# C4 Code-Level Documentation: Mobile App (React Native/Expo)

## Overview

**Location:** `/mobile/src`
**Framework:** Expo 54, React Native 0.81
**Language:** TypeScript
**Purpose:** Cross-platform mobile app with offline-first architecture

---

## 1. Navigation Structure

### Router Configuration (`app/_layout.tsx`)

**Route Groups:**
- `(auth)`: Authentication screens (login, register)
- `(tabs)`: Bottom tab navigation (main app)
- `(stack)`: Modal screens (settings, reports, etc.)

### Tab Routes (5 tabs)
1. **Dashboard** - Summary cards, budget progress, recent transactions
2. **Transactions** - List with filters, create/edit
3. **Budgets** - Category budgets, progress tracking
4. **Savings** - Goal tracking, contributions
5. **More** - Navigation to secondary features

### Stack Routes (Modals)
- Debts, Recurring, Calendar, Reports, Rates, Calculator, Settings

---

## 2. Component Architecture

### Directory Structure
```
src/components/
├── ui/                    # Primitives
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Card.tsx
│   ├── Badge.tsx
│   └── Progress.tsx
├── shared/                # Feature-agnostic
│   ├── BottomSheet.tsx
│   ├── DatePicker.tsx
│   ├── Select.tsx
│   ├── EmptyState.tsx
│   ├── ErrorState.tsx
│   └── LoadingState.tsx
├── dashboard/
│   ├── SummaryCards.tsx
│   ├── BudgetProgress.tsx
│   └── RecentTransactions.tsx
├── transactions/
│   ├── TransactionForm.tsx
│   └── TransactionItem.tsx
├── budgets/
│   ├── BudgetForm.tsx
│   └── BudgetCard.tsx
├── savings/
│   ├── SavingsForm.tsx
│   ├── SavingsGoalCard.tsx
│   └── ContributeDialog.tsx
├── debts/
│   ├── DebtForm.tsx
│   ├── DebtCard.tsx
│   └── PaymentDialog.tsx
├── BiometricLock.tsx
└── SyncStatusIndicator.tsx
```

---

## 3. Custom Hooks

### Data Fetching (React Query)

```typescript
// Dashboard
useDashboard()
useMonthlyDashboard(year, month)

// Transactions
useTransactions(filters?)
useCreateTransaction()
useUpdateTransaction()
useDeleteTransaction()

// Budgets
useBudgets()
useCreateBudget()
useUpdateBudget()
useDeleteBudget()

// Savings
useSavingsGoals()
useCreateSavingsGoal()
useContributeSavingsGoal()

// Debts
useDebts()
useCreateDebt()
makeDebtPayment()
getPayoffPlan()

// Recurring
useRecurringTransactions()
pauseRecurring()
resumeRecurring()
getUpcomingBills()
```

### Offline Hook
```typescript
interface UseOfflineResult {
  isOnline: boolean
  isSyncing: boolean
  pendingSyncCount: number
  lastSyncResult: SyncResult | null
  sync(): Promise<SyncResult>
  refreshPendingCount(): Promise<void>
}
```

### Biometric Hook
```typescript
interface UseBiometricResult {
  status: BiometricStatus | null
  isEnabled: boolean
  isAuthenticating: boolean
  biometricTypeName: string
  authenticate(promptMessage?): Promise<boolean>
  enableBiometric(): Promise<boolean>
  disableBiometric(): Promise<void>
}
```

---

## 4. State Management (Zustand)

### Auth Store
```typescript
interface AuthState {
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean
  isInitialized: boolean

  initialize(): Promise<void>
  login(email, password): Promise<void>
  register(email, password, name, currency?): Promise<void>
  logout(): void
  setUser(user): void
  updateUser(updates): void
}
```

### Settings Store
```typescript
interface AppSettings {
  biometricEnabled: boolean
  notificationsEnabled: boolean
  theme: 'light' | 'dark' | 'system'
  currency: string
  biometricStatus: BiometricStatus | null
  isLoading: boolean
  isInitialized: boolean
}
```

---

## 5. Local Database (SQLite + Drizzle ORM)

### Tables

**transactions**
```typescript
{
  id: text PRIMARY KEY
  type: 'income' | 'expense'
  amount: REAL
  currency: string
  category: string
  description: text
  date: string
  userId: string
  syncStatus: 'synced' | 'pending' | 'conflict'
  createdAt: string
  updatedAt: string
}
```

**budgets**
```typescript
{
  id: text PRIMARY KEY
  category: string
  amount: REAL
  spent: REAL
  currency: string
  period: 'monthly' | 'weekly' | 'yearly'
  startDate: string
  endDate: string
  userId: string
  syncStatus: string
}
```

**savings_goals**
```typescript
{
  id: text PRIMARY KEY
  name: string
  targetAmount: REAL
  currentAmount: REAL
  currency: string
  targetDate: string
  color: string
  icon: string
  userId: string
  syncStatus: string
}
```

**debts**
```typescript
{
  id: text PRIMARY KEY
  name: string
  type: string
  originalAmount: REAL
  currentBalance: REAL
  interestRate: REAL
  minimumPayment: REAL
  dueDate: INTEGER
  currency: string
  userId: string
  syncStatus: string
}
```

**sync_queue**
```typescript
{
  id: INTEGER PRIMARY KEY AUTOINCREMENT
  operation: 'create' | 'update' | 'delete'
  tableName: string
  recordId: string
  data: JSON
  createdAt: string
  retryCount: INTEGER
  lastError: text
}
```

**dashboard_cache**
```typescript
{
  id: text PRIMARY KEY  // 'dashboard'
  balance: REAL
  totalIncome: REAL
  totalExpenses: REAL
  totalSavings: REAL
  currency: string
  lastUpdated: string
}
```

---

## 6. API Client

### Token Management
```typescript
async setToken(token: string | null)    // SecureStore (native) / localStorage (web)
async getToken(): Promise<string | null>
async clearToken(): Promise<void>
```

### Endpoints
```typescript
// Auth
POST   /api/auth/register     → { token, user }
POST   /api/auth/login        → { token, user }
GET    /api/auth/me           → User
PUT    /api/auth/settings     → User

// Dashboard
GET    /api/dashboard         → DashboardData

// Transactions
GET    /api/transactions      → Transaction[]
POST   /api/transactions      → Transaction
PUT    /api/transactions/{id} → Transaction
DELETE /api/transactions/{id} → (204)

// All other CRUD follows same pattern...
```

### Query Client Config
```typescript
{
  queries: {
    staleTime: 60000,         // 1 minute
    gcTime: 300000,           // 5 minutes
    retry: 2,
    refetchOnWindowFocus: false,
    refetchOnReconnect: true,
  }
}
```

---

## 7. Sync Service

### Architecture
```
Write: Save to SQLite → Mark 'pending' → Queue for sync
Read:  Always from SQLite → Background pull latest
Sync:  Process queue → Push changes → Pull latest
```

### Methods
```typescript
initialize()                     // Start network monitoring
destroy()                        // Stop monitoring
onStatusChange(listener)         // Subscribe to online/offline
getIsOnline(): boolean
getIsSyncing(): boolean

queueOperation(operation, tableName, recordId, data?)
getPendingSyncCount(): Promise<number>
syncAll(): Promise<SyncResult>
```

### Sync Algorithm
1. **Push:** Process pending operations (create/update/delete)
2. **Handle Response:** Update local record with server ID
3. **Pull:** Fetch latest from server, upsert to SQLite
4. **Conflict Resolution:** Server wins

---

## 8. Biometric Service

### Status Detection
```typescript
interface BiometricStatus {
  isAvailable: boolean
  isEnrolled: boolean
  biometricType: 'fingerprint' | 'facial' | 'iris' | 'none'
  supportedTypes: BiometricType[]
}
```

### Methods
```typescript
getStatus(): Promise<BiometricStatus>
getBiometricTypeName(type): string  // 'facial' → 'Face ID'
isBiometricEnabled(): Promise<boolean>
setBiometricEnabled(enabled): Promise<void>
authenticate(promptMessage?): Promise<boolean>
```

---

## 9. Authentication Flows

### Login Flow
```
User enters credentials
    ↓
validateInputs()
    ↓
useAuthStore.login()
    ├─ POST /api/auth/login
    ├─ Save token (SecureStore)
    └─ Update store state
    ↓
Navigate to (tabs)
```

### Biometric Lock Flow
```
App backgrounded > 30 seconds
    ↓
App returns to foreground
    ↓
If biometric enabled
    └─ Show BiometricLock overlay
    ↓
User options:
    ├─ Authenticate with biometric → unlock()
    └─ Use Password → logout() → login screen
```

### Token Validation
```
initialize()
    ├─ Get token from storage
    ├─ Validate: GET /api/auth/me
    ├─ If valid → Set user, authenticated = true
    └─ If invalid → Clear token, authenticated = false
```

---

## 10. Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| expo-router | 6.0 | File-based routing |
| expo-sqlite | 16.0 | Local database |
| expo-secure-store | 15.0 | Secure token storage |
| expo-local-authentication | 17.0 | Biometric auth |
| drizzle-orm | 0.45 | Type-safe ORM |
| zustand | 5.0 | State management |
| @tanstack/react-query | 5.90 | Server state |
| tamagui | 1.144 | UI framework |
| lucide-react-native | 0.562 | Icons |

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    UI Layer (React Native)              │
└─────────────────────────┬───────────────────────────────┘
                          │
         ┌────────────────┼────────────────┐
         ▼                ▼                ▼
  ┌──────────────┐ ┌─────────────┐ ┌──────────────┐
  │  Custom      │ │  Zustand    │ │  React Query │
  │  Hooks       │ │  Stores     │ │              │
  └──────┬───────┘ └─────┬───────┘ └──────┬───────┘
         │                │                │
         └────────────────┼────────────────┘
                          │
         ┌────────────────┼────────────────┐
         ▼                ▼                ▼
  ┌──────────────┐ ┌─────────────┐ ┌──────────────┐
  │  Services    │ │  SQLite     │ │  API Client  │
  │  (Sync,      │ │  (Drizzle)  │ │  (Bearer)    │
  │  Biometric)  │ │             │ │              │
  └──────────────┘ └─────────────┘ └──────────────┘
                          │
         ┌────────────────┴────────────────┐
         ▼                                 ▼
    ┌─────────┐                      ┌────────┐
    │ Backend │                      │Network │
    │  API    │                      │Status  │
    └─────────┘                      └────────┘
```

---

## Summary

- **Offline-First:** SQLite local storage with sync queue
- **Type Safety:** TypeScript + Drizzle ORM
- **State:** Zustand (auth/settings) + React Query (server)
- **Security:** Biometric auth + SecureStore
- **Platform Support:** iOS 13+, Android 7+, Web
