# Project Master Plan: Scalable Full-Stack Web Platform

This document serves as a foundational guide and technical roadmap for building a modern software ecosystem utilizing **Hexagonal Architecture**, **TDD (Test-Driven Development)**, **asynchronous messaging**, and a **comprehensive testing strategy** (Unit, Integration, Component, and E2E).

---

## 1. Proposed Tech Stack

* **Repository Management:** Monorepo (using **Turborepo** or **Nx**) or a structured Multi-repo. *(Recommended: Monorepo with `pnpm workspaces` to share types/DTOs across Frontend, Backend, and E2E).*
* **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, TanStack Query (React Query) or Zustand.
* **Backend:** NestJS, TypeScript, Hexagonal Architecture (Ports & Adapters).
* **Database:**
  * *Relational Option (Recommended for integrity and transactions):* PostgreSQL with Prisma or TypeORM.
  * *NoSQL Option:* MongoDB with Mongoose.
* **Messaging / Event-Driven:** RabbitMQ (ideal for local environments with Docker) or AWS SQS (simulatable locally with LocalStack).
* **Infrastructure & Containers:** Docker and Docker Compose (to orchestrate DB, Message Broker, Backend, and Frontend).
* **Testing Strategy:**
  * **Backend:** Jest / Vitest (Unit & Integration) + Testcontainers (for real integration tests with DB and RabbitMQ).
  * **Frontend:** Vitest + React Testing Library (Unit & Component) + MSW (Mock Service Worker for integration).
  * **E2E:** Playwright (full flow testing in a real browser).

---

## 2. Project Structure (Monorepo)

```text
my-project/
├── apps/
│   ├── backend/                 # NestJS API (Hexagonal Architecture)
│   ├── frontend/                # Next.js Web Application
│   └── e2e/                     # Dedicated Playwright project for E2E
│       ├── components/          # Component-level Playwright specs
│       ├── pages/               # Page Object Model + page specs
│       ├── integration/         # Multi-step flow / integration specs
│       ├── shared/              # Fixtures, test data, and shared setup
│       └── utils/               # Helpers (auth, waits, selectors, env)
├── packages/
│   ├── shared-types/            # Shared interfaces, DTOs, and contracts
│   └── eslint-config/           # Shared linting rules and best practices
├── docker/
│   ├── docker-compose.yml       # Development environment (DB, RabbitMQ, Redis, etc.)
│   └── docker-compose.test.yml  # Isolated environment to run E2E tests in CI/CD
├── package.json
└── pnpm-workspace.yaml
```

---

## 3. Backend Architecture Design (NestJS + Hexagonal)

The goal is to isolate business logic (Domain) from frameworks, databases, and external systems.

### Folder Structure Inside `apps/backend/src/modules/<domain>/`

```text
<domain>/                        # e.g., pages, users, orders
├── domain/                      # CORE (No external dependencies or Nest decorators)
│   ├── entities/                # Business entities and Value Objects
│   ├── repositories/            # Outbound ports (Interfaces for persistence)
│   ├── events/                  # Domain events (e.g., PageCreatedEvent)
│   └── exceptions/              # Domain-specific errors
├── application/                 # USE CASES
│   ├── use-cases/               # Application logic (e.g., CreatePageUseCase)
│   ├── ports/                   # Inbound/Outbound ports (e.g., EventPublisherPort)
│   └── dtos/                    # Internal Data Transfer Objects
└── infrastructure/              # ADAPTERS (Technical details)
    ├── controllers/             # HTTP inbound adapters (REST / GraphQL)
    ├── persistence/             # Repository implementations (Prisma/TypeORM/Mongoose)
    ├── messaging/               # RabbitMQ / SQS Producers and Consumers
    └── <domain>.module.ts       # Dependency injection (NestJS wiring)
```

### Event Flow (RabbitMQ / SQS)

1. The user creates or updates a page from the Frontend.
2. The `CreatePageUseCase` saves the entity to the DB via the `PageRepository` port.
3. The use case publishes an event (`PagePublishedEvent`) through `EventPublisherPort`.
4. The RabbitMQ/SQS adapter dispatches the message to a queue.
5. A *Worker/Consumer* listens to the queue to execute asynchronous tasks (e.g., cache invalidation, search indexing, sending notifications, or generating metrics).

---

## 4. Frontend Architecture Design (Next.js)

Feature-oriented organization (*Feature-Sliced* or modular) to facilitate component and integration testing.

Styling uses **Tailwind CSS** (no separate component CSS framework). Global styles live in `src/app/globals.css` and are loaded by the App Router layout.

```text
apps/frontend/
├── postcss.config.mjs           # Tailwind PostCSS plugin
├── tailwind.config.ts           # Content paths and theme extensions
└── src/
    ├── app/                     # Next.js routes and Pages (App Router)
    │   ├── globals.css          # @import "tailwindcss"
    │   └── layout.tsx           # Root layout; imports globals.css
    ├── features/                # Functional modules (e.g., auth, page-builder, dashboard)
    │   └── <feature>/
    │       ├── components/      # Specific UI components + their .test.tsx files
    │       ├── hooks/           # Custom hooks (state logic and API calls)
    │       ├── services/        # HTTP clients pointing to the backend
    │       └── types/           # Local types
    ├── shared/
    │   ├── ui/                  # Design System / Atomic components (Button, Input, Modal)
    │   └── lib/                 # Configurations (Axios/Fetch wrapper, utils)
    └── tests/                   # Vitest, RTL, and MSW handlers setup
```

---

## 5. Testing Strategy & TDD

Development will follow the **Red -> Green -> Refactor** cycle before implementing final logic.

### A. Backend (`apps/backend`)

1. **Unit Tests (Domain and Use Cases):**
   * Entities and `UseCases` are tested in complete isolation.
   * Repositories and the message broker are replaced with *Mocks* or *In-Memory Repositories*.
   * *Goal:* Millisecond execution, 100% coverage on business rules.
2. **Integration Tests (Infrastructure):**
   * Real adapters are tested (HTTP Controllers + Database + RabbitMQ).
   * Use of **Testcontainers** to spin up real, ephemeral instances of PostgreSQL/MongoDB and RabbitMQ during test execution.

### B. Frontend (`apps/frontend`)

1. **Unit Tests:**
   * Tests for pure functions, formatters, validators, and *custom hooks*.
2. **Component Tests (Vitest + React Testing Library):**
   * Isolated rendering of UI components (`shared/ui` and `features/*/components`).
   * Verification of accessibility (ARIA roles), visual states, and user events (clicks, inputs).
3. **Page / Integration Tests (Vitest + RTL + MSW):**
   * Rendering of a complete page or multi-step flow.
   * Use of **MSW (Mock Service Worker)** to intercept network requests and simulate successful responses or backend errors without needing to spin up NestJS.

### C. E2E Project (`apps/e2e` with Playwright)

E2E tests run with **Playwright** as a dedicated app that drives the real browser against the stack deployed in Docker.

```text
apps/e2e/
├── components/                  # Isolated UI pieces exercised in the browser
├── pages/                       # Page Objects and page-level specs
├── integration/                 # Cross-page flows (login → create → publish)
├── shared/                      # Fixtures, seed data, and Playwright config helpers
└── utils/                       # Auth helpers, custom waits, env, and selectors
```

* **Page Object Model (POM):** Selectors and actions for each view live in `pages/` and are reused by `integration/` specs.
* **Component specs:** `components/` covers reusable UI (design system and feature widgets) in a real browser, separate from Vitest + RTL.
* **Integration specs:** `integration/` covers critical user journeys end to end.
* **Shared and utils:** `shared/` holds fixtures and test data; `utils/` holds auth, waits, and environment helpers so specs stay thin.
* **Critical flows:** Registration/Login, page creation, public viewing, and verifying that asynchronous events processed the data properly.

---

## 6. Implementation Roadmap

### Phase 1: Foundations & Infrastructure
* [ ] Initialize the Monorepo with `pnpm` and configure TypeScript, ESLint, and Prettier.
* [ ] Create `docker-compose.yml` with the Database (Postgres or Mongo) and RabbitMQ (with Management UI).
* [ ] Set up the `shared-types` package.

### Phase 2: Backend Core (TDD + Hexagonal)
* [ ] Initialize the NestJS project in `apps/backend`.
* [ ] Apply TDD to create the first domain entity (e.g., `Page`) and its use case (`CreatePageUseCase`) using an in-memory repository.
* [ ] Implement the Database adapter and write integration tests.
* [ ] Configure the RabbitMQ/SQS module to publish and consume domain events.
* [ ] Expose REST endpoints via Controllers and document with Swagger/OpenAPI.

### Phase 3: Frontend (TDD + Component/Integration Testing)
* [ ] Initialize Next.js in `apps/frontend` and configure Vitest, React Testing Library, and MSW.
* [ ] Develop base UI components along with their respective *Component Tests*.
* [ ] Build the main pages connected to the Backend.
* [ ] Write *Page Integration Tests* mocking API responses with MSW (success, loading, and error states).

### Phase 4: End-to-End Testing (Playwright)
* [ ] Configure Playwright in `apps/e2e` with `components/`, `pages/`, `integration/`, `shared/`, and `utils/`.
* [ ] Structure *Page Objects* under `pages/` for the primary views.
* [ ] Add component specs, integration flows, shared fixtures, and utils (auth, waits, env).
* [ ] Implement the E2E test suite against the environment spun up via Docker Compose.

### Phase 5: Automation (CI/CD)
* [ ] Create a pipeline (GitHub Actions / GitLab CI) that runs on every Pull Request:
  1. Linter and type-checking (`tsc`).
  2. Unit & Integration Tests (Backend and Frontend).
  3. Container startup and execution of the Playwright E2E suite.