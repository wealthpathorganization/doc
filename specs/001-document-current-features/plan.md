# Implementation Plan: WealthPath Personal Finance Application

**Branch**: `001-document-current-features` | **Date**: 2026-02-19 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-document-current-features/spec.md`

## Summary

This plan covers the complete WealthPath personal finance application -- a multi-platform system with a Go backend API, Next.js web frontend, React Native mobile app, and infrastructure managed via Terraform and Ansible. The majority of functional requirements (33 of 41) are already fully implemented. This plan focuses on completing the remaining gaps: 3 NOT IMPLEMENTED and 5 PARTIAL items.

## Implementation Status Overview

| Status | Count | FRs |
|--------|-------|-----|
| Fully Implemented | 33 | FR-002 through FR-004, FR-006 through FR-014, FR-016 through FR-032, FR-034, FR-036, FR-040, FR-041 |
| Partially Implemented | 5 | FR-001 (OAuth on register page), FR-005 (web edit UI), FR-015 (public calculator route), FR-033 (admin panel frontend), FR-038 (operational dashboards) |
| Not Implemented | 3 | FR-035 (account deletion), FR-037 (distributed tracing), FR-039 (error rate alerting) |

## Technical Context

**Language/Version**: Go 1.24 (backend), TypeScript (frontend + mobile)
**Primary Dependencies**: chi/v5, sqlx, jwt/v5 (backend); Next.js 14, React 18, TailwindCSS, Zustand, React Query (frontend); React Native 0.81, Expo 54, Drizzle ORM, expo-sqlite (mobile)
**Storage**: PostgreSQL 16 (primary), SQLite (mobile offline)
**Testing**: Go test (backend), Jest/RTL (frontend), Jest (mobile)
**Target Platform**: Linux server (DigitalOcean), Web browsers, iOS 13+, Android 7.0+
**Project Type**: Multi-repo (backend, frontend, mobile, infra-terraform, infra-ansible, doc)
**Performance Goals**: Dashboard < 2s, transaction entry < 30s, 1,000 concurrent users, 99% uptime
**Constraints**: Single DigitalOcean droplet (~$17/mo), VND-first with multi-currency support
**Scale/Scope**: Individual users, 10k transactions per user, 10 Vietnamese banks scraped hourly

## Constitution Check

*No constitution file found at `.specify/memory/constitution.md`. No gates to evaluate.*

## Project Structure

### Documentation (this feature)

```text
specs/001-document-current-features/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
├── checklists/          # Quality checklists
│   └── requirements.md  # Spec quality checklist
└── tasks.md             # Phase 2 output (created by /speckit.tasks)
```

### Source Code (across organization repos)

```text
wealthpathorganization/
├── backend/                    # Go REST API
│   ├── cmd/api/main.go         # Entry point, routes
│   ├── internal/
│   │   ├── handler/            # HTTP handlers (17 handlers)
│   │   ├── service/            # Business logic (14 services)
│   │   ├── repository/         # Data access (10 repositories)
│   │   ├── model/              # Data models
│   │   ├── config/             # Configuration
│   │   ├── logger/             # Structured logging
│   │   ├── apperror/           # Error handling
│   │   ├── scheduler/          # Cron jobs
│   │   └── scraper/            # Bank rate scraping
│   │       ├── banks/          # 10 bank-specific scrapers
│   │       ├── browser/        # Browser pool (rod)
│   │       └── pdf/            # PDF parsing
│   └── pkg/currency/           # Multi-currency support
│
├── frontend/                   # Next.js 14 web app
│   └── src/
│       ├── app/[locale]/       # Locale-based routing
│       │   ├── (auth)/         # Login, register pages
│       │   └── (dashboard)/    # Protected pages (12 pages)
│       ├── components/         # 40+ React components
│       ├── lib/                # API client, utilities
│       ├── store/              # Zustand auth store
│       ├── messages/           # i18n (en.json, vi.json)
│       └── hooks/              # Custom hooks
│
├── mobile/                     # React Native / Expo 54
│   ├── app/                    # Expo Router screens
│   │   ├── (tabs)/             # Tab navigation (5 tabs)
│   │   └── (stack)/            # Stack screens
│   └── src/
│       ├── components/         # Native UI components
│       ├── db/                 # SQLite schema + Drizzle ORM
│       ├── services/           # Sync, biometric, notifications
│       ├── hooks/              # TanStack Query hooks
│       ├── store/              # Zustand stores (auth, settings)
│       └── lib/                # API client
│
├── infra-terraform/            # DigitalOcean provisioning (HCL)
├── infra-ansible/              # Server deployment (Ansible)
│   └── scripts/                # backup-db.sh, restore-db.sh
└── doc/                        # This repo (C4 docs, SpecKit)
```

**Structure Decision**: Multi-repo monorepo-like organization under the `wealthpathorganization` GitHub org. Each deployable unit (backend, frontend, mobile, infra) is a separate repo. Documentation and specs live in the `doc` repo.

## Remaining Work (PARTIAL + NOT IMPL)

### Priority 1: Quick Fixes (PARTIAL items)

| FR | Issue | Fix | Repo | Estimated Effort |
|----|-------|-----|------|-----------------|
| FR-005 | Web frontend missing transaction edit UI | Add edit dialog/modal to transactions page | frontend | Small (1-2 hours) |
| FR-015 | Interest calculator route behind auth | Move `/api/debts/calculator` outside auth middleware group in main.go | backend | Trivial (15 min) |
| FR-001 | Register page missing OAuth buttons | Add Google/Facebook OAuth buttons to registration page (same pattern as login) | frontend | Small (1 hour) |

### Priority 2: New Features (NOT IMPL)

| FR | Feature | Repo(s) | Estimated Effort |
|----|---------|---------|-----------------|
| FR-035 | Account deletion (full cascade delete of all user data) | backend + frontend + mobile | Medium (4-8 hours) |
| FR-037 | Distributed tracing (OpenTelemetry integration) | backend + frontend | Large (2-3 days) |
| FR-039 | Error rate alerting (threshold-based alerts) | infra-ansible or infra-terraform | Medium (4-8 hours) |

### Priority 3: Enhancement (PARTIAL items)

| FR | Issue | Fix | Repo(s) | Estimated Effort |
|----|-------|-----|---------|-----------------|
| FR-033 | Admin panel - no frontend found (may be separate Spring Boot app per C4 docs) | Verify if admin panel exists in a separate repo or needs building | TBD | TBD |
| FR-038 | Only scraper metrics exist; no general operational dashboards | Add Prometheus exporter + Grafana dashboards | backend + infra | Large (2-3 days) |

## Complexity Tracking

No constitution violations to justify.
