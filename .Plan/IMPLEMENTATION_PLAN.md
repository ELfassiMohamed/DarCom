# IMPLEMENTATION_PLAN.md — Auth (JWT + Roles) for darcom-backend

Target: implement authentication/authorization for `HOST`, `VISITOR` and `ADMIN` using JAX-RS (Jersey) + JWT.
Email verification, password reset and SMTP are **out of scope for now** (see §9).

Read this whole file first, then execute the phases in §5 in order.

---

## 0. Rules for the agent (OpenCode)

1. **Read before you write.** Never guess names of entity fields, existing helpers or packages. Open the file, then use what is there.
2. **Reuse the existing DB setup** (EntityManager / SessionFactory bootstrap). Do not replace or rewrite it.
3. **Build after every phase:** `mvn -q clean package -DskipTests` must pass before starting the next phase. Fix errors immediately.
4. **No new dependencies** except the test-scope ones listed in Phase 1. Everything else (jjwt 0.13.0, bcrypt 0.10.2, Jersey 3.1.1 + HK2, Hibernate Validator 8, Jackson 2.18.5 + jsr310, dotenv-java) is already in `pom.xml`.
5. **Resources never return JPA entities.** Use DTOs (Java records). Hash / password fields never appear in any response, log line or exception message.
6. **Do not implement deferred features** (verify-email, resend-verification, forgot/reset-password, SMTP, rate limiting).
7. If the spec is silent, follow §3 (Decisions). If still unclear, pick the simplest safe option and list it in the final report (§10). Do not stop to ask unless the build is blocked.
8. Java 21 is available: use records for DTOs, `var`, switch expressions where they help. Keep code boring and readable.

---

## 1. Scope

**In scope (this plan)**

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout` |
| Profile | `GET /users/me`, `PUT /users/me` |
| Admin users | `GET /admin/users`, `GET /admin/users/{id}`, `PATCH /admin/users/{id}/block`, `PATCH /admin/users/{id}/unblock` |
| Health | `GET /health` |
| Infra | JWT filter, role checks, error envelope, pagination envelope, CORS, admin seed SQL |

Base path: `/api` (JAX-RS `@ApplicationPath("/api")`). All JSON is UTF-8. IDs are UUIDs. Timestamps are ISO-8601 UTC (`2026-09-19T14:30:00Z`).

**Out of scope:** everything listed in §9.

---

## 2. What we know about the existing project

From `pom.xml`:
- `war` packaging, Java 21, groupId `com.backend`, artifactId `darcom-backend`.
- Jersey 3.1.1 with **`jersey-hk2`** (HK2 dependency injection) and `jersey-bean-validation`; Hibernate Core 6.4.4 bundled in the WAR; PostgreSQL driver; `dotenv-java`; Swagger annotations + swagger-ui webjar.
- **No CDI implementation (Weld) and no JTA** are declared. So, unless Phase 0 proves otherwise: use **HK2 for injection** (`@Inject` from `jakarta.inject`, bindings via `AbstractBinder`) and **resource-local transactions** (`EntityManager` + `EntityTransaction`). The spec says "CDI service" — treat that as "injectable service class", not a hard requirement for Weld.
- `jjwt-impl` and `jjwt-jackson` are `runtime` scope: only code against the `io.jsonwebtoken` **API** types.

From the spec: entities `User`, `RefreshToken` and enum `UserRole` (`VISITOR`, `HOST`, `ADMIN`) already exist and are migrated. The DB connection already works.

**Not visible to me (verify in Phase 0):** the root package, how `EntityManager` is obtained, the `Application`/`ResourceConfig` class, whether `Listing` / `Report` entities exist, and how the app is deployed (context path).

---

## 3. Decisions (already made — do not re-debate)

**Tokens**
- Access token: JWT, HS256, TTL **900 s** (`expiresIn: 900`). Claims: `sub` = user UUID, `role`, `typ` = `access`, `iss`, `iat`, `exp`.
- Refresh token: JWT, HS256, TTL **7 days**. Claims: `sub`, `typ` = `refresh`, `iss`, `iat`, `exp`, **`jti` = random UUID** (the `jti` guarantees two tokens issued in the same second never collide on the `UNIQUE token_hash` column).
- The parser must **check `typ`**: a refresh token must be rejected as an access token and vice-versa.
- Refresh tokens are stored in `refresh_tokens` as **SHA-256 hex of the raw token string** (64 chars). The raw token is never stored.
- `/auth/refresh` returns only a new access token (as in the spec) — **no rotation** in v1.
- Secret comes from env var `JWT_SECRET` (≥ 32 bytes). **Fail fast at startup** if missing or too short.

**Passwords**
- BCrypt via `at.favre.lib.crypto.bcrypt`, cost **12**.
- Policy (→ `400 VALIDATION_ERROR`): 8–72 **bytes** (UTF-8; 72 is bcrypt's hard limit and the library throws above it), at least one lowercase, one uppercase, one digit, one special character.
- On login with an unknown email, still run a BCrypt verify against a pre-computed dummy hash so response time does not reveal whether the email exists.
- Check the password **before** checking `blocked`, so blocked status is not revealed to someone without the password.

**Users**
- Emails are `trim().toLowerCase()` before every lookup/insert (keeps the unique index effectively case-insensitive).
- Register accepts only `HOST` or `VISITOR`. Validate `role` as a **String with `@Pattern("HOST|VISITOR")`** (not as the enum) so `"ADMIN"` or garbage returns a clean `400 VALIDATION_ERROR` instead of a Jackson error.
- Register never signs the user in (returns the 201 user body only).
- `verified` stays `false` after registration for now. Login works regardless of `verified` (per spec).

**Authorization**
- Name-binding annotation `@Secured` (custom) + `AuthenticationFilter` → missing/invalid/expired token = **401 `UNAUTHENTICATED`**.
- Role checks use `@RolesAllowed("ADMIN")` + Jersey `RolesAllowedDynamicFeature` → wrong role = **403 `FORBIDDEN`**. (Do **not** rely on `RolesAllowedDynamicFeature` for unauthenticated requests — it returns 403 there; our filter handles 401 first.)
- The filter loads the user by primary key on each secured request: rejects if the user no longer exists (401) or is `blocked` (**403 `ACCOUNT_BLOCKED`**) and uses the **current DB role** for the `SecurityContext`. (One PK lookup per request; this makes a block effective immediately instead of after ≤15 min.)
- Blocking a user also **deletes all of that user's refresh tokens**.

**Admin block rules**
- `reason` is required (`@NotBlank`, max 500). It is **logged, not persisted** (no column exists; no schema change in this plan).
- Blocking an already-blocked user → `409 ALREADY_BLOCKED`; unblocking a non-blocked user → `409 NOT_BLOCKED`.
- An admin cannot block an `ADMIN` account (including themselves) → `409 CANNOT_BLOCK_ADMIN`.

**Pagination:** `page` 0-indexed default 0; `size` default 20, values > 100 clamp to 100; `page < 0` or `size < 1` → `400 VALIDATION_ERROR`. `sort=field,dir` with a **whitelist** (`createdAt`, `email`, `fullName`, `role`); default `createdAt,desc`; anything else → `400 VALIDATION_ERROR`.

---

## 4. Target layout

Use the project's existing root package (call it `<root>`). Create only what is missing.

```
<root>/
  config/       AppConfig, ApiApplication (ResourceConfig / @ApplicationPath("/api")), JacksonConfig
  security/     Secured, AuthenticatedUser, AppSecurityContext, AuthenticationFilter,
                JwtService, PasswordService, TokenHasher
  exception/    ApiException, ApiError, ErrorCode, + ExceptionMappers (see Phase 2)
  dto/common/   PageResponse<T>
  dto/auth/     RegisterRequest, LoginRequest, RefreshRequest, LogoutRequest,
                RegisterResponse, LoginResponse, LoginUserDto, RefreshResponse
  dto/user/     UserDto (full), UserSummaryDto, UserDetailDto, UpdateProfileRequest, BlockUserRequest
  repository/   UserRepository, RefreshTokenRepository
  service/      AuthService, UserService, AdminUserService
  resource/     AuthResource, UserResource, AdminUserResource, HealthResource
  web/          CorsFilter
```

---

## 5. Phases

### Phase 0 — Discovery (no code changes)
1. List `src/main/java`, `src/main/resources`, `src/main/webapp`. Find: the `Application`/`ResourceConfig` class, `web.xml`, `persistence.xml` or programmatic Hibernate bootstrap, any existing util that hands out `EntityManager`.
2. Open `User`, `RefreshToken`, `UserRole`. Note which getters/setters/constructors exist, and whether `createdAt` is set anywhere (`@PrePersist`?). Check whether `Listing` and `Report` entities exist (fields for owner + status).
3. Run `mvn -q clean package -DskipTests` (baseline) and `mvn dependency:tree | grep -i jackson` — note if Jackson modules from Jersey have a different version than 2.18.5.
4. Decide DI: if the project already uses something, keep it; otherwise HK2 (§2).
5. Summarize findings in ≤10 lines in your reply and continue.

**Done when:** baseline builds and you know the root package, EM access pattern and app-config class.

### Phase 1 — Build, config, entities
1. **pom.xml**: add test deps only — `org.junit.jupiter:junit-jupiter:5.10.2` (test) and `maven-surefire-plugin` 3.2.5. If Phase 0 showed mixed Jackson versions, add a `dependencyManagement` import of `com.fasterxml.jackson:jackson-bom:2.18.5`.
2. **AppConfig** (singleton): reads `System.getenv()` first, then `.env` via `Dotenv.configure().ignoreIfMissing().load()`. Properties:
   `JWT_SECRET` (required, ≥32 bytes), `JWT_ISSUER` (default `darcom`), `JWT_ACCESS_TTL_SECONDS` (900), `JWT_REFRESH_TTL_SECONDS` (604800), `CORS_ALLOWED_ORIGINS` (comma list, default `http://localhost:3000,http://localhost:5173`). Reuse the project's existing way of loading `.env` if there is one.
3. Create `.env.example` with those keys (dummy values; comment: generate with `openssl rand -base64 48`). Make sure `.env` is in `.gitignore`.
4. **Entities** (minimal changes only): add missing getters/setters, add `@PrePersist` that sets `createdAt = Instant.now().truncatedTo(ChronoUnit.SECONDS)` if null on `User` and `RefreshToken`. Do not change columns or mappings. Confirm `UserRole` has exactly `VISITOR`, `HOST`, `ADMIN`.

**Done when:** build passes; app fails fast with a clear message if `JWT_SECRET` is missing.

### Phase 2 — Common web infrastructure
1. **ErrorCode** constants/enum + **ApiException(status, code, message)** (unchecked).
2. **Error envelope** record `ApiError(timestamp, status, error, message, path)` — exactly the spec shape. `timestamp` = `Instant.now()` truncated to seconds.
3. **ExceptionMappers** (all return the envelope, `Content-Type: application/json`, `path` from `@Context UriInfo`):
   - `ApiException` → its status/code.
   - `ConstraintViolationException` → 400 `VALIDATION_ERROR`; message = readable list like `email: must be a well-formed email address; password: ...` (property names without the method/arg prefix).
   - `JsonParseException` and `JsonMappingException` (Jackson) → 400 `VALIDATION_ERROR` ("Malformed request body"). Register them explicitly — Jersey ships its own mappers for these two types and they would bypass the envelope.
   - `WebApplicationException` → keep its status; code mapped: 404 `NOT_FOUND`, 405 `METHOD_NOT_ALLOWED`, 403 `FORBIDDEN`, 415 `UNSUPPORTED_MEDIA_TYPE`, else `ERROR`.
   - `Throwable` → 500 `INTERNAL_ERROR`, generic message, log the stack trace server-side only.
4. **JacksonConfig** (`ContextResolver<ObjectMapper>`): register `JavaTimeModule`, disable `WRITE_DATES_AS_TIMESTAMPS`, keep `FAIL_ON_UNKNOWN_PROPERTIES` disabled, omit nothing special (nulls are serialized as `null`).
5. **PageResponse<T>** record: `items, page, size, totalItems, totalPages`.
6. **CorsFilter**: a `@PreMatching` `ContainerRequestFilter` that answers `OPTIONS` preflight with 204 + headers, and a `ContainerResponseFilter` adding `Access-Control-Allow-Origin` (only if the `Origin` is in `CORS_ALLOWED_ORIGINS`), `Allow-Headers: Authorization, Content-Type`, `Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS`, `Vary: Origin`.
7. **ApiApplication**: `@ApplicationPath("/api")`, scan the resource/filter/exception packages, register `RolesAllowedDynamicFeature`, and (if HK2) register the `AbstractBinder` that binds repositories, services, `AppConfig`, `JwtService`, `PasswordService` as singletons. If an Application class already exists, extend it instead of creating a second one.
8. **HealthResource**: `GET /health` → `200 {"status":"UP"}` (no DB call, no auth).

**Done when:** deploy/run, `GET /api/health` returns `{"status":"UP"}`; `GET /api/nope` returns the 404 envelope; `POST /api/health` returns the 405 envelope.

### Phase 3 — Repositories
Use short-lived `EntityManager` per operation (open → work → close in `finally`); never share one across requests. If the project has no helper, add a small `Tx` helper: `<T> T inTransaction(Function<EntityManager,T>)` that begins, commits, rolls back on exception, always closes.

- **UserRepository**: `findById`, `findByEmail(lowercased)`, `save`, `update/merge`, `search(role, verified, blocked, search, pageable)` returning items + total count.
  - `search` filters are all optional; text search matches `lower(email)` or `lower(fullName)` with `LIKE %term%` — **escape `%`, `_`, `\`** in the term and use parameters (never string-concatenate user input into JPQL).
  - Use JPQL/Criteria with `setFirstResult/setMaxResults` and a separate `count` query; apply the whitelisted sort.
- **RefreshTokenRepository**: `save`, `findByTokenHash` (fetch the `user` in the same query — the association is `LAZY`), `deleteByTokenHashAndUserId`, `deleteAllByUserId`, `deleteExpiredByUserId`.

**Done when:** compiles; (optional) a quick throwaway main/test confirms `findByEmail` against the real DB.

### Phase 4 — Security primitives
1. **PasswordService**: `hash(char[]|String)`, `matches(raw, hash)`, `matchesDummy(raw)` (verify against a constant pre-computed hash), and password-policy validation (bytes length 8–72 + character classes). Expose a custom constraint annotation `@StrongPassword` for DTOs, or validate in the service and throw `ApiException(400, VALIDATION_ERROR, …)` — either is fine; keep the message specific ("Password must contain …").
2. **TokenHasher**: `sha256Hex(String)`.
3. **JwtService** — **use the jjwt 0.13 API** (`Jwts.parser()`, `verifyWith`, `parseSignedClaims`; *not* the old `parserBuilder()` / `setSubject()`):

   ```java
   SecretKey key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));

   String access = Jwts.builder()
       .issuer(issuer).subject(user.getId().toString())
       .claim("role", user.getRole().name()).claim("typ", "access")
       .issuedAt(Date.from(now)).expiration(Date.from(now.plusSeconds(accessTtl)))
       .signWith(key).compact();

   Claims c = Jwts.parser().verifyWith(key).requireIssuer(issuer)
       .build().parseSignedClaims(token).getPayload();   // throws JwtException
   ```
   Methods: `createAccessToken(User)`, `createRefreshToken(User)` (adds `.id(UUID.randomUUID().toString())`), `parseAccess(String)` and `parseRefresh(String)` → each verifies signature, expiry, issuer **and `typ`**, returns subject UUID (+ role for access); any `JwtException | IllegalArgumentException` → a single internal `InvalidTokenException`.
4. **Secured** (`@NameBinding`, `@Retention(RUNTIME)`, targets TYPE + METHOD), **AuthenticatedUser** (`record`/class implementing `java.security.Principal`: `id`, `email`, `role`; `getName()` = id string).
5. **AppSecurityContext** implements `SecurityContext`: `getUserPrincipal()` → the user, `isUserInRole(r)` → `role.name().equals(r)`, `isSecure()` delegates to the original context, `getAuthenticationScheme()` → `"Bearer"`.
6. **AuthenticationFilter** — `@Provider @Secured @Priority(Priorities.AUTHENTICATION)`:
   1. Read `Authorization`; must start with `Bearer ` (case-insensitive scheme) and have a non-blank token → else `401 UNAUTHENTICATED`.
   2. `JwtService.parseAccess` → on failure `401 UNAUTHENTICATED`.
   3. Load user by id → missing → `401 UNAUTHENTICATED`; `blocked` → `403 ACCOUNT_BLOCKED`.
   4. Set `AppSecurityContext` with the **DB** role.
   Throw `ApiException` (the mapper builds the envelope) — do not craft responses by hand.

**Done when:** unit tests for `JwtService` (valid, expired, wrong signature, wrong `typ`, wrong issuer) and `PasswordService` (policy accept/reject, 73-byte password rejected, hash/verify) pass.

### Phase 5 — Auth endpoints (`AuthResource` + `AuthService`)
All four live under `/auth`. Bodies are validated with `@Valid`. A missing body → 400 `VALIDATION_ERROR`.

**POST /auth/register** (public) → `201`
- DTO `RegisterRequest(email, password, fullName, role)`: `@NotBlank @Email @Size(max=255)` email; password per policy; `@NotBlank @Size(max=255)` fullName; `@NotBlank @Pattern(regexp="HOST|VISITOR")` role.
- Normalize email → if exists `409 EMAIL_ALREADY_EXISTS`. Also catch the unique-constraint violation on insert (race condition) and map to the same 409.
- Insert with hashed password, `verified=false`, `blocked=false`.
- Response `RegisterResponse(id, email, fullName, role, verified, createdAt)`. No email is sent.

**POST /auth/login** (public) → `200`
- Unknown email → dummy BCrypt verify → `401 INVALID_CREDENTIALS`. Wrong password → same. Right password + `blocked` → `403 ACCOUNT_BLOCKED`.
- On success: delete the user's expired refresh tokens, create access + refresh tokens, store the refresh token hash (`expiresAt` = now + refresh TTL).
- Response: `{accessToken, refreshToken, expiresIn, user:{id,email,role,verified}}`.

**POST /auth/refresh** (public) → `200 {accessToken, expiresIn}`
- `parseRefresh` → hash → `findByTokenHash` → check row not expired → user exists and not blocked. Any failure → `401 INVALID_OR_EXPIRED_REFRESH_TOKEN` (same code for all reasons).

**POST /auth/logout** (`@Secured`) → `204`
- Body `{refreshToken}` (`@NotBlank`). Delete the row where `tokenHash = sha256(token)` **and** `user.id = principal.id`. Idempotent: if nothing was deleted still return 204.

**Done when:** build passes and the register/login/refresh/logout section of §8 works.

### Phase 6 — Profile (`UserResource` + `UserService`), class-level `@Secured`
- **GET /users/me** → `200 UserDto(id, email, fullName, phone, role, verified, blocked, createdAt)`. Load by principal id (404 `USER_NOT_FOUND` if it vanished).
- **PUT /users/me** → `200 UserDto`. Body `UpdateProfileRequest(fullName, phone)`: `fullName` `@NotBlank @Size(max=255)`; `phone` optional, `@Pattern("^\\+[1-9]\\d{6,14}$")` (E.164, e.g. `+212600000000`). PUT = replace: omitted/`null` phone clears it. Never touch email, password, role, verified, blocked from this endpoint (the DTO simply doesn't have those fields).

### Phase 7 — Admin users (`AdminUserResource` + `AdminUserService`)
Class-level `@Secured @RolesAllowed("ADMIN")`, path `/admin/users`.

- **GET /admin/users** → `200 PageResponse<UserSummaryDto>`; query params `role`, `verified`, `blocked`, `search`, `page`, `size`, `sort` (rules in §3). Invalid `role` value → `400 VALIDATION_ERROR`.
- **GET /admin/users/{id}** (`UUID` path param) → `200 UserDetailDto` = `UserDto` + `listingCount` + `reportCount`; unknown id → `404 USER_NOT_FOUND`.
- **PATCH /admin/users/{id}/block** → body `BlockUserRequest(reason)`; rules in §3 (409s); in **one transaction**: set `blocked=true`, delete all the user's refresh tokens, and if the user is a `HOST` set their `ACTIVE` listings to `HIDDEN`. Log `admin=<id> blocked user=<id> reason=<reason>`. Returns `200 UserDto`.
- **PATCH /admin/users/{id}/unblock** → `blocked=false`; does **not** restore listings. `200 UserDto`.

**Listings/reports dependency:** if `Listing` / `Report` entities exist (Phase 0), implement the hide step as one JPQL bulk update (`UPDATE Listing l SET l.status = :hidden WHERE l.host.id = :id AND l.status = :active` — use the *actual* field and enum names you read) and implement the two counts. If they do not exist yet, return `0` for both counts, skip the hide step, leave a `// TODO(listings)` at each spot, and say so in the final report.

### Phase 8 — Admin seed SQL
Create `src/main/resources/db/seed/seed_admin.sql` (reference only — **not** auto-executed) with the content from §7. Also mention it in the final report. Do not hard-code any real password.

### Phase 9 — Verify
1. Run the unit tests (`mvn test`).
2. Deploy and run the smoke checklist in §8. Fix any mismatch against §6.
3. `grep -rn "passwordHash\|password_hash"` across `dto/`, `resource/` — it must not appear in any response DTO.

---

## 6. API contract cheat-sheet

| Endpoint | Auth | Success | Errors |
|---|---|---|---|
| `POST /auth/register` | none | 201 | 400 `VALIDATION_ERROR`, 409 `EMAIL_ALREADY_EXISTS` |
| `POST /auth/login` | none | 200 | 400 `VALIDATION_ERROR`, 401 `INVALID_CREDENTIALS`, 403 `ACCOUNT_BLOCKED` |
| `POST /auth/refresh` | none | 200 | 400 `VALIDATION_ERROR`, 401 `INVALID_OR_EXPIRED_REFRESH_TOKEN` |
| `POST /auth/logout` | Bearer | 204 | 400 `VALIDATION_ERROR`, 401 `UNAUTHENTICATED` |
| `GET /users/me` | Bearer | 200 | 401 |
| `PUT /users/me` | Bearer | 200 | 400, 401 |
| `GET /admin/users` | ADMIN | 200 | 400, 401, 403 `FORBIDDEN` |
| `GET /admin/users/{id}` | ADMIN | 200 | 401, 403, 404 `USER_NOT_FOUND` |
| `PATCH /admin/users/{id}/block` | ADMIN | 200 | 400, 401, 403, 404, 409 `ALREADY_BLOCKED` / `CANNOT_BLOCK_ADMIN` |
| `PATCH /admin/users/{id}/unblock` | ADMIN | 200 | 401, 403, 404, 409 `NOT_BLOCKED` |
| `GET /health` | none | 200 | — |

Every 4xx/5xx body uses the envelope `{timestamp, status, error, message, path}`. Generic codes: `UNAUTHENTICATED` (401), `FORBIDDEN` (403), `NOT_FOUND` (404), `INTERNAL_ERROR` (500).

---



## 7. Deferred (do NOT build now) — prepare, don't implement

`POST /auth/verify-email`, `POST /auth/resend-verification` (+ its rate limiting), `POST /auth/forgot-password`, `POST /auth/reset-password`, Gmail SMTP, any mailer class, verification/reset token tables.

Seams already in place for the later email phase: `verified` flag on `User`, `AuthService` as the single place that will trigger the "send verification email" side effect after register, and `AppConfig` where `SMTP_*` settings will go. Add no placeholder endpoints.

---

## 10. Definition of done & final report

Done when: `mvn clean package` passes, unit tests pass, every line of §8 returns the commented result, no response DTO exposes a password/hash, and `.env` is git-ignored.

Final reply to the user must contain, briefly:
1. Files created/changed (grouped by package).
2. Phase 0 findings that changed the plan (DI approach, deployment context path, EM pattern).
3. Anything you decided that §3 did not cover.
4. `// TODO(listings)` spots, if `Listing`/`Report` entities did not exist.
5. The exact steps to run: set `.env` (`JWT_SECRET`), run the seed SQL, start the server.
