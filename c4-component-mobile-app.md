# C4 Component Documentation: Mobile Application

## Overview

**Name:** WealthPath Mobile App
**Type:** Cross-Platform Mobile Application
**Technology:** React Native 0.81, Expo 54, TypeScript
**Location:** `/mobile`

---

## Purpose

The Mobile Application provides an offline-first native experience for WealthPath users, enabling:

- Quick financial data entry on the go
- Offline transaction recording with background sync
- Biometric authentication (Face ID, Touch ID)
- Push notification support
- Native performance and gestures
- Dashboard overview and financial tracking

---

## Software Features

| Feature | Description |
|---------|-------------|
| Offline-First | Local SQLite storage with sync queue |
| Biometric Auth | Face ID, Touch ID, Fingerprint |
| Dashboard | Summary cards, recent transactions |
| Transactions | Create, edit with offline support |
| Budgets | Budget tracking and progress |
| Savings Goals | Goal management and contributions |
| Debts | Debt tracking and payments |
| Recurring | Bill scheduling and calendar |
| Reports | Financial analytics |
| Interest Rates | Bank rate comparison |
| Settings | Profile, biometric, notifications |
| Sync | Background data synchronization |

---

## Code Elements

This component synthesizes the following code-level documentation:

| File | Description |
|------|-------------|
| [c4-code-mobile.md](./c4-code-mobile.md) | Complete mobile app documentation |

---

## Interfaces

### User Interface

**Type:** Native Mobile (iOS, Android)
**Navigation:** Expo Router (file-based)
**Gestures:** Native touch handling

### API Client

**Protocol:** HTTPS
**Format:** JSON
**Authentication:** JWT Bearer tokens (SecureStore)

### Local Database

**Type:** SQLite (expo-sqlite)
**ORM:** Drizzle ORM
**Sync:** Background queue processing

---

## Dependencies

### Components Used

| Component | Purpose |
|-----------|---------|
| Backend API | Data source and sync target |
| SQLite | Local data persistence |
| SecureStore | Secure credential storage |

### External Systems

| System | Purpose |
|--------|---------|
| Apple Push | iOS notifications |
| Firebase Cloud Messaging | Android notifications |
| Biometric Hardware | Face ID, Touch ID |

---

## Internal Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Mobile App Component                       │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                 Screens (Expo Router)                 │   │
│  │  (auth): login, register                             │   │
│  │  (tabs): dashboard, transactions, budgets, savings   │   │
│  │  (stack): debts, recurring, calendar, reports, rates │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                    Components                         │   │
│  │  UI: Button, Input, Card, Badge, Progress            │   │
│  │  Shared: BottomSheet, DatePicker, Select             │   │
│  │  Features: SummaryCards, TransactionForm, DebtCard   │   │
│  │  System: BiometricLock, SyncStatusIndicator          │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                 State & Data Layer                    │   │
│  │  Zustand: Auth Store, Settings Store                 │   │
│  │  React Query: Server state (with offline support)    │   │
│  │  Drizzle ORM: Local SQLite database                  │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │                    Services                           │   │
│  │  Sync Service: Queue processing, conflict resolution │   │
│  │  Biometric Service: Authentication, status check     │   │
│  │  API Client: HTTP with token management              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Navigation Structure

### Tab Navigation (5 tabs)
| Tab | Screen | Features |
|-----|--------|----------|
| Dashboard | Home | Summary, charts, recent |
| Transactions | List | Filter, create, edit |
| Budgets | List | Progress, alerts |
| Savings | Goals | Contributions |
| More | Menu | Secondary features |

### Stack Navigation (Modals)
| Screen | Purpose |
|--------|---------|
| Debts | Debt management |
| Recurring | Bill scheduling |
| Calendar | Bill calendar |
| Reports | Analytics |
| Rates | Interest rates |
| Calculator | Debt calculator |
| Settings | Profile, biometric |

---

## Offline Architecture

### Data Flow
```
User Action
    │
    ▼
Save to SQLite (immediate)
    │
    ├── Mark syncStatus = 'pending'
    └── Add to sync_queue table
    │
    ▼
Background Sync (when online)
    │
    ├── Process queue (FIFO)
    ├── Push to server
    ├── Update local record with server ID
    └── Mark syncStatus = 'synced'
```

### Sync Queue Schema
```sql
CREATE TABLE sync_queue (
    id INTEGER PRIMARY KEY,
    operation TEXT,      -- create, update, delete
    tableName TEXT,
    recordId TEXT,
    data TEXT,           -- JSON payload
    retryCount INTEGER,
    lastError TEXT
);
```

### Conflict Resolution
- **Strategy:** Server wins
- **Retry:** Max 5 attempts per operation
- **Network:** Auto-sync on reconnect

---

## State Management

### Auth Store (Zustand)
```typescript
{
  user: User | null
  isAuthenticated: boolean
  isInitialized: boolean
  initialize(), login(), logout()
}
```

### Settings Store (Zustand)
```typescript
{
  biometricEnabled: boolean
  notificationsEnabled: boolean
  theme: 'light' | 'dark' | 'system'
  currency: string
}
```

---

## Biometric Flow

```
App Backgrounded > 30 seconds
    │
    ▼
App Returns to Foreground
    │
    ├── Check biometricEnabled
    │
    ▼ (if enabled)
Show BiometricLock Overlay
    │
    ├── Biometric Success → Unlock
    └── Use Password → Logout → Login
```

---

## Configuration

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `EXPO_PUBLIC_API_URL` | Backend API endpoint |

### Platform Requirements

| Platform | Minimum Version |
|----------|-----------------|
| iOS | 13.0+ |
| Android | API 24 (7.0)+ |
| Web | Modern browsers |

---

## Deployment

- **Build:** Expo EAS Build
- **Distribution:** App Store, Google Play
- **Updates:** Expo OTA updates

---

## Component Diagram

```mermaid
C4Component
    title Mobile App Component Diagram

    Container_Boundary(mobile, "Mobile App") {
        Component(screens, "Screens", "Expo Router", "Navigation")
        Component(components, "Components", "React Native", "UI")
        Component(stores, "Stores", "Zustand", "State")
        Component(query, "Query Client", "React Query", "Cache")
        Component(sqlite, "SQLite", "Drizzle", "Local DB")
        Component(sync, "Sync Service", "TypeScript", "Background sync")
        Component(biometric, "Biometric", "Expo", "Auth")
    }

    Container(backend, "Backend API", "Go")
    System_Ext(push, "Push Services", "Notifications")

    Rel(screens, components, "Renders")
    Rel(components, stores, "State")
    Rel(components, query, "Queries")
    Rel(query, sqlite, "Local first")
    Rel(sync, sqlite, "Processes queue")
    Rel(sync, backend, "Syncs to")
    Rel(biometric, stores, "Auth check")
```
