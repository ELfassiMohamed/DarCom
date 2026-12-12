# Implementation Plan — Listings API

**Target Specification:** [`API-Specification - Listings.md`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/API-Specification%20-%20Listings.md)  
**Feasibility Reference:** [`Feasibility Report - Listings API.md`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/Feasibility%20Report%20-%20Listings%20API.md)  
**Backend Framework:** Jakarta EE 10 · Jersey 3.1.1 (HK2 DI) · Hibernate 6.4.4 · PostgreSQL

---

## 1. Overview & Strategy

The implementation directly leverages the existing architecture and conventions in `darcom-backend`:
- **Repository pattern:** Repositories instantiate inside `Tx.inTransaction` or `Tx.inRead` with a transactional `EntityManager`.
- **Dependency Injection:** HK2 `@Singleton` bindings registered in `ApiApplication.java`.
- **Security & RBAC:** `@Secured` combined with `@RolesAllowed("HOST")` and principal extraction via `AuthenticatedUser`.
- **DTOs:** Pure Java `record`s with static `from(Entity)` factories and validation annotations.
- **Pagination:** Reusing `Pageable` and `PageResponse<T>`.

---

## 2. Phase-by-Phase Breakdown

```mermaid
flowchart TD
    P0["Phase 0: Dependencies & Config"] --> P1["Phase 1: DTOs & Error Codes"]
    P1 --> P2["Phase 2: Repository Layer"]
    P2 --> P3["Phase 3: Photo Storage & Service Layer"]
    P3 --> P4["Phase 4: JAX-RS Resource Endpoints"]
    P4 --> P5["Phase 5: App Registration & Verification"]
```

---

### Phase 0: Dependencies & Configuration Fixes

#### 1. Add Multipart Dependency in [`pom.xml`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/pom.xml)
Add `jersey-media-multipart` matching Jersey version `3.1.1`:
```xml
<dependency>
    <groupId>org.glassfish.jersey.media</groupId>
    <artifactId>jersey-media-multipart</artifactId>
    <version>3.1.1</version>
</dependency>
```

#### 2. Update [`Listing.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/main/java/com/backend/domain/Listing.java)
- Adjust `pricePerNight` validation annotation from `@PositiveOrZero` to `@Positive` to enforce strict positive pricing as required by the specification.

#### 3. Update [`ErrorCode.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/main/java/com/backend/exception/ErrorCode.java)
Add error codes referenced by the specification:
```java
public static final String LISTING_NOT_FOUND = "LISTING_NOT_FOUND";
public static final String NOT_OWNER = "NOT_OWNER";
public static final String EMAIL_NOT_VERIFIED = "EMAIL_NOT_VERIFIED";
public static final String CANNOT_DELETE_WITH_ACTIVE_BOOKINGS = "CANNOT_DELETE_WITH_ACTIVE_BOOKINGS";
public static final String INVALID_FILE_TYPE = "INVALID_FILE_TYPE";
public static final String FILE_TOO_LARGE = "FILE_TOO_LARGE";
```

#### 4. Configure Upload Storage in [`AppConfig.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/main/java/com/backend/config/AppConfig.java)
- Add property `uploadDir` (defaulting to e.g. `uploads/photos` or configured via `.env` variable `UPLOAD_DIR`).
- Add base URL resolution for serving photos locally (e.g. `http://localhost:8080/api/photos/` or direct static context).

---

### Phase 1: DTO Layer (`com.backend.dto.listing`)

Create Java records in package `com.backend.dto.listing`:

1. **`CreateListingRequest.java`** / **`UpdateListingRequest.java`**:
   - `title`: `@NotBlank @Size(max = 255)`
   - `description`: `@Size(max = 2000)`
   - `city`: `@NotBlank @Size(max = 120)`
   - `address`: `@Size(max = 255)`
   - `pricePerNight`: `@NotNull @Positive`
   - `currency`: `@Size(max = 3)` (defaults to `"MAD"`)
   - `mealsIncluded`: `boolean`
   - `activities`: `Set<String>`

2. **`HostSummaryDto.java`**:
   - Fields: `UUID id`, `String fullName`
   - Factory: `static HostSummaryDto from(User user)`

3. **`PhotoDto.java`**:
   - Fields: `UUID id`, `String url`, `int sortOrder`
   - Factory: `static PhotoDto from(Photo photo)`

4. **`ListingSummaryDto.java`**:
   - Fields: `UUID id`, `String title`, `String city`, `BigDecimal pricePerNight`, `String currency`, `String mainPhotoUrl`, `String hostName`
   - Factory: `static ListingSummaryDto from(Listing listing)`

5. **`ListingDetailDto.java`**:
   - Fields: `UUID id`, `HostSummaryDto host`, `String title`, `String description`, `String city`, `String address`, `BigDecimal pricePerNight`, `String currency`, `boolean mealsIncluded`, `Set<String> activities`, `ListingStatus status`, `List<PhotoDto> photos`, `Instant createdAt`, `Instant updatedAt`
   - Factory: `static ListingDetailDto from(Listing listing)`

---

### Phase 2: Repository Layer (`com.backend.repository.ListingRepository`)

Create `ListingRepository` extending `GenericRepository<Listing>` following the query patterns in [`UserRepository.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/main/java/com/backend/repository/UserRepository.java):

```java
public class ListingRepository extends GenericRepository<Listing> {
    public ListingRepository(EntityManager em) {
        super(em, Listing.class);
    }
    
    // Public search with dynamic predicates (CriteriaBuilder)
    public List<Listing> search(String city, BigDecimal minPrice, BigDecimal maxPrice, 
                                Boolean mealsIncluded, Pageable pageable, String sortField, boolean asc);

    // Matching count query for pagination envelope
    public long countSearch(String city, BigDecimal minPrice, BigDecimal maxPrice, Boolean mealsIncluded);

    // Host listings (all statuses: ACTIVE, HIDDEN, REMOVED)
    public List<Listing> findByHost(UUID hostId, Pageable pageable, String sortField, boolean asc);
    public long countByHost(UUID hostId);

    // Check for active bookings preventing soft delete (PENDING, CONFIRMED)
    public boolean hasActiveBookings(UUID listingId);
}
```

#### Booking Check Implementation Detail:
```sql
SELECT COUNT(b) FROM Booking b 
WHERE b.listing.id = :listingId 
  AND b.status IN (BookingStatus.PENDING, BookingStatus.CONFIRMED)
```

---

### Phase 3: Service Layer & Storage Utility

#### 1. File Storage (`com.backend.service.FileStorageService`)
- Responsible for handling photo storage:
  - Allowed MIME types: `image/jpeg`, `image/png`, `image/webp`.
  - Max file size: 5 MB (throws `413 FILE_TOO_LARGE`).
  - Generates secure unique filename using `UUID.randomUUID()` + extension.
  - Saves file to designated upload directory.
  - Deletes physical files when a photo is removed.

#### 2. `ListingService` (`com.backend.service.ListingService`)
Annotated with `@Singleton`:

| Method | Role/Rule | Behavior |
|---|---|---|
| `create(UUID hostId, CreateListingRequest req)` | `HOST` (verified) | Validates host is verified; creates `Listing` with `status = ACTIVE`; persists via `Tx.inTransaction`. |
| `listPublic(city, minPrice, maxPrice, mealsIncluded, page, size, sort)` | Public | Parses query params; queries `ListingRepository.search()` filtering only `status = ACTIVE`; returns `PageResponse<ListingSummaryDto>`. |
| `getById(UUID id)` | Public | Fetches listing; throws `404 LISTING_NOT_FOUND` if absent or `REMOVED`; returns `ListingDetailDto`. |
| `update(UUID id, UUID hostId, CreateListingRequest req)` | `HOST` | Checks ownership (`403 NOT_OWNER`); updates all fields; returns `ListingDetailDto`. |
| `delete(UUID id, UUID hostId)` | `HOST` | Checks ownership; checks `hasActiveBookings` (`409 CANNOT_DELETE_WITH_ACTIVE_BOOKINGS`); sets `status = REMOVED`. |
| `listMine(UUID hostId, page, size, sort)` | `HOST` | Queries host's listings regardless of status; returns `PageResponse<ListingSummaryDto>`. |
| `addPhoto(UUID listingId, UUID hostId, InputStream stream, FormDataContentDisposition meta)` | `HOST` | Checks ownership; saves photo file via `FileStorageService`; attaches `Photo` entity with next `sortOrder`; returns `PhotoDto`. |
| `deletePhoto(UUID listingId, UUID photoId, UUID hostId)` | `HOST` | Checks ownership; removes `Photo` entity and triggers disk deletion. |

---

### Phase 4: JAX-RS Resource Endpoints (`com.backend.resource.ListingResource`)

Create `ListingResource` mapped at `@Path("/listings")`:

```java
@Path("/listings")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class ListingResource {

    @Inject
    private ListingService listingService;

    // 1. POST /listings (Create)
    @POST
    @Secured
    @RolesAllowed("HOST")
    public Response create(@Context SecurityContext sec, @Valid CreateListingRequest req);

    // 2. GET /listings (Public Search)
    @GET
    public Response list(
        @QueryParam("city") String city,
        @QueryParam("minPrice") String minPrice,
        @QueryParam("maxPrice") String maxPrice,
        @QueryParam("mealsIncluded") String mealsIncluded,
        @QueryParam("page") @DefaultValue("0") String page,
        @QueryParam("size") @DefaultValue("20") String size,
        @QueryParam("sort") String sort
    );

    // 3. GET /listings/mine (Host's own listings - defined BEFORE /{id} to avoid path collision)
    @GET
    @Path("/mine")
    @Secured
    @RolesAllowed("HOST")
    public Response listMine(@Context SecurityContext sec, ...);

    // 4. GET /listings/{id} (Public Detail)
    @GET
    @Path("/{id}")
    public Response getById(@PathParam("id") UUID id);

    // 5. PUT /listings/{id} (Full Replace)
    @PUT
    @Path("/{id}")
    @Secured
    @RolesAllowed("HOST")
    public Response update(@PathParam("id") UUID id, @Context SecurityContext sec, @Valid CreateListingRequest req);

    // 6. DELETE /listings/{id} (Soft Delete)
    @DELETE
    @Path("/{id}")
    @Secured
    @RolesAllowed("HOST")
    public Response delete(@PathParam("id") UUID id, @Context SecurityContext sec);

    // 7. POST /listings/{id}/photos (Photo Upload)
    @POST
    @Path("/{id}/photos")
    @Consumes(MediaType.MULTIPART_FORM_DATA)
    @Secured
    @RolesAllowed("HOST")
    public Response uploadPhoto(
        @PathParam("id") UUID id,
        @Context SecurityContext sec,
        @FormDataParam("file") InputStream fileStream,
        @FormDataParam("file") FormDataContentDisposition fileMetaData
    );

    // 8. DELETE /listings/{id}/photos/{photoId}
    @DELETE
    @Path("/{id}/photos/{photoId}")
    @Secured
    @RolesAllowed("HOST")
    public Response deletePhoto(@PathParam("id") UUID id, @PathParam("photoId") UUID photoId, @Context SecurityContext sec);
}
```

> [!IMPORTANT]
> Ensure `@Path("/mine")` is declared before `@Path("/{id}")` so JAX-RS path matching does not attempt to parse `"mine"` as a `UUID`.

---

### Phase 5: HK2 DI Registration & App Configuration

Update [`ApiApplication.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/main/java/com/backend/config/ApiApplication.java):
1. Register `MultiPartFeature.class`:
   ```java
   register(MultiPartFeature.class);
   ```
2. Bind the new services in `AbstractBinder`:
   ```java
   bind(FileStorageService.class).to(FileStorageService.class).in(Singleton.class);
   bind(ListingService.class).to(ListingService.class).in(Singleton.class);
   ```

---

## 3. Verification & Testing Checklist

| Test Case | Method & Route | Expected Status & Outcome |
|---|---|---|
| Unverified host attempts listing creation | `POST /listings` | `403 EMAIL_NOT_VERIFIED` |
| Valid listing creation by verified host | `POST /listings` | `201 Created` with full `ListingDetailDto` |
| Public browse with filters (city, price) | `GET /listings?city=Tetouan&maxPrice=500` | `200 OK` with `PageResponse<ListingSummaryDto>` |
| Fetch listing by valid ID | `GET /listings/{id}` | `200 OK` with full details & photos |
| Fetch non-existent listing ID | `GET /listings/{random-uuid}` | `404 LISTING_NOT_FOUND` |
| Non-owner attempts PUT/DELETE | `PUT/DELETE /listings/{id}` | `403 NOT_OWNER` |
| Delete listing with pending booking | `DELETE /listings/{id}` | `409 CANNOT_DELETE_WITH_ACTIVE_BOOKINGS` |
| Valid soft delete | `DELETE /listings/{id}` | `204 No Content` (`status = REMOVED` in DB) |
| Host accesses my listings | `GET /listings/mine` | `200 OK` showing all host listings including `REMOVED`/`HIDDEN` |
| Upload invalid file type (.exe / .txt) | `POST /listings/{id}/photos` | `400 INVALID_FILE_TYPE` |
| Upload valid photo (JPEG/PNG) | `POST /listings/{id}/photos` | `201 Created` with `PhotoDto` |
