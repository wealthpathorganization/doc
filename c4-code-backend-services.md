# C4 Code-Level Documentation: Backend Services

## Overview

**Location:** `/backend/internal/service`
**Language:** Go
**Purpose:** Business logic layer - orchestrates operations between handlers and repositories

The service layer enforces business rules, coordinates repository operations, and provides domain-specific calculations.

---

## Service Architecture

### Pattern
```
HTTP Handler
    ↓
Service (depends on Repository interfaces)
    ↓
Repository (concrete implementations)
    ↓
Database
```

---

## Services

### 1. UserService (`user_service.go`)

**Purpose:** Authentication, user accounts, profile management

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Register` | `(ctx, input) (*AuthResponse, error)` | Create new user |
| `Login` | `(ctx, input) (*AuthResponse, error)` | Authenticate user |
| `LoginWithTOTP` | `(ctx, tempToken, code) (*AuthResponse, error)` | Complete 2FA login |
| `LoginWithBackupCode` | `(ctx, tempToken, code) (*AuthResponse, error)` | Login with backup code |
| `GetByID` | `(ctx, id) (*User, error)` | Get user profile |
| `UpdateSettings` | `(ctx, userID, input) (*User, error)` | Update settings |
| `RefreshToken` | `(ctx, userID) (*AuthResponse, error)` | Refresh JWT |
| `OAuthLogin` | `(ctx, provider, code) (*AuthResponse, error)` | OAuth authentication |

**Business Logic:**
- Password hashing using bcrypt
- JWT token generation (7-day expiry)
- 2FA flow with temporary tokens (5-minute expiry)
- Currency validation against supported codes
- OAuth provider integration

---

### 2. TransactionService (`transaction_service.go`)

**Purpose:** Financial transaction CRUD with filtering

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Create` | `(ctx, userID, input) (*Transaction, error)` | Create transaction |
| `Get` | `(ctx, id) (*Transaction, error)` | Get by ID |
| `List` | `(ctx, userID, input) ([]Transaction, error)` | List with filters |
| `Update` | `(ctx, id, userID, input) (*Transaction, error)` | Update transaction |
| `Delete` | `(ctx, id, userID) error` | Delete transaction |

**Business Logic:**
- Currency validation and default to USD
- Date preset resolution (last7days, last30days, etc.)
- Pagination with max 100 items per page
- User ownership verification

---

### 3. BudgetService (`budget_service.go`)

**Purpose:** Budget management with spending tracking

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Create` | `(ctx, userID, input) (*Budget, error)` | Create budget |
| `List` | `(ctx, userID) ([]Budget, error)` | List budgets |
| `ListWithSpent` | `(ctx, userID) ([]BudgetWithSpent, error)` | List with spending |
| `Update` | `(ctx, id, userID, input) (*Budget, error)` | Update budget |
| `Delete` | `(ctx, id, userID) error` | Delete budget |

**Business Logic:**
- Period calculations (weekly, monthly, yearly)
- Rollover amount tracking
- Spent percentage computation

---

### 4. DebtService (`debt_service.go`)

**Purpose:** Debt tracking and payoff calculations

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Create` | `(ctx, userID, input) (*Debt, error)` | Create debt |
| `MakePayment` | `(ctx, debtID, userID, input) (*Debt, error)` | Record payment |
| `GetPayoffPlan` | `(ctx, id, monthlyPayment) (*PayoffPlan, error)` | Calculate payoff |
| `CalculateInterest` | `(input) (*InterestCalculatorResult, error)` | Amortization |
| `GetDebtSummary` | `(ctx, userID) (*DebtSummary, error)` | Aggregate summary |

**Business Logic:**
- Interest rate stored as APR percentage
- Monthly rate = APR / 100 / 12
- Payment split: Interest = Balance × Monthly Rate
- 30-year (360 month) cap on projections
- Amortization formula: M = P × [r(1+r)^n] / [(1+r)^n - 1]

---

### 5. SavingsGoalService (`savings_service.go`)

**Purpose:** Savings goal tracking with projections

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Create` | `(ctx, userID, input) (*SavingsGoal, error)` | Create goal |
| `Contribute` | `(ctx, id, userID, amount) (*SavingsGoal, error)` | Add contribution |
| `ListWithProjections` | `(ctx, userID) ([]SavingsGoalWithProjection, error)` | Goals with projections |

**Projection Calculations:**
```
MonthlyContributionRate = CurrentAmount / MonthsSinceCreation
MonthsToCompletion = Remaining / MonthlyRate
EstimatedCompletionDate = Now + MonthsToCompletion
IsOnTrack = EstimatedCompletionDate <= TargetDate
```

---

### 6. RecurringService (`recurring_service.go`)

**Purpose:** Recurring transaction management

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Create` | `(ctx, userID, input) (*RecurringTransaction, error)` | Create recurring |
| `Pause` | `(ctx, userID, id) (*RecurringTransaction, error)` | Pause recurring |
| `Resume` | `(ctx, userID, id) (*RecurringTransaction, error)` | Resume paused |
| `GetUpcoming` | `(ctx, userID, limit) ([]UpcomingBill, error)` | Get upcoming bills |
| `ProcessDueTransactions` | `(ctx) (int, error)` | Generate due transactions (cron) |

**Frequency Calculations:**
- Daily: +1 day
- Weekly: +7 days
- Biweekly: +14 days
- Monthly: +1 month
- Yearly: +1 year

---

### 7. DashboardService (`dashboard_service.go`)

**Purpose:** Aggregate financial data for dashboard

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `GetDashboard` | `(ctx, userID) (*DashboardData, error)` | Current month |
| `GetMonthlyDashboard` | `(ctx, userID, year, month) (*DashboardData, error)` | Specific month |

**Aggregations:**
- Income and expenses for month
- Net cash flow calculation
- Budget progress (spent/remaining/percentage)
- 6-month income vs expenses trend
- Last 10 transactions
- Total savings and debt

---

### 8. ReportService (`report_service.go`)

**Purpose:** Financial analytics with anomaly detection

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `GetMonthlyReport` | `(ctx, userID, year, month) (*MonthlyReport, error)` | Monthly report |
| `GetCategoryTrends` | `(ctx, userID, months, limit) (*CategoryTrendsResponse, error)` | Spending trends |

**Anomaly Detection:**
- Looks back 3 months
- Threshold: 50% increase triggers anomaly
- Severity: "warning" (50-100%), "critical" (>100%)
- Detects unusual expenses and missed income

**Trend Analysis:**
- Compares current month to previous
- "improving": Savings up >10% or expenses down >5%
- "declining": Savings down >10% or expenses up >15%

---

### 9. AIService (`ai_service.go`)

**Purpose:** Natural language processing for financial actions

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Chat` | `(ctx, userID, req) (*ChatResponse, error)` | Process message |

**Intent Actions:**
- `add_transaction`: Create income/expense
- `add_budget`: Create budget
- `add_savings_goal`: Create savings goal
- `query`: Information request
- `unknown`: Unrecognized command

**External:** OpenAI gpt-4o-mini

---

### 10. TOTPService (`totp_service.go`)

**Purpose:** Two-factor authentication

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Setup` | `(ctx, userID) (*TOTPSetupResponse, error)` | Generate secret |
| `Verify` | `(ctx, userID, code) ([]string, error)` | Verify and enable |
| `ValidateCode` | `(ctx, userID, code) error` | Validate TOTP code |
| `ValidateBackupCode` | `(ctx, userID, code) error` | Validate backup code |
| `Disable` | `(ctx, userID, code) error` | Disable 2FA |
| `RegenerateBackupCodes` | `(ctx, userID, code) ([]string, error)` | New backup codes |

**Features:**
- 32-byte random TOTP secrets
- QR code URL generation
- 10 backup codes on enable
- One-time use backup codes

---

### 11. InterestRateService (`interest_rate_service.go`)

**Purpose:** Interest rate data and scraping

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `ScrapeAndUpdateRates` | `(ctx) (int, error)` | Scrape all banks |
| `ListRates` | `(ctx, type, term, bank) ([]InterestRate, error)` | List rates |
| `GetBestRates` | `(ctx, type, term, limit) ([]InterestRate, error)` | Top rates |
| `CompareRates` | `(ctx, type, term) ([]InterestRate, error)` | Compare banks |
| `GetBanks` | `() []Bank` | Supported banks |
| `GetRateHistory` | `(ctx, bank, type, term, days) ([]RateHistoryEntry, error)` | History |

**Supported Banks:** Vietcombank, Techcombank, MB Bank, BIDV, VPBank, TPBank, ACB, Sacombank

---

### 12. NotificationService (`notification_service.go`)

**Purpose:** Interest rate change notifications

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Subscribe` | `(ctx, userID, input) (*RateSubscription, error)` | Subscribe to alerts |
| `Unsubscribe` | `(ctx, userID, id) error` | Remove subscription |
| `CheckAndNotify` | `(ctx) (int, error)` | Check rates, send notifications |

---

### 13. PushNotificationService (`push_notification_service.go`)

**Purpose:** Web Push notifications

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Subscribe` | `(ctx, userID, endpoint, p256dh, auth, userAgent) (*PushSubscription, error)` | Register device |
| `Unsubscribe` | `(ctx, userID, endpoint) error` | Remove subscription |
| `SendBillReminder` | `(ctx, userID, billName, amount, dueDate, recurringID) error` | Bill reminder |
| `SendBudgetAlert` | `(ctx, userID, category, percentage, budgetID) error` | Budget alert |
| `SendGoalMilestone` | `(ctx, userID, goalName, percentage, goalID) error` | Goal milestone |

---

### 14. ExportService (`export_service.go`)

**Purpose:** Data export (CSV, PDF)

**Key Methods:**

| Method | Signature | Purpose |
|--------|-----------|---------|
| `ExportTransactionsCSV` | `(ctx, userID, filters) ([]byte, error)` | CSV export |
| `ExportMonthlyReportPDF` | `(reportData) ([]byte, error)` | PDF report |

**CSV Columns:** Date, Type, Category, Amount, Currency, Description

---

## Error Handling

### Sentinel Errors
```go
var (
    ErrInvalidCredentials = errors.New("invalid credentials")
    ErrEmailTaken = errors.New("email already taken")
    ErrTransactionNotFound = errors.New("transaction not found")
    // etc.
)
```

### Error Wrapping
```go
return nil, fmt.Errorf("creating transaction: %w", err)
```

---

## Data Type Conventions

| Type | Usage |
|------|-------|
| `uuid.UUID` | Entity identifiers |
| `decimal.Decimal` | Monetary amounts |
| `time.Time` | Timestamps |
| `string` | Categories, types |

---

## Summary

- **14 Domain Services** covering all business logic
- **Clean Architecture** with interface-based design
- **Comprehensive Calculations** for financial projections
- **Error Handling** with context wrapping
- **External Integrations** (OpenAI, OAuth, Web Push)
