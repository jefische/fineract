# Apache Fineract: Architecture Walkthrough

> Results of the investigation requested in `z_prompts.md`.
> Checkout: branch `fineract-3256`, based on `develop` at `a1a0d992b2`. Line numbers were checked against this checkout.

## How to read this document

| Marker | Meaning |
|---|---|
| **[V]** | Verified directly in the code or in git |
| **[I]** | My inference from the evidence |
| **[?]** | Unknown: I could not confirm it |

JIRA tickets and GitHub PR pages were **not** opened. The history section relies only on local git.

**Path abbreviations used in tables:**

| Abbreviation | Full path |
|---|---|
| `SEC` | `fineract-security/src/main/java/org/apache/fineract/infrastructure/security` |
| `PRV` | `fineract-provider/src/main/java/org/apache/fineract` |
| `CORE` | `fineract-core/src/main/java/org/apache/fineract` |
| `PT` | `fineract-core/src/main/java/org/apache/fineract/portfolio/paymenttype` |

## Contents

1. [The project in plain English](#1-the-project-in-plain-english)
2. [Folder structure map](#2-folder-structure-map)
3. [Entry points](#3-entry-points)
4. [High-level architecture](#4-high-level-architecture)
5. [Request lifecycle](#5-request-lifecycle)
6. [Login trace](#6-login-trace-http-basic-mode-the-default)
7. [A normal API-to-database trace](#7-a-normal-api-to-database-trace-post-apiv1paymenttypes)
8. [Database architecture](#8-database-architecture)
9. [Git history and architectural decisions](#9-git-history-and-architectural-decisions)
10. [Testing guide](#10-testing-guide)
11. [Local development](#11-local-development)
12. [Contribution roadmap](#12-contribution-roadmap)

---

## 1. The project in plain English

Apache Fineract is a **core banking back end for microfinance and financial inclusion**. It stores:

- offices, staff and users
- clients and groups
- loan and savings products and accounts
- charges
- a general-ledger accounting system

It exposes all of this as a **multi-tenant REST API** under `/api/v1/...` that a web app or other clients call.

### Type of application [V]

A **modular monolith**. About 40 Gradle modules (`settings.gradle`) are packaged into a single Spring Boot application (`fineract-provider`). It can also be built as a WAR (`fineract-war`). It is **not** a set of microservices.

It can be split into roles with these properties (`application.properties:84-87`), plus remote batch workers over JMS or Kafka:

- `fineract.mode.read-enabled`
- `fineract.mode.write-enabled`
- `fineract.mode.batch-manager-enabled`
- `fineract.mode.batch-worker-enabled`

### Main technologies [V]

| Area | Technology |
|---|---|
| Runtime | Java, Spring Boot 4.1 (commit `48e4e88ac1`) |
| REST | JAX-RS through **Jersey**, not Spring MVC (`JerseyConfig.java:37-38`) |
| Security | Spring Security: HTTP Basic by default; OAuth2/JWT and OIDC federation are optional |
| Persistence | JPA through **EclipseLink**, not Hibernate (`JPAConfig.java:145`); Spring Data JPA; JdbcTemplate; QueryDSL (some code is being moved to it) |
| Migrations | Liquibase |
| Connection pools | HikariCP |
| Databases | PostgreSQL by default (`application.properties:526-527`); MariaDB and MySQL also supported, with their own CI workflows |
| Jobs | Spring Batch + Quartz |
| Messaging | Kafka and JMS for events and remote batch work; Avro schemas for events |
| Other | Resilience4j `@Retry`, MapStruct, Lombok |

### Multi-tenancy [V]

Every request must name a tenant with the `Fineract-Platform-TenantId` header. Each tenant has its own database, and a separate "tenant store" database lists the tenants.

### Two ways to process write requests [V]

| Pipeline | Flow | Handlers |
|---|---|---|
| Legacy | `CommandWrapper` → `JsonCommand` → `NewCommandSourceHandler` | **419** |
| Typed (FSIP-5, `fineract-command`) | `CommandDispatcher` → `CommandHandler<Request, Response>` | **89** |

Migration from the legacy pipeline to the typed one is ongoing.

---

## 2. Folder structure map

| Path | Responsibility | Layer |
|---|---|---|
| `fineract-provider/` | The runnable app: `ServerApplication`, security config, Jersey config, JPA and transaction config, Liquibase changelogs (`src/main/resources/db/changelog`), `application.properties`, jobs, and older features that haven't been split out yet | Bootstrap, config, persistence setup, much business logic |
| `fineract-core/` | Shared base: `AbstractPersistableCustom`, `ThreadLocalContextUtil`, `RoutingDataSource`, tenant services, exception mappers (`infrastructure/core/exceptionmapper/`), the legacy command pipeline (`commands/`), users, offices, clients, and the reference **payment types** feature | Infrastructure + core domain |
| `fineract-security/` | `AuthenticationApiResource`, `TenantAwareBasicAuthenticationFilter`, user details service, 2FA API and filter (split out in `356dd07ca0`, 2026-01-27) | Authentication |
| `fineract-command*` | New typed command infrastructure: `command` (core, dispatcher, hooks), `-audit`, `-idempotency`, `-jdbc` (storage), `-async`, `-disruptor`, `-test` | Application/command layer |
| `fineract-loan`, `-progressive-loan`, `-working-capital-loan`, `-loan-origination` | Loan domain: `Loan`, schedules, transactions, close-of-business (COB) jobs, COB API filters | Core business logic |
| `fineract-savings`, `-shares`, `-account-transfer`, `-charge`, `-fund`, `-rates`, `-tax`, `-branch`, `-investor` | Other business domains | Core business logic |
| `fineract-accounting` | Journal entries and GL posting | Core business logic |
| `fineract-document`, `fineract-report` | Documents and images (also a reference for the typed pipeline), reports | Feature |
| `fineract-validation` | Custom Jakarta Validation constraints, `ValidationMessages.properties` | Validation |
| `fineract-querydsl`, `fineract-querydsl-gradle-plugin` | Type-safe SQL, replacing hand-written JDBC SQL | Persistence |
| `fineract-avro-schemas` | Schemas for external events | Integration |
| `fineract-client`, `fineract-client-feign` | Java API clients generated from OpenAPI (used by tests) | Client SDK |
| `integration-tests/`, `twofactor-tests/`, `oauth2-tests/`, `oauth2-twofactor-tests/` | Tests run over HTTP against a live server | Testing |
| `fineract-e2e-tests-core/`, `-runner/` | Cucumber end-to-end tests (208 `.feature` files) | Testing |
| `fineract-testcontainers-support/` | Testcontainers helpers | Testing |
| `fineract-doc/` | AsciiDoc docs, including `chapters/command/` | Docs |
| `config/`, `buildSrc/`, `build.gradle` | Checkstyle, Spotless formatter, build logic | Tooling |
| `docker-compose-*.yml`, `kubernetes/`, `docker/` | Local and CI environments | Ops |
| `custom/` | Extension point for custom modules (`settings.gradle` includes `custom:*` dynamically) | Extension |

### How the modules connect

- `fineract-provider` depends on all the feature modules.
- Feature modules depend on `fineract-core`.
- Spring scans `org.apache.fineract.**` (`FineractWebApplicationConfiguration.java:52`).
- Jersey registers every `@Path` and `@Provider` bean it finds (`JerseyConfig.java:56-61`). There are **170** `@Path` resource classes.

---

## 3. Entry points

### Startup and configuration

| Kind | File:line | What |
|---|---|---|
| `main` | `fineract-provider/src/main/java/org/apache/fineract/ServerApplication.java:56-58` | `SpringApplicationBuilder(...).run(args)` |
| WAR bootstrap | same file `:47-50` | `SpringBootServletInitializer.configure` |
| Root config | `PRV/infrastructure/core/boot/FineractWebApplicationConfiguration.java:45-57` | Excludes Spring Boot's own DataSource, JPA and Liquibase auto-configuration (`:46-48`) so Fineract can set them up itself; turns on transactions (`:49`) and web security (`:50`) |
| Liquibase-only mode | `PRV/infrastructure/core/boot/FineractLiquibaseOnlyApplicationConfiguration.java` | Runs migrations only (added in `6c86e15eb7`) |
| Jersey | `PRV/infrastructure/core/jersey/JerseyConfig.java:37-61` | `@ApplicationPath("/api")`; registers `ValidationFeature` at `:49` |
| Migrations at startup | `PRV/infrastructure/core/service/migration/TenantDatabaseUpgradeService.java:80` | `afterPropertiesSet` |
| Per-tenant pools at startup | `CORE/infrastructure/core/service/database/TomcatJdbcDataSourcePerTenantService.java:100` | `onApplicationEvent` |

### Security

| Kind | File:line | What |
|---|---|---|
| Security (Basic, default) | `PRV/infrastructure/core/config/SecurityConfig.java:127-195` | `filterChain` |
| Authorization rules | `PRV/infrastructure/core/config/ApiAuthorizationRules.java:339-344` | One rule per route; payment types at `:150-153` |
| OAuth2 (optional) | `PRV/infrastructure/security/config/AuthorizationServerConfig.java:99, 152, 172` | Spring Authorization Server + JWT resource server (`:190-191`) |
| OIDC federation (optional) | `PRV/infrastructure/security/config/OidcFederationSecurityConfig.java:88, 132` | |
| Login API | `SEC/api/AuthenticationApiResource.java:85` | `POST /api/v1/authentication` |
| 2FA | `SEC/api/TwoFactorApiResource.java:61`, `SEC/filter/TwoFactorAuthenticationFilter.java:57` | |
| Login events | `PRV/infrastructure/security/service/LoginAttemptEventListener.java:50, 81` | Failure / success listeners |

### REST APIs

| Kind | File:line | What |
|---|---|---|
| Example business API | `PT/api/PaymentTypeApiResource.java:52` | `/v1/paymenttypes` |
| Batch API | `CORE/batch/api/BatchApiResource.java:94` | `handleBatchRequests` |
| Jobs API | `PRV/infrastructure/jobs/api/SchedulerJobApiResource.java:86` | |

### Background work

| Kind | File:line | What |
|---|---|---|
| Quartz scheduler startup | `PRV/infrastructure/jobs/service/JobSchedulerServiceImpl.java:55` | `onApplicationEvent(ContextRefreshedEvent)` |
| Job execution | `PRV/infrastructure/jobs/service/JobRegisterServiceImpl.java:92`, `PRV/infrastructure/jobs/service/JobStarter.java:80` | `executeJob`, `run` (job names in the `JobName` enum in `fineract-core`) |
| Remote batch workers | `PRV/infrastructure/springbatch/messagehandler/jms/JmsBatchWorkerMessageListener.java:58`, `.../kafka/KafkaRemoteMessageListener.java:46` | `onMessage` |
| Loan COB | `fineract-loan/.../cob/loan/LoanCOBManagerConfiguration.java:56`, `LoanCOBWorkerConfiguration.java:52`, `cob/service/InlineLoanCOBExecutorServiceImpl.java:44`, `infrastructure/jobs/filter/LoanCOBApiFilter.java:25` | |
| Outgoing events | `CORE/infrastructure/event/business/service/BusinessEventNotifierServiceImpl.java:50`, `CORE/infrastructure/event/external/jobs/SendAsynchronousEventsTasklet.java:64` | |
| Event producers | `KafkaExternalEventProducer.java:45`, `JMSMultiExternalEventProducer.java:55` | |

> There is no CLI entry point beyond `main`. No `@Scheduled` methods were found; all scheduling goes through Quartz.

---

## 4. High-level architecture

```mermaid
flowchart LR
  C[Web UI / API clients] -->|HTTPS + Fineract-Platform-TenantId| F
  subgraph App[fineract-provider - Spring Boot]
    F[Security filter chain<br/>SecurityConfig / AuthorizationServerConfig] --> J[Jersey JerseyConfig<br/>*ApiResource classes]
    J -->|reads| RS[Read services<br/>JdbcTemplate / QueryDSL / JPA]
    J -->|typed writes| D[CommandDispatcher<br/>SynchronousCommandDispatcher]
    J -->|legacy writes| P[PortfolioCommandSourceWritePlatformService<br/>-> SynchronousCommandProcessingService]
    D --> H[CommandHandler e.g. PaymentTypeCreateCommandHandler]
    P --> LH[NewCommandSourceHandler]
    H --> WS[Write services]
    LH --> WS
    WS --> DOM[JPA entities: AppUser, Client, Loan, SavingsAccount, JournalEntry...]
    DOM --> REPO[Spring Data JPA repositories]
    REPO --> RDS[RoutingDataSource]
    RS --> RDS
    Q[Quartz + Spring Batch jobs / COB] --> WS
    WS --> EV[BusinessEventNotifierServiceImpl]
  end
  RDS --> TPOOL[Per-tenant Hikari pools<br/>TomcatJdbcDataSourcePerTenantService]
  TPOOL --> TDB[(Tenant DBs e.g. fineract_default)]
  F --> TS[(Tenant store fineract_tenants:<br/>tenants, tenant_server_connections)]
  EV --> MQ[[Kafka / JMS]]
  Q <-->|remote partitions| MQ
```

---

## 5. Request lifecycle

```mermaid
sequenceDiagram
  participant Cl as Client
  participant TF as TenantAwareBasicAuthenticationFilter
  participant BA as BasicAuthenticationFilter (super)
  participant AZ as ApiAuthorizationRules / AuthorizationFilter
  participant OF as RequestResponse / Correlation / InstanceMode / COB / Idempotency filters
  participant JR as Jersey resource
  participant SVC as Dispatcher or legacy pipeline
  participant DB as RoutingDataSource -> tenant DB
  Cl->>TF: HTTP + tenant header + Authorization: Basic
  TF->>TF: loadTenantById, ThreadLocalContextUtil.setTenant / setBusinessDates
  TF->>BA: super.doFilterInternal
  BA->>DB: ProviderManager -> loadUserByUsername (cached) + password check
  BA->>AZ: SecurityContext holds AppUser
  AZ->>AZ: fullyAuthenticated + permission rule (+ 2FA)
  AZ->>OF: filter chain continues
  OF->>JR: JAX-RS method
  JR->>SVC: dispatch(command) / logCommandSource(wrapper)
  SVC->>DB: @Transactional handler -> repository
  DB-->>SVC: entity / id
  SVC-->>JR: response DTO
  JR-->>Cl: JSON (exceptions -> @Provider ExceptionMappers)
  TF->>TF: finally ThreadLocalContextUtil.reset()
```

### Filter order

From `SecurityConfig.java:149-179`:

1. `TenantAwareBasicAuthenticationFilter`, before `SecurityContextHolderFilter` (`:151`)
2. `RequestResponseFilter`, after `ExceptionTranslationFilter`
3. `CorrelationHeaderFilter`
4. `FineractInstanceModeApiFilter`
5. Loan and working-capital COB filters and model checkers
6. `IdempotencyStoreFilter` (`:173`)
7. Optional: IP-tracking filter and 2FA filter

---

## 6. Login trace (HTTP Basic mode, the default)

> **Key fact:** there are **no sessions and no JWTs** in this mode. The session policy is `STATELESS` (`SecurityConfig.java:150`).
>
> "Login" checks the credentials and returns user data plus `base64EncodedAuthenticationKey`. That key is just `base64(username:password)` (`AuthenticationApiResource.java:108-109`). The client sends it as `Authorization: Basic …` on every request, and the credentials are checked again each time.

### Step-by-step

| Step | File | Class / method | Lines | What happens |
|---|---|---|---|---|
| 1. Route allowed without auth | `PRV/infrastructure/core/config/SecurityConfig.java` | `filterChain` | 140 | `POST /api/*/authentication` is `permitAll` |
| 1a. Tenant resolution | `SEC/filter/TenantAwareBasicAuthenticationFilter.java` | `doFilterInternal` | 113-122, 129-132 | Reads `Fineract-Platform-TenantId` (or the `tenantIdentifier` query parameter); throws if missing; loads the tenant; stores tenant and business dates in thread-locals |
| 1b. Tenant query | `SEC/service/AuthTenantDetailsServiceJdbc.java` | `loadTenantById` | 47-60 | `@Cacheable("tenantsById")`, `@Retry`; JdbcTemplate on `hikariTenantDataSource`; SQL from `CORE/infrastructure/core/service/tenant/TenantMapper.java:44` |
| 1c. Basic filter | `TenantAwareBasicAuthenticationFilter` | → `super.doFilterInternal` | 153 | The login call has no Basic header, so Spring's filter passes it on |
| 2. Request DTO and checks | `SEC/api/AuthenticationApiResource.java` | `AuthenticateRequest`, `authenticate` | 67-71, 88-94 | Parses the raw body with Gson (`TODO FINERACT-819` at 86); `IllegalArgumentException` if body or a field is null |
| 3. Controller | same | `authenticate` | 85-97 | Builds a `UsernamePasswordAuthenticationToken` and calls `customAuthenticationProvider.authenticate` **directly** |
| 4. Auth provider | `PRV/infrastructure/core/config/SecurityConfig.java` | `authProvider` | 250-256 | `TemporaryPasswordAwareAuthenticationProvider` + password encoder + `PlatformUserDetailsChecker` as post-auth check |
| 5. User lookup | `SEC/service/TenantAwareJpaPlatformUserDetailsService.java` | `loadUserByUsername` | 41-57 | `@Cacheable("usersByUsername")` keyed by tenant + username; read-only transaction; active users only; `UsernameNotFoundException` if none |
| 6. Query | `CORE/useradministration/domain/AppUserRepository.java` | `findByUsernameAndDeletedAndEnabled` | 30-39 | JPQL: `AppUser` join fetch `office`, left join fetch `roles` and their `permissions` |
| 6a. Connection | `CORE/infrastructure/core/service/database/RoutingDataSource.java` → `TomcatJdbcDataSourcePerTenantService.java` | `getConnection` / `retrieveDataSource` | 61-75 / 65-97 | Picks the tenant's pool (`computeIfAbsent` by connection ID) |
| 7. Password check | `PRV/infrastructure/security/service/TemporaryPasswordAwareAuthenticationProvider.java` | `additionalAuthenticationChecks` | 39-58 | `encoder.matches(raw, stored)`; else an unexpired temporary password (`AppUser.java:214-216`); else `BadCredentialsException` |
| 7a. Encoder | `SecurityConfig.java` | `passwordEncoder` | 258-261 | `createDelegatingPasswordEncoder()`; algorithm from the hash's `{id}` prefix. Seeded users use `{SHA-256}{n}…` (`0002_initial_data.xml:1179`) |
| 7b. Post-check | `PRV/infrastructure/security/service/PlatformUserDetailsChecker.java` | `check` | 34-38 | `CredentialsExpiredException` if credentials expired |
| 8. Authorities | `CORE/useradministration/domain/AppUser.java` | `getAuthorities` / `populateGrantedAuthorities` | 301-314 | Each role's permission codes become a `SimpleGrantedAuthority` |
| 9. Response | `AuthenticationApiResource.java` | `authenticate` | 99-147 | Permissions, roles, office, staff, 2FA flag (126-127), base64 key; returns `AuthenticatedUserData` |
| 9a. Forced password reset | same; `SEC/service/SpringSecurityPlatformSecurityContext.java:150-169`; `SEC/exception/PasswordResetRequiredExceptionMapper.java:52-56` | | 129-133 | Throws `PasswordResetRequiredException` → **403** with user data and `shouldRenewPassword=true` |
| 10. Cleanup | `TenantAwareBasicAuthenticationFilter.java` | `finally` | 161-166 | `ThreadLocalContextUtil.reset()`, timing log |

### Tables accessed

- **Tenant store:** `tenants`, `tenant_server_connections`
- **Tenant database:** `m_appuser`, `m_office`, `m_appuser_role`, `m_role`, `m_role_permission`, `m_permission`, plus `m_staff` through `AppUser.staff` (`AppUser.java:107-110`)
- Configuration reads through `ConfigurationDomainService` (password expiry, retry limits)

### Failure handling

| Failure | Result |
|---|---|
| Missing or invalid tenant | **400** (`TenantAwareBasicAuthenticationFilter.java:155-160`) |
| Wrong password | `BadCredentialsException` → **401** (`CORE/infrastructure/core/exceptionmapper/BadCredentialsExceptionMapper.java:47-51`) |
| Unknown user | Hidden as bad credentials by Spring's `DaoAuthenticationProvider` default **[I]** |
| Locked, disabled or expired account | Spring's pre-authentication checks throw `LockedException` and similar **[I]**. No dedicated mapper for `LockedException` was found, so the HTTP status is **[?]** |

### Later authenticated requests

1. The Basic header goes through `BasicAuthenticationFilter` → `authenticationManagerBean` (`SecurityConfig.java:276-281`, a `ProviderManager` around the same provider) → cached `loadUserByUsername` → password check.
2. On success, `onSuccessfulAuthentication` (`TenantAwareBasicAuthenticationFilter.java:170-181`) adds the `X-Notification-Refresh` header.
3. Authorization uses route rules (`ApiAuthorizationRules.configure`, `:339-344`) plus the catch-all `fullyAuthenticated` rule and 2FA (`SecurityConfig.java:132-148`).
4. Legacy write requests also call `currentUser.validateHasPermissionTo` (`CORE/commands/service/PortfolioCommandSourceWritePlatformServiceImpl.java:79`).

### OAuth2 mode

Enabled by `fineract.security.oauth2.enabled` (`AuthorizationServerConfig.java:99`). Spring Authorization Server issues JWTs, and the API validates them as a resource server (`:190-191`). The same `ApiAuthorizationRules` apply (`:180`).

### ⚠ Open question worth testing [?]

Login-retry limiting (`LoginAttemptEventListener.java:48-94`, added in `3c242a88e1`, FINERACT-2004) listens for Spring authentication **events**. However:

- `/authentication` calls the provider directly (`AuthenticationApiResource.java:97`), and a provider does not publish events.
- The `ProviderManager` built manually at `SecurityConfig.java:278` has no `AuthenticationEventPublisher` set anywhere I could find.

The listener's unit test (`LoginAttemptEventListenerTest`) calls it directly, so it would not catch this. An integration test is needed to confirm whether failed logins actually increase `failed_login_attempts`.

---

## 7. A normal API-to-database trace: `POST /api/v1/paymenttypes`

Payment types were chosen because `AGENTS.md` names them as the reference for the typed pipeline.

| Stage | File:lines | What happens |
|---|---|---|
| Filters and authentication | as in §6 | Tenant, Basic authentication |
| **Authorization** | `PRV/infrastructure/core/config/ApiAuthorizationRules.java:151` | Needs `ALL_FUNCTIONS`, `ALL_FUNCTIONS_WRITE` or `CREATE_PAYMENTTYPE`, combined with the base rules (`:342`) |
| Routing | `PT/api/PaymentTypeApiResource.java:52, 77-89` | `createPaymentType(PaymentTypeCreateRequest)` |
| Request DTO and validation | `PT/data/PaymentTypeCreateRequest.java:41-55` | `@NotBlank name`, `@Size`, `@PositiveOrZero`, `@NotNull isSystemDefined` |
| Command | `PT/command/PaymentTypeCreateCommand.java:28-38` | Entity `PAYMENTTYPE`, action `CREATE` |
| Dispatch | `fineract-command/.../implementation/SynchronousCommandDispatcher.java:45-76` | Before hooks (54) → handler (60) → after hooks (65); on error: error hooks and rethrow (68-73) |
| Handler lookup | `fineract-command/.../implementation/DefaultCommandHandlerManager.java:53-66` | First handler whose `matches(command)` is true; startup rejects duplicate handlers per request type (68-91) |
| **Transaction begins and ends** | `PT/handler/PaymentTypeCreateCommandHandler.java:39-44` | `@Retry("commandPaymentTypeCreate")` + `@Transactional` on `handle`; commits when `handle` returns |
| Service | `PT/service/PaymentTypeWriteServiceImpl.java:46-54` | `@CacheEvict("payment_types")`; MapStruct mapping (`PT/mapper/PaymentTypeCreateRequestMapper.java:30-32`); `repository.saveAndFlush`; returns `PaymentTypeCreateResponse{resourceId}` |
| Domain | `PT/domain/PaymentType.java:32-36` | `@Entity @Table("m_payment_type")` |
| Repository | `PT/domain/PaymentTypeRepository.java:25` | `JpaRepository`; EclipseLink issues the INSERT through `RoutingDataSource` |
| Response | `PT/data/PaymentTypeCreateResponse.java:37` | Returned by the resource (`:88`), serialized by Jersey |
| **Exceptions** | `CORE/infrastructure/core/exceptionmapper/*` | Registered through `JerseyConfig.java:60`; e.g. `PlatformDataIntegrityExceptionMapper`, `JakartaValidationExceptionMapper` |

### Command hooks

These run around the handler, inside the dispatcher. **[I]** They run outside the handler's transaction.

- `fineract-command/.../hook/` — `TimestampCommandHook`, `UsernameCommandHook`, `ServletHeadersCommandHook`
- `fineract-command-audit/.../hook/` — audit before/after/error
- `fineract-command-idempotency/.../hook/` — idempotency checks
- `CORE/infrastructure/hooks/command/` — `WebhookCommandHookAfter`, `WebhookCommandHookError`

### Validation trigger [?]

- The constraints exist on the DTO.
- Jersey's `ValidationFeature` is registered (`JerseyConfig.java:49`).
- `PaymentTypeWriteServiceImpl.createPaymentType` has `@Valid` on its parameter (`:48`).
- **But** the resource parameter has no `@Valid` (`PaymentTypeApiResource.java:81`), and there is no `@Validated` on the service or its interface.

Where validation actually fires could not be confirmed. Test with a blank `name` before relying on it.

### Legacy pipeline, for contrast

1. The resource builds a `CommandWrapper` and calls `PortfolioCommandSourceWritePlatformServiceImpl.logCommandSource` (`CORE/commands/service/PortfolioCommandSourceWritePlatformServiceImpl.java:61-95`):
   - checks the permission (79)
   - checks maker-checker (80-83)
   - builds a `JsonCommand` (89)
2. `SynchronousCommandProcessingService.executeCommand` (`:107-110`) runs `executeCommandAttempt` (`:121-165`), which resolves the idempotency key and saves a row in `m_portfolio_command_source` (`:153`).
3. `executeCommandInTransaction` (`:167+`) runs the handler.

---

## 8. Database architecture

### Two database levels

| Level | Database | Contents | Pool |
|---|---|---|---|
| Tenant store | `fineract_tenants` | `tenants`, `tenant_server_connections` | Hikari, `spring.datasource.hikari.*` (`application.properties:526-554`): max 10, `READ_COMMITTED` |
| Per tenant | e.g. `fineract_default` | All business tables | Created by `TomcatJdbcDataSourcePerTenantService` (`:65-97`), eagerly on `ContextRefreshedEvent` (`:100-105`) |

- The "Tomcat" name is historical. `HikariDataSourceFactory` is in the same package; **[?]** the factory was not opened to confirm the per-tenant pool type.
- **Routing:** `RoutingDataSource` is the `@Primary` `"dataSource"` (`RoutingDataSource.java:46-75`). It picks a pool from the thread-local tenant (`RoutingDataSourceServiceFactory.java:38-45`).

### ORM and data access

- EclipseLink with static weaving and the shared cache turned off (`JPAConfig.java:95-100`; see `STATIC_WEAVING.md`).
- Spring Data repositories in `**.domain` and `**.repository` (`JPAConfig.java:65-68`).
- Reads often use JdbcTemplate with RowMappers (the `*ReadPlatformServiceImpl` classes).
- Code is being moved to QueryDSL (61 commits since June 2026, e.g. "Type safe query: [SQL 088]…").

### Transactions

- `@EnableTransactionManagement`
- `ExtendedJpaTransactionManager` (`JpaTransactionConfig.java:41-44`)
- JDBC transaction manager (`JdbcTransactionConfig.java:40`)
- `spring.jpa.open-in-view=false` (`application.properties:555`)

### Migrations

Liquibase changelogs live in `fineract-provider/src/main/resources/db/changelog/`:

- `db.changelog-master.xml`
- `tenant-store/`
- `tenant/changelog-tenant.xml`
- ~300 files in `tenant/parts/*.xml`

How they run:

1. `TenantDatabaseUpgradeService.afterPropertiesSet` (`:80`) runs `upgradeTenantStore` (`:104`), then `upgradeIndividualTenants` (`:138`).
2. The entity manager factory waits for them through `@DependsOn("tenantDatabaseUpgradeService")` (`JPAConfig.java:86`).
3. Migrations are skipped when the instance is not write-enabled (`:82-85`).

> Read the `fineract-database` skill before adding a changelog.

### ER diagram

```mermaid
erDiagram
  m_office ||--o{ m_office : parent_id
  m_office ||--o{ m_staff : office_id
  m_office ||--o{ m_appuser : office_id
  m_staff |o--o{ m_appuser : staff_id
  m_appuser }o--o{ m_role : m_appuser_role
  m_role }o--o{ m_permission : m_role_permission
  m_office ||--o{ m_client : office_id
  m_staff |o--o{ m_client : staff_id
  m_client }o--o{ m_group : m_group_client
  m_client ||--o{ m_loan : client_id
  m_group |o--o{ m_loan : group_id
  m_product_loan ||--o{ m_loan : product_id
  m_staff |o--o{ m_loan : loan_officer_id
  m_loan ||--o{ m_loan_repayment_schedule : loan_id
  m_loan ||--o{ m_loan_transaction : loan_id
  m_loan ||--o{ m_loan_charge : loan_id
  m_charge ||--o{ m_loan_charge : charge_id
  m_product_loan }o--o{ m_charge : m_product_loan_charge
  m_client ||--o{ m_savings_account : client_id
  acc_gl_account ||--o{ acc_gl_journal_entry : account_id
  m_office ||--o{ acc_gl_journal_entry : office_id
  m_appuser ||--o{ m_portfolio_command_source : maker_id
```

Relationships come from the `@JoinColumn` / `@JoinTable` mappings in `Office`, `Staff`, `AppUser`, `Role`, `Client`, `Loan`, `LoanProduct`, `LoanRepaymentScheduleInstallment`, `LoanTransaction`, `LoanCharge`, `Charge`, `SavingsAccount`, `JournalEntry`, `GLAccount` and `CommandSource`.

---

## 9. Git history and architectural decisions

- **12,951 commits.** The first is `32bfd8681e` (2012-04-20, Keith Woodlock, "initial commit").
- Package paths `mifosng-provider/…/org/mifosplatform` appear in blame output **[V]**, confirming the code descends from Mifos X.

| Decision | Confirmed evidence | Interpretation |
|---|---|---|
| Database per tenant, tenant resolved in the Basic auth filter | `15f0fc4677` (2012-07-13, Woodlock): "support schema per tenant multi-tenancy. basic auth security filter is extended to detect tenant-id header…" | Explains why tenant lookup lives in the authentication filter |
| Commands logged before processing; maker-checker | `edae10ed4b` (2012-11-29), MIFOSX-97: "…When maker checker is enabled no changes are persisted through until a checker approves them." `892afd409d` (2012-12-12) created `SynchronousCommandProcessingService` (**180** commits since) | Core of the legacy pipeline: audit trail + four-eyes approval |
| Embedded Spring Boot launcher | `4b0658a685` (2014-09-22, Michael Vorburger), MIFOSX-1552: "Spring Boot + MariaDB4j" | Run from the IDE instead of deploying a WAR (the class Javadoc says the same) |
| Credentials in body, not URL | `AuthenticationApiResource.java:90, 93` refer to FINERACT-726 | **[I]** Moved for security; ticket not read |
| XML Spring config → Java config | `2b57bf379e` (2021-11-18, Petri Tuomola), FINERACT-1433. Blame: `authProvider` and `passwordEncoder` date from here | `TenantAwareJpaPlatformUserDetailsService.java:33` still mentions "securityContext.xml" — a stale leftover |
| Delegating password encoder | First appears in `1fbe75281c` (2019-10-11), FINERACT-724 (Spring Security upgrade) | Lets legacy `{SHA-256}` hashes coexist with newer ones |
| Flyway → Liquibase | `45bed0a05a` (2022-02-09, Arnold Galovics), FINERACT-1498; ~30k lines added | No reason given in the message |
| Hibernate → EclipseLink | `d5c611564f` (2022-03-03), FINERACT-849; `JPAConfig` created then | Reason not in the commit; JIRA would have it |
| Liquibase-only mode | `6c86e15eb7` (2023-02-15): "for scaled environments" | |
| New typed command infrastructure | `8d83b5547c` (2025-01-16, Aleksandar Vidakovic), FINERACT-2169; hooks `7d7371a585` (2026-03-05); hooks get `CommandContext` `891437b029` (2026-11-12) | Reasons in `fineract-command/README.md`, `REFACTORING.md`, FSIP-5 |
| Payment types on the typed pipeline | `3a842ecb9a` (2026-02-18), FINERACT-2243 (#5506), 69 files | Became the reference implementation |
| Security split into its own module | `356dd07ca0` (2026-01-27), FINERACT-1932 | |
| Forced password reset at login | `ca3e980543` (2026-01-27), FINERACT-2003; blame on `AuthenticationApiResource.java:126-133`, `SecurityConfig.java:254` | |
| Temporary passwords | `455033f4d1` (2026-04-09), FINERACT-2006 | |
| Login retry limits | `3c242a88e1` (2026-02-04), FINERACT-2004 | See the open question in §6 |
| Route rules moved out of `SecurityConfig` | `7580ac3713` (2026-11-14), `2e0593352e` (2026-11-15), FINERACT-2968: rules shared by Basic, OAuth2 and OIDC chains; paths normalized like JAX-RS; `ApiAuthorizationCoverageTest` checks every route has a rule | Security hardening |
| Payload removed from auth error messages | `dab9d6e4e7` (2026-09-23), FINERACT-2684 | Avoid leaking credentials |
| Self-service removed | `5364ddbe12` (2026-02-15), FINERACT-2480: "Remove insecure self-service feature" | |

### Caveats

- Many commit messages are just a JIRA title. The real motivation usually lives in the FINERACT JIRA ticket, which was not accessed.
- `git log --follow` on `SynchronousCommandDispatcher.java` points to `99470c0cf8` (2023, an events commit). **[I]** Probably a rename-detection artefact, since the command module was created in `8d83b5547c`.

---

## 10. Testing guide

### Test types

| Type | Where | Notes |
|---|---|---|
| Unit | Each module's `src/test` | JUnit 5 + Mockito. Not retried on failure |
| Cucumber (in provider) | `fineract-provider/src/test` | 17 `.feature` files (e.g. `CommandServiceStepDefinitions`) |
| Integration / API | `integration-tests/` | 678 Java files, Feign and RestAssured clients. **Needs a live server** |
| E2E | `fineract-e2e-tests-runner` | 208 Cucumber features. **Needs a live server** |
| Auth modes | `twofactor-tests/`, `oauth2-tests/`, `oauth2-twofactor-tests/` | Server must run in the matching auth mode |
| Fixtures | `fineract-command-test` (`CommandBaseTest`, `sample/`), `fineract-testcontainers-support`, Feign test bases (`FeignLoanTestBase`, `FeignSavingsTestBase`) | |

Only the integration, 2FA and OAuth2 suites are retried automatically.

### Commands

**All unit tests** (~1,500 tests, ~5 minutes per CONTRIBUTING.md):

```bash
./gradlew test -x :twofactor-tests:test -x :oauth2-tests:test -x :integration-tests:test -x :fineract-e2e-tests-runner:test
```

**One unit test:**

```bash
./gradlew :fineract-provider:test --tests LoginAttemptEventListenerTest
```

**Integration tests:**

```bash
./gradlew :fineract-provider:jibDockerBuild -Djib.to.image=fineract -x test -x cucumber
docker compose -f docker-compose-postgresql-test.yml up -d
./gradlew :integration-tests:waitForFineract
./gradlew :integration-tests:test --tests ClientLoanIntegrationTest
```

**E2E tests** (first run needs `INITIALIZATION_ENABLED=true`):

```bash
cd fineract-e2e-tests-runner
../gradlew cucumber -Pcucumber.features="src/test/resources/features/Loan.feature"
```

### Read these before changing core behaviour

- `ApiAuthorizationCoverageTest`
- `SynchronousCommandProcessingServiceTest`
- `PortfolioCommandSourceWritePlatformServiceImplTest`
- `PaymentTypeIdempotencyIntegrationTest`
- `LoginAttemptEventListenerTest`
- `TenantDataSourceFactoryTest`
- `InlineLoanCOBExecutorServiceImplTest`
- `LoanCOBApiFilterTest`

---

## 11. Local development

1. **Create the databases** (or use a `docker-compose-postgresql.yml` stack):

   ```bash
   ./gradlew createPGDB -PdbName=fineract_tenants
   ./gradlew createPGDB -PdbName=fineract_default
   ```

2. **Start the app** with `./gradlew bootRun` or `./gradlew devRun`, or run `ServerApplication` from the IDE.

3. **Defaults** (`application.properties:503-507, 63`):

   | Setting | Value |
   |---|---|
   | Protocol / port | HTTPS on `8443` |
   | Context path | `/fineract-provider` |
   | Tenant | `default` |
   | Seeded user | `mifos` (`0002_initial_data.xml`); password usually given as `password` — not confirmed from the hash |

4. **Try it:**

   ```
   POST https://localhost:8443/fineract-provider/api/v1/authentication
   Fineract-Platform-TenantId: default
   ```

---

## 12. Contribution roadmap

### Process

- Fork, branch from `develop`, open a PR.
- **PR title** must match `^FINERACT-[0-9]+: ` (`.github/workflows/pr-title-check.yml:23`), followed by an imperative verb. Example: `FINERACT-821: Add enforced HideUtilityClassConstructor checkstyle`.
- Fill in the checklist in `.github/pull_request_template.md`:
  - green build
  - tests added or updated
  - Swagger and `apiLive.htm` updated for API changes
  - no "code dumps"
- **AI disclosure:** add an `Assisted-By: TOOL-MODEL-VERSION` commit trailer when AI tools are used (CONTRIBUTING.md).

### Formatting and checks

- `./gradlew spotlessApply` / `./gradlew spotlessCheck`
- Checkstyle: `config/checkstyle/checkstyle.xml`
- CI also checks Liquibase DDL/DML safety, changelog registration, and API backward compatibility.

### Architecture rule (`AGENTS.md`)

In features already on `CommandDispatcher`, don't add legacy handlers.

### Five good starter areas

Based on how active each area has been since June 2026:

1. **Move a feature to the typed command pipeline.** 112 related commits; 419 legacy handlers remain. Copy the payment types package exactly; `fineract-command/REFACTORING.md` is the guide.
2. **Replace hand-written JDBC SQL with QueryDSL.** 61 commits, small tickets such as "[SQL 088]…". Each is a single read query, so the scope is easy to contain.
3. **Code-health cleanups.** Error Prone and Javadoc work such as FINERACT-3104, -3112, -3113. Low risk, and a good way to learn the build.
4. **Jakarta Validation on typed request DTOs.** This also covers the open question in §7 about where `@Valid` is enforced.
5. **Authorization and security tests.** Add `ApiAuthorizationRules` coverage for new routes. A good first ticket: an integration test for whether `/authentication` failures really increase the login-retry counter (§6).
