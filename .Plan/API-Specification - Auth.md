# What I want to achive 

Me goal to to build a effecient Authenticated system using Java EE + JWT and email verification using Gmail SMTP
For Now I want Auth for user , admin and JWT , the email verfification will come after this , I already have a DB connection implemented also entites migrated .
Create a direct clear IMPLEMENTATION_PLAN.md that has instruction for OpenCode to start building  


# API Specification for Auth — Co-Hosting Platform MVP

Stack: Jakarta EE 10 (JAX-RS) · Java 21 · PostgreSQL + Hibernate 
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
  "path": "/api/auth/register"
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
| **RefreshToken** | id, userId, tokenHash, expiresAt, createdAt — not in the original list; it's what actually makes `/auth/refresh` and `/auth/logout` in §4 possible |

Passwords are never returned in any response, ever. Full JPA entity code and SQL DDL for all seven entities: §12–§13.

---

## 4. Auth & Account

### `POST /auth/register`
**Auth:** none
Public registration for `HOST` or `VISITOR` only — one unified flow, one `User` table with a `role` field. Do not build separate host/visitor auth systems.

**Request**
```json
{
  "email": "host@example.com",
  "password": "SecurePass123!",
  "fullName": "Youssef El Amrani",
  "role": "HOST"  or "VISITOR"
}
```

**Response `201`**
```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "email": "host@example.com",
  "fullName": "Youssef El Amrani",
  "role": "HOST",
  "verified": false,
  "createdAt": "2026-09-19T14:30:00Z"
}
```
Side effect: sends a verification email containing a signed, time-limited token.(Avoid this for Now , SMTP not yet set up)

**Errors**
| Status | Code |
|---|---|
| 400 | `VALIDATION_ERROR` (weak password, invalid email, role not HOST/VISITOR) |
| 409 | `EMAIL_ALREADY_EXISTS` |

---

### `POST /auth/verify-email`(Avoid this for Now , SMTP not yet set up)
**Auth:** none
**Request:** `{ "token": "eyJhbGciOi..." }`
**Response `200`:** `{ "message": "Email verified successfully" }`
**Errors:** `400 INVALID_OR_EXPIRED_TOKEN`

---

### `POST /auth/resend-verification`(Avoid this for Now , SMTP not yet set up)
**Auth:** none
**Request:** `{ "email": "host@example.com" }`
**Response `200`:** `{ "message": "Verification email sent" }`
**Errors:** `404 USER_NOT_FOUND`, `409 ALREADY_VERIFIED`
Rate-limit this endpoint — it's a classic spam/abuse vector.

---

### `POST /auth/login`
**Auth:** none
Login succeeds regardless of verification status — verification gates specific *actions*, not the ability to sign in and browse. This is deliberate; see the note at the top of this response.

**Request:** `{ "email": "host@example.com", "password": "SecurePass123!" }`

**Response `200`**
```json
{
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "eyJhbGciOi...",
  "expiresIn": 900,
  "user": {
    "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "email": "host@example.com",
    "role": "HOST",
    "verified": false
  }
}
```
**Errors:** `401 INVALID_CREDENTIALS`, `403 ACCOUNT_BLOCKED`

---

### `POST /auth/refresh`
**Auth:** none (refresh token carried in body)
**Request:** `{ "refreshToken": "eyJhbGciOi..." }`
**Response `200`:** `{ "accessToken": "eyJhbGciOi...", "expiresIn": 900 }`
**Errors:** `401 INVALID_OR_EXPIRED_REFRESH_TOKEN`

---

### `POST /auth/logout`
**Auth:** Bearer
**Request:** `{ "refreshToken": "eyJhbGciOi..." }`
**Response:** `204`
Requires a server-side refresh-token store (DB table or cache) that this call deletes from — a pure stateless JWT cannot be revoked before it naturally expires. See Open Decisions.

---

### `POST /auth/forgot-password`(Avoid this for Now , SMTP not yet set up)
**Auth:** none
**Request:** `{ "email": "host@example.com" }`
**Response `200`:** `{ "message": "If that email exists, a reset link was sent" }`
Always return this generic message — never reveal whether the email exists. That's a standard enumeration-prevention practice, not paranoia.

---

### `POST /auth/reset-password`(Avoid this for Now , SMTP not yet set up)
**Auth:** none
**Request:** `{ "token": "eyJhbGciOi...", "newPassword": "NewSecurePass456!" }`
**Response `200`:** `{ "message": "Password reset successfully" }`
**Errors:** `400 INVALID_OR_EXPIRED_TOKEN`

---

## 5. User Profile

### `GET /users/me`
**Auth:** Bearer (any role)
**Response `200`:** full `User` object (see §3).

### `PUT /users/me`
**Auth:** Bearer
**Request:** `{ "fullName": "Youssef El Amrani", "phone": "+212600000000" }`
Email and password changes are deliberately **not** handled here — separate flows (reset-password for password; a dedicated change-email flow with re-verification if you build it later) so this endpoint can't be used to silently hijack the identity fields.
**Response `200`:** updated `User` object.

-----------------------------------------------------------------------------------------------------------------

## 6. Admin — Users

Provide Sql script to seed Admin via PgAdmin 


### `GET /admin/users`
**Auth:** `ADMIN`
**Query params:** `role`, `verified`, `blocked`, `search` (name/email), `page`, `size`
**Response `200`:** paginated users.

### `GET /admin/users/{id}`
**Auth:** `ADMIN`
**Response `200`:** full user detail, including a summary of their listing count / report count.

### `PATCH /admin/users/{id}/block`
**Auth:** `ADMIN`
**Request:** `{ "reason": "Multiple verified reports of no-show" }`
**Response `200`:** updated user, `blocked: true`.
**Side effect:** if the blocked user is a `HOST`, all of their `ACTIVE` listings are set to `HIDDEN`. A blocked host with live listings is an inconsistent state, not an edge case to ignore.

### `PATCH /admin/users/{id}/unblock`
**Auth:** `ADMIN`
**Response `200`:** updated user, `blocked: false`. (Listings hidden by the block are **not** auto-restored — the admin re-activates them deliberately, see Open Decisions.)

---

## 11. Health

### `GET /health`
**Auth:** none
**Response `200`:** `{ "status": "UP" }`
Trivial, but you want this before deploying to any free-tier host — it's what uptime checks and deployment platforms poll.

----
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    @Column(name = "id", updatable = false, nullable = false)
    private UUID id;

    @Email
    @NotBlank
    @Column(name = "email", nullable = false, unique = true, length = 255)
    private String email;

    @NotBlank
    @Column(name = "password_hash", nullable = false, length = 255)
    private String passwordHash;

    @NotBlank
    @Column(name = "full_name", nullable = false, length = 255)
    private String fullName;

    @Column(name = "phone", length = 30)
    private String phone;

    @NotNull
    @Enumerated(EnumType.STRING)
    @Column(name = "role", nullable = false, length = 20)
    private UserRole role;

    @Column(name = "verified", nullable = false)
    private boolean verified = false;

    @Column(name = "blocked", nullable = false)
    private boolean blocked = false;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

------------

@Entity
@Table(name = "refresh_tokens")
public class RefreshToken {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    @Column(name = "id", updatable = false, nullable = false)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @NotBlank
    @Column(name = "token_hash", nullable = false, unique = true, length = 512)
    private String tokenHash;

    @NotNull
    @Column(name = "expires_at", nullable = false)
    private Instant expiresAt;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;


