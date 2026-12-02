# mono

Monorepo for a full-stack web platform. The backend follows hexagonal architecture (ports and adapters). The frontend is a Next.js app. End-to-end tests live in their own Playwright app. Local infrastructure runs in Docker.

The repository is a scaffold. NestJS, Next.js, and Playwright are not initialized yet. Shared packages are empty. The runnable piece today is Docker Compose.

The technical roadmap is in [`ai/plan.md`](ai/plan.md).

## Stack

| Area | Choice |
| --- | --- |
| Workspace | pnpm workspaces (`pnpm@9.15.0`) |
| Backend | NestJS, TypeScript, hexagonal modules |
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS |
| Database | PostgreSQL 16 |
| Messaging | RabbitMQ 3 (management UI) |
| Tests | Jest or Vitest, Testcontainers, Vitest + React Testing Library + MSW, Playwright |

## Layout

```text
apps/
  backend/          NestJS API. First module: pages (domain, application, infrastructure)
  frontend/         Next.js app (App Router, Tailwind, feature folders)
  e2e/              Playwright (components, pages, integration, shared, utils)
packages/
  shared-types/     Shared contracts (placeholder)
  eslint-config/    Shared lint config (placeholder)
docker/
  docker-compose.yml       Local Postgres and RabbitMQ
  docker-compose.test.yml  Same services, database app_test, no published ports
```

Backend modules keep business rules in `domain/` and `application/`. HTTP, persistence, and messaging stay in `infrastructure/`.

## Prerequisites

- [pnpm](https://pnpm.io) 9.15
- Docker

## Local infrastructure

From the repository root:

```bash
docker compose -f docker/docker-compose.yml up -d
```

| Service | URL / port | Credentials |
| --- | --- | --- |
| PostgreSQL | `localhost:5432` | user `app`, password `app`, database `app` |
| RabbitMQ | `localhost:5672` | guest / guest (image default) |
| RabbitMQ management | http://localhost:15672 | guest / guest |

Stop it with:

```bash
docker compose -f docker/docker-compose.yml down
```

The test compose file starts the same images with database `app_test` and does not publish host ports. Use it when integration or E2E runs should stay off the development ports:

```bash
docker compose -f docker/docker-compose.test.yml up -d
```

## Status

- Workspace file and root `package.json` exist. There are no app scripts yet.
- `apps/backend` has the `pages` module folders and an empty `pages.module.ts`.
- `apps/frontend` has a root layout, Tailwind, and PostCSS config. There is no `package.json` or Next.js app entry.
- `apps/e2e` and `packages/*` are directories only.
