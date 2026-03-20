# Project Architecture — IA Web NELP Library

## Overview
This repository hosts a monorepo for IA Web NELP applications and shared packages. It organizes multiple apps and shared packages to promote reuse, consistent patterns, and faster delivery across teams.

## High-level structure
- `app-code/` — primary workspace containing apps and packages.
  - `apps/` — application-specific projects (each app has `api`, `web`, `business-logic`, etc.).
  - `packages/` — shared libraries and utilities used by multiple apps (front-end, back-end, test utils).
  - tooling files: `pnpm-workspace.yaml`, `package.json`, `tsconfig.*` for consistent build and lint rules.

## Key architectural principles
- Monorepo with workspace-aware package manager (`pnpm`) to enable local development, cross-package linking, and atomic refactors.
- Clear separation between `apps/` (product code) and `packages/` (shared code) to maximize reuse.
- Centralized TypeScript configs and build tooling to enforce consistent transpilation targets and linting rules.
- Small, focused packages (single responsibility) to make upgrades and testing straightforward.

## Package types
This monorepo uses several package categories to keep concerns separated and promote reuse:

- **Front-end packages**: UI components, design system tokens, shared styles, and client-side utilities. Examples: `ui-components`, `ui-theme`, `frontend-utils`.
- **Back-end packages**: API utilities, database access layers, domain services, and integration adapters. Examples: `api-utils`, `db-client`, `auth-service`.
- **Shared / Cross-cutting packages**: Type definitions, constants, date/number formatters, feature-flag helpers, and logging. Examples: `types`, `constants`, `shared-utils`.
- **Integration clients / adapters**: Encapsulate outbound HTTP/gRPC clients and connectors to external services so apps can swap implementations easily.
- **Test utilities**: Test runners, mocks, fixtures, and helpers for unit/e2e tests (example: `test-utils`).
- **Tooling and infra scripts**: CI helpers, release scripts, and build tooling helpers that run across the workspace.

## Code structure diagram
Below is a high-level diagram showing the repo layout and how apps and packages relate. Paste this into a Markdown viewer that supports Mermaid to render the diagram.

```mermaid
graph TD
  repo["ia-web-nelp-lib (repo)"]
  subgraph AC [app-code]
    apps["apps/"]
    pkgs["packages/"]
  end

  repo --> AC
  AC --> apps
  AC --> pkgs

  subgraph APPS [Applications]
    a1["ia-nelp-web-gco-red/"]
    a2["ia-nelp-web-labelling/"]
    a3["ia-web-nelp-owl/"]
  end

  apps --> a1
  apps --> a2
  apps --> a3

  subgraph A1SUB [ia-nelp-web-gco-red]
    a1_api["api/"]
    a1_web["web/"]
    a1_bl["business-logic/"]
  end

  a1 --> a1_api
  a1 --> a1_web
  a1 --> a1_bl

  subgraph PACK [Packages]
    fe["front-end-packages/"]
    be["back-end-packages/"]
    shared["shared/ (types, utils)"]
    testu["test-utils/"]
  end

  pkgs --> fe
  pkgs --> be
  pkgs --> shared
  pkgs --> testu

  fe --> ui["ui-components"]
  be --> apiutils["api-utils"]
  shared --> types["types"]
  testu --> mocks["mocks/fixtures"]

  %% Relationships
  ui --- a1_web
  apiutils --- a1_api
  types --- a1_bl
  testu --- a1

```
## How this improves time efficiency
- Shared packages eliminate repeated implementation work across applications — add a feature once, consume everywhere.
- Local workspace linking (via `pnpm`) enables rapid iterative development without repeated publishing steps.
- Centralized build and lint scripts reduce onboarding time and prevent per-app configuration drift.
- Reusable test utilities speed up writing reliable tests and reduce duplicated test scaffolding.

## How this improves code consistency
- Single source of truth for common utilities and UI components ensures consistent behavior and appearance across apps.
- Central `tsconfig` and lint rules enforce the same coding standards and type-safety across the repo.
- Shared CI/CD conventions and scripts provide consistent build and release processes across projects.

## Practical benefits (summary)
- Faster feature delivery: reuse reduces implementation time and maintenance effort.
- Safer refactors: central packages enable coordinated updates with less risk of regressions.
- Easier onboarding: predictable structure and tooling make it quicker for new contributors to get productive.
- Better quality: shared tests and utilities promote consistent, well-tested behavior.

## Where to look
- Apps: `app-code/apps/` — each app folder contains `api/`, `web/`, and any app-specific modules.
- Shared code: `app-code/packages/` — reusable libraries differentiated by platform (front-end/back-end).
- Root configs: `app-code/package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json` for workspace-level settings.

## Contributing
- Add new shared logic in `app-code/packages/` when functionality will be reused.
- Keep packages small and document public APIs.
- Run tests and linting at the package or app level before submitting PRs.

---
If you want, I can: add this to the root `README.md`, create a shortened version for onboarding, or embed a visual diagram. Which would you prefer next?
