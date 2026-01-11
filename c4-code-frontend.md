# C4 Code-Level Documentation: Frontend (Next.js)

## Overview

**Location:** `/frontend/src`
**Framework:** Next.js 14 (App Router)
**Language:** TypeScript
**Purpose:** Server-side rendered web application for personal finance management

---

## 1. App Router Structure

### Directory Layout
```
src/app/
├── [locale]/                    # Internationalization (en, vi)
│   ├── layout.tsx              # Root layout with i18n provider
│   ├── (auth)/                 # Auth route group
│   │   ├── login/page.tsx     # Login with 2FA support
│   │   └── register/page.tsx  # Registration
│   ├── (dashboard)/           # Protected dashboard routes
│   │   ├── layout.tsx         # Dashboard layout with sidebar
│   │   ├── dashboard/page.tsx # Main dashboard
│   │   ├── transactions/      # Transaction management
│   │   ├── budgets/           # Budget tracking
│   │   ├── savings/           # Savings goals
│   │   ├── debts/             # Debt management
│   │   ├── recurring/         # Recurring transactions
│   │   ├── calculator/        # Debt calculator
│   │   ├── calendar/          # Bill calendar
│   │   ├── rates/             # Interest rates
│   │   ├── reports/           # Financial reports
│   │   └── settings/          # User settings
│   └── page.tsx               # Landing page
├── layout.tsx                  # Root layout
├── robots.ts                   # SEO robots config
└── sitemap.ts                  # SEO sitemap
```

### Layout Hierarchy
```
App Root (layout.tsx)
└── [locale] Layout (i18n + Providers)
    ├── NextIntlClientProvider
    ├── Providers (React Query + Toast)
    └── Route content
        ├── Auth Routes (login, register)
        └── Dashboard Routes (protected)
            └── Sidebar + AIChat + Content
```

---

## 2. Component Architecture

### Component Organization
```
components/
├── ui/                        # Shadcn/ui primitives
│   ├── button.tsx
│   ├── input.tsx
│   ├── card.tsx
│   ├── dialog.tsx
│   ├── select.tsx
│   ├── progress.tsx
│   ├── currency-input.tsx
│   ├── empty-state.tsx
│   └── use-toast.ts
├── layout/
│   └── sidebar.tsx            # Navigation sidebar
├── transactions/
│   └── transaction-filters.tsx
├── calendar/
│   ├── bill-calendar.tsx
│   └── calendar-day.tsx
├── reports/
│   ├── anomaly-alert.tsx
│   ├── category-chart.tsx
│   └── report-summary.tsx
├── settings/
│   ├── notification-preferences.tsx
│   └── two-factor-setup.tsx
├── chat/
│   └── ai-chat.tsx
├── providers.tsx
└── language-switcher.tsx
```

### Key Components

#### Sidebar (`components/layout/sidebar.tsx`)
- Mobile: Sheet drawer with fixed header
- Desktop: Fixed 256px sidebar
- Auth-aware user display
- Navigation with active state detection
- Language switcher integration

#### Transaction Filters (`components/transactions/transaction-filters.tsx`)
- Search input with 300ms debounce
- Date preset selector
- Advanced filters popover (amount range, categories)
- URL parameter synchronization

#### AI Chat (`components/chat/ai-chat.tsx`)
- Floating button (bottom-right)
- Message history display
- Auto-scroll to latest
- Query invalidation on actions

---

## 3. State Management (Zustand)

### Auth Store (`store/auth.ts`)

```typescript
interface AuthState {
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean

  // Actions
  login(email: string, password: string): Promise<LoginResult>
  loginWithTOTP(tempToken: string, code: string): Promise<void>
  loginWithBackupCode(tempToken: string, backupCode: string): Promise<void>
  register(email: string, password: string, name: string): Promise<void>
  logout(): void
  setUser(user: User | null): void
  setToken(token: string): Promise<void>
}
```

**Configuration:**
- Middleware: persist
- Storage key: "auth-storage"
- Persisted: user, isAuthenticated

**Authentication Flow:**
1. `login()` → API call → check `requiresTOTP`
2. If 2FA required: Return `{ requiresTOTP: true, tempToken }`
3. `loginWithTOTP()` → Complete 2FA → Set token and user

---

## 4. API Client (`lib/api.ts`)

### Token Management
```typescript
setToken(token: string | null): void  // Persists to localStorage
getToken(): string | null             // Retrieves from localStorage
```

### Authentication Endpoints
```typescript
api.register(data)           // POST /api/auth/register
api.login(data)              // POST /api/auth/login
api.loginWithTOTP(data)      // POST /api/auth/login/2fa
api.loginWithBackupCode(data) // POST /api/auth/login/2fa/backup
api.getMe()                  // GET /api/auth/me
api.updateSettings(data)     // PUT /api/auth/settings
```

### 2FA Management
```typescript
api.setup2FA()               // POST /api/auth/2fa/setup
api.verify2FA(code)          // POST /api/auth/2fa/verify
api.disable2FA(code)         // POST /api/auth/2fa/disable
api.regenerateBackupCodes(code) // POST /api/auth/2fa/backup-codes
```

### Resource Endpoints
```typescript
// Transactions
api.getTransactions(params)  // GET /api/transactions
api.createTransaction(data)  // POST /api/transactions
api.updateTransaction(id, data) // PUT /api/transactions/:id
api.deleteTransaction(id)    // DELETE /api/transactions/:id

// Budgets
api.getBudgets()             // GET /api/budgets
api.createBudget(data)       // POST /api/budgets

// Savings Goals
api.getSavingsGoals()        // GET /api/savings-goals
api.contributeSavingsGoal(id, amount) // POST /api/savings-goals/:id/contribute

// Debts
api.getDebts()               // GET /api/debts
api.getDebtSummary()         // GET /api/debts/summary
api.makeDebtPayment(id, amount, date) // POST /api/debts/:id/payment
api.getPayoffPlan(id, monthlyPayment?) // GET /api/debts/:id/payoff-plan

// Recurring
api.getRecurringTransactions() // GET /api/recurring
api.pauseRecurringTransaction(id) // POST /api/recurring/:id/pause

// Dashboard & Reports
api.getDashboard()           // GET /api/dashboard
api.getMonthlyReport(year, month) // GET /api/reports/monthly
api.getCategoryTrends(months?, limit?) // GET /api/reports/category-trends

// Interest Rates
api.getInterestRates(params) // GET /api/interest-rates
api.getBestRates(params)     // GET /api/interest-rates/best

// AI Chat
api.chat(message)            // POST /api/chat
```

---

## 5. Custom Hooks

### useCurrency (`hooks/use-currency.ts`)
```typescript
const {
  currency,
  currencyInfo,
  formatCurrency,       // formatCurrency(1000) → "$1,000.00"
  formatCurrencyCompact,
  formatAmount,
  formatCurrencyWithSign,
  getCurrencySymbol,
} = useCurrency()
```

### useDebounce (`hooks/use-debounce.ts`)
```typescript
const debouncedSearch = useDebounce(search, 300)
```

### useToast (`components/ui/use-toast.ts`)
```typescript
const { toast } = useToast()
toast({ title: "Success", description: "...", variant: "default" | "destructive" })
```

---

## 6. Data Fetching (React Query)

### Query Configuration
```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60000,           // 1 minute
      refetchOnWindowFocus: false,
    },
  },
})
```

### Query Key Convention
```typescript
["dashboard"]              // Single resource
["transactions", filters]  // Filtered resource
["upcoming-bills"]         // Specific data
```

### Usage Pattern
```typescript
const { data, isLoading } = useQuery<DashboardData>({
  queryKey: ["dashboard"],
  queryFn: () => api.getDashboard(),
})
```

---

## 7. Type Definitions

### Core Types
```typescript
interface User {
  id: string
  email: string
  name: string
  currency: string
  totpEnabled: boolean
  createdAt: string
}

interface Transaction {
  id: string
  userId: string
  type: "income" | "expense"
  amount: string
  currency: string
  category: string
  description: string
  date: string
  createdAt: string
}

interface BudgetWithSpent {
  // Budget fields...
  spent: string
  remaining: string
  percentage: number
}

interface DashboardData {
  totalIncome: string
  totalExpenses: string
  netCashFlow: string
  totalSavings: string
  totalDebt: string
  budgetSummary: BudgetWithSpent[]
  savingsGoals: SavingsGoal[]
  recentTransactions: Transaction[]
  expensesByCategory: Record<string, string>
  incomeVsExpenses: MonthlyComparison[]
}
```

---

## 8. Features Overview

| Feature | Page | Components |
|---------|------|------------|
| Dashboard | `/dashboard` | Stats cards, charts, recent transactions |
| Transactions | `/transactions` | Filters, list, CRUD, CSV export |
| Budgets | `/budgets` | Progress bars, rollover, alerts |
| Savings | `/savings` | Goal cards, contributions, projections |
| Debts | `/debts` | Summary, payoff calculator, timeline |
| Recurring | `/recurring` | Pause/resume, upcoming bills |
| Calendar | `/calendar` | Monthly view, bill highlighting |
| Rates | `/rates` | Bank comparisons, trends |
| Reports | `/reports` | Monthly analytics, anomaly detection |
| Settings | `/settings` | Profile, 2FA, notifications |

---

## 9. Key Patterns

### Protected Routes
```typescript
// Dashboard layout checks auth
useEffect(() => {
  if (!isAuthenticated) {
    router.push(`/${locale}/login`)
  }
}, [isAuthenticated])
```

### Form Submission
```typescript
const mutation = useMutation({
  mutationFn: (data) => api.createResource(data),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ["resources"] })
    toast({ title: "Success" })
  },
})
```

### Responsive Layout
```typescript
<main className="pt-16 lg:pt-0 lg:pl-64">
  <div className="p-4 md:p-6 lg:p-8">{children}</div>
</main>
```

### Internationalization
```typescript
const t = useTranslations('dashboard')
const locale = useLocale()
<span>{t('title')}</span>
<Link href={`/${locale}/settings`}>Settings</Link>
```

---

## 10. Dependencies

| Package | Purpose |
|---------|---------|
| Next.js 14 | App Router, SSR |
| React 18 | UI framework |
| Zustand | State management |
| TanStack React Query | Server state |
| Recharts | Data visualization |
| Tailwind CSS | Styling |
| Shadcn/ui | Component library |
| next-intl | i18n |
| Lucide React | Icons |

---

## Summary

- **12 Main Pages** + Auth pages
- **40+ Components** (UI + Feature)
- **1 Zustand Store** (Auth)
- **60+ API Methods**
- **2 Languages** (English, Vietnamese)
- **10 Supported Currencies**
