# C4 Code-Level Documentation: Backend Repositories

## Overview

**Location:** `/backend/internal/repository`
**Language:** Go
**Purpose:** Data access layer - database operations and queries

The repository layer provides database abstraction using `sqlx` for PostgreSQL access.

---

## Architecture

### Pattern
```go
type Repository struct {
    db *sqlx.DB
}

func NewRepository(db *sqlx.DB) *Repository {
    return &Repository{db: db}
}
```

### Conventions
- All methods accept `context.Context` as first parameter
- Uses parameterized queries (`$1, $2`) to prevent SQL injection
- `uuid.UUID` for entity IDs
- `decimal.Decimal` for monetary values
- Consistent error handling with sentinel errors

---

## Repositories

### 1. UserRepository

**Table:** `users`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, user) error` | INSERT |
| `GetByEmail` | `(ctx, email) (*User, error)` | SELECT WHERE email |
| `GetByID` | `(ctx, id) (*User, error)` | SELECT WHERE id |
| `Update` | `(ctx, user) error` | UPDATE |
| `EmailExists` | `(ctx, email) (bool, error)` | SELECT EXISTS |
| `UpdateLastLogin` | `(ctx, id) error` | UPDATE last_login |
| `GetOrCreateByOAuth` | `(ctx, user) (*User, error)` | UPSERT |
| `GetByOAuth` | `(ctx, provider, oauthID) (*User, error)` | SELECT WHERE oauth |
| `UpdateTOTPSecret` | `(ctx, userID, secret) error` | UPDATE totp_secret |
| `EnableTOTP` | `(ctx, userID, backupCodes) error` | UPDATE totp_enabled |
| `DisableTOTP` | `(ctx, userID) error` | UPDATE totp_enabled=false |

---

### 2. TransactionRepository

**Table:** `transactions`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, tx) error` | INSERT |
| `GetByID` | `(ctx, id) (*Transaction, error)` | SELECT WHERE id |
| `List` | `(ctx, userID, filters) ([]Transaction, error)` | SELECT with filters |
| `Update` | `(ctx, tx) error` | UPDATE |
| `Delete` | `(ctx, id, userID) error` | DELETE |
| `GetMonthlyTotals` | `(ctx, userID, year, month) (income, expense, error)` | SUM GROUP BY type |
| `GetExpensesByCategory` | `(ctx, userID, start, end) (map[string]Decimal, error)` | SUM GROUP BY category |
| `GetSpentByCategory` | `(ctx, userID, category, start, end) (Decimal, error)` | SUM WHERE category |
| `GetRecentTransactions` | `(ctx, userID, limit) ([]Transaction, error)` | SELECT ORDER BY date LIMIT |

**Filter Support:**
- Type (income/expense)
- Category/Categories
- Date range
- Amount range
- Search (description ILIKE)
- Pagination (page, pageSize)

---

### 3. BudgetRepository

**Table:** `budgets`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, budget) error` | INSERT |
| `GetByID` | `(ctx, id) (*Budget, error)` | SELECT WHERE id |
| `List` | `(ctx, userID) ([]Budget, error)` | SELECT WHERE user_id |
| `GetActiveForUser` | `(ctx, userID) ([]Budget, error)` | SELECT WHERE active |
| `Update` | `(ctx, budget) error` | UPDATE |
| `Delete` | `(ctx, id, userID) error` | DELETE |

---

### 4. DebtRepository

**Tables:** `debts`, `debt_payments`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, debt) error` | INSERT |
| `GetByID` | `(ctx, id) (*Debt, error)` | SELECT WHERE id |
| `List` | `(ctx, userID) ([]Debt, error)` | SELECT WHERE user_id |
| `Update` | `(ctx, debt) error` | UPDATE |
| `Delete` | `(ctx, id, userID) error` | DELETE |
| `RecordPayment` | `(ctx, payment) error` | INSERT (transaction) |
| `GetTotalDebt` | `(ctx, userID) (Decimal, error)` | SUM(current_balance) |

**Transaction Support:** `RecordPayment` uses database transaction to atomically record payment and update balance.

---

### 5. SavingsGoalRepository

**Table:** `savings_goals`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, goal) error` | INSERT |
| `GetByID` | `(ctx, id) (*SavingsGoal, error)` | SELECT WHERE id |
| `List` | `(ctx, userID) ([]SavingsGoal, error)` | SELECT WHERE user_id |
| `Update` | `(ctx, goal) error` | UPDATE |
| `Delete` | `(ctx, id, userID) error` | DELETE |
| `AddContribution` | `(ctx, id, userID, amount) error` | UPDATE current_amount += |
| `GetTotalSavings` | `(ctx, userID) (Decimal, error)` | SUM(current_amount) |

---

### 6. RecurringRepository

**Table:** `recurring_transactions`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, rt) error` | INSERT |
| `GetByID` | `(ctx, id) (*RecurringTransaction, error)` | SELECT WHERE id |
| `GetByUserID` | `(ctx, userID) ([]RecurringTransaction, error)` | SELECT WHERE user_id |
| `Update` | `(ctx, rt) error` | UPDATE |
| `Delete` | `(ctx, id) error` | DELETE |
| `GetUpcoming` | `(ctx, userID, limit) ([]UpcomingBill, error)` | SELECT WHERE active ORDER BY next_occurrence |
| `GetDueTransactions` | `(ctx, now) ([]RecurringTransaction, error)` | SELECT WHERE due |
| `UpdateLastGenerated` | `(ctx, id, lastGenerated, nextOccurrence) error` | UPDATE |

---

### 7. InterestRateRepository

**Tables:** `interest_rates`, `interest_rate_history`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, rate) error` | INSERT |
| `CreateBulk` | `(ctx, rates) error` | BULK INSERT |
| `Upsert` | `(ctx, rate) error` | INSERT ON CONFLICT UPDATE |
| `GetByBankAndTerm` | `(ctx, bank, type, term) (*InterestRate, error)` | SELECT |
| `List` | `(ctx, type, term, bank) ([]InterestRate, error)` | SELECT with filters |
| `GetBestRates` | `(ctx, type, term, limit) ([]InterestRate, error)` | SELECT ORDER BY rate DESC |
| `GetHistory` | `(ctx, bank, type, term, days) ([]RateHistoryEntry, error)` | SELECT history |

---

### 8. RateSubscriptionRepository

**Tables:** `rate_subscriptions`, `rate_notifications`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `Create` | `(ctx, sub) error` | INSERT |
| `GetByUserID` | `(ctx, userID) ([]RateSubscription, error)` | SELECT WHERE user_id |
| `Delete` | `(ctx, id, userID) error` | DELETE |
| `GetActiveSubscriptions` | `(ctx) ([]RateSubscription, error)` | SELECT WHERE active |
| `UpdateLastNotified` | `(ctx, id, rate) error` | UPDATE |
| `LogNotification` | `(ctx, notification) error` | INSERT notification |

---

### 9. PushRepository

**Tables:** `push_subscriptions`, `notification_preferences`, `notification_log`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `CreateSubscription` | `(ctx, sub) error` | INSERT |
| `GetSubscriptionsByUserID` | `(ctx, userID) ([]PushSubscription, error)` | SELECT WHERE user_id |
| `GetAllActiveSubscriptions` | `(ctx) ([]PushSubscription, error)` | SELECT all |
| `DeleteSubscription` | `(ctx, userID, endpoint) error` | DELETE |
| `DeleteSubscriptionByEndpoint` | `(ctx, endpoint) error` | DELETE WHERE endpoint |
| `GetPreferences` | `(ctx, userID) (*NotificationPreferences, error)` | SELECT |
| `UpsertPreferences` | `(ctx, prefs) error` | INSERT ON CONFLICT UPDATE |
| `LogNotification` | `(ctx, log) error` | INSERT |
| `HasRecentNotification` | `(ctx, userID, type, refID, refDate) (bool, error)` | SELECT EXISTS |

---

### 10. ReportRepository

**Table:** `transactions`, `users`

**Methods:**

| Method | Signature | SQL Operation |
|--------|-----------|---------------|
| `GetMonthlyTotals` | `(ctx, userID, year, month) (income, expense, error)` | SUM GROUP BY type |
| `GetTopExpenseCategories` | `(ctx, userID, year, month, limit) ([]CategoryTotal, error)` | SUM GROUP BY category |
| `GetCategoryAverageForPeriod` | `(ctx, userID, category, start, end) (avg, count, error)` | AVG, COUNT |
| `GetCategoryAmountForMonth` | `(ctx, userID, category, year, month) (Decimal, error)` | SUM |
| `GetCategoryTrendsData` | `(ctx, userID, start, end, limit) ([]CategoryMonthlyAmount, error)` | SUM GROUP BY month, category |
| `GetDistinctExpenseCategories` | `(ctx, userID, start, end) ([]string, error)` | SELECT DISTINCT |
| `GetDistinctIncomeCategories` | `(ctx, userID, start, end) ([]string, error)` | SELECT DISTINCT |
| `GetUserCurrency` | `(ctx, userID) (string, error)` | SELECT currency FROM users |

---

## Query Patterns

### Filtering with Dynamic WHERE
```go
query := `SELECT * FROM transactions WHERE user_id = $1`
args := []interface{}{userID}
argCount := 1

if filters.Type != "" {
    argCount++
    query += fmt.Sprintf(" AND type = $%d", argCount)
    args = append(args, filters.Type)
}
```

### Aggregation
```go
SELECT
    COALESCE(SUM(CASE WHEN type = 'income' THEN amount ELSE 0 END), 0) as income,
    COALESCE(SUM(CASE WHEN type = 'expense' THEN amount ELSE 0 END), 0) as expenses
FROM transactions
WHERE user_id = $1 AND EXTRACT(YEAR FROM date) = $2 AND EXTRACT(MONTH FROM date) = $3
```

### Upsert Pattern
```go
INSERT INTO interest_rates (bank_code, product_type, term_months, rate, ...)
VALUES ($1, $2, $3, $4, ...)
ON CONFLICT (bank_code, product_type, term_months)
DO UPDATE SET rate = EXCLUDED.rate, updated_at = NOW()
```

---

## Error Handling

### Sentinel Errors
```go
var (
    ErrNotFound = errors.New("not found")
    ErrUserNotFound = errors.New("user not found")
    ErrTransactionNotFound = errors.New("transaction not found")
)
```

### Not Found Detection
```go
if err == sql.ErrNoRows {
    return nil, ErrNotFound
}
```

---

## Indexes

Key indexes for performance:

| Table | Index | Columns |
|-------|-------|---------|
| transactions | idx_transactions_user_date | user_id, date |
| transactions | idx_transactions_user_type | user_id, type |
| budgets | idx_budgets_user | user_id |
| savings_goals | idx_savings_user | user_id |
| debts | idx_debts_user | user_id |
| recurring_transactions | idx_recurring_user | user_id |
| interest_rates | idx_rates_bank_term | bank_code, term_months |

---

## Summary

- **10 Repository Classes** for all domain entities
- **PostgreSQL** via sqlx with parameterized queries
- **Consistent Patterns** for CRUD operations
- **Aggregation Queries** for reports and dashboards
- **Upsert Support** for rate subscriptions and preferences
- **Transaction Support** for atomic operations (debt payments)
