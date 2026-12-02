# ms-user

User identity, authentication, profiles, badges and leaderboard service of the Volontariapp platform, exposed over gRPC.

## Overview

- Owns the user accounts in a dedicated PostgreSQL database (`ms_user`): sign-up, login, token refresh, profile updates, account deletion, badges, impact score and leaderboard.
- Headless service: it only exposes gRPC endpoints (contracts from `proto-registry`, consumed through `@volontariapp/contracts` and `@volontariapp/contracts-nest`). Clients reach it through the `api-gateway`, which forwards a signed internal token checked by `@volontariapp/auth`.
- Business logic, entities and repositories live in the shared package `@volontariapp/domain-user` (in `npm-packages`). This repository holds the NestJS wiring, gRPC controllers, DTOs and migrations.
- Calls `ms-social` over gRPC to resolve follows, followers, event participants and post likers into user profiles, and `ms-storage` (through `@volontariapp/storage-client`) for avatar files.
- Publishes domain events through the transactional outbox (`event_queue` table), relayed to Redis Streams by `outbox-runners`.

## gRPC API

| Service | Methods |
| :--- | :--- |
| User (commands) | `SignUp`, `Login`, `RefreshToken`, `UpdateUser`, `DeleteUser`, `AddBadgeToUser`, `RemoveBadgeFromUser`, `IncrementImpactScore`, `AdminUpdateUser`, `AdminDeleteUser` |
| User (queries) | `GetUser`, `GetUsersByIds`, `ListUsers`, `GetPublicUser`, `AdminGetUser`, `GetMyFollowsProfiles`, `GetMyFollowersProfiles`, `GetEventParticipantsProfiles`, `GetPostLikersProfiles`, `GetLeaderboard`, `GetMyRank` |
| Badge | `CreateBadge`, `UpdateBadge`, `DeleteBadge`, `GetBadge`, `GetBadgeBySlug`, `ListBadges`, `GetMyBadgeProgress` |

Controllers live in `src/modules/user/controllers/` (split into `command/` and `queries/`).

When a write operation fails for a reason other than a client error (400, 404, 409), `BaseCommandController.withFallback` stores a fallback job in `jobs_outbox` (queue `UserQueue.FALLBACK_USER`) and answers with `FALLBACK_ACTIVATED`.

## Events

| Event | Produced by |
| :--- | :--- |
| `user.created` | PostgreSQL trigger on the users table (`src/migrations/domain/1792400000000-RefreshUserCreatedTrigger.ts`) |
| `user.deleted` | `@volontariapp/domain-user` when an account deletion is requested; fanned out to the social, post, event, storage and ranking post-processors and to `ws-service` |
| `user.avatar_replaced` | `@volontariapp/domain-user` when the avatar changes |

## Getting started

### Prerequisites

- Node.js 24 (the version used by the `Dockerfile`)
- Yarn 4 (`corepack enable`)
- A PostgreSQL instance; the shared local stack (PostgreSQL, Redis, and more) is provided by [`ci-tools`](https://github.com/Volontariapp/ci-tools)
- The key files referenced by the `auth` configuration (`certs/` by default)

### Install and run

```bash
yarn install

# Run the database migrations against the local database
yarn migration:run:local

# Start with hot reload (NODE_ENV=local, or start:dev for NODE_ENV=development)
yarn start:local
```

The process serves gRPC on `microServices.msUserUrl` (default `localhost:5001`) and an HTTP server on `port` (default `3001`) for the health endpoint and Swagger UI (`/api`).

### Tests and lint

```bash
yarn test        # unit tests (*.spec.ts under src/)
yarn test:cov    # with coverage
yarn lint
```

End-to-end tests run in CI through the shared `ci-tools` E2E orchestrator, not from this repository.

### Migrations

```bash
yarn migration:generate                # generate a migration from entity changes
yarn migration:run:<local|dev|test|prod>
yarn migration:revert:<local|dev|test|prod>
```

Migrations are split into `src/migrations/common/` (outbox, `event_queue`, `job_audit`, shared across services) and `src/migrations/domain/` (users, badges, badge progress, impact score credits, deletion status, avatar).

## Configuration

Configuration is loaded by `@volontariapp/config` from `config/*.config.json` (selected by `NODE_ENV`) and validated against `CustomConfig` (`src/config/base-config.ts`). Environment variables override values through `config/custom-env-vars.json`:

| Variable | Config key | Purpose |
| :--- | :--- | :--- |
| `PORT` | `port` | HTTP port (health, Swagger) |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_MAX_POOL_SIZE`, `DB_SSL` | `db.*` | PostgreSQL connection |
| `LOGGER_LEVEL`, `LOGGER_FORMAT` | `logger.*` | Logging |
| `AUTH_INTERNAL_PUBLIC_KEY_PATH` | `auth.internalPublicKeyPath` | Verifies the internal token minted by the gateway |
| `AUTH_ACCESS_TOKEN_PRIVATE_KEY_PATH`, `AUTH_REFRESH_TOKEN_PRIVATE_KEY_PATH`, `AUTH_REFRESH_TOKEN_PUBLIC_KEY_PATH` | `auth.*` | Signing and verifying access and refresh tokens |
| `AUTH_ACCESS_TOKEN_EXPIRES_IN`, `AUTH_REFRESH_TOKEN_EXPIRES_IN` | `auth.*` | Token lifetimes (defaults `15m` and `7d`) |
| `MS_USER_URL`, `MS_POST_URL`, `MS_EVENT_URL`, `MS_SOCIAL_URL`, `MS_WS_URL`, `MS_STORAGE_URL` | `microServices.*` | gRPC addresses (own listen address and peers) |
| `EMAIL_ENCRYPTION_SECRET` | `emailEncryptionSecret` | Key used to encrypt email addresses at rest |

## Project structure

```text
src/
├── main.ts                 # Bootstrap: config, logger, Swagger, gRPC microservice
├── app.module.ts           # Auth, health check, validation pipe, exception filter
├── config/                 # CustomConfig, AppConfigService, TypeORM data source
├── grpc/                   # gRPC client registrations
├── migrations/
│   ├── common/             # Outbox and job audit tables, shared across services
│   └── domain/             # User domain schema
├── providers/database/     # TypeORM module
└── modules/user/           # Controllers, DTOs, transformers, gRPC clients, services
```

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the split between this service and `@volontariapp/domain-user`.

## CI/CD

`.github/workflows/ci.yml` calls the reusable workflows of `ci-tools`: lint, tests and build, Docker image build and push, the E2E orchestrator, an E2E matrix check, and on `main` an update of the submodule in the `deploy` repository (GitOps with ArgoCD).

## Related repositories

- [api-gateway](https://github.com/Volontariapp/api-gateway): REST entry point that calls this service
- [npm-packages](https://github.com/Volontariapp/npm-packages): `@volontariapp/domain-user` and the shared packages
- [proto-registry](https://github.com/Volontariapp/proto-registry): gRPC contracts
- [ms-social](https://github.com/Volontariapp/ms-social), [ms-storage](https://github.com/Volontariapp/ms-storage): services called by `ms-user`
- [outbox-runners](https://github.com/Volontariapp/outbox-runners), [post-processors-runner](https://github.com/Volontariapp/post-processors-runner): event relay and consumers
- [ci-tools](https://github.com/Volontariapp/ci-tools), [deploy](https://github.com/Volontariapp/deploy)
- Organization: https://github.com/Volontariapp
