# Feasibility Report — Listings API Specification

> [!IMPORTANT]
> **Verdict: HIGHLY FEASIBLE ✅** — The codebase already has a solid, well-architected foundation. Every pattern needed (auth, pagination, error handling, DTO mapping, transactions) already exists. The Listings API is a straightforward extension.

---

## What Already Exists ✅

| Layer | Status | Details |
|---|---|---|
| **Dependencies** | ✅ | Jakarta EE 10, Jersey 3.1.1, Hibernate 6.4.4, PostgreSQL, JWT, BCrypt, Bean Validation, Jackson with JSR-310 |
| **Entities** | ✅ | `User`, `Listing`, `Photo`, `ListingStatus`, `RefreshToken`, `Booking`, `BookingStatus` — all present and match the spec |
| **Security** | ✅ | `@Secured` + `AuthenticationFilter` + JWT + `@RolesAllowed("HOST")` — fully functional, ready to use |
| **Pagination** | ✅ | `Pageable`, `PageResponse<T>` — matches the spec envelope exactly |
| **Base Repository** | ✅ | `GenericRepository<T>` with `findById`, `findAll(Pageable)`, `create`, `update`, `delete`, `count` |
| **Error Handling** | ✅ | Standard error envelope + `ErrorCode` constants + exception mappers |
| **Transactions** | ✅ | `Tx` utility with `inTransaction()`, `inRead()` — short-lived EntityManager per operation |
| **Config** | ✅ | `persistence.xml`, `.env`-based config, Jackson ISO-8601 setup |

---

## What Needs to Be Created ❌

| Component | Files to Create | Effort |
|---|---|---|
| **Resource** | `ListingResource.java` (7 endpoints) | Medium |
| **Service** | `ListingService.java` (all business logic) | Medium |
| **Repository** | `ListingRepository.java` (search queries, booking checks) | Medium |
| **DTOs** | `CreateListingRequest`, `ListingSummaryDto`, `ListingDetailDto`, `PhotoDto`, `HostSummaryDto` | Low |
| **Error Codes** | Add 6 new constants to `ErrorCode.java` | Trivial |
| **HK2 Binding** | Register `ListingService` + `ListingRepository` in `ApiApplication` | Trivial |
| **Dependency** | Add `jersey-media-multipart` to `pom.xml` | Trivial |
| **Photo Storage** | Local-disk file storage utility | Low |
| **MultiPart Registration** | Register `MultiPartFeature` in `ApiApplication` | Trivial |

---

## Endpoint-by-Endpoint Feasibility

| Endpoint | Feasibility | Notes |
|---|---|---|
| `POST /listings` | ✅ Easy | Follow `AuthResource` pattern; check HOST role + verified |
| `GET /listings` | ✅ Easy | Public, paginated; needs Criteria API queries for filters (`city`, `minPrice`, `maxPrice`, `mealsIncluded`). `UserRepository.search()` is a template |
| `GET /listings/{id}` | ✅ Easy | Standard findById → map to detail DTO |
| `PUT /listings/{id}` | ✅ Easy | Ownership check + full replace |
| `DELETE /listings/{id}` | ✅ Easy | Soft delete; needs booking status check (`PENDING`/`CONFIRMED` → `409`) |
| `GET /listings/mine` | ✅ Easy | Filter by `host_id` from JWT, return all statuses |
| `POST /listings/{id}/photos` | ⚠️ Moderate | Requires adding `jersey-media-multipart` dependency + `MultiPartFeature` + file storage utility |
| `DELETE /listings/{id}/photos/{photoId}` | ✅ Easy | Ownership check + cascade/orphanRemoval |

---

## Minor Inconsistencies to Resolve

| Issue | Severity | Recommendation |
|---|---|---|
| CDI vs HK2 | 🟢 None | Project uses HK2 consistently — just follow existing pattern |
| `@PositiveOrZero` on `pricePerNight` | 🟡 Low | Change to `@Positive` to match spec (price = 0 is likely unintended) |
| `Set<String>` vs `List<String>` for activities | 🟢 None | Set is arguably better — prevents duplicates, serializes as JSON array |
| Missing error codes in `ErrorCode` | 🟡 Low | Add: `LISTING_NOT_FOUND`, `NOT_OWNER`, `EMAIL_NOT_VERIFIED`, `INVALID_FILE_TYPE`, `FILE_TOO_LARGE`, `CANNOT_DELETE_WITH_ACTIVE_BOOKINGS` |

---

## Risk Assessment

| Risk | Level | Mitigation |
|---|---|---|
| Multipart upload (photo) | 🟡 Low | Standard Jersey extension; well-documented |
| Complex search queries | 🟡 Low | Existing `UserRepository.search()` is an excellent template |
| BookingStatus check for soft-delete | ✅ Confirmed | `BookingStatus` enum includes `PENDING` and `CONFIRMED` |
| Photo storage path config | 🟡 Low | Local disk with `.env` config is simplest for MVP |

> [!TIP]
> **No blockers identified.** The estimated effort for full implementation is **~1–2 days** for an experienced developer familiar with the codebase.
