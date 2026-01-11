# C4 Component Documentation: Frontend Web Application

## Overview

**Name:** WealthPath Web Frontend
**Type:** Server-Side Rendered Web Application
**Technology:** Next.js 14, React 18, TypeScript, TailwindCSS
**Location:** `/frontend`

---

## Purpose

The Frontend Web Application provides the user interface for WealthPath, enabling users to:

- Manage their financial data through an intuitive dashboard
- Track income and expenses with advanced filtering
- Set and monitor budgets with visual progress indicators
- Create and track savings goals
- Manage debts with payoff planning
- Schedule recurring transactions
- View financial reports and analytics
- Interact with an AI financial assistant
- Compare Vietnamese bank interest rates
- Configure account settings and notifications

---

## Software Features

| Feature | Description |
|---------|-------------|
| Dashboard | Financial overview with charts and summaries |
| Transactions | List, filter, create, edit, delete, export |
| Budgets | Category budget management with rollover |
| Savings Goals | Goal tracking with projections |
| Debts | Debt management with payoff calculator |
| Recurring | Bill and income scheduling |
| Calendar | Visual bill calendar |
| Reports | Monthly analytics with anomaly detection |
| Interest Rates | Bank rate comparison and trends |
| AI Chat | Floating AI assistant |
| Settings | Profile, 2FA, notifications |
| Authentication | Email/password, OAuth, 2FA |
| Internationalization | English and Vietnamese support |

---

## Code Elements

This component synthesizes the following code-level documentation:

| File | Description |
|------|-------------|
| [c4-code-frontend.md](./c4-code-frontend.md) | Complete frontend documentation |

---

## Interfaces

### User Interface

**Type:** Web Browser
**Responsive:** Yes (Mobile-first)
**Accessibility:** ARIA labels, keyboard navigation

### API Client

**Protocol:** HTTPS
**Format:** JSON
**Authentication:** JWT Bearer tokens (localStorage)

**API Integration:**
- 60+ API methods covering all backend endpoints
- React Query for caching and state management
- Optimistic updates for better UX

---

## Dependencies

### Components Used

| Component | Purpose |
|-----------|---------|
| Backend API | Data and business logic |
| Zustand Store | Client-side auth state |

### External Systems

| System | Purpose |
|--------|---------|
| Google OAuth | Social authentication |
| Facebook OAuth | Social authentication |

---

## Internal Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 Frontend Web Component                       │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    Pages (App Router)                 │   │
│  │  [locale]/(auth)/login, register                     │   │
│  │  [locale]/(dashboard)/dashboard, transactions,       │   │
│  │    budgets, savings, debts, recurring, calendar,     │   │
│  │    rates, reports, calculator, settings              │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                    Components                         │   │
│  │  UI: Button, Input, Card, Dialog, Select, Progress   │   │
│  │  Layout: Sidebar, LanguageSwitcher                   │   │
│  │  Features: TransactionFilters, AIChat, Charts        │   │
│  │  Settings: TwoFactorSetup, NotificationPreferences   │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                 State & Data Layer                    │   │
│  │  Zustand: Auth Store (user, token, auth state)       │   │
│  │  React Query: Server state caching (60s stale)       │   │
│  │  API Client: HTTP requests with token injection      │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                  Hooks & Utilities                    │   │
│  │  useCurrency, useDebounce, useToast                  │   │
│  │  Currency formatting, date utilities                  │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Page Structure

### Authentication Pages
- `/[locale]/login` - Email/password + OAuth + 2FA
- `/[locale]/register` - New user registration

### Dashboard Pages (Protected)
| Page | Path | Features |
|------|------|----------|
| Dashboard | `/dashboard` | Stats, charts, summaries |
| Transactions | `/transactions` | List, filter, CRUD |
| Budgets | `/budgets` | Progress, rollover |
| Savings | `/savings` | Goals, contributions |
| Debts | `/debts` | Payoff calculator |
| Recurring | `/recurring` | Pause/resume |
| Calendar | `/calendar` | Bill calendar |
| Rates | `/rates` | Bank comparison |
| Reports | `/reports` | Analytics |
| Calculator | `/calculator` | Debt calculator |
| Settings | `/settings` | Profile, 2FA |

---

## Component Hierarchy

```
App Root
└── [locale] Layout (i18n Provider)
    └── Providers (React Query, Toast)
        ├── Auth Pages
        │   ├── Login (OAuth buttons, 2FA flow)
        │   └── Register (Currency selection)
        └── Dashboard Layout (Protected)
            ├── Sidebar (Navigation, User info)
            ├── Main Content (Page components)
            ├── AI Chat (Floating)
            └── Toaster (Notifications)
```

---

## State Management

### Auth Store (Zustand)
```typescript
{
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean
  login(), logout(), register()
  loginWithTOTP(), loginWithBackupCode()
}
```

### Server State (React Query)
- Query keys: `["dashboard"]`, `["transactions", filters]`, etc.
- Stale time: 60 seconds
- Automatic refetch on reconnect

---

## Configuration

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `NEXT_PUBLIC_API_URL` | Backend API endpoint |
| `NEXT_PUBLIC_BASE_URL` | Frontend base URL |

---

## Deployment

- **Container Image:** `ghcr.io/wealthpathorganization/frontend:latest`
- **Port:** 3000 (internal)
- **Build:** Static generation + SSR
- **CDN:** Caddy reverse proxy

---

## Component Diagram

```mermaid
C4Component
    title Frontend Web Component Diagram

    Container_Boundary(frontend, "Web Frontend") {
        Component(pages, "Pages", "Next.js", "Route handling")
        Component(components, "Components", "React", "UI elements")
        Component(store, "Auth Store", "Zustand", "Auth state")
        Component(query, "Query Client", "React Query", "Server state")
        Component(api, "API Client", "TypeScript", "HTTP client")
    }

    Container(backend, "Backend API", "Go")
    System_Ext(oauth, "OAuth Providers", "Auth")

    Rel(pages, components, "Renders")
    Rel(components, store, "Reads/writes")
    Rel(components, query, "Queries")
    Rel(query, api, "Fetches via")
    Rel(api, backend, "HTTP/JSON")
    Rel(pages, oauth, "OAuth flow")
```
