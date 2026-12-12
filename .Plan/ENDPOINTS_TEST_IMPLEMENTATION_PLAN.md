# DarCom Backend — Endpoint Test Implementation Plan

> **Project**: `com.backend:darcom-backend:0.0.1-SNAPSHOT`
> **Stack**: Java 21 · JAX-RS (Jersey 3.1.1) · HK2 DI · Hibernate 6.4 · PostgreSQL · JWT · JUnit 5
> **Date**: 2026-10-26
> **Scope**: Endpoint testing only (JAX-RS resources). No unit tests for services/DTOs, no integration tests for repositories, no E2E with Testcontainers.

---

## Executive Summary

This plan defines a **single-phase implementation** for testing JAX-RS resource endpoints using the **Jersey Test Framework** with Grizzly2. Services are mocked with Mockito, so no database is required. Each test class extends `JerseyTest`, registers the target resource + mocked service bindings, and makes real HTTP calls via the `target()` client.

**Target coverage**: All resource endpoints across Auth, Profile, Admin Users, Listings, and Health.  
**Estimated test count**: ~67 test methods across 5 resource test classes.  
**Estimated effort**: ~4–5 days.

---

## Current State Audit

### Existing Tests

| File | Type | Methods | Coverage |
|------|------|---------|----------|
| `JwtServiceTest.java` | Unit | 7 | JwtService only |
| `PasswordServiceTest.java` | Unit | 5 | PasswordService only |
| `PersistenceSmokeCheck.java` | ❌ Manual | 0 | Not a JUnit test |

**Zero endpoint tests exist.** Every JAX-RS resource (`AuthResource`, `UserResource`, `AdminUserResource`, `ListingResource`, `HealthResource`) has no test coverage.

### Missing Test Infrastructure

| Component | Status | Needed For |
|-----------|--------|------------|
| Jersey Test Framework | ❌ Missing from `pom.xml` | Cannot test JAX-RS resources |
| Mockito | ❌ Missing from `pom.xml` | Cannot mock services in resource tests |

---

## Gaps by API Surface

| API Domain | Endpoints | Test Cases Needed |
|------------|-----------|-------------------|
| Auth (`/auth/*`) | 8 | ~20 |
| Profile (`/users/me`) | 2 | ~8 |
| Admin Users (`/admin/users/*`) | 4 | ~15 |
| Listings (`/listings/*`) | 8 | ~22 |
| Health (`/health`) | 1 | ~2 |
| **Total** | **23** | **~67** |

---

## Test Architecture

### Testing Model

```
┌─────────────────────────────────────┐
│  Jersey Test (Grizzly2 in-process)  │
│  HTTP request → Resource → Mock Svc │
└─────────────────────────────────────┘
```

- Each test class extends `org.glassfish.jersey.test.JerseyTest`
- `configure()` registers Jackson, exception mappers, the resource class, and mocked service instances
- Real HTTP calls via `target("/api/...").request().get()/post()/put()/delete()`
- No database, no H2, no Testcontainers, no Docker required

### Dependencies

Only two new test dependencies are needed:

```xml
<!-- Mockito — mock services in resource tests -->
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.14.2</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.14.2</version>
    <scope>test</scope>
</dependency>

<!-- Jersey Test Framework — JAX-RS resource testing -->
<dependency>
    <groupId>org.glassfish.jersey.test-framework</groupId>
    <artifactId>jersey-test-framework-core</artifactId>
    <version>3.1.1</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.glassfish.jersey.test-framework.providers</groupId>
    <artifactId>jersey-test-framework-provider-grizzly2</artifactId>
    <version>3.1.1</version>
    <scope>test</scope>
</dependency>
```

### Maven Plugins

No JaCoCo, no Failsafe, no profile configuration needed. Surefire already exists in `pom.xml` and will run `*Test.java` classes by default.

---

## Package Structure

```
src/test/
└── java/com/backend/
    ├── resource/
    │   ├── BaseResourceTest.java        # Abstract JerseyTest base class
    │   ├── AuthResourceTest.java        # ~20 tests
    │   ├── UserResourceTest.java        # ~8 tests
    │   ├── AdminUserResourceTest.java   # ~15 tests
    │   ├── ListingResourceTest.java     # ~22 tests
    │   └── HealthResourceTest.java      # ~2 tests
    └── TestFixtures.java                # Shared test data builders
```

---

## Resource Test Base Class

**File**: `src/test/java/com/backend/resource/BaseResourceTest.java`

```java
package com.backend.resource;

import com.backend.config.JacksonConfig;
import com.backend.exception.*;
import org.glassfish.jersey.server.ResourceConfig;
import org.glassfish.jersey.test.JerseyTest;

public abstract class BaseResourceTest extends JerseyTest {

    @Override
    protected ResourceConfig configure() {
        return new ResourceConfig()
                .register(JacksonConfig.class)
                .register(ApiExceptionMapper.class)
                .register(ConstraintViolationExceptionMapper.class)
                .register(JsonMappingExceptionMapper.class)
                .register(JsonParseExceptionMapper.class)
                .register(WebApplicationExceptionMapper.class)
                .register(ThrowableMapper.class)
                .register(resourceClass())
                .registerInstances(bindings());
    }

    protected abstract Class<?> resourceClass();
    protected abstract Object[] bindings();
}
```

Each concrete test class provides its resource class and mocked service bindings.

---

## Test Matrix

### `HealthResourceTest` — ~2 tests

| # | Endpoint | Scenario | Expected |
|---|----------|----------|----------|
| 1 | `GET /health` | Public, no auth | `200`, body `{"status":"UP"}` |
| 2 | `GET /health` | Content-Type check | `application/json` |

### `AuthResourceTest` — ~20 tests

| # | Endpoint | Scenario | Expected |
|---|----------|----------|----------|
| 1 | `POST /auth/register` | Valid HOST | `201` |
| 2 | `POST /auth/register` | Valid VISITOR | `201` |
| 3 | `POST /auth/register` | Duplicate email | `409` |
| 4 | `POST /auth/register` | ADMIN role | `400` |
| 5 | `POST /auth/register` | Missing fields | `400` |
| 6 | `POST /auth/register` | Weak password | `400` |
| 7 | `POST /auth/register` | Invalid email | `400` |
| 8 | `POST /auth/login` | Valid credentials | `200` + tokens |
| 9 | `POST /auth/login` | Wrong password | `401` |
| 10 | `POST /auth/login` | Blocked account | `403` |
| 11 | `POST /auth/refresh` | Valid refresh token | `200` |
| 12 | `POST /auth/refresh` | Expired token | `401` |
| 13 | `POST /auth/logout` | Valid token | `204` |
| 14 | `POST /auth/logout` | No auth header | `401` |
| 15 | `POST /auth/verify-email` | Valid token | `200` |
| 16 | `POST /auth/verify-email` | Expired token | `400` |
| 17 | `POST /auth/resend-verification` | Known email | `204` |
| 18 | `POST /auth/resend-verification` | Rate limit | `429` |
| 19 | `POST /auth/forgot-password` | Known email | `204` |
| 20 | `POST /auth/reset-password` | Valid token | `204` |

### `UserResourceTest` — ~8 tests

| # | Endpoint | Scenario | Expected |
|---|----------|----------|----------|
| 1 | `GET /users/me` | Authenticated | `200` + user |
| 2 | `GET /users/me` | No auth | `401` |
| 3 | `PUT /users/me` | Valid update | `200` |
| 4 | `PUT /users/me` | Clear phone (null) | `200` |
| 5 | `PUT /users/me` | Invalid phone | `400` |
| 6 | `PUT /users/me` | Blank fullName | `400` |
| 7 | `PUT /users/me` | No auth | `401` |
| 8 | `PUT /users/me` | User not found | `404` |

### `AdminUserResourceTest` — ~15 tests

| # | Endpoint | Scenario | Expected |
|---|----------|----------|----------|
| 1 | `GET /admin/users` | ADMIN role | `200` |
| 2 | `GET /admin/users` | Non-ADMIN role | `403` |
| 3 | `GET /admin/users` | No auth | `401` |
| 4 | `GET /admin/users` | With filters (role/verified/blocked) | `200` |
| 5 | `GET /admin/users` | With pagination | `200` |
| 6 | `GET /admin/users` | With sort | `200` |
| 7 | `GET /admin/users` | Invalid sort field | `400` |
| 8 | `GET /admin/users/{id}` | Exists | `200` |
| 9 | `GET /admin/users/{id}` | Not found | `404` |
| 10 | `PATCH /admin/users/{id}/block` | Valid | `200` |
| 11 | `PATCH /admin/users/{id}/block` | Already blocked | `409` |
| 12 | `PATCH /admin/users/{id}/block` | ADMIN target | `409` |
| 13 | `PATCH /admin/users/{id}/block` | Missing reason | `400` |
| 14 | `PATCH /admin/users/{id}/unblock` | Valid | `200` |
| 15 | `PATCH /admin/users/{id}/unblock` | Not blocked | `409` |

### `ListingResourceTest` — ~22 tests

| # | Endpoint | Scenario | Expected |
|---|----------|----------|----------|
| 1 | `POST /listings` | Valid HOST | `201` |
| 2 | `POST /listings` | Unverified host | `403` |
| 3 | `POST /listings` | No auth | `401` |
| 4 | `POST /listings` | Missing/invalid fields | `400` |
| 5 | `GET /listings` | Public, no filters | `200` + paginated envelope |
| 6 | `GET /listings` | City filter | `200` |
| 7 | `GET /listings` | Price range filter | `200` |
| 8 | `GET /listings/{id}` | Exists | `200` + full detail |
| 9 | `GET /listings/{id}` | Not found | `404` |
| 10 | `GET /listings/mine` | HOST role | `200` + all statuses |
| 11 | `GET /listings/mine` | VISITOR role | `403` |
| 12 | `PUT /listings/{id}` | Owner | `200` |
| 13 | `PUT /listings/{id}` | Not owner | `403` |
| 14 | `DELETE /listings/{id}` | Owner | `204` |
| 15 | `DELETE /listings/{id}` | Not owner | `403` |
| 16 | `DELETE /listings/{id}` | Active bookings exist | `409` |
| 17 | `POST /listings/{id}/photos` | Valid JPEG | `201` |
| 18 | `POST /listings/{id}/photos` | Invalid file type | `400` |
| 19 | `DELETE /listings/{id}/photos/{photoId}` | Owner | `204` |
| 20 | `DELETE /listings/{id}/photos/{photoId}` | Not owner | `403` |

---

## TestFixtures

**File**: `src/test/java/com/backend/TestFixtures.java`

Shared factory for building test users and listings. Used by all resource tests to construct mock service return values and expected DTOs.

```java
package com.backend;

import com.backend.domain.*;
import com.backend.domain.enums.*;
import java.math.BigDecimal;
import java.util.List;

public final class TestFixtures {

    private TestFixtures() {}

    public static User host() {
        return user("host@test.com", "Test Host", UserRole.HOST, true, false);
    }

    public static User visitor() {
        return user("visitor@test.com", "Test Visitor", UserRole.VISITOR, true, false);
    }

    public static User admin() {
        return user("admin@test.com", "Test Admin", UserRole.ADMIN, true, false);
    }

    public static User unverifiedHost() {
        return user("unverified@test.com", "Unverified Host", UserRole.HOST, false, false);
    }

    public static User blockedHost() {
        return user("blocked@test.com", "Blocked Host", UserRole.HOST, true, true);
    }

    public static User user(String email, String fullName, UserRole role,
                            boolean verified, boolean blocked) {
        User u = new User();
        u.setEmail(email);
        u.setPasswordHash("$2a$12$hashed");
        u.setFullName(fullName);
        u.setRole(role);
        u.setVerified(verified);
        u.setBlocked(blocked);
        return u;
    }

    public static Listing activeListing(User host) {
        Listing l = new Listing();
        l.setHost(host);
        l.setTitle("Cozy riad near the medina");
        l.setDescription("Two-bedroom riad, 10 min walk to the stadium.");
        l.setCity("Tetouan");
        l.setAddress("12 Rue de la Kasbah");
        l.setPricePerNight(new BigDecimal("450.00"));
        l.setCurrency("MAD");
        l.setMealsIncluded(true);
        l.setActivities(List.of("Airport pickup", "Guided medina tour"));
        l.setStatus(ListingStatus.ACTIVE);
        return l;
    }
}
```

---

## Naming Conventions

| Convention | Example |
|------------|---------|
| Test class | `{ResourceName}ResourceTest.java` |
| Test method | `should{Action}_when{Condition}` |
| Display name | `@DisplayName("should return 401 when password is wrong")` |
| Nested class | `@Nested class Login { ... }` |

Example:

```java
@DisplayName("ListingResource")
class ListingResourceTest extends BaseResourceTest {

    @Nested
    @DisplayName("POST /listings")
    class CreateListing {

        @Test
        @DisplayName("should return 201 when host is verified")
        void shouldReturn201_whenHostIsVerified() { ... }

        @Test
        @DisplayName("should return 403 when host email is not verified")
        void shouldReturn403_whenHostIsNotVerified() { ... }
    }
}
```

---

## Implementation Sequence

### Phase 0 — Add Dependencies (1 day)

1. Add Mockito + Jersey Test Framework dependencies to `pom.xml`
2. Create `src/test/java/com/backend/resource/BaseResourceTest.java`
3. Create `src/test/java/com/backend/TestFixtures.java`

### Phase 1 — Write Resource Tests (~4–5 days)

Write test classes in this order:

1. `HealthResourceTest` (~2 tests) — simplest, validates the test harness works
2. `ListingResourceTest` (~22 tests) — your newly implemented endpoints, highest priority
3. `AuthResourceTest` (~20 tests)
4. `UserResourceTest` (~8 tests)
5. `AdminUserResourceTest` (~15 tests)

### Running Tests

```bash
# Run all endpoint tests
mvn test

# Run a single resource test
mvn test -Dtest=ListingResourceTest

# Run tests matching a pattern
mvn test -Dtest="*ResourceTest"
```

---

## Summary

| Phase | Tests | Dependencies | Effort | Scope |
|-------|-------|-------------|--------|-------|
| 0 — Infra | 0 | Mockito, Jersey Test | 1 day | Unblocks endpoint testing |
| 1 — API Tests | ~67 | Phase 0 | 4–5 days | All 23 endpoints |
| **Total** | **~67** | — | **~5–6 days** | **Endpoint coverage only** |

> [!TIP]
> **Quick Start**: Add the two dependencies (Mockito + Jersey Test), create `BaseResourceTest` and `TestFixtures`, then write `HealthResourceTest` to validate the harness. After that, prioritize `ListingResourceTest` since those are your newly implemented endpoints.