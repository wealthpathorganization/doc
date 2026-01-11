# C4 Component Documentation: Backend API

## Overview

**Name:** WealthPath Backend API
**Type:** REST API Application
**Technology:** Go 1.24, chi/v5 router, PostgreSQL
**Location:** `/backend`

---

## Purpose

The Backend API component provides the core business logic and data management for the WealthPath personal finance application. It handles:

- User authentication and authorization (including 2FA and OAuth)
- Financial transaction management
- Budget tracking and alerts
- Savings goal management
- Debt tracking and payoff calculations
- Recurring transaction automation
- Financial reporting and analytics
- AI-powered financial assistance
- Interest rate aggregation from Vietnamese banks
- Push notification delivery

---

## Software Features

| Feature | Description |
|---------|-------------|
| User Management | Registration, login, profile settings, 2FA setup |
| Transaction Tracking | Income/expense recording with categorization |
| Budget Management | Category budgets with rollover support |
| Savings Goals | Goal tracking with contribution projections |
| Debt Management | Debt tracking with amortization calculations |
| Recurring Transactions | Automated bill/income scheduling |
| Financial Reports | Monthly reports with anomaly detection |
| AI Chat | Natural language financial assistant |
| Interest Rates | Vietnamese bank rate scraping and comparison |
| Notifications | Web push and email notifications |
| Data Export | CSV and PDF export capabilities |

---

## Code Elements

This component synthesizes the following code-level documentation:

| File | Description |
|------|-------------|
| [c4-code-backend-handlers.md](./c4-code-backend-handlers.md) | HTTP request handlers and endpoints |
| [c4-code-backend-services.md](./c4-code-backend-services.md) | Business logic services |
| [c4-code-backend-repositories.md](./c4-code-backend-repositories.md) | Data access layer |
| [c4-code-backend-core.md](./c4-code-backend-core.md) | Models, config, logging, scraping |

---

## Interfaces

### REST API

**Protocol:** HTTP/HTTPS
**Format:** JSON
**Authentication:** JWT Bearer tokens

**Endpoint Groups:**

| Path Prefix | Purpose | Auth |
|-------------|---------|------|
| `/api/auth/*` | Authentication & user management | Mixed |
| `/api/transactions/*` | Transaction CRUD & export | Required |
| `/api/budgets/*` | Budget management | Required |
| `/api/savings-goals/*` | Savings goal management | Required |
| `/api/debts/*` | Debt management & calculator | Mixed |
| `/api/recurring/*` | Recurring transactions & calendar | Required |
| `/api/dashboard/*` | Dashboard aggregation | Required |
| `/api/reports/*` | Financial reports | Required |
| `/api/chat` | AI assistant | Required |
| `/api/interest-rates/*` | Bank rate comparison | None |
| `/api/notifications/*` | Push notification management | Mixed |

### Health Check

**Endpoint:** `GET /api/health`
**Purpose:** Service health verification for load balancers

---

## Dependencies

### Components Used

| Component | Purpose |
|-----------|---------|
| PostgreSQL Database | Primary data storage |
| OpenAI API | AI chat functionality |
| Google/Facebook OAuth | Social authentication |
| Web Push Service | Push notifications |

### External Systems

| System | Purpose |
|--------|---------|
| Vietnamese Bank Websites | Interest rate scraping |
| SMTP Server | Email notifications |
| DigitalOcean Spaces | Backup storage |

---

## Internal Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Backend API Component                     │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   Handler Layer                       │   │
│  │  (AuthHandler, TransactionHandler, BudgetHandler,    │   │
│  │   DebtHandler, SavingsHandler, RecurringHandler,     │   │
│  │   DashboardHandler, ReportHandler, AIHandler,        │   │
│  │   TOTPHandler, OAuthHandler, ExportHandler,          │   │
│  │   InterestRateHandler, CalendarHandler, PushHandler) │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                   Service Layer                       │   │
│  │  (UserService, TransactionService, BudgetService,    │   │
│  │   DebtService, SavingsGoalService, RecurringService, │   │
│  │   DashboardService, ReportService, AIService,        │   │
│  │   TOTPService, NotificationService, PushService,     │   │
│  │   InterestRateService, ExportService)                │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                 Repository Layer                      │   │
│  │  (UserRepo, TransactionRepo, BudgetRepo, DebtRepo,   │   │
│  │   SavingsGoalRepo, RecurringRepo, InterestRateRepo,  │   │
│  │   RateSubscriptionRepo, PushRepo, ReportRepo)        │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │              Supporting Modules                       │   │
│  │  (Config, Logger, AppError, Scheduler, Scraper)      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Models

### Core Entities

| Entity | Purpose |
|--------|---------|
| User | User accounts with auth settings |
| Transaction | Income/expense records |
| Budget | Category spending limits |
| Debt | Debt tracking with interest |
| SavingsGoal | Savings targets |
| RecurringTransaction | Scheduled transactions |
| InterestRate | Bank rate data |
| PushSubscription | Device notification subscriptions |
| NotificationPreferences | User notification settings |

---

## Configuration

### Environment Variables

| Variable | Required | Purpose |
|----------|----------|---------|
| `DATABASE_URL` | Yes | PostgreSQL connection |
| `JWT_SECRET` | Yes (prod) | Token signing |
| `ALLOWED_ORIGINS` | No | CORS configuration |
| `GOOGLE_CLIENT_ID` | No | Google OAuth |
| `OPENAI_API_KEY` | No | AI features |
| `VAPID_*` | No | Web push |

---

## Deployment

- **Container Image:** `ghcr.io/wealthpathorganization/backend:latest`
- **Port:** 8080 (internal)
- **Health Check:** `/api/health`
- **Restart Policy:** Always

---

## Component Diagram

```mermaid
C4Component
    title Backend API Component Diagram

    Container_Boundary(backend, "Backend API") {
        Component(handlers, "Handlers", "Go", "HTTP request routing")
        Component(services, "Services", "Go", "Business logic")
        Component(repos, "Repositories", "Go", "Data access")
        Component(scraper, "Scraper", "Go", "Rate scraping")
        Component(scheduler, "Scheduler", "Go", "Cron jobs")
    }

    ContainerDb(db, "PostgreSQL", "Database")
    System_Ext(openai, "OpenAI", "AI API")
    System_Ext(banks, "Bank Websites", "Rate data")
    System_Ext(oauth, "OAuth Providers", "Auth")

    Rel(handlers, services, "Calls")
    Rel(services, repos, "Queries")
    Rel(repos, db, "SQL")
    Rel(services, openai, "API calls")
    Rel(scraper, banks, "HTTP scraping")
    Rel(scheduler, scraper, "Triggers")
    Rel(handlers, oauth, "OAuth flow")
```
