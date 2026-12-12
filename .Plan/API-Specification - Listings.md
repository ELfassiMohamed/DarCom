# API Specification — Co-Hosting Platform MVP

Stack: Jakarta EE 10 (JAX-RS, Jakarta Security, CDI) · PostgreSQL + Hibernate · Angular frontend
Base URL: `http://localhost:8080/api` (dev) — versioned under `/api` from day one.

---

## 1. Conventions

**Content-Type:** `application/json; charset=utf-8` for all requests/responses, except photo upload (`multipart/form-data`).

**Authentication:** `Authorization: Bearer <accessToken>` header. Any endpoint marked "Auth: Bearer" returns `401 UNAUTHENTICATED` if the header is missing, malformed, or the token is expired/invalid — this is not repeated per endpoint below.

**IDs:** UUID v4 strings for every resource (`3fa85f64-5717-4562-b3fc-2c963f66afa6`). Avoids ID enumeration on public endpoints like listing browsing.

**Timestamps:** ISO 8601 UTC, e.g. `2026-09-19T14:30:00Z`.

**Architecture layering (what sits behind each endpoint):**
`JAX-RS Resource (controller)` → `CDI Service (business logic, validation, transactions)` → `Repository/DAO (JPA)` → `Entity`.
Resources never serialize JPA entities directly — map to DTOs at the boundary. This matters concretely with Hibernate: a raw entity response will either leak internal fields or throw lazy-initialization exceptions on unfetched associations the moment Jackson tries to serialize them. List endpoints return **summary DTOs** (lighter payload); `GET /{id}` returns **full DTOs**.

**Single-resource responses** are returned raw (not wrapped). **Collection responses** use a standard paginated envelope:
```json
{
  "items": [ ],
  "page": 0,
  "size": 20,
  "totalItems": 137,
  "totalPages": 7
}
```
Query params: `page` (0-indexed, default 0), `size` (default 20, max 100), `sort` (e.g. `sort=createdAt,desc`).

**Standard error envelope** (all 4xx/5xx):
```json
{
  "timestamp": "2026-09-19T14:30:00Z",
  "status": 409,
  "error": "EMAIL_ALREADY_EXISTS",
  "message": "An account with this email already exists",
  "path": "/api/v1/auth/register"
}
```

**Status codes used:**

| Code | Used for |
|---|---|
| 200 OK | Successful GET / PUT / PATCH with a body |
| 201 Created | Successful POST creating a resource |
| 204 No Content | Successful DELETE, or actions with no body to return |
| 400 Bad Request | Validation failure on input |
| 401 Unauthorized | Missing / invalid / expired token (implicit on all Bearer endpoints) |
| 403 Forbidden | Authenticated, but wrong role / not the resource owner / not verified |
| 404 Not Found | Resource doesn't exist |
| 409 Conflict | State conflict (duplicate email, invalid status transition) |
| 500 Internal Server Error | Unhandled — not listed per endpoint |

---

## 2. Roles

| Role | Assigned via |
|---|---|
| `VISITOR` | Public registration |
| `HOST` | Public registration |
| `ADMIN` | **Not self-registerable.** Seeded directly (migration script / initial DB seed), or created by an existing admin out-of-band. There is no public endpoint that issues the ADMIN role. |

---

## 3. Core Resources (data dictionary)

| Entity | Key fields |
|---|---|
| **User** | id, email, fullName, role (`HOST`\|`VISITOR`\|`ADMIN`), verified, blocked, createdAt |
| **Listing** | id, hostId, title, description, city, address, pricePerNight, currency, mealsIncluded, activities[], status (`ACTIVE`\|`HIDDEN`\|`REMOVED`), createdAt |
| **Photo** | id, listingId, url, sortOrder |
| **RefreshToken** | id, userId, tokenHash, expiresAt, createdAt — not in the original list; it's what actually makes `/auth/refresh` and `/auth/logout` in §4 possible |


---

## 6. Listings

### `POST /listings`
**Auth:** Bearer, role `HOST`
**Request**
```json
{
  "title": "Cozy riad near the medina",
Passwords are never returned in any response, ever. Full JPA entity code and SQL DDL for all seven entities: §12–§13.
  "description": "Two-bedroom riad, 10 min walk to the stadium.",
  "city": "Tetouan",
  "address": "12 Rue de la Kasbah",
  "pricePerNight": 450.00,
  "currency": "MAD",
  "mealsIncluded": true,
  "activities": ["Airport pickup", "Guided medina tour"]
}
```
**Response `201`:** full `Listing` object, `status` defaults to `ACTIVE`.
**Errors:** `400 VALIDATION_ERROR`, `403 EMAIL_NOT_VERIFIED`

---

### `GET /listings`
**Auth:** none (public)
**Query params:** `city`, `minPrice`, `maxPrice`, `mealsIncluded`, `page`, `size`, `sort`
**Response `200`:** paginated envelope of **summary** DTOs:
```json
{
  "items": [
    {
      "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "title": "Cozy riad near the medina",
      "city": "Tetouan",
      "pricePerNight": 450.00,
      "currency": "MAD",
      "mainPhotoUrl": "https://.../photo1.jpg",
      "hostName": "Youssef El Amrani"
    }
  ],
  "page": 0, "size": 20, "totalItems": 1, "totalPages": 1
}
```

---

### `GET /listings/{id}`
**Auth:** none
**Response `200`:** full `Listing` DTO including `photos[]` and a host summary block.
**Errors:** `404 LISTING_NOT_FOUND`

---

### `PUT /listings/{id}`
**Auth:** Bearer, role `HOST`, must own the listing
Full replace — the frontend submits the complete edited form, not a partial diff.
**Request:** same shape as `POST /listings`.
**Response `200`:** updated `Listing`.
**Errors:** `403 NOT_OWNER`, `404 LISTING_NOT_FOUND`

---

### `DELETE /listings/{id}`
**Auth:** Bearer, role `HOST`, owner
Soft delete — sets `status = REMOVED`, never a hard delete (preserves booking/message history for anything already tied to it).
**Response:** `204`
**Errors:** `403 NOT_OWNER`, `404 LISTING_NOT_FOUND`, `409 CANNOT_DELETE_WITH_ACTIVE_BOOKINGS` (has `PENDING` or `CONFIRMED` bookings)

---

### `GET /listings/mine`
**Auth:** Bearer, role `HOST`
**Response `200`:** paginated list of the host's own listings, any status (so they can see their `HIDDEN`/`REMOVED` ones too).

---

### `POST /listings/{id}/photos`
**Auth:** Bearer, role `HOST`, owner
**Content-Type:** `multipart/form-data`, field name `file`
**Response `201`:** `{ "id": "...", "url": "https://.../photo1.jpg", "sortOrder": 0 }`
**Errors:** `400 INVALID_FILE_TYPE`, `413 FILE_TOO_LARGE`, `403 NOT_OWNER`
Storage backend (local disk vs. object storage) is an infrastructure decision, not an API contract detail — see Open Decisions.

---

### `DELETE /listings/{id}/photos/{photoId}`
**Auth:** Bearer, role `HOST`, owner
**Response:** `204`



## 12. Entities (JPA)

Seven entities, not six. `RefreshToken` wasn't in the original data dictionary, but §4 already commits you to `/auth/refresh` and `/auth/logout` — without a table to persist and revoke refresh tokens, both of those endpoints are unbuildable. Adding it now instead of leaving it as a gap you discover mid-sprint.

A few choices below worth understanding, not just copying:

- **`GenerationType.UUID`** generates the UUID in Java before insert (standard since Jakarta Persistence 3.1 / Jakarta EE 10) — no round-trip to the DB required to get the ID back.
- **`BigDecimal`, never `double`/`float`, for `pricePerNight`.** Binary floating point can't represent most decimal fractions exactly — `0.1 + 0.2` isn't `0.3` in a `double`. For money that's not a rounding curiosity, it's a bug waiting to be found by a recruiter asking "how do you handle currency." `BigDecimal` in Java maps to `NUMERIC(10,2)` in Postgres.
- **`activities` is `@ElementCollection`, not a full entity.** A list of strings owned entirely by the listing doesn't need its own identity or repository — making it a full `Activity` entity would be modeling ceremony with no payoff.
- **Omitted below for brevity, but required to compile:** a no-args constructor (JPA needs one), getters/setters (or pull in Lombok's `@Getter @Setter` to cut the boilerplate), and `equals()`/`hashCode()` implemented off `id` alone — not all fields, which breaks the moment Hibernate hands you a lazy proxy instead of the real object.
- **`@Email`, `@NotBlank`, `@Positive`, `@NotNull`** are Jakarta Bean Validation (`jakarta.validation.constraints.*`), not JPA. They fire when you call `@Valid` on the incoming DTO in a JAX-RS resource method, before anything touches the database — validate at the boundary, don't rely on the DB constraint to be your only line of defense.

### User
```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Email
    @NotBlank
    @Column(nullable = false, unique = true)
    private String email;

    @NotBlank
    @Column(nullable = false)
    private String passwordHash;

    @NotBlank
    @Column(nullable = false)
    private String fullName;

    private String phone;

    @NotNull
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Role role;

    @Column(nullable = false)
    private boolean verified = false;

    @Column(nullable = false)
    private boolean blocked = false;

    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    public enum Role { HOST, VISITOR, ADMIN }
}
```

### Listing
```java
@Entity
@Table(name = "listings")
public class Listing {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "host_id", nullable = false)
    private User host;

    @NotBlank
    @Column(nullable = false)
    private String title;

    @Column(columnDefinition = "TEXT")
    private String description;

    @NotBlank
    @Column(nullable = false)
    private String city;

    private String address;

    @Positive
    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal pricePerNight;

    @Column(nullable = false, length = 3)
    private String currency = "MAD";

    @Column(nullable = false)
    private boolean mealsIncluded = false;

    @ElementCollection
    @CollectionTable(name = "listing_activities", joinColumns = @JoinColumn(name = "listing_id"))
    @Column(name = "activity")
    private List<String> activities = new ArrayList<>();

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Status status = Status.ACTIVE;

    @OneToMany(mappedBy = "listing", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Photo> photos = new ArrayList<>();

    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    private Instant updatedAt;

    public enum Status { ACTIVE, HIDDEN, REMOVED }
}
```

### Photo
```java
@Entity
@Table(name = "photos")
public class Photo {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "listing_id", nullable = false)
    private Listing listing;

    @NotBlank
    @Column(nullable = false)
    private String url;

    @Column(nullable = false)
    private int sortOrder = 0;
}
```



### RefreshToken
```java
@Entity
@Table(name = "refresh_tokens")
public class RefreshToken {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @Column(nullable = false, unique = true, length = 512)
    private String tokenHash;

    @Column(nullable = false)
    private Instant expiresAt;

    @Column(nullable = false, updatable = false)
    private Instant createdAt;
}
```
Store a **hash** of the refresh token, not the raw value — same principle as passwords. A leaked `refresh_tokens` table shouldn't hand out usable tokens.

### Entity Relationships
```mermaid
erDiagram
    USERS ||--o{ LISTINGS : hosts
    USERS ||--o{ BOOKINGS : "books as visitor"
    USERS ||--o{ MESSAGES : sends
    USERS ||--o{ MESSAGES : receives
    USERS ||--o{ REPORTS : files
    USERS ||--o{ REPORTS : "is reported in"
    USERS ||--o{ REFRESH_TOKENS : owns
    LISTINGS ||--o{ PHOTOS : has
    LISTINGS ||--o{ LISTING_ACTIVITIES : has
    LISTINGS ||--o{ BOOKINGS : receives
    LISTINGS ||--o{ MESSAGES : "discussed in"
    LISTINGS |o--o{ REPORTS : "optionally referenced in"
```



## 14. Open Decisions You Still Need to Make

These aren't optional footnotes — each one changes actual entity fields or endpoint behavior if you decide differently:

1. **Pricing model.** This spec assumes **per-night** pricing (`pricePerNight × nights = totalPrice`), for more than 3 night add 7.5% discount .
2. **Refresh token storage — now built, confirm you actually want it.** §12–§13 already give you the `RefreshToken` entity and `refresh_tokens` table, so `/auth/refresh` and `/auth/logout` are implementable exactly as specified. The real decision left is whether that's worth the complexity on your timeline: if not, cut `/logout` and `refresh_tokens` entirely, shorten the access token's `expiresIn`, and accept that as your only mitigation instead of building and testing real token revocation under a deadline.
3. **Photo storage backend.** Local disk works for a demo 
4. **Unhiding listings after unblock.** Right now, unblocking a host does not automatically re-activate their hidden listings. Fine as a safe default — but decide if that's actually what you want, or if it should be a deliberate second admin action.

