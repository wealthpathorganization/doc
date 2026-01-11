# C4 Code-Level Documentation: Backend Handlers

## Overview

**Location:** `/backend/internal/handler`
**Language:** Go
**Purpose:** HTTP request handling layer - receives requests, delegates to services, formats responses

The handler layer operates at the REST API boundary, implementing clean architecture: `handler → service → repository → model`.

---

## Core Infrastructure

### Middleware (`middleware.go`)

| Component | Type | Responsibility |
|-----------|------|----------------|
| `UserIDKey` | context.Key | Context key for authenticated user ID |
| `AuthMiddleware` | http.HandlerFunc | Bearer token validation and user context injection |
| `GetUserID` | Function | Extracts user ID from request context |

**Authentication Flow:**
```
HTTP Request → Extract Authorization header → Validate Bearer token →
Extract user ID from token → Inject into context → Next handler
```

### Response Handling (`response.go`)

```go
type ErrorResponse struct {
    Error string `json:"error"`
    Field string `json:"field,omitempty"`
}

// Response writers
respondJSON(w http.ResponseWriter, status int, data interface{})
respondError(w http.ResponseWriter, status int, message string)
respondAppError(w http.ResponseWriter, err *apperror.AppError)
```

---

## Handler Components

### 1. AuthHandler (`auth_handler.go`)

**Purpose:** User authentication, registration, and profile management

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/auth/register` | Register() | None | Create new user account |
| POST | `/auth/login` | Login() | None | Authenticate with email/password |
| GET | `/auth/me` | Me() | Bearer | Fetch authenticated user profile |
| PUT | `/auth/settings` | UpdateSettings() | Bearer | Update user profile settings |
| POST | `/auth/refresh` | RefreshToken() | Bearer | Refresh JWT token |
| POST | `/auth/login/2fa` | LoginWithTOTP() | None | Complete 2FA with TOTP code |
| POST | `/auth/login/2fa/backup` | LoginWithBackupCode() | None | Complete 2FA with backup code |

---

### 2. TransactionHandler (`transaction_handler.go`)

**Purpose:** Income and expense transaction management with filtering

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/transactions` | Create() | Bearer | Create new transaction |
| GET | `/transactions` | List() | Bearer | List transactions with filters |
| GET | `/transactions/{id}` | Get() | Bearer | Fetch single transaction |
| PUT | `/transactions/{id}` | Update() | Bearer | Update existing transaction |
| DELETE | `/transactions/{id}` | Delete() | Bearer | Delete transaction |

**Query Parameters (List):**
- `page`, `pageSize` - Pagination
- `type` - "income" or "expense"
- `category`, `categories` - Category filtering
- `search` - Description search
- `minAmount`, `maxAmount` - Amount range
- `datePreset`, `startDate`, `endDate` - Date filtering

---

### 3. BudgetHandler (`budget_handler.go`)

**Purpose:** Budget creation and spending tracking

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/budgets` | Create() | Bearer | Create new budget |
| GET | `/budgets` | List() | Bearer | List all budgets with spent amounts |
| GET | `/budgets/{id}` | Get() | Bearer | Fetch single budget |
| PUT | `/budgets/{id}` | Update() | Bearer | Update budget |
| DELETE | `/budgets/{id}` | Delete() | Bearer | Delete budget |

---

### 4. DebtHandler (`debt_handler.go`)

**Purpose:** Debt tracking and payoff planning

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/debts` | Create() | Bearer | Create new debt |
| GET | `/debts` | List() | Bearer | List all debts |
| GET | `/debts/{id}` | Get() | Bearer | Fetch single debt |
| PUT | `/debts/{id}` | Update() | Bearer | Update debt details |
| DELETE | `/debts/{id}` | Delete() | Bearer | Delete debt |
| POST | `/debts/{id}/payment` | MakePayment() | Bearer | Record payment |
| GET | `/debts/{id}/payoff-plan` | GetPayoffPlan() | Bearer | Calculate payoff schedule |
| GET | `/debts/summary` | GetSummary() | Bearer | Get debt summary |
| GET | `/debts/calculator` | InterestCalculator() | None | Calculate interest (public) |

---

### 5. SavingsGoalHandler (`savings_handler.go`)

**Purpose:** Savings goal tracking with contributions

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/savings-goals` | Create() | Bearer | Create new savings goal |
| GET | `/savings-goals` | List() | Bearer | List all goals with projections |
| GET | `/savings-goals/{id}` | Get() | Bearer | Fetch single goal |
| PUT | `/savings-goals/{id}` | Update() | Bearer | Update goal |
| DELETE | `/savings-goals/{id}` | Delete() | Bearer | Delete goal |
| POST | `/savings-goals/{id}/contribute` | Contribute() | Bearer | Add contribution |

---

### 6. RecurringHandler (`recurring_handler.go`)

**Purpose:** Recurring transaction management

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/recurring` | Create() | Bearer | Create recurring transaction |
| GET | `/recurring` | List() | Bearer | List all recurring transactions |
| GET | `/recurring/{id}` | Get() | Bearer | Fetch single recurring |
| PUT | `/recurring/{id}` | Update() | Bearer | Update recurring |
| DELETE | `/recurring/{id}` | Delete() | Bearer | Delete recurring |
| POST | `/recurring/{id}/pause` | Pause() | Bearer | Pause recurring |
| POST | `/recurring/{id}/resume` | Resume() | Bearer | Resume paused |
| GET | `/recurring/upcoming` | Upcoming() | Bearer | Get next 10 upcoming bills |

---

### 7. DashboardHandler (`dashboard_handler.go`)

**Purpose:** Aggregated financial overview

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| GET | `/dashboard` | GetDashboard() | Bearer | Current month dashboard |
| GET | `/dashboard/monthly/{year}/{month}` | GetMonthlyDashboard() | Bearer | Specific month dashboard |

---

### 8. ReportHandler (`report_handler.go`)

**Purpose:** Financial analytics and trends

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| GET | `/reports/monthly` | GetMonthlyReport() | Bearer | Monthly financial report |
| GET | `/reports/category-trends` | GetCategoryTrends() | Bearer | Category spending trends |

---

### 9. AIHandler (`ai_handler.go`)

**Purpose:** AI-powered financial advisor

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/chat` | Chat() | Bearer | Send message to AI assistant |

---

### 10. TOTPHandler (`totp_handler.go`)

**Purpose:** Two-factor authentication management

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| POST | `/auth/2fa/setup` | Setup() | Bearer | Initialize 2FA |
| POST | `/auth/2fa/verify` | Verify() | Bearer | Verify and enable 2FA |
| POST | `/auth/2fa/disable` | Disable() | Bearer | Disable 2FA |
| POST | `/auth/2fa/backup-codes` | RegenerateBackupCodes() | Bearer | Generate new backup codes |

---

### 11. OAuthHandler (`oauth_handler.go`)

**Purpose:** OAuth provider integration

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| GET | `/auth/oauth/{provider}` | OAuthLogin() | None | Initiate OAuth flow |
| GET | `/auth/oauth/{provider}/callback` | OAuthCallback() | None | Handle OAuth callback |
| POST | `/auth/oauth/{provider}/token` | OAuthToken() | None | Token-based OAuth login |

---

### 12. ExportHandler (`export_handler.go`)

**Purpose:** Data export (CSV, PDF)

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| GET | `/transactions/export/csv` | ExportTransactionsCSV() | Bearer | Export transactions to CSV |
| GET | `/reports/monthly/{year}/{month}/export/pdf` | ExportMonthlyReportPDF() | Bearer | Export report to PDF |

---

### 13. InterestRateHandler (`interest_rate_handler.go`)

**Purpose:** Vietnamese bank interest rate data

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| GET | `/interest-rates` | ListRates() | None | List rates with filters |
| GET | `/interest-rates/best` | GetBestRates() | None | Top rates for term |
| GET | `/interest-rates/compare` | CompareRates() | None | Compare rates across banks |
| GET | `/interest-rates/banks` | GetBanks() | None | List supported banks |
| GET | `/interest-rates/history` | GetHistory() | None | Historical rate data |
| POST | `/interest-rates/seed` | SeedRates() | None | Populate sample rates |
| POST | `/interest-rates/scrape` | ScrapeRates() | None | Scrape live rates |
| GET | `/interest-rates/scraper-health` | GetScraperHealth() | None | Scraper status |

---

### 14. CalendarHandler (`calendar_handler.go`)

**Purpose:** Recurring transactions calendar view

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| GET | `/recurring/calendar` | GetCalendar() | Bearer | Monthly calendar view |

---

### 15. PushHandler (`push_handler.go`)

**Purpose:** Web push notification management

**Endpoints:**

| Method | Path | Handler | Auth | Purpose |
|--------|------|---------|------|---------|
| GET | `/api/notifications/vapid-public-key` | GetVAPIDPublicKey() | None | Get VAPID key |
| POST | `/api/notifications/subscribe` | Subscribe() | Bearer | Subscribe to push |
| DELETE | `/api/notifications/unsubscribe` | Unsubscribe() | Bearer | Unsubscribe |
| GET | `/api/notifications/preferences` | GetPreferences() | Bearer | Get notification prefs |
| PUT | `/api/notifications/preferences` | UpdatePreferences() | Bearer | Update preferences |

---

## Cross-Cutting Concerns

### Authentication Pattern
```
Authorization: Bearer <JWT_TOKEN>
```

Protected endpoints require valid JWT token in Authorization header.

### Error Response Format
```json
{
    "error": "descriptive error message",
    "field": "optional field name for validation errors"
}
```

### Status Code Mapping
- 200: OK
- 201: Created
- 204: No Content
- 400: Bad Request
- 401: Unauthorized
- 404: Not Found
- 409: Conflict
- 500: Internal Server Error

### Data Type Standards
- **Monetary Amounts:** `decimal.Decimal` (shopspring/decimal)
- **Entity IDs:** `uuid.UUID`
- **Dates:** `time.Time` (parsed from "2006-01-02" format)

---

## Dependencies

All handlers follow dependency injection pattern:

```go
type Handler struct {
    service ServiceInterface
}

func NewHandler(service ServiceInterface) *Handler {
    return &Handler{service: service}
}
```

---

## Summary

- **17 Handler Classes** covering all application features
- **50+ HTTP Endpoints** for CRUD and specialized operations
- **Consistent Patterns** for authentication, error handling, and responses
- **Service Layer Abstraction** enables testability
- **Strong Type Safety** using decimal.Decimal and uuid.UUID
