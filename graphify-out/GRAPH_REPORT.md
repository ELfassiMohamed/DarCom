# Graph Report - .  (2026-12-21)

## Corpus Check
- 173 files · ~58,491 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 1500 nodes · 2849 edges · 101 communities (90 shown, 11 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 295 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Mock Data & Handlers|Mock Data & Handlers]]
- [[_COMMUNITY_JWT Claims & Config|JWT Claims & Config]]
- [[_COMMUNITY_API Specs & Business Rules|API Specs & Business Rules]]
- [[_COMMUNITY_User Resource Endpoints|User Resource Endpoints]]
- [[_COMMUNITY_API Exception Handling|API Exception Handling]]
- [[_COMMUNITY_Listing Repository Queries|Listing Repository Queries]]
- [[_COMMUNITY_Angular Dependencies|Angular Dependencies]]
- [[_COMMUNITY_Admin User Service|Admin User Service]]
- [[_COMMUNITY_Auth Resource Tests|Auth Resource Tests]]
- [[_COMMUNITY_Auth Resource & Service|Auth Resource & Service]]
- [[_COMMUNITY_Booking Domain Entity|Booking Domain Entity]]
- [[_COMMUNITY_Report Domain Entity|Report Domain Entity]]
- [[_COMMUNITY_Listing Resource Tests|Listing Resource Tests]]
- [[_COMMUNITY_App Configuration Settings|App Configuration Settings]]
- [[_COMMUNITY_Listing Domain Entity|Listing Domain Entity]]
- [[_COMMUNITY_Listing Resource Endpoints|Listing Resource Endpoints]]
- [[_COMMUNITY_Auth Token Domain|Auth Token Domain]]
- [[_COMMUNITY_Message Domain Entity|Message Domain Entity]]
- [[_COMMUNITY_User Domain Entity|User Domain Entity]]
- [[_COMMUNITY_Auth Service Logic|Auth Service Logic]]
- [[_COMMUNITY_Listing DTOs & Requests|Listing DTOs & Requests]]
- [[_COMMUNITY_Admin Users Component|Admin Users Component]]
- [[_COMMUNITY_Refresh Token Domain|Refresh Token Domain]]
- [[_COMMUNITY_Photo Domain Entity|Photo Domain Entity]]
- [[_COMMUNITY_Listing Service Logic|Listing Service Logic]]
- [[_COMMUNITY_User DTOs|User DTOs]]
- [[_COMMUNITY_Frontend Listings Service|Frontend Listings Service]]
- [[_COMMUNITY_Mock Database|Mock Database]]
- [[_COMMUNITY_Auth Card & Error Messages|Auth Card & Error Messages]]
- [[_COMMUNITY_Authentication Filter|Authentication Filter]]
- [[_COMMUNITY_Persistence & Transactions|Persistence & Transactions]]
- [[_COMMUNITY_Admin Placeholder & Mega Nav|Admin Placeholder & Mega Nav]]
- [[_COMMUNITY_Frontend Auth Service|Frontend Auth Service]]
- [[_COMMUNITY_Angular App Config|Angular App Config]]
- [[_COMMUNITY_Frontend Models & Auth|Frontend Models & Auth]]
- [[_COMMUNITY_Generic Repository|Generic Repository]]
- [[_COMMUNITY_Report Repository|Report Repository]]
- [[_COMMUNITY_Refresh Token Repository|Refresh Token Repository]]
- [[_COMMUNITY_Auth Token Repository|Auth Token Repository]]
- [[_COMMUNITY_Dot Map Component|Dot Map Component]]
- [[_COMMUNITY_Create Listing Request|Create Listing Request]]
- [[_COMMUNITY_Angular Routes & Guards|Angular Routes & Guards]]
- [[_COMMUNITY_Token Hashing & Auth DTOs|Token Hashing & Auth DTOs]]
- [[_COMMUNITY_Test Fixtures|Test Fixtures]]
- [[_COMMUNITY_Home & Landing Components|Home & Landing Components]]
- [[_COMMUNITY_API Application Wiring|API Application Wiring]]
- [[_COMMUNITY_Profile Component|Profile Component]]
- [[_COMMUNITY_Angular Build Config|Angular Build Config]]
- [[_COMMUNITY_MSW Service Worker|MSW Service Worker]]
- [[_COMMUNITY_Constraint Violation Handling|Constraint Violation Handling]]
- [[_COMMUNITY_Admin Nav Component|Admin Nav Component]]
- [[_COMMUNITY_Mock Build Configuration|Mock Build Configuration]]
- [[_COMMUNITY_Test Servlet|Test Servlet]]
- [[_COMMUNITY_Jackson Configuration|Jackson Configuration]]
- [[_COMMUNITY_User Service|User Service]]
- [[_COMMUNITY_Angular Test Options|Angular Test Options]]
- [[_COMMUNITY_Angular Workspace Config|Angular Workspace Config]]
- [[_COMMUNITY_Admin Service|Admin Service]]
- [[_COMMUNITY_JSON Mapping Exception Mapper|JSON Mapping Exception Mapper]]
- [[_COMMUNITY_JSON Parse Exception Mapper|JSON Parse Exception Mapper]]
- [[_COMMUNITY_Throwable Exception Mapper|Throwable Exception Mapper]]
- [[_COMMUNITY_WebApplication Exception Mapper|WebApplication Exception Mapper]]
- [[_COMMUNITY_Frontend Project Config|Frontend Project Config]]
- [[_COMMUNITY_Dev Proxy Config|Dev Proxy Config]]
- [[_COMMUNITY_Page Response DTO|Page Response DTO]]
- [[_COMMUNITY_Development Build Config|Development Build Config]]
- [[_COMMUNITY_Test Builder Config|Test Builder Config]]
- [[_COMMUNITY_SSR Server Entry|SSR Server Entry]]
- [[_COMMUNITY_Host Summary DTO|Host Summary DTO]]
- [[_COMMUNITY_Booking Status Enum|Booking Status Enum]]
- [[_COMMUNITY_Default Build Config|Default Build Config]]
- [[_COMMUNITY_Listing Detail Component|Listing Detail Component]]
- [[_COMMUNITY_API Error Model|API Error Model]]
- [[_COMMUNITY_Error Code Enum|Error Code Enum]]
- [[_COMMUNITY_Tailwind PostCSS Config|Tailwind PostCSS Config]]
- [[_COMMUNITY_Environment Check Script|Environment Check Script]]
- [[_COMMUNITY_Mock Environment Config|Mock Environment Config]]

## God Nodes (most connected - your core abstractions)
1. `Listing` - 37 edges
2. `Booking` - 27 edges
3. `AuthService` - 27 edges
4. `Report` - 26 edges
5. `MockDatabase` - 26 edges
6. `User` - 24 edges
7. `AdminUsersComponent` - 22 edges
8. `AuthToken` - 21 edges
9. `Message` - 20 edges
10. `AppConfig` - 19 edges

## Surprising Connections (you probably didn't know these)
- `API-Specification.md (PDF export)` --semantically_similar_to--> `Full API Specification - Co-Hosting Platform MVP`  [INFERRED] [semantically similar]
  .Plan/API-Specification.md.pdf → .Plan/API-Specification.md
- `DarCom Backend API Documentation (.Plan copy)` --semantically_similar_to--> `DarCom Backend API Documentation (darcom-backend)`  [INFERRED] [semantically similar]
  .Plan/API_DOCS.md → darcom-backend/API_DOCS.md
- `Enterprise Test Implementation Plan` --conceptually_related_to--> `CI + Auto PR Workflow`  [INFERRED]
  .Plan/TEST_IMPLEMENTATION_PLAN.md → .github/workflows/ci-and-pr.yml
- `DarCom Backend API Documentation (darcom-backend)` --references--> `User Profile endpoints (/users/me)`  [EXTRACTED]
  darcom-backend/API_DOCS.md → .Plan/API_DOCS.md
- `MSW Mock API (Mock Service Worker handlers)` --conceptually_related_to--> `Auth and Account endpoints (/auth/*)`  [INFERRED]
  darcom-frontend/docs/MSW_INTEGRATION.md → .Plan/API-Specification.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **JWT auth flow: spec, service, filter, token store, roles** — auth_api_specification, auth_service, jwt_auth, refresh_token_persistence, authentication_filter, rbac_roles [INFERRED 0.85]
- **Listings API spec to feasibility to implementation to summary** — listings_api_specification, feasibility_report_listings, implementation_plan_listings, implementation_summary [INFERRED 0.85]
- **Frontend mock mode: MSW API, seed users, production isolation, badge** — msw_mock_api, mock_seed_accounts, mock_production_isolation, frontend_app_html, mocks_readme [INFERRED 0.80]

## Communities (101 total, 11 thin omitted)

### Community 0 - "Mock Data & Handlers"
Cohesion: 0.05
Nodes (57): Role, SortDir, adminHandlers, ListQuery, parseFlag(), parseInteger(), parseListQuery(), SORT_FIELDS (+49 more)

### Community 1 - "JWT Claims & Config"
Cohesion: 0.08
Nodes (24): AccessClaims, Claims, AppConfig, Inject, String, User, UUID, AuthenticatedUser (+16 more)

### Community 2 - "API Specs & Business Rules"
Cohesion: 0.09
Nodes (58): CANNOT_DELETE_WITH_ACTIVE_BOOKINGS guard (PENDING/CONFIRMED), Blocking a host hides ACTIVE listings, Admin User Management endpoints (/admin/users/*), Angular frontend (DarcomFrontend), Standard API error envelope {timestamp,status,error,message,path}, API-Specification.md (PDF export), API Specification - Auth, Auth and Account endpoints (/auth/*) (+50 more)

### Community 3 - "User Resource Endpoints"
Cohesion: 0.07
Nodes (29): GET, Inject, Path, PUT, Response, SecurityContext, UpdateProfileRequest, UUID (+21 more)

### Community 4 - "API Exception Handling"
Cohesion: 0.06
Nodes (23): ApiException, ConstraintValidatorContext, String, Throwable, Override, Response, String, Throwable (+15 more)

### Community 5 - "Listing Repository Queries"
Cohesion: 0.10
Nodes (25): BigDecimal, Boolean, CriteriaBuilder, EntityManager, List, Listing, Pageable, Predicate (+17 more)

### Community 6 - "Angular Dependencies"
Cohesion: 0.05
Nodes (41): dependencies, @angular/common, @angular/compiler, @angular/core, @angular/forms, @angular/platform-browser, @angular/platform-server, @angular/router (+33 more)

### Community 7 - "Admin User Service"
Cohesion: 0.10
Nodes (23): AdminUserService, BlockUserRequest, GET, Inject, Path, Response, SecurityContext, String (+15 more)

### Community 8 - "Auth Resource Tests"
Cohesion: 0.11
Nodes (17): AuthenticatedUser, DisplayName, LoginRequest, LoginResponse, RegisterRequest, RegisterResponse, SecurityContext, Test (+9 more)

### Community 9 - "Auth Resource & Service"
Cohesion: 0.11
Nodes (25): AuthService, ForgotPasswordRequest, Inject, LoginRequest, LogoutRequest, Object, Path, POST (+17 more)

### Community 10 - "Booking Domain Entity"
Cohesion: 0.08
Nodes (12): BookingStatus, Instant, Listing, Object, Override, PrePersist, PreUpdate, String (+4 more)

### Community 11 - "Report Domain Entity"
Cohesion: 0.09
Nodes (11): Instant, Listing, Object, Override, PrePersist, ReportStatus, String, User (+3 more)

### Community 12 - "Listing Resource Tests"
Cohesion: 0.15
Nodes (16): AuthenticatedUser, CreateListingRequest, DisplayName, ListingDetailDto, ListingSummaryDto, SecurityContext, Test, CreateListing (+8 more)

### Community 13 - "App Configuration Settings"
Cohesion: 0.12
Nodes (8): AppConfig, List, String, AppConfig, Inject, String, MailService, Session

### Community 14 - "Listing Domain Entity"
Cohesion: 0.11
Nodes (10): Instant, List, Object, Override, Photo, PrePersist, PreUpdate, UUID (+2 more)

### Community 15 - "Listing Resource Endpoints"
Cohesion: 0.21
Nodes (19): Consumes, CreateListingRequest, FormDataContentDisposition, GET, Inject, InputStream, Path, POST (+11 more)

### Community 16 - "Auth Token Domain"
Cohesion: 0.11
Nodes (9): Instant, Object, Override, PrePersist, String, TokenPurpose, User, UUID (+1 more)

### Community 17 - "Message Domain Entity"
Cohesion: 0.11
Nodes (9): Instant, Listing, Object, Override, PrePersist, String, User, UUID (+1 more)

### Community 18 - "User Domain Entity"
Cohesion: 0.12
Nodes (9): Instant, Object, Override, PrePersist, String, UserRole, UUID, String (+1 more)

### Community 19 - "Auth Service Logic"
Cohesion: 0.18
Nodes (13): EntityManager, ForgotPasswordRequest, Instant, LogoutRequest, RegisterRequest, RegisterResponse, ResendVerificationRequest, String (+5 more)

### Community 20 - "Listing DTOs & Requests"
Cohesion: 0.14
Nodes (14): BigDecimal, CreateListingRequest, Listing, Listing, ListingDetailDto, Listing, ListingSummaryDto, Listing (+6 more)

### Community 21 - "Admin Users Component"
Cohesion: 0.11
Nodes (3): AdminUsersComponent, AdminSortField, AdminUserSummary

### Community 22 - "Refresh Token Domain"
Cohesion: 0.12
Nodes (8): Instant, Object, Override, PrePersist, String, User, UUID, RefreshToken

### Community 23 - "Photo Domain Entity"
Cohesion: 0.12
Nodes (9): Listing, Object, Override, String, UUID, Photo, PhotoDto, Photo (+1 more)

### Community 24 - "Listing Service Logic"
Cohesion: 0.17
Nodes (13): User, AppConfig, BigDecimal, Boolean, FormDataContentDisposition, InputStream, ListingDetailDto, PhotoDto (+5 more)

### Community 25 - "User DTOs"
Cohesion: 0.13
Nodes (13): User, UserDetailDto, User, UserDto, User, UserSummaryDto, LoginRequest, LoginResponse (+5 more)

### Community 26 - "Frontend Listings Service"
Cohesion: 0.13
Nodes (9): ListingPhoto, ListingsService, CreateListingRequest, Listing, ListingDetails, ListingPageResponse, ListingQuery, UpdateListingRequest (+1 more)

### Community 28 - "Auth Card & Error Messages"
Cohesion: 0.14
Nodes (8): AuthCardComponent, isApiError(), toUserMessage(), RegisterRole, LoginComponent, RegisterComponent, VerifyEmailComponent, VerifyState

### Community 29 - "Authentication Filter"
Cohesion: 0.14
Nodes (14): ContainerRequestFilter, ContainerResponseContext, ContainerResponseFilter, ContainerRequestContext, Inject, JwtService, Override, AppConfig (+6 more)

### Community 30 - "Persistence & Transactions"
Cohesion: 0.16
Nodes (9): PersistenceSmokeCheck, Consumer, EntityManager, EntityManager, T, EntityManagerFactory, Function, JpaUtil (+1 more)

### Community 31 - "Admin Placeholder & Mega Nav"
Cohesion: 0.13
Nodes (8): AdminPlaceholderComponent, ADMIN_NAV, MegaColumn, MegaLink, MegaMenu, MegaNavComponent, NavEntry, USER_NAV

### Community 32 - "Frontend Auth Service"
Cohesion: 0.15
Nodes (6): NavEntry, NavGroup, NavSubItem, AuthService, UpdateProfileRequest, User

### Community 33 - "Angular App Config"
Cohesion: 0.18
Nodes (7): App, appConfig, config, serverConfig, serverRoutes, environment, bootstrap()

### Community 34 - "Frontend Models & Auth"
Cohesion: 0.17
Nodes (10): AdminListingQuery, ApiError, ListingHost, ListingPhoto, LoginRequest, LoginResponse, RefreshResponse, RegisteredUser (+2 more)

### Community 35 - "Generic Repository"
Cohesion: 0.20
Nodes (8): Class, EntityManager, List, Optional, Pageable, T, UUID, GenericRepository

### Community 36 - "Report Repository"
Cohesion: 0.22
Nodes (9): EntityManager, List, Optional, Pageable, ReportStatus, User, UUID, Report (+1 more)

### Community 37 - "Refresh Token Repository"
Cohesion: 0.23
Nodes (6): EntityManager, Optional, String, UUID, RefreshToken, RefreshTokenRepository

### Community 38 - "Auth Token Repository"
Cohesion: 0.24
Nodes (8): AuthToken, EntityManager, Instant, Optional, String, TokenPurpose, UUID, AuthTokenRepository

### Community 39 - "Dot Map Component"
Cohesion: 0.19
Nodes (6): Dot, DotMapComponent, generateDots(), Route, RoutePoint, ROUTES

### Community 41 - "Angular Routes & Guards"
Cohesion: 0.21
Nodes (7): routes, adminGuard(), authGuard(), authInterceptor(), isApiRequest(), isPublicRequest(), PUBLIC_PATHS

### Community 42 - "Token Hashing & Auth DTOs"
Cohesion: 0.17
Nodes (5): String, ResetPasswordRequest, UserDto, VerifyEmailRequest, TokenHasher

### Community 43 - "Test Fixtures"
Cohesion: 0.31
Nodes (5): TestFixtures, Listing, String, User, UserRole

### Community 44 - "Home & Landing Components"
Cohesion: 0.22
Nodes (7): HomeComponent, generateSquares(), LandingComponent, orderedSquares(), shuffle(), Square, SQUARE_IMAGES

### Community 45 - "API Application Wiring"
Cohesion: 0.24
Nodes (7): ApiApplication, AppConfig, Inject, JwtService, MailService, PasswordService, ResourceConfig

### Community 47 - "Angular Build Config"
Cohesion: 0.22
Nodes (9): serve, production, assets, budgets, buildTarget, outputHashing, builder, configurations (+1 more)

### Community 48 - "MSW Service Worker"
Cohesion: 0.42
Nodes (8): activeClientIds, getResponse(), handleRequest(), IS_MOCKED_RESPONSE, resolveMainClient(), respondWithMock(), sendToClient(), serializeRequest()

### Community 49 - "Constraint Violation Handling"
Cohesion: 0.33
Nodes (6): ConstraintViolation, ConstraintViolationException, Override, Response, String, ConstraintViolationExceptionMapper

### Community 51 - "Mock Build Configuration"
Cohesion: 0.25
Nodes (8): mock, browser, buildTarget, extractLicenses, fileReplacements, optimization, outputPath, sourceMap

### Community 52 - "Test Servlet"
Cohesion: 0.43
Nodes (5): TestServlet, Override, HttpServlet, HttpServletRequest, HttpServletResponse

### Community 53 - "Jackson Configuration"
Cohesion: 0.33
Nodes (4): JacksonConfig, Class, Override, ObjectMapper

### Community 54 - "User Service"
Cohesion: 0.52
Nodes (4): UpdateProfileRequest, UserDto, UUID, UserService

### Community 55 - "Angular Test Options"
Cohesion: 0.29
Nodes (7): options, assets, browser, security, styles, tsConfig, allowedHosts

### Community 56 - "Angular Workspace Config"
Cohesion: 0.29
Nodes (6): cli, packageManager, newProjectRoot, projects, $schema, version

### Community 58 - "JSON Mapping Exception Mapper"
Cohesion: 0.47
Nodes (4): Override, Response, JsonMappingExceptionMapper, JsonMappingException

### Community 59 - "JSON Parse Exception Mapper"
Cohesion: 0.47
Nodes (4): Override, Response, JsonParseExceptionMapper, JsonParseException

### Community 60 - "Throwable Exception Mapper"
Cohesion: 0.40
Nodes (4): Override, Response, Throwable, ThrowableMapper

### Community 61 - "WebApplication Exception Mapper"
Cohesion: 0.47
Nodes (4): Override, Response, WebApplicationExceptionMapper, WebApplicationException

### Community 62 - "Frontend Project Config"
Cohesion: 0.33
Nodes (6): prefix, projectType, root, schematics, sourceRoot, darcom-frontend

### Community 63 - "Dev Proxy Config"
Cohesion: 0.33
Nodes (5): /api, changeOrigin, logLevel, secure, target

### Community 64 - "Page Response DTO"
Cohesion: 0.50
Nodes (4): of(), List, PageResponse, T

### Community 65 - "Development Build Config"
Cohesion: 0.40
Nodes (5): development, buildTarget, extractLicenses, optimization, sourceMap

### Community 66 - "Test Builder Config"
Cohesion: 0.40
Nodes (5): test, architect, setupFiles, builder, options

### Community 67 - "SSR Server Entry"
Cohesion: 0.40
Nodes (4): angularApp, app, browserDistFolder, reqHandler

### Community 68 - "Host Summary DTO"
Cohesion: 0.67
Nodes (3): User, HostSummaryDto, from()

### Community 70 - "Default Build Config"
Cohesion: 0.50
Nodes (4): build, builder, configurations, defaultConfiguration

### Community 72 - "API Error Model"
Cohesion: 0.50
Nodes (3): ApiError, String, of()

## Knowledge Gaps
- **208 isolated node(s):** `check-env.sh script`, `Override`, `Class`, `Override`, `Object` (+203 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **11 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ApiException` connect `API Exception Handling` to `User Resource Endpoints`, `Admin User Service`, `Auth Resource & Service`, `App Configuration Settings`, `Auth Service Logic`, `User Service`, `Listing Service Logic`, `Authentication Filter`?**
  _High betweenness centrality (0.072) - this node is a cross-community bridge._
- **Why does `Set` connect `Listing DTOs & Requests` to `API Exception Handling`, `Booking Status Enum`, `Admin User Service`, `Create Listing Request`, `Test Fixtures`, `Listing Resource Tests`, `Listing Domain Entity`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._
- **What connects `check-env.sh script`, `Override`, `Class` to the rest of the system?**
  _208 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Mock Data & Handlers` be split into smaller, more focused modules?**
  _Cohesion score 0.05225576111652061 - nodes in this community are weakly interconnected._
- **Should `JWT Claims & Config` be split into smaller, more focused modules?**
  _Cohesion score 0.08022598870056497 - nodes in this community are weakly interconnected._
- **Should `API Specs & Business Rules` be split into smaller, more focused modules?**
  _Cohesion score 0.0852994555353902 - nodes in this community are weakly interconnected._
- **Should `User Resource Endpoints` be split into smaller, more focused modules?**
  _Cohesion score 0.07272727272727272 - nodes in this community are weakly interconnected._