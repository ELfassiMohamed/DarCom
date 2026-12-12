# DarCom Backend — Enterprise Test Implementation Plan

> **Project**: `com.backend:darcom-backend:0.0.1-SNAPSHOT`
> **Stack**: Java 21 · JAX-RS (Jersey 3.1.1) · HK2 DI · Hibernate 6.4 · PostgreSQL · JWT · JUnit 5
> **Date**: 2026-10-26 · **Author**: Automated Test Audit

---

## Executive Summary

The DarCom backend currently has **~2% test coverage** — only 2 pure-unit test classes (12 test methods total) covering `JwtService` and `PasswordService`. There are **zero tests** for any resource endpoint, service, repository, DTO mapping, security filter, validation rule, or error handler. This plan defines a **4-phase implementation** adding **~280+ test cases** across the full testing pyramid.

```mermaid
xychart-beta
  title "Current vs Target Test Coverage"
  x-axis ["Security", "Services", "Resources", "Repositories", "DTOs", "Filters", "Validation", "Exception Mappers"]
  y-axis "Test Count" 0 --> 60
  bar [12, 0, 0, 0, 0, 0, 0, 0]
  bar [20, 75, 90, 35, 22, 15, 18, 12]
```

---

## 1. Current State Audit

### 1.1 Existing Tests

| File | Type | Methods | Coverage |
|------|------|---------|----------|
| [`JwtServiceTest.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/test/java/com/backend/security/JwtServiceTest.java) | Unit | 7 | JwtService only |
| [`PasswordServiceTest.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/test/java/com/backend/security/PasswordServiceTest.java) | Unit | 5 | PasswordService only |
| [`PersistenceSmokeCheck.java`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/src/test/java/com/backend/PersistenceSmokeCheck.java) | ❌ Manual | 0 | Not a JUnit test (has `main()`) |

### 1.2 Missing Test Infrastructure

| Component | Status | Impact |
|-----------|--------|--------|
| `src/test/resources/` | ❌ Missing | No test-specific config |
| Test `persistence.xml` (H2) | ❌ Missing | Cannot test repositories without real PostgreSQL |
| Mocking framework (Mockito) | ❌ Missing from `pom.xml` | Cannot unit-test services in isolation |
| Jersey Test Framework | ❌ Missing from `pom.xml` | Cannot test JAX-RS resources |
| Testcontainers | ❌ Missing from `pom.xml` | No reproducible integration DB |
| AssertJ | ❌ Missing from `pom.xml` | No fluent assertions |
| JaCoCo plugin | ❌ Missing from `pom.xml` | No coverage reporting |
| Surefire config | ⚠️ Minimal | No profiles, no tag filtering |

### 1.3 Gaps by API Surface

| API Domain | Endpoints | Test Cases Needed | Current |
|------------|-----------|-------------------|---------|
| Auth (`/auth/*`) | 8 | ~55 | 0 |
| Profile (`/users/me`) | 2 | ~15 | 0 |
| Admin Users (`/admin/users/*`) | 4 | ~30 | 0 |
| Listings (`/listings/*`) | 8 | ~45 | 0 |
| Health (`/health`) | 1 | ~2 | 0 |
| Security Filter | — | ~15 | 0 |
| Error Mappers | 5 mappers | ~12 | 0 |
| Validation | 2 custom | ~8 | 0 |
| **Total** | **23** | **~282** | **12** |

---

## 2. Test Architecture

### 2.1 Testing Pyramid

```mermaid
graph TD
    subgraph "Testing Pyramid"
        E2E["🔺 E2E / API Contract Tests<br/>Jersey Test Framework + Testcontainers<br/>~40 tests · Slowest"]
        INT["🔶 Integration Tests<br/>Repository + DB (H2 / Testcontainers)<br/>~35 tests"]
        UNIT["🟩 Unit Tests<br/>Services + DTOs + Validators + Mappers<br/>~200+ tests · Fastest"]
    end
    UNIT --> INT --> E2E

    style UNIT fill:#22c55e,color:#fff
    style INT fill:#f59e0b,color:#fff
    style E2E fill:#ef4444,color:#fff
```

### 2.2 Test Classification Strategy

| Layer | Scope | Dependencies | Speed | Maven Profile |
|-------|-------|-------------|-------|---------------|
| **Unit** | Single class, mocked deps | Mockito, AssertJ | < 1ms/test | `default` (always runs) |
| **Integration** | Repository ↔ DB | H2 in-memory or Testcontainers | ~50ms/test | `-Pit` |
| **API / E2E** | Full HTTP request ↔ response | Jersey Test + Grizzly + H2/TC | ~200ms/test | `-Pe2e` |

### 2.3 Package Structure

```
src/test/
├── java/com/backend/
│   ├── TestFixtures.java                    # Shared builder/factory for test data
│   ├── TestEntityManagerProvider.java       # H2-backed EM for integration tests
│   ├── security/
│   │   ├── JwtServiceTest.java              ✅ EXISTS
│   │   ├── PasswordServiceTest.java         ✅ EXISTS
│   │   ├── StrongPasswordValidatorTest.java # NEW
│   │   ├── TokenHasherTest.java             # NEW
│   │   └── AuthenticationFilterTest.java    # NEW
│   ├── service/
│   │   ├── AuthServiceTest.java             # NEW — unit (mocked repos)
│   │   ├── UserServiceTest.java             # NEW
│   │   ├── AdminUserServiceTest.java        # NEW
│   │   ├── ListingServiceTest.java          # NEW
│   │   ├── MailServiceTest.java             # NEW
│   │   └── FileStorageServiceTest.java      # NEW
│   ├── repository/
│   │   ├── UserRepositoryIT.java            # NEW — integration
│   │   ├── ListingRepositoryIT.java         # NEW
│   │   ├── AuthTokenRepositoryIT.java       # NEW
│   │   ├── RefreshTokenRepositoryIT.java    # NEW
│   │   └── ReportRepositoryIT.java          # NEW
│   ├── resource/
│   │   ├── AuthResourceTest.java            # NEW — API-level
│   │   ├── UserResourceTest.java            # NEW
│   │   ├── AdminUserResourceTest.java       # NEW
│   │   ├── ListingResourceTest.java         # NEW
│   │   └── HealthResourceTest.java          # NEW
│   ├── dto/
│   │   ├── UserDtoMappingTest.java          # NEW
│   │   ├── ListingDtoMappingTest.java       # NEW
│   │   └── PageResponseTest.java            # NEW
│   ├── exception/
│   │   ├── ApiExceptionMapperTest.java      # NEW
│   │   ├── ConstraintViolationMapperTest.java # NEW
│   │   └── JsonParseExceptionMapperTest.java  # NEW
│   └── web/
│       └── CorsFilterTest.java              # NEW
└── resources/
    ├── META-INF/
    │   └── persistence.xml                  # H2 in-memory, create-drop
    └── test.env                             # Test env vars (JWT secret, etc.)
```

---

## 3. Dependencies to Add

> [!IMPORTANT]
> These dependencies must be added to [`pom.xml`](file:///C:/Dev/Eclipse/DarCom/darcom-backend/pom.xml) before any new test can be written.

```xml
<!-- ═══════════ TEST DEPENDENCIES ═══════════ -->

<!-- Mockito — service-level mocking -->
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

<!-- AssertJ — fluent assertions -->
<dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <version>3.26.3</version>
    <scope>test</scope>
</dependency>

<!-- H2 — in-memory database for integration tests -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.2.224</version>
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

<!-- Testcontainers — real PostgreSQL for E2E (optional, Phase 4) -->
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers</artifactId>
    <version>1.20.4</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <version>1.20.4</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>1.20.4</version>
    <scope>test</scope>
</dependency>
```

### Maven Plugins to Add / Update

```xml
<!-- JaCoCo — coverage reporting -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <execution>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals><goal>report</goal></goals>
        </execution>
    </executions>
</plugin>

<!-- Surefire — unit tests (default phase) -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <configuration>
        <excludes>
            <exclude>**/*IT.java</exclude>
        </excludes>
    </configuration>
</plugin>

<!-- Failsafe — integration tests (verify phase) -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>3.2.5</version>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

---

## 4. Test Infrastructure Setup

### 4.1 Test `persistence.xml` (H2)

**File**: `src/test/resources/META-INF/persistence.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence xmlns="https://jakarta.ee/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="https://jakarta.ee/xml/ns/persistence
             https://jakarta.ee/xml/ns/persistence/persistence_3_1.xsd"
             version="3.1">

    <persistence-unit name="test-pu" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>

        <!-- Explicitly list all entity classes -->
        <class>com.backend.domain.User</class>
        <class>com.backend.domain.Listing</class>
        <class>com.backend.domain.Photo</class>
        <class>com.backend.domain.Booking</class>
        <class>com.backend.domain.Message</class>
        <class>com.backend.domain.Report</class>
        <class>com.backend.domain.AuthToken</class>
        <class>com.backend.domain.RefreshToken</class>

        <properties>
            <property name="jakarta.persistence.jdbc.driver" value="org.h2.Driver"/>
            <property name="jakarta.persistence.jdbc.url"
                      value="jdbc:h2:mem:darcom_test;DB_CLOSE_DELAY=-1;MODE=PostgreSQL"/>
            <property name="jakarta.persistence.jdbc.user" value="sa"/>
            <property name="jakarta.persistence.jdbc.password" value=""/>
            <property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect"/>
            <property name="hibernate.hbm2ddl.auto" value="create-drop"/>
            <property name="hibernate.show_sql" value="false"/>
            <property name="hibernate.format_sql" value="false"/>
        </properties>
    </persistence-unit>
</persistence>
```

### 4.2 `TestEntityManagerProvider.java`

Shared base class for integration tests that need a real database.

```java
package com.backend;

import jakarta.persistence.*;
import org.junit.jupiter.api.*;

public abstract class TestEntityManagerProvider {

    private static EntityManagerFactory emf;
    protected EntityManager em;

    @BeforeAll
    static void createFactory() {
        emf = Persistence.createEntityManagerFactory("test-pu");
    }

    @AfterAll
    static void closeFactory() {
        if (emf != null) emf.close();
    }

    @BeforeEach
    void openEm() {
        em = emf.createEntityManager();
        em.getTransaction().begin();
    }

    @AfterEach
    void closeEm() {
        if (em.getTransaction().isActive()) em.getTransaction().rollback();
        em.close();
    }
}
```

### 4.3 `TestFixtures.java`

Centralized factory for test data — prevents brittle, duplicated setup.

```java
package com.backend;

import com.backend.domain.*;
import com.backend.domain.enums.*;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.*;

public final class TestFixtures {

    private TestFixtures() {}

    // ── Users ──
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
        u.setPasswordHash("$2a$12$hashed"); // placeholder
        u.setFullName(fullName);
        u.setRole(role);
        u.setVerified(verified);
        u.setBlocked(blocked);
        return u;
    }

    // ── Listings ──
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

    // ── Auth tokens ──
    public static String VALID_PASSWORD = "Str0ng!Pass";
    public static String WEAK_PASSWORD  = "weak";
}
```

---

## 5. Phased Implementation Plan

### Phase 1 — Foundation & Unit Tests (Week 1–2)

> [!TIP]
> Start here. These tests require **zero database** and run in milliseconds. They catch the most bugs per minute invested.

#### 1A. Security & Validation (extend existing)

| Test Class | Methods | Description |
|------------|---------|-------------|
| `StrongPasswordValidatorTest` | 8 | All edge cases: min/max length, missing lowercase/uppercase/digit/special, valid, boundary (8 & 72 chars) |
| `TokenHasherTest` | 4 | SHA-256 determinism, different inputs → different hashes, null handling, consistent encoding |
| `AuthenticationFilterTest` | 8 | Missing header → 401, malformed "Bearer" → 401, expired token → 401, valid token sets SecurityContext, blocked user → 403, unknown user → 401, wrong scheme ("Basic") → 401, null header → pass-through (non-@Secured) |

#### 1B. Service Unit Tests (Mockito)

Since repositories are instantiated inside `Tx.inTransaction()`, services need a **refactoring seam** to be unit-testable. Two strategies:

> [!WARNING]
> The current pattern of `new UserRepository(em)` inside `Tx.inTransaction()` lambdas is **not mockable** without refactoring. The recommended approach is to extract a `RepositoryFactory` or use a thin test subclass that overrides the `Tx` calls. See Strategy A below.

**Strategy A (Recommended)**: Introduce a `RepositoryFactory` / functional interface that services accept via constructor. In production, it creates real repos. In tests, it returns mocks.

**Strategy B (Quick win)**: Test services at the integration level with H2 (Phase 2), skipping pure unit tests for service classes. Unit-test only the static helper methods.

##### Service Tests (Strategy A applied or Strategy B for full coverage)

| Test Class | Methods | Key Scenarios |
|------------|---------|---------------|
| **`AuthServiceTest`** | 22 | register: success HOST, success VISITOR, duplicate email → 409, ADMIN role → 400, invalid email → 400, weak password → 400; login: success, wrong password → 401, blocked → 403; refresh: valid, expired → 401, revoked → 401; logout: success, idempotent; verify-email: valid token, expired → 400, used → 400; forgot-password: known email, unknown email (still 204); reset-password: valid, expired → 400, revokes all sessions; resend-verification: success, rate limit → 429 |
| **`UserServiceTest`** | 6 | getMe: exists, not-found → 404; updateMe: update fullName, update phone, clear phone (null), invalid phone → 400 |
| **`AdminUserServiceTest`** | 16 | list: no filters, filter by role, by verified, by blocked, search, pagination, sort; getById: exists with counts, not-found → 404; block: success (revokes tokens + hides listings), already blocked → 409, admin → 409 CANNOT_BLOCK_ADMIN, not-found → 404; unblock: success, not blocked → 409 |
| **`ListingServiceTest`** | 18 | create: success, unverified host → 403; get by ID: found, not found → 404, removed → 404; list public: no filters, city filter, price range, mealsIncluded, pagination; list mine: returns all statuses; update: success, not-owner → 403; delete: success (soft), has active bookings → 409; photo upload: valid JPEG, invalid type → 400; photo delete: success, not owner → 403 |
| **`MailServiceTest`** | 5 | sendVerification: success, SMTP disabled → skips silently; sendPasswordReset: success; handles SMTP error gracefully; builds correct URLs |
| **`FileStorageServiceTest`** | 5 | store: creates file on disk; store: rejects bad extension; delete: removes file; store: generates unique filename; handles missing upload dir |

#### 1C. DTO Mapping Tests

| Test Class | Methods | Description |
|------------|---------|-------------|
| `UserDtoMappingTest` | 6 | `UserDto.from(User)`, `UserSummaryDto.from(User)`, `UserDetailDto.from(User, long, long)`, null phone handling, all roles map |
| `ListingDtoMappingTest` | 6 | `ListingDetailDto.from(Listing)`, `ListingSummaryDto.from(Listing)`, `HostSummaryDto.from(User)`, `PhotoDto.from(Photo)`, empty photos list, null updatedAt |
| `PageResponseTest` | 3 | `of()` factory, totalPages calculation (exact, remainder), empty items |

#### 1D. Exception Mapper Tests

| Test Class | Methods | Description |
|------------|---------|-------------|
| `ApiExceptionMapperTest` | 4 | Maps ApiException → correct status, error code, message, path |
| `ConstraintViolationMapperTest` | 3 | Single violation, multiple violations, field path extraction |
| `JsonParseExceptionMapperTest` | 2 | Malformed JSON → 400, includes helpful message |
| `ThrowableMapperTest` | 2 | Unknown exception → 500 INTERNAL_ERROR, does not leak stack trace |

#### 1E. CorsFilter Test

| Test Class | Methods | Description |
|------------|---------|-------------|
| `CorsFilterTest` | 5 | OPTIONS preflight → 200 with headers, allowed origin echoed, disallowed origin blocked, regular request adds CORS headers, no Origin header → no CORS headers |

**Phase 1 Total: ~116 tests**

---

### Phase 2 — Integration Tests (Week 2–3)

> [!NOTE]
> These tests verify repository queries against a real (H2) database. They extend `TestEntityManagerProvider` and use `create-drop` schema generation.

| Test Class | Methods | Key Scenarios |
|------------|---------|---------------|
| **`UserRepositoryIT`** | 8 | findByEmail: exists, not exists; existsByEmail: true/false; search: by role, by verified, by blocked, by text (email match, fullName match), pagination & sort; countSearch matches |
| **`ListingRepositoryIT`** | 10 | findById: exists; search: by city (partial match), by minPrice/maxPrice, by mealsIncluded, combined filters, pagination, sort by pricePerNight; findByHost; countByHost; hasActiveBookings: true/false |
| **`AuthTokenRepositoryIT`** | 7 | save + findByTokenHash; countRecentByUserAndPurpose: rate limiting correct; deleteAllByUserAndPurpose; deleteExpiredByUserAndPurpose; findByTokenHash: used token still found; token isolation between users |
| **`RefreshTokenRepositoryIT`** | 7 | save + findByTokenHash; deleteByTokenHashAndUserId: correct user only; deleteAllByUserId; deleteExpiredByUserId; deleteAllExpired (global); token not found returns empty |
| **`ReportRepositoryIT`** | 5 | findByStatus with fetch joins; findByIdWithDetails; countByStatus; countByReportedHost; empty results |

**Phase 2 Total: ~37 tests**

---

### Phase 3 — API / Resource Tests (Week 3–4)

> [!NOTE]
> These use **Jersey Test Framework** with Grizzly2 in-process container. Each test class extends `JerseyTest`, registers the resource + mocked services, and makes real HTTP calls via the `target()` client.

#### Resource Test Base Class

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

#### API Test Matrix

| Test Class | Methods | Key Scenarios |
|------------|---------|---------------|
| **`HealthResourceTest`** | 2 | GET `/health` → 200 `{"status":"UP"}`; correct Content-Type |
| **`AuthResourceTest`** | 20 | POST `/register`: valid HOST → 201, valid VISITOR → 201, duplicate email → 409, ADMIN role → 400, missing fields → 400, weak password → 400, invalid email → 400; POST `/login`: valid → 200 with tokens, wrong password → 401, blocked → 403; POST `/refresh`: valid → 200, expired → 401; POST `/logout`: valid → 204, no auth → 401; POST `/verify-email`: valid → 200, expired → 400; POST `/resend-verification`: success → 204, rate limit → 429; POST `/forgot-password`: success → 204; POST `/reset-password`: valid → 204, expired → 400 |
| **`UserResourceTest`** | 8 | GET `/users/me`: authenticated → 200, no auth → 401; PUT `/users/me`: valid update → 200, clear phone → 200, invalid phone → 400, blank fullName → 400, no auth → 401, not found → 404 |
| **`AdminUserResourceTest`** | 15 | GET `/admin/users`: ADMIN → 200, non-ADMIN → 403, no auth → 401, with filters, with pagination, with sort, invalid sort → 400; GET `/admin/users/{id}`: exists → 200, not found → 404; PATCH `/admin/users/{id}/block`: valid → 200, already blocked → 409, admin target → 409, no reason → 400; PATCH `/admin/users/{id}/unblock`: valid → 200, not blocked → 409 |
| **`ListingResourceTest`** | 22 | POST `/listings`: valid → 201, unverified → 403, no auth → 401, missing fields → 400; GET `/listings`: public → 200, with city filter, with price range; GET `/listings/{id}`: exists → 200, not found → 404; GET `/listings/mine`: HOST → 200, VISITOR → 403; PUT `/listings/{id}`: owner → 200, not-owner → 403; DELETE `/listings/{id}`: owner → 204, not-owner → 403, active bookings → 409; POST `/listings/{id}/photos`: valid JPEG → 201, invalid type → 400; DELETE `/listings/{id}/photos/{photoId}` → 204 |

**Phase 3 Total: ~67 tests**

---

### Phase 4 — E2E with Testcontainers & Cross-Cutting (Week 4–5)

> [!IMPORTANT]
> Phase 4 tests use a real PostgreSQL container and verify full request→DB→response flows. These are the most expensive but catch integration bugs that H2 cannot.

#### 4A. Full-Stack E2E Flows

| Test Class | Methods | Description |
|------------|---------|-------------|
| **`AuthFlowE2ETest`** | 8 | Complete registration → verify email → login → refresh → logout flow; register + login unverified; register + forgot-password + reset-password + login with new password; blocked user flow |
| **`ListingFlowE2ETest`** | 6 | HOST registers → verifies → creates listing → uploads photo → updates → soft-deletes; public search returns active only; VISITOR cannot create listing |
| **`AdminFlowE2ETest`** | 5 | ADMIN lists users → blocks HOST → HOST's listings hidden → unblock HOST → listings stay hidden; search filters; pagination across real data |

#### 4B. Edge Cases & Concurrency

| Test Class | Methods | Description |
|------------|---------|-------------|
| **`ConcurrencyTest`** | 4 | Concurrent registration with same email → exactly one succeeds; concurrent login; concurrent token refresh; rate limiting under parallel requests |
| **`DataIntegrityTest`** | 4 | Cascade delete listing → photos removed; email uniqueness constraint; UUID generation uniqueness; timestamp auto-population |

#### 4C. Contract / Regression Tests

| Test Class | Methods | Description |
|------------|---------|-------------|
| **`ErrorEnvelopeContractTest`** | 6 | Every 4xx/5xx response matches `{timestamp, status, error, message, path}` envelope; 404 unknown path; 405 wrong method; 415 non-JSON body; 500 does not leak internals |
| **`PaginationContractTest`** | 5 | Page response shape matches `{items, page, size, totalItems, totalPages}`; page 0 default; size clamped to 100; totalPages correct for exact/non-exact division; empty result |

**Phase 4 Total: ~38 tests**

---

## 6. Implementation Sequence & Commands

```mermaid
flowchart LR
    A["Phase 0<br/>Add Dependencies<br/>& Test Infra"] --> B["Phase 1<br/>Unit Tests<br/>~116 tests"]
    B --> C["Phase 2<br/>Integration Tests<br/>~37 tests"]
    C --> D["Phase 3<br/>API Tests<br/>~67 tests"]
    D --> E["Phase 4<br/>E2E + Edge Cases<br/>~38 tests"]
    E --> F["CI Gate<br/>Coverage ≥ 70%"]

    style A fill:#6366f1,color:#fff
    style B fill:#22c55e,color:#fff
    style C fill:#f59e0b,color:#fff
    style D fill:#ef4444,color:#fff
    style E fill:#8b5cf6,color:#fff
    style F fill:#0ea5e9,color:#fff
```

### Maven Commands

```bash
# Run unit tests only (fast feedback)
mvn test

# Run unit + integration tests
mvn verify -Pit

# Run all tests including E2E (requires Docker for Testcontainers)
mvn verify -Pe2e

# Generate coverage report
mvn test jacoco:report
# Report at: target/site/jacoco/index.html

# Run a single test class
mvn test -Dtest=AuthServiceTest

# Run tests matching a pattern
mvn test -Dtest="com.backend.service.*Test"
```

---

## 7. Quality Gates & CI/CD Integration

### 7.1 Coverage Targets

| Layer | Target | Enforcement |
|-------|--------|-------------|
| Service classes | ≥ 80% line coverage | JaCoCo rule |
| Resource classes | ≥ 75% line coverage | JaCoCo rule |
| Repository classes | ≥ 70% line coverage | JaCoCo rule |
| Overall project | ≥ 70% line coverage | CI gate |
| Critical paths (Auth) | ≥ 90% branch coverage | Manual review |

### 7.2 JaCoCo Enforcement Rule

```xml
<configuration>
    <rules>
        <rule>
            <element>BUNDLE</element>
            <limits>
                <limit>
                    <counter>LINE</counter>
                    <value>COVEREDRATIO</value>
                    <minimum>0.70</minimum>
                </limit>
            </limits>
        </rule>
    </rules>
</configuration>
```

### 7.3 CI Pipeline Stage

```yaml
# GitHub Actions / GitLab CI example
test:
  stage: test
  script:
    - mvn verify -Pe2e
    - mvn jacoco:report
  artifacts:
    reports:
      junit: target/surefire-reports/*.xml
    paths:
      - target/site/jacoco/
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

---

## 8. Naming Conventions

| Convention | Example |
|------------|---------|
| Test class | `{ClassName}Test.java` for unit, `{ClassName}IT.java` for integration |
| Test method | `should{Action}_when{Condition}` |
| Display name | `@DisplayName("should return 401 when password is wrong")` |
| Nested class | `@Nested class Login { ... }` to group related tests |

**Example:**

```java
@DisplayName("AuthService")
class AuthServiceTest {

    @Nested
    @DisplayName("register")
    class Register {

        @Test
        @DisplayName("should create HOST account and return 201")
        void shouldCreateHostAccount_whenValidRequest() { ... }

        @Test
        @DisplayName("should reject ADMIN role with 400")
        void shouldReject_whenRoleIsAdmin() { ... }
    }

    @Nested
    @DisplayName("login")
    class Login {

        @Test
        @DisplayName("should return tokens when credentials are valid")
        void shouldReturnTokens_whenCredentialsValid() { ... }

        @Test
        @DisplayName("should return 403 when account is blocked")
        void shouldReturn403_whenAccountBlocked() { ... }
    }
}
```

---

## 9. Refactoring Recommendations

> [!CAUTION]
> These refactorings are **prerequisites** to achieving full unit-test isolation for the service layer. Without them, services can only be tested at the integration level.

| # | Refactoring | Why | Effort |
|---|-------------|-----|--------|
| 1 | **Extract `RepositoryFactory`** — inject a factory that creates repos from an EM, so tests can inject a factory returning mocks | Current `new XxxRepository(em)` inside lambdas is unmockable | Medium |
| 2 | **Make `Tx` injectable** — wrap `Tx.inTransaction` in an interface `TransactionRunner` that services take via `@Inject` | Allows tests to run lambdas synchronously without a real EM | Medium |
| 3 | **Extract `JpaUtil` to interface** — `EntityManagerProvider` so tests can supply H2-backed EMs | Decouples from static `.env`-based factory | Low |
| 4 | **Convert `PersistenceSmokeCheck` to JUnit** — Replace `main()` with `@Test` methods | It's dead code in the current test suite | Low |

---

## 10. Summary Matrix

| Phase | Tests | Dependencies | Effort | Value |
|-------|-------|-------------|--------|-------|
| **0 — Infra** | 0 | Mockito, AssertJ, H2, Jersey Test, JaCoCo | 1 day | Unblocks everything |
| **1 — Unit** | ~116 | Phase 0 | 5–7 days | Highest ROI |
| **2 — Integration** | ~37 | Phase 0 + H2 persistence.xml | 3–4 days | Catches query bugs |
| **3 — API** | ~67 | Phase 0 + Jersey Test | 4–5 days | Full endpoint coverage |
| **4 — E2E** | ~38 | Testcontainers + Docker | 3–4 days | Real-world confidence |
| **Total** | **~258+** | — | **~16–21 days** | **≥70% coverage** |

---

> [!TIP]
> **Quick Start**: Run `Phase 0` (add dependencies) + `Phase 1A` (security/validation tests) in the first day. These ~20 tests need no refactoring and give immediate regression safety on the most critical code paths.
