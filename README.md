# WealthPath C4 Architecture Documentation

This directory contains comprehensive C4 architecture documentation for the WealthPath personal finance application.

## Organization Repositories

The WealthPath project spans multiple repositories under the [`wealthpathorganization`](https://github.com/wealthpathorganization) GitHub organization:

| Repository | Language | Description | Links |
|-----------|----------|-------------|-------|
| [`doc`](https://github.com/wealthpathorganization/doc) | Markdown | C4 architecture documentation, OpenAPI specs, SpecKit workflow | *this repo* |
| [`backend`](https://github.com/wealthpathorganization/backend) | Go | REST API server (chi/v5), business logic, Flyway DB migrations | [Component](./c4-component-backend-api.md) · [Handlers](./c4-code-backend-handlers.md) · [Services](./c4-code-backend-services.md) · [Repositories](./c4-code-backend-repositories.md) · [Core](./c4-code-backend-core.md) |
| [`frontend`](https://github.com/wealthpathorganization/frontend) | TypeScript | Next.js 14 web application with React 18, TailwindCSS, Zustand | [Component](./c4-component-frontend-web.md) · [Code](./c4-code-frontend.md) |
| [`WealthPath`](https://github.com/wealthpathorganization/WealthPath) | Go | Mobile application (React Native / Expo 54) | [Component](./c4-component-mobile-app.md) · [Code](./c4-code-mobile.md) |
| [`infra-terraform`](https://github.com/wealthpathorganization/infra-terraform) | HCL | Infrastructure as Code - Terraform/Terragrunt for DigitalOcean provisioning | [Infrastructure](./c4-component-infrastructure.md) · [Code](./c4-code-infrastructure.md) |
| [`infra-ansible`](https://github.com/wealthpathorganization/infra-ansible) | Shell | Configuration management - Ansible playbooks for deployment & server setup | [Infrastructure](./c4-component-infrastructure.md) · [Code](./c4-code-infrastructure.md) |

### Repository Relationship Diagram

```
                    ┌──────────────────┐
                    │       doc        │  Architecture docs,
                    │   (this repo)    │  API specs, SpecKit
                    └────────┬─────────┘
                             │ documents
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
  │   frontend    │ │    backend    │ │  WealthPath   │
  │  (Next.js)    │ │    (Go)      │ │ (Mobile App)  │
  └───────┬───────┘ └───────┬───────┘ └───────┬───────┘
          │                 │                  │
          └────────►  REST API  ◄──────────────┘
                         │
                    ┌────▼────┐
                    │PostgreSQL│
                    └────┬────┘
                         │
          ┌──────────────┼──────────────┐
          ▼                             ▼
  ┌───────────────┐           ┌─────────────────┐
  │infra-terraform│           │  infra-ansible   │
  │ (provisioning)│           │  (deployment)    │
  └───────────────┘           └─────────────────┘
```

## Documentation Structure

### Overview Documents

| Document | Level | Description |
|----------|-------|-------------|
| [c4-context.md](./c4-context.md) | Context | System overview, personas, user journeys |
| [c4-container.md](./c4-container.md) | Container | Deployment containers and infrastructure |
| [c4-component.md](./c4-component.md) | Component | Component index and relationships |

### Component Documentation

| Document | Description |
|----------|-------------|
| [c4-component-backend-api.md](./c4-component-backend-api.md) | Backend REST API component |
| [c4-component-frontend-web.md](./c4-component-frontend-web.md) | Web frontend component |
| [c4-component-mobile-app.md](./c4-component-mobile-app.md) | Mobile application component |
| [c4-component-infrastructure.md](./c4-component-infrastructure.md) | Infrastructure component |

### Code-Level Documentation

| Document | Scope |
|----------|-------|
| [c4-code-backend-handlers.md](./c4-code-backend-handlers.md) | Go HTTP handlers |
| [c4-code-backend-services.md](./c4-code-backend-services.md) | Go business services |
| [c4-code-backend-repositories.md](./c4-code-backend-repositories.md) | Go data access |
| [c4-code-backend-core.md](./c4-code-backend-core.md) | Go models, config, scraper |
| [c4-code-frontend.md](./c4-code-frontend.md) | Next.js web frontend |
| [c4-code-mobile.md](./c4-code-mobile.md) | React Native mobile app |
| [c4-code-infrastructure.md](./c4-code-infrastructure.md) | Terraform & Ansible |

### API Specifications

| Document | Description |
|----------|-------------|
| [apis/backend-api.yaml](./apis/backend-api.yaml) | OpenAPI 3.1 specification |

## C4 Model Overview

The [C4 model](https://c4model.com/) provides four levels of abstraction:

1. **Context** - How the system fits into the world
2. **Container** - High-level technology choices and deployment units
3. **Component** - Logical components within containers
4. **Code** - Implementation details (optional)

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    WealthPath System                     │
│                                                          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                  │
│  │Frontend │  │ Mobile  │  │ Backend │                  │
│  │ (Web)   │  │  App    │  │  API    │                  │
│  └────┬────┘  └────┬────┘  └────┬────┘                  │
│       │            │            │                        │
│       └────────────┴────────────┘                        │
│                    │                                     │
│              ┌─────▼─────┐                               │
│              │PostgreSQL │                               │
│              └───────────┘                               │
└─────────────────────────────────────────────────────────┘
```

## Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 14, React 18, TypeScript |
| Mobile | React Native, Expo 54 |
| Backend | Go 1.24, chi/v5 |
| Database | PostgreSQL 16 |
| Infrastructure | Terraform, Ansible, Docker |
| Cloud | DigitalOcean |

## Quick Links

- **Backend API Docs:** [c4-component-backend-api.md](./c4-component-backend-api.md)
- **API Specification:** [apis/backend-api.yaml](./apis/backend-api.yaml)
- **Deployment:** [c4-container.md](./c4-container.md)
- **User Journeys:** [c4-context.md](./c4-context.md#user-journeys)

## Generated

This documentation was generated using the C4 Architecture Documentation Workflow on 2025-01-11.
