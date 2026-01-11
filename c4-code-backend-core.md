# C4 Code-Level Documentation: Backend Core Modules

## Overview

**Location:** `/backend/internal`
**Language:** Go
**Purpose:** Core infrastructure modules - models, config, errors, logging, scheduling, scraping

---

## 1. Data Models (`/internal/model`)

### User Model
```go
type User struct {
    ID              uuid.UUID
    Email           string
    PasswordHash    *string
    Name            string
    Currency        string      // Default: "USD"
    OAuthProvider   *string     // google, facebook
    OAuthID         *string
    AvatarURL       *string
    TOTPSecret      *string     // 2FA secret
    TOTPEnabled     bool
    TOTPBackupCodes []string
    TOTPVerifiedAt  *time.Time
    CreatedAt       time.Time
    UpdatedAt       time.Time
}
```

### Transaction Model
```go
type TransactionType string
const (
    TransactionTypeIncome  TransactionType = "income"
    TransactionTypeExpense TransactionType = "expense"
)

type Transaction struct {
    ID          uuid.UUID
    UserID      uuid.UUID
    Type        TransactionType
    Amount      decimal.Decimal
    Currency    string
    Category    string
    Description string
    Date        time.Time
    CreatedAt   time.Time
    UpdatedAt   time.Time
}
```

### Budget Model
```go
type Budget struct {
    ID                uuid.UUID
    UserID            uuid.UUID
    Category          string
    Amount            decimal.Decimal
    Currency          string
    Period            string          // "monthly", "weekly", "yearly"
    StartDate         time.Time
    EndDate           *time.Time
    EnableRollover    bool
    MaxRolloverAmount *decimal.Decimal
    RolloverAmount    decimal.Decimal
    CreatedAt         time.Time
    UpdatedAt         time.Time
}

type BudgetWithSpent struct {
    Budget
    Spent      decimal.Decimal
    Remaining  decimal.Decimal
    Percentage float64
}
```

### Debt Model
```go
type DebtType string
const (
    DebtTypeMortgage     DebtType = "mortgage"
    DebtTypeAutoLoan     DebtType = "auto_loan"
    DebtTypeStudentLoan  DebtType = "student_loan"
    DebtTypeCreditCard   DebtType = "credit_card"
    DebtTypePersonalLoan DebtType = "personal_loan"
    DebtTypeOther        DebtType = "other"
)

type Debt struct {
    ID             uuid.UUID
    UserID         uuid.UUID
    Name           string
    Type           DebtType
    OriginalAmount decimal.Decimal
    CurrentBalance decimal.Decimal
    InterestRate   decimal.Decimal // APR percentage
    MinimumPayment decimal.Decimal
    Currency       string
    DueDay         int
    StartDate      time.Time
    ExpectedPayoff *time.Time
    CreatedAt      time.Time
    UpdatedAt      time.Time
}

type PayoffPlan struct {
    DebtID           uuid.UUID
    CurrentBalance   decimal.Decimal
    MonthlyPayment   decimal.Decimal
    TotalInterest    decimal.Decimal
    TotalPayment     decimal.Decimal
    PayoffDate       time.Time
    MonthsToPayoff   int
    AmortizationPlan []AmortizationRow
}
```

### Savings Goal Model
```go
type SavingsGoal struct {
    ID            uuid.UUID
    UserID        uuid.UUID
    Name          string
    TargetAmount  decimal.Decimal
    CurrentAmount decimal.Decimal
    Currency      string
    TargetDate    *time.Time
    Color         string
    Icon          string
    CreatedAt     time.Time
    UpdatedAt     time.Time
}
```

### Recurring Transaction Model
```go
type RecurringFrequency string
const (
    FrequencyDaily    RecurringFrequency = "daily"
    FrequencyWeekly   RecurringFrequency = "weekly"
    FrequencyBiweekly RecurringFrequency = "biweekly"
    FrequencyMonthly  RecurringFrequency = "monthly"
    FrequencyYearly   RecurringFrequency = "yearly"
)

type RecurringTransaction struct {
    ID             uuid.UUID
    UserID         uuid.UUID
    Type           TransactionType
    Amount         decimal.Decimal
    Currency       string
    Category       string
    Description    string
    Frequency      RecurringFrequency
    StartDate      time.Time
    EndDate        *time.Time
    NextOccurrence time.Time
    LastGenerated  *time.Time
    IsActive       bool
    CreatedAt      time.Time
    UpdatedAt      time.Time
}
```

### Interest Rate Model
```go
type InterestRate struct {
    ID            int64
    BankCode      string
    BankName      string
    BankLogo      string
    ProductType   string          // "deposit"
    TermMonths    int
    TermLabel     string          // "12 tháng"
    Rate          decimal.Decimal
    MinAmount     decimal.Decimal
    MaxAmount     decimal.Decimal
    Currency      string          // "VND"
    EffectiveDate time.Time
    ScrapedAt     time.Time
    CreatedAt     time.Time
    UpdatedAt     time.Time
}

type Bank struct {
    Code    string
    Name    string
    NameVi  string
    Logo    string
    Website string
}
```

### Notification Models
```go
type NotificationType string
const (
    NotificationTypeBillReminder  NotificationType = "bill_reminder"
    NotificationTypeBudgetAlert   NotificationType = "budget_alert"
    NotificationTypeGoalMilestone NotificationType = "goal_milestone"
    NotificationTypeWeeklySummary NotificationType = "weekly_summary"
)

type NotificationPreferences struct {
    ID                     uuid.UUID
    UserID                 uuid.UUID
    BillRemindersEnabled   bool
    BillReminderDaysBefore int
    BudgetAlertsEnabled    bool
    BudgetAlertThreshold   int
    GoalMilestonesEnabled  bool
    WeeklySummaryEnabled   bool
    CreatedAt              time.Time
    UpdatedAt              time.Time
}
```

### Dashboard Model
```go
type DashboardData struct {
    TotalIncome        decimal.Decimal
    TotalExpenses      decimal.Decimal
    NetCashFlow        decimal.Decimal
    TotalSavings       decimal.Decimal
    TotalDebt          decimal.Decimal
    BudgetSummary      []BudgetWithSpent
    SavingsGoals       []SavingsGoal
    RecentTransactions []Transaction
    ExpensesByCategory map[string]decimal.Decimal
    IncomeVsExpenses   []MonthlyComparison
}
```

---

## 2. Configuration (`/internal/config`)

### Config Structure
```go
type Config struct {
    Port            string        // Default: "8080"
    Env             string        // "development" | "production"
    DatabaseURL     string
    JWTSecret       string
    AllowedOrigins  []string
    FrontendURL     string

    // OAuth
    GoogleClientID     string
    GoogleClientSecret string
    GoogleRedirectURI  string
    FacebookAppID      string
    FacebookAppSecret  string
    FacebookRedirectURI string

    // AI
    OpenAIAPIKey string
    EnableAIChat bool        // Default: true

    // Scraper
    ScraperEnabled  bool          // Default: true
    ScraperSchedule string        // Cron expression
    ScraperTimeout  time.Duration // Default: 5m

    // Web Push
    VAPIDPublicKey  string
    VAPIDPrivateKey string
    VAPIDSubject    string
}
```

### Environment Variables
| Variable | Default | Required |
|----------|---------|----------|
| `PORT` | 8080 | No |
| `ENV` | development | No |
| `DATABASE_URL` | postgres://localhost | No |
| `JWT_SECRET` | dev-secret | **Yes (prod)** |
| `ALLOWED_ORIGINS` | http://localhost:3000 | No |
| `GOOGLE_CLIENT_ID` | - | No |
| `OPENAI_API_KEY` | - | No |
| `VAPID_PUBLIC_KEY` | - | No |

---

## 3. Error Handling (`/internal/apperror`)

### Sentinel Errors
```go
var (
    ErrNotFound           = errors.New("resource not found")
    ErrUnauthorized       = errors.New("unauthorized")
    ErrForbidden          = errors.New("forbidden")
    ErrBadRequest         = errors.New("bad request")
    ErrConflict           = errors.New("conflict")
    ErrInternal           = errors.New("internal server error")
    ErrValidation         = errors.New("validation error")
    ErrInvalidCredentials = errors.New("invalid credentials")
)
```

### AppError Type
```go
type AppError struct {
    Err        error   // Original error (for logging)
    Message    string  // User-friendly message
    StatusCode int     // HTTP status code
    Field      string  // Optional field for validation
}

func (e *AppError) Error() string
func (e *AppError) Unwrap() error
```

### Constructor Functions
```go
func NotFound(resource string) *AppError      // 404
func BadRequest(message string) *AppError     // 400
func ValidationError(field, msg string) *AppError // 400
func Unauthorized(message string) *AppError   // 401
func Forbidden(message string) *AppError      // 403
func Conflict(message string) *AppError       // 409
func Internal(err error) *AppError            // 500
func Wrap(err error, message string) *AppError
```

### Utility Functions
```go
func GetStatusCode(err error) int
func GetMessage(err error) string
```

---

## 4. Structured Logging (`/internal/logger`)

### Initialization
```go
// Production: JSON logging
// Development: Text logging
func init() {
    if env == "production" {
        handler = slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo})
    } else {
        handler = slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelDebug})
    }
}
```

### Context-Based Logging
```go
func WithRequestID(ctx context.Context, requestID string) context.Context
func WithUserID(ctx context.Context, userID string) context.Context
func FromContext(ctx context.Context) *slog.Logger

// Usage
log := logger.FromContext(ctx)
log.Info("Creating transaction", slog.String("category", input.Category))
```

### Convenience Functions
```go
func Logger() *slog.Logger
func Info(msg string, args ...any)
func Error(msg string, args ...any)
func Debug(msg string, args ...any)
func Warn(msg string, args ...any)
```

---

## 5. Scheduler (`/internal/scheduler`)

### Configuration
```go
type Config struct {
    Schedule string        // Cron expression: "0 * * * *"
    Timeout  time.Duration // Default: 5 minutes
    Enabled  bool          // Default: true
}
```

### Scheduler Structure
```go
type Scheduler struct {
    cron        *cron.Cron
    rateService *service.InterestRateService
    config      Config
    logger      *slog.Logger
    entryID     cron.EntryID
}
```

### Lifecycle Methods
```go
func (s *Scheduler) Start() error
func (s *Scheduler) Stop() context.Context
func (s *Scheduler) RunNow()
func (s *Scheduler) GetNextRunTime() time.Time
func (s *Scheduler) GetLastRunTime() time.Time
func (s *Scheduler) IsRunning() bool
```

### Cron Format
```
0  *  *  *  *
┬  ┬  ┬  ┬  ┬
│  │  │  │  └─ Day of week (0-6)
│  │  │  └──── Month (1-12)
│  │  └─────── Day of month (1-31)
│  └────────── Hour (0-23)
└───────────── Minute (0-59)
```

---

## 6. Web Scraping System (`/internal/scraper`)

### Orchestrator Configuration
```go
type OrchestratorConfig struct {
    MinDelay        time.Duration // 2s between banks
    MaxDelay        time.Duration // 5s max delay
    RequestTimeout  time.Duration // 60s per request
    RetryConfig     RetryConfig
    MaxBrowserPages int           // 3 concurrent pages
    EnableParallel  bool
}
```

### Retry Configuration
```go
type RetryConfig struct {
    MaxAttempts  int           // 3
    InitialDelay time.Duration // 1s
    MaxDelay     time.Duration // 30s
    Multiplier   float64       // 2.0 (exponential backoff)
}
```

### Scrape Result
```go
type ScrapeResult struct {
    BankCode     string
    BankName     string
    Rates        []model.InterestRate
    Success      bool
    Error        error
    Duration     time.Duration
    RatesScraped int
}
```

### Supported Vietnamese Banks
| Code | Bank | Method |
|------|------|--------|
| vcb | Vietcombank | JSON from HTML |
| tcb | Techcombank | HTML parsing |
| mb | MB Bank | HTML parsing |
| bidv | BIDV | HTML parsing |
| vpbank | VPBank | HTML parsing |
| tpbank | TPBank | HTML parsing |
| acb | ACB | HTML parsing |
| agribank | Agribank | HTML parsing |
| sacombank | Sacombank | HTML parsing |
| hdbank | HDBank | HTML parsing |

### Bank Scraper Interface
```go
type BankScraper interface {
    BankCode() string
    BankName() string
    ScrapeRates(ctx context.Context) ([]model.InterestRate, error)
}

type BrowserScraper interface {
    BankScraper
    NeedsBrowser() bool
    ScrapeWithBrowser(ctx context.Context, page *rod.Page) ([]model.InterestRate, error)
}
```

### Metrics Collection
```go
type MetricsCollector struct {
    currentRun     map[string]*ScrapeMetrics
    lastRun        map[string]*ScrapeMetrics
    totalRuns      int
    successfulRuns int
    failedRuns     int
    lastRunTime    time.Time
}

type HealthStatus struct {
    Healthy        bool
    LastRunTime    time.Time
    NextRunTime    time.Time
    TotalBanks     int
    HealthyBanks   int
    UnhealthyBanks []string
    BankStatuses   map[string]string
    Message        string
}
```

### Scraper Errors
```go
var (
    ErrNetworkTimeout  = errors.New("network request timed out")
    ErrParsingFailed   = errors.New("failed to parse rate data")
    ErrInvalidResponse = errors.New("invalid response from bank")
    ErrRateLimited     = errors.New("rate limited by bank server")
    ErrBankUnavailable = errors.New("bank website unavailable")
    ErrNoDataFound     = errors.New("no interest rate data found")
)
```

### Browser Pool (`/internal/scraper/browser`)
```go
type Pool struct {
    browser  *rod.Browser
    pagePool chan *rod.Page
    maxPages int
}

func (p *Pool) Acquire(ctx context.Context) (*rod.Page, error)
func (p *Pool) Release(page *rod.Page)
func (p *Pool) Close() error
```

### PDF Parsing (`/internal/scraper/pdf`)
```go
func DownloadPDF(url string) (string, error)
func ExtractText(filePath string) (string, error)

type RateInfo struct {
    TermMonths int
    Rate       float64
    TermLabel  string
}

func ParseRateTable(text string) []RateInfo
```

---

## Dependencies

| Module | Purpose |
|--------|---------|
| `github.com/google/uuid` | UUID generation |
| `github.com/shopspring/decimal` | Precise decimal arithmetic |
| `github.com/robfig/cron/v3` | Cron job scheduling |
| `github.com/go-rod/rod` | Headless browser automation |
| `github.com/PuerkitoBio/goquery` | HTML parsing |
| `log/slog` | Structured logging (Go 1.21+) |

---

## Summary

- **Data Models:** 10+ entity types with relationships
- **Configuration:** 25+ environment variables
- **Error Handling:** HTTP-aware AppError with constructors
- **Logging:** Context-propagated structured logging
- **Scheduler:** Cron-based job scheduling
- **Scraping:** Multi-bank rate scraping with retry and metrics
