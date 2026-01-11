# C4 Component Index: WealthPath

## Overview

This document provides an index of all components in the WealthPath system, synthesized from code-level documentation.

---

## System Components

| Component | Type | Technology | Documentation |
|-----------|------|------------|---------------|
| Backend API | REST API Server | Go, chi/v5, PostgreSQL | [c4-component-backend-api.md](./c4-component-backend-api.md) |
| Frontend Web | Web Application | Next.js 14, React 18, TypeScript | [c4-component-frontend-web.md](./c4-component-frontend-web.md) |
| Mobile App | Mobile Application | React Native, Expo 54 | [c4-component-mobile-app.md](./c4-component-mobile-app.md) |
| Infrastructure | Cloud & Deployment | Terraform, Ansible, Docker | [c4-component-infrastructure.md](./c4-component-infrastructure.md) |

---

## Code-Level Documentation

| Document | Scope |
|----------|-------|
| [c4-code-backend-handlers.md](./c4-code-backend-handlers.md) | HTTP request handlers |
| [c4-code-backend-services.md](./c4-code-backend-services.md) | Business logic services |
| [c4-code-backend-repositories.md](./c4-code-backend-repositories.md) | Data access layer |
| [c4-code-backend-core.md](./c4-code-backend-core.md) | Models, config, scraper |
| [c4-code-frontend.md](./c4-code-frontend.md) | Web frontend |
| [c4-code-mobile.md](./c4-code-mobile.md) | Mobile app |
| [c4-code-infrastructure.md](./c4-code-infrastructure.md) | Infrastructure code |

---

## Component Relationships Diagram

```mermaid
C4Context
    title WealthPath Component Relationships

    Person(user, "User", "Personal finance management")

    System_Boundary(wealthpath, "WealthPath System") {
        Container(frontend, "Web Frontend", "Next.js", "Browser-based UI")
        Container(mobile, "Mobile App", "React Native", "iOS/Android app")
        Container(backend, "Backend API", "Go", "REST API server")
        ContainerDb(db, "PostgreSQL", "Database", "Primary data store")
        Container(infra, "Infrastructure", "Terraform/Ansible", "Cloud resources")
    }

    System_Ext(oauth, "OAuth Providers", "Google, Facebook")
    System_Ext(openai, "OpenAI", "AI chat")
    System_Ext(banks, "Bank Websites", "Rate scraping")
    System_Ext(push, "Push Services", "Notifications")
    System_Ext(do, "DigitalOcean", "Cloud hosting")

    Rel(user, frontend, "Uses", "HTTPS")
    Rel(user, mobile, "Uses", "Native")
    Rel(frontend, backend, "API calls", "HTTPS/JSON")
    Rel(mobile, backend, "API calls", "HTTPS/JSON")
    Rel(backend, db, "Queries", "SQL")
    Rel(backend, oauth, "Auth", "OAuth 2.0")
    Rel(backend, openai, "Chat", "API")
    Rel(backend, banks, "Scrapes", "HTTP")
    Rel(backend, push, "Sends", "Web Push")
    Rel(infra, do, "Provisions", "API")
```

---

## Component Dependencies

### Backend API Dependencies
- PostgreSQL Database (internal)
- OpenAI API (external)
- OAuth Providers (external)
- Bank Websites (external)
- Push Services (external)

### Frontend Web Dependencies
- Backend API
- OAuth Providers (external)

### Mobile App Dependencies
- Backend API
- Local SQLite (internal)
- Push Services (external)
- Biometric Hardware (platform)

### Infrastructure Dependencies
- DigitalOcean (external)
- GitHub Actions (external)
- GitHub Container Registry (external)
- Let's Encrypt (external)

---

## Technology Stack Summary

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 14, React 18, TailwindCSS, Zustand |
| Mobile | React Native 0.81, Expo 54, Drizzle ORM |
| Backend | Go 1.24, chi/v5, sqlx, JWT |
| Database | PostgreSQL 16 |
| Infrastructure | Terraform, Ansible, Docker, Caddy |
| Cloud | DigitalOcean Droplets, Spaces |
| CI/CD | GitHub Actions |

---

## Feature Distribution

| Feature | Backend | Frontend | Mobile |
|---------|---------|----------|--------|
| Authentication | ✓ | ✓ | ✓ |
| Transactions | ✓ | ✓ | ✓ |
| Budgets | ✓ | ✓ | ✓ |
| Savings Goals | ✓ | ✓ | ✓ |
| Debts | ✓ | ✓ | ✓ |
| Recurring | ✓ | ✓ | ✓ |
| Reports | ✓ | ✓ | ✓ |
| AI Chat | ✓ | ✓ | - |
| Interest Rates | ✓ | ✓ | ✓ |
| 2FA | ✓ | ✓ | - |
| OAuth | ✓ | ✓ | - |
| Push Notifications | ✓ | ✓ | ✓ |
| Offline Support | - | - | ✓ |
| Biometric Auth | - | - | ✓ |

---

## Next Steps

- [c4-container.md](./c4-container.md) - Container-level documentation
- [c4-context.md](./c4-context.md) - System context documentation
