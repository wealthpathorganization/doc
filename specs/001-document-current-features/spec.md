# Feature Specification: WealthPath Personal Finance Application

**Feature Branch**: `001-document-current-features`  
**Created**: 2026-02-19  
**Status**: Draft  
**Input**: User description: "Document all current WealthPath features including transaction management, budgets, savings goals, debt management, recurring transactions, reports, AI assistant, interest rates, authentication, notifications, and data export"

## Clarifications

### Session 2026-02-19

- Q: What features are explicitly out of scope for this specification? → A: Bank account linking, family/shared budgets, premium tier, and multi-account support are out of scope.
- Q: What is the data retention and deletion policy for user financial data? → A: No formal retention policy; data persists indefinitely until user deletes their account.
- Q: What level of observability is required for the system? → A: Comprehensive: structured logging, distributed tracing, dashboards, and alerting on error rate thresholds.
- Q: What are the disaster recovery and backup expectations? → A: Daily automated database backups, 30-day retention, recovery target under 4 hours (RTO), max 24 hours data loss (RPO).

## Out of Scope

The following capabilities are explicitly excluded from this specification. They are recognized as potential future enhancements but are not part of the current feature set:

- **Bank account linking** (automatic transaction import from connected bank accounts)
- **Family/shared budgets** (multi-user household financial management)
- **Premium tier** (paid subscription with gated advanced features)
- **Multi-account support** (separate financial accounts/wallets within a single user)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Daily Transaction Tracking (Priority: P1)

An individual user records daily income and expenses to maintain an accurate picture of their finances. They open the app (web or mobile), tap "Add Transaction", select income or expense type, enter the amount, choose a category (e.g., Food & Dining), add an optional description, and save. The dashboard updates immediately to reflect the new transaction. Users can also list, filter by date/category/amount/type, search by description, edit, and delete transactions.

**Why this priority**: Transaction tracking is the foundational feature -- all other features (budgets, reports, savings) depend on accurate transaction data.

**Independent Test**: Can be fully tested by creating, listing, filtering, editing, and deleting transactions. Delivers immediate value as a standalone expense tracker.

**Acceptance Scenarios**:

1. **Given** a logged-in user, **When** they create an expense transaction with amount 150,000 VND in category "Food & Dining", **Then** the transaction is saved and appears in the transaction list with correct details.
2. **Given** a user with existing transactions, **When** they filter by type "expense" and category "Food & Dining" for the last 30 days, **Then** only matching transactions are returned with correct pagination.
3. **Given** a user viewing a transaction, **When** they update the amount and category, **Then** the changes are persisted and reflected across dashboard and reports.
4. **Given** a user, **When** they delete a transaction, **Then** it is permanently removed and totals are recalculated.
5. **Given** a mobile user with no internet connection, **When** they create a transaction, **Then** it is saved locally and automatically synced when connectivity is restored.

---

### User Story 2 - Budget Management with Alerts (Priority: P1)

A user sets category-based spending limits to control their finances. They create budgets for categories like "Food", "Transport", "Entertainment" with monthly, weekly, or yearly periods. The system tracks actual spending against each budget and displays progress (spent amount, remaining, percentage). When spending approaches or exceeds the limit, the user receives a push notification alert. Budgets support rollover of unused amounts to the next period.

**Why this priority**: Budget tracking is the second most-used feature after transactions and directly supports the core goal of financial control.

**Independent Test**: Can be tested by creating budgets, recording transactions in budgeted categories, and verifying spent amounts and alert thresholds.

**Acceptance Scenarios**:

1. **Given** a logged-in user, **When** they create a monthly budget of 5,000,000 VND for "Food & Dining", **Then** the budget appears in the budget list with 0% spent.
2. **Given** a budget exists for "Food & Dining", **When** the user records food expenses totaling 4,500,000 VND, **Then** the budget shows 90% spent and a budget alert notification is triggered (based on user-configured threshold).
3. **Given** a budget with rollover enabled and 500,000 VND unspent, **When** the new period begins, **Then** the rollover amount is added to the new period's budget (capped by optional max rollover amount).
4. **Given** a user, **When** they update a budget's amount or period, **Then** the spent calculations adjust accordingly.

---

### User Story 3 - Savings Goals with Projections (Priority: P2)

A user creates savings goals (e.g., "Vacation Fund" targeting 20,000,000 VND by December) and tracks progress through contributions. The system calculates monthly contribution rate, estimated completion date, and whether the user is on track to meet their target date.

**Why this priority**: Savings goals represent forward-looking financial planning, building on the transaction foundation.

**Independent Test**: Can be tested by creating a goal, making contributions, and verifying projection accuracy.

**Acceptance Scenarios**:

1. **Given** a logged-in user, **When** they create a savings goal "Vacation" with target 20,000,000 VND and target date December 2026, **Then** the goal appears with 0% progress and an estimated monthly contribution needed.
2. **Given** a savings goal with current amount 5,000,000 VND created 2 months ago, **When** the user views projections, **Then** the system shows monthly contribution rate (2,500,000 VND/month), estimated completion date, and on-track status.
3. **Given** a savings goal, **When** the user adds a contribution of 3,000,000 VND, **Then** the current amount increases and projections recalculate.
4. **Given** a savings goal at 50% completion, **When** the milestone is reached, **Then** the user receives a goal milestone push notification.

---

### User Story 4 - Debt Management and Payoff Planning (Priority: P2)

A user tracks debts (mortgage, auto loan, student loan, credit card, personal loan) with details including original amount, current balance, interest rate (APR), and minimum payment. The system provides payoff plans with amortization schedules, showing total interest, payoff date, and how extra payments reduce cost.

**Why this priority**: Debt management completes the financial picture alongside income/expense tracking and savings.

**Independent Test**: Can be tested by creating debts, recording payments, and verifying amortization calculations.

**Acceptance Scenarios**:

1. **Given** a logged-in user, **When** they create a credit card debt with balance 50,000,000 VND at 18% APR and minimum payment 1,500,000 VND, **Then** the debt is saved with correct details and a debt summary is updated.
2. **Given** an existing debt, **When** the user requests a payoff plan with monthly payment of 2,000,000 VND, **Then** the system returns months to payoff, total interest, total payment, payoff date, and a full amortization schedule.
3. **Given** an existing debt, **When** the user records a payment of 2,000,000 VND, **Then** the current balance decreases and payoff projections update.
4. **Given** no authentication, **When** any user accesses the public interest calculator, **Then** they can calculate amortization for any principal/rate/term combination.

---

### User Story 5 - Recurring Transactions and Calendar (Priority: P2)

A user sets up recurring bills and income (rent, salary, subscriptions) with configurable frequency (daily, weekly, biweekly, monthly, yearly). The system automatically generates transactions when they come due. Users can view upcoming bills in a calendar view, pause and resume recurring transactions.

**Why this priority**: Automating recurring entries reduces manual effort and ensures completeness of financial records.

**Independent Test**: Can be tested by creating recurring transactions, verifying auto-generation on due dates, and testing pause/resume.

**Acceptance Scenarios**:

1. **Given** a logged-in user, **When** they create a monthly recurring expense "Rent" for 8,000,000 VND starting on the 1st, **Then** the recurring transaction is saved and appears in the upcoming bills list.
2. **Given** a recurring transaction is due today, **When** the system processes due transactions (via scheduled job), **Then** a new transaction is generated and the next occurrence date advances.
3. **Given** a recurring transaction, **When** the user pauses it, **Then** no transactions are generated until resumed.
4. **Given** a user viewing the calendar for the current month, **When** they request the calendar view, **Then** all upcoming recurring transactions are displayed on their respective dates.
5. **Given** a recurring bill approaching its due date, **When** the reminder period is reached, **Then** the user receives a bill reminder push notification.

---

### User Story 6 - Financial Dashboard (Priority: P1)

A user views an aggregated financial overview on the dashboard showing: total income and expenses for the current month, net cash flow, budget progress for each category, 6-month income vs. expenses trend chart, last 10 transactions, total savings, and total debt. Users can also view dashboards for specific past months.

**Why this priority**: The dashboard is the landing page and primary interface for daily financial awareness.

**Independent Test**: Can be tested by populating transactions/budgets/savings/debts and verifying all dashboard aggregations render correctly.

**Acceptance Scenarios**:

1. **Given** a logged-in user with transactions this month, **When** they view the dashboard, **Then** they see total income, total expenses, net cash flow, budget summaries, recent transactions, and trend data.
2. **Given** a user, **When** they navigate to a specific month dashboard (e.g., January 2026), **Then** the dashboard shows aggregated data for that month only.
3. **Given** a user with no transactions, **When** they view the dashboard, **Then** all amounts show zero with appropriate empty states.

---

### User Story 7 - Financial Reports and Analytics (Priority: P2)

A user generates monthly financial reports showing income vs. expenses breakdown, category spending analysis, and trend comparisons to previous months. The system detects spending anomalies (categories with >50% increase over 3-month average) and flags them with severity levels (warning: 50-100% increase, critical: >100% increase). Users can view category spending trends over configurable time periods.

**Why this priority**: Reports provide actionable insights that drive behavioral changes in spending.

**Independent Test**: Can be tested by generating reports with known transaction data and verifying anomaly detection thresholds.

**Acceptance Scenarios**:

1. **Given** a user with transactions across multiple months, **When** they request a monthly report for January 2026, **Then** the report shows income/expense totals, category breakdown, savings rate, and comparison to December 2025.
2. **Given** a user whose "Entertainment" spending increased 80% over the 3-month average, **When** the monthly report is generated, **Then** an anomaly is flagged with "warning" severity for that category.
3. **Given** a user, **When** they request category trends for the last 6 months with top 5 categories, **Then** the system returns month-by-month spending data for the top 5 expense categories.
4. **Given** a user viewing a monthly report, **When** they export it as PDF, **Then** a formatted PDF file is downloaded containing the full report data.

---

### User Story 8 - User Authentication and Security (Priority: P1)

A user registers with email/password or via Google/Facebook OAuth. They log in and receive a JWT token for session management. Users can enable two-factor authentication (TOTP) which generates a QR code for authenticator apps and provides 10 one-time backup codes. Mobile users can enable biometric authentication (Face ID, Touch ID) for quick access. The biometric lock activates when the app has been backgrounded for more than 30 seconds.

**Why this priority**: Authentication is a prerequisite for all protected features and security is critical for financial data.

**Independent Test**: Can be tested by registering, logging in, enabling 2FA, and verifying token-based access to protected endpoints.

**Acceptance Scenarios**:

1. **Given** a new user, **When** they register with email and password, **Then** an account is created and a JWT token is returned.
2. **Given** an existing user, **When** they log in with correct credentials, **Then** a JWT token (7-day expiry) is returned.
3. **Given** a user with 2FA enabled, **When** they log in with correct password, **Then** a temporary token (5-minute expiry) is returned and they must provide a TOTP code or backup code to complete login.
4. **Given** a mobile user with biometrics enabled, **When** the app returns to foreground after 30+ seconds, **Then** a biometric lock overlay appears requiring Face ID/Touch ID to unlock.
5. **Given** a user, **When** they initiate Google or Facebook OAuth, **Then** they are redirected to the provider, authenticate, and return with a valid JWT session.

---

### User Story 9 - AI Financial Assistant (Priority: P3)

A user interacts with a natural language AI chat assistant to perform quick financial actions. They can type commands like "Add expense 50k for coffee" and the AI extracts the intent, creates the transaction, and confirms. Users can also ask questions like "How much did I spend on coffee this month?" and receive summarized answers.

**Why this priority**: The AI assistant is a convenience feature that enhances but is not required for core financial management.

**Independent Test**: Can be tested by sending various natural language commands and verifying correct intent extraction and action execution.

**Acceptance Scenarios**:

1. **Given** a logged-in user, **When** they send "Add expense 50k for coffee", **Then** the AI creates an expense transaction for 50,000 in the appropriate category and confirms the action.
2. **Given** a user, **When** they ask "How much did I spend on food this month?", **Then** the AI queries their transactions and returns a spending summary.
3. **Given** a user, **When** they send an unrecognizable command, **Then** the AI responds with a helpful clarification rather than an error.

---

### User Story 10 - Vietnamese Bank Interest Rate Comparison (Priority: P3)

Any user (no authentication required) can compare deposit interest rates across Vietnamese banks. The system scrapes rates from 10 major banks (Vietcombank, Techcombank, MB Bank, BIDV, VPBank, TPBank, ACB, Agribank, Sacombank, HDBank) hourly. Users can filter by term length, sort by best rate, view historical trends, and see bank details.

**Why this priority**: Interest rate comparison is a public feature that attracts users but is independent of the core personal finance management workflow.

**Independent Test**: Can be tested by verifying scraped rate data is displayed correctly with filtering and sorting.

**Acceptance Scenarios**:

1. **Given** any visitor (no login required), **When** they view interest rates for 12-month deposits, **Then** rates from all scraped banks are displayed sortable by rate.
2. **Given** the scraper runs hourly, **When** new rates are scraped, **Then** the data is updated and historical entries are preserved.
3. **Given** a user viewing rates, **When** they request history for Vietcombank 12-month deposit over the last 30 days, **Then** a rate trend chart/data is returned.
4. **Given** a scraper failure for one bank, **When** the health endpoint is checked, **Then** the unhealthy bank is listed and other banks continue to function.

---

### User Story 11 - Push Notifications (Priority: P2)

Users receive push notifications for bill reminders (configurable days before due date), budget alerts (when spending exceeds configurable threshold), savings goal milestones, and weekly summaries. Users can configure notification preferences and subscribe/unsubscribe from web push. Mobile users receive notifications via Apple Push Service (iOS) and Firebase Cloud Messaging (Android).

**Why this priority**: Notifications drive engagement and prevent missed bills and budget overruns.

**Independent Test**: Can be tested by configuring preferences, triggering events (bill due, budget threshold), and verifying notification delivery.

**Acceptance Scenarios**:

1. **Given** a user with bill reminders enabled (3 days before), **When** a recurring transaction is due in 3 days, **Then** a bill reminder push notification is sent.
2. **Given** a user with budget alerts enabled (threshold 80%), **When** spending reaches 80% of a budget, **Then** a budget alert notification is sent.
3. **Given** a user, **When** they update notification preferences (disable weekly summary), **Then** the preference is saved and no weekly summary notifications are sent.
4. **Given** a web user, **When** they subscribe to push notifications, **Then** their VAPID subscription is registered and they begin receiving notifications.

---

### User Story 12 - Data Export (Priority: P3)

A user exports their financial data for external use or tax preparation. They can export transactions as CSV (with columns: Date, Type, Category, Amount, Currency, Description) with the same filters available in the transaction list. Monthly reports can be exported as formatted PDF documents.

**Why this priority**: Export is a convenience/compliance feature used periodically, not daily.

**Independent Test**: Can be tested by exporting transactions to CSV and reports to PDF, verifying content accuracy and format.

**Acceptance Scenarios**:

1. **Given** a logged-in user with transactions, **When** they export transactions as CSV with a date range filter, **Then** a CSV file is downloaded containing only matching transactions with correct columns.
2. **Given** a user viewing a monthly report, **When** they export it as PDF, **Then** a formatted PDF is generated containing the full report data.

---

### User Story 13 - System Administration (Priority: P3)

A system administrator monitors system health, manages user issues, views metrics, and checks backup status through a dedicated admin panel. The admin can verify the interest rate scraper health, view active user counts, and review error logs.

**Why this priority**: Administration is essential for operations but does not directly deliver user-facing value.

**Independent Test**: Can be tested by accessing the admin panel and verifying health endpoints, metrics display, and scraper status.

**Acceptance Scenarios**:

1. **Given** an administrator, **When** they access the admin dashboard, **Then** they see system health status, active user count, and recent error summary.
2. **Given** a running system, **When** the health endpoint is queried, **Then** it returns the status of all services including database connectivity and scraper health.
3. **Given** daily backups are configured, **When** an administrator checks backup status, **Then** they see the last successful backup timestamp, retention count, and any failed backup alerts.

---

### Edge Cases

- What happens when a user creates a transaction with a currency different from their default? The system accepts it; transactions support per-transaction currency.
- How does the system handle concurrent budget updates? The database enforces consistency via transactions; last-write-wins for budget modifications.
- What happens when the mobile app has offline transactions and the server has newer data? Server-wins conflict resolution strategy is applied; max 5 retry attempts per sync operation.
- What happens when the AI assistant receives a request it cannot parse? It returns an "unknown" intent with a helpful clarification message.
- What happens when a bank website is down during scraping? The scraper logs the failure, marks the bank as unhealthy, retries up to 3 times with exponential backoff (1s initial, 2x multiplier, 30s max), and continues scraping other banks.
- What happens when a user disables 2FA while a temporary token is active? The temporary token becomes invalid; the user must log in again.
- What happens when push notification delivery fails? The subscription is retained; failed deliveries are logged but not retried automatically.
- What happens when a user deletes a recurring transaction with pending sync entries? The delete is queued in the sync queue and processed when online.
- What happens when a user deletes their account? All user data (transactions, budgets, debts, savings goals, recurring transactions, subscriptions, preferences) is permanently and irreversibly removed. No retention period applies.

## Requirements *(mandatory)*

### Functional Requirements

> **Implementation Status Legend**: [DONE] = Fully implemented across all relevant repos | [PARTIAL] = Partially implemented (see notes) | [NOT IMPL] = Not yet implemented

- **FR-001** [PARTIAL]: System MUST allow users to register via email/password or OAuth (Google, Facebook). *Note: Backend fully implemented (auth + OAuth handlers). Frontend login has OAuth buttons but registration page only supports email/password (no OAuth on register). Mobile not yet verified for OAuth.*
- **FR-002** [DONE]: System MUST authenticate users via JWT tokens with 7-day expiry.
- **FR-003** [DONE]: System MUST support two-factor authentication via TOTP with QR code setup and 10 backup codes.
- **FR-004** [DONE]: System MUST support biometric authentication (Face ID, Touch ID) on mobile with auto-lock after 30 seconds backgrounded.
- **FR-005** [PARTIAL]: System MUST allow users to create, read, update, and delete transactions with type (income/expense), amount, currency, category, description, and date. *Note: Backend fully implements CRUD. Frontend web has create and delete but no edit UI. Mobile has full create/edit/delete.*
- **FR-006** [DONE]: System MUST support transaction filtering by type, category, date range, amount range, and description search with pagination (max 100 per page).
- **FR-007** [DONE]: System MUST allow users to create category-based budgets with weekly, monthly, or yearly periods.
- **FR-008** [DONE]: System MUST calculate and display budget spent amount, remaining amount, and percentage based on matching transactions.
- **FR-009** [DONE]: System MUST support budget rollover of unused amounts with optional maximum rollover cap.
- **FR-010** [DONE]: System MUST allow users to create savings goals with target amount, target date, color, and icon.
- **FR-011** [DONE]: System MUST allow users to contribute to savings goals and recalculate projections (monthly rate, estimated completion, on-track status).
- **FR-012** [DONE]: System MUST allow users to track debts of types: mortgage, auto loan, student loan, credit card, personal loan, and other.
- **FR-013** [DONE]: System MUST calculate payoff plans with amortization schedules using standard financial amortization formula with a 360-month cap.
- **FR-014** [DONE]: System MUST allow recording payments against debts and updating the current balance.
- **FR-015** [PARTIAL]: System MUST provide a public interest calculator (no authentication required). *Note: Backend calculator logic exists but the route is inside the authenticated group -- not publicly accessible as specified.*
- **FR-016** [DONE]: System MUST allow users to create recurring transactions with frequencies: daily, weekly, biweekly, monthly, yearly.
- **FR-017** [DONE]: System MUST automatically generate transactions from recurring entries when they come due (via scheduled job).
- **FR-018** [DONE]: System MUST allow users to pause and resume recurring transactions.
- **FR-019** [DONE]: System MUST provide a calendar view of upcoming recurring transactions.
- **FR-020** [DONE]: System MUST display a dashboard with: monthly income/expenses, net cash flow, budget progress, 6-month trend, last 10 transactions, total savings, and total debt.
- **FR-021** [DONE]: System MUST generate monthly reports with category breakdown, anomaly detection (50% threshold over 3-month average), and month-over-month comparison.
- **FR-022** [DONE]: System MUST detect spending anomalies with severity levels: "warning" (50-100% increase) and "critical" (>100% increase).
- **FR-023** [DONE]: System MUST provide category spending trend analysis over configurable time periods.
- **FR-024** [DONE]: System MUST provide an AI chat assistant that extracts intents (add_transaction, add_budget, add_savings_goal, query, unknown) from natural language input.
- **FR-025** [DONE]: System MUST scrape interest rates from 10 Vietnamese banks hourly and store historical data.
- **FR-026** [DONE]: System MUST provide public (no auth) endpoints for listing, comparing, and viewing history of interest rates.
- **FR-027** [DONE]: System MUST support push notifications for bill reminders, budget alerts, goal milestones, and weekly summaries.
- **FR-028** [DONE]: System MUST allow users to configure notification preferences (enable/disable each type, reminder days, alert threshold).
- **FR-029** [DONE]: System MUST export transactions to CSV and monthly reports to PDF.
- **FR-030** [DONE]: System MUST support English and Vietnamese localization.
- **FR-031** [DONE]: System MUST support multiple currencies with user-configurable default currency.
- **FR-032** [DONE]: System MUST provide mobile offline transaction entry with local storage and background sync (server-wins conflict resolution, max 5 retries).
- **FR-033** [PARTIAL]: System MUST provide an admin panel for system health monitoring, user metrics, and scraper status. *Note: Backend health endpoint and scraper health exist. No frontend admin panel implementation found -- may be served by a separate Spring Boot admin app (referenced in C4 docs) not in the frontend repo.*
- **FR-034** [DONE]: System MUST expose a health check endpoint for service verification.
- **FR-035** [NOT IMPL]: System MUST allow users to delete their account, permanently removing all associated data (transactions, budgets, debts, savings goals, recurring transactions, notification preferences, and push subscriptions). Data persists indefinitely until the user initiates deletion.
- **FR-036** [DONE]: System MUST produce structured logs for all API requests including request ID, user ID, endpoint, status code, and response time.
- **FR-037** [NOT IMPL]: System MUST support distributed tracing across frontend, backend, and external service calls to enable end-to-end request correlation. *Note: Only basic request ID propagation exists via chi middleware. No OpenTelemetry/Jaeger/distributed tracing dependencies found.*
- **FR-038** [PARTIAL]: System MUST expose operational dashboards showing key business metrics: active users, transactions per day, scraper success rate, error rates, and response time percentiles. *Note: Scraper MetricsCollector and health endpoint exist. No Prometheus exporter, Grafana dashboards, or general application metrics found.*
- **FR-039** [NOT IMPL]: System MUST trigger alerts when error rates exceed defined thresholds (configurable per service/endpoint). *Note: No alerting configuration (PagerDuty, OpsGenie, Slack alerts) found in any repo.*
- **FR-040** [DONE]: System MUST perform daily automated database backups with 30-day retention, stored in offsite/cloud storage.
- **FR-041** [DONE]: System MUST support database restoration from backup with a recovery time objective (RTO) of under 4 hours and recovery point objective (RPO) of max 24 hours data loss.

### Key Entities

- **User**: Account holder with email, password hash, name, default currency, optional OAuth provider/ID, optional TOTP secret and backup codes, avatar URL. Uniquely identified by email.
- **Transaction**: Financial record with type (income/expense), amount (decimal), currency, category, description, date. Belongs to a User.
- **Budget**: Spending limit for a category with amount, currency, period (weekly/monthly/yearly), start/end dates, rollover settings. Belongs to a User. Tracks spent amount calculated from matching Transactions.
- **Debt**: Loan/credit record with name, type (mortgage/auto_loan/student_loan/credit_card/personal_loan/other), original amount, current balance, interest rate (APR), minimum payment, currency, due day, start date, expected payoff date. Belongs to a User.
- **SavingsGoal**: Target with name, target amount, current amount, currency, optional target date, color, icon. Belongs to a User.
- **RecurringTransaction**: Scheduled transaction template with type, amount, currency, category, description, frequency (daily/weekly/biweekly/monthly/yearly), start/end dates, next occurrence, active status. Belongs to a User.
- **InterestRate**: Bank deposit rate data with bank code/name/logo, product type, term months/label, rate (decimal), min/max amounts, currency (VND), effective date, scraped timestamp. Public data, not user-specific.
- **PushSubscription**: Device registration for web push with endpoint, p256dh key, auth key, user agent. Belongs to a User.
- **NotificationPreferences**: User settings for bill reminders (enabled, days before), budget alerts (enabled, threshold percentage), goal milestones (enabled), weekly summary (enabled). Belongs to a User.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can record a transaction in under 30 seconds from app open to save confirmation.
- **SC-002**: Dashboard loads with complete aggregated data within 2 seconds for users with up to 10,000 transactions.
- **SC-003**: Budget spent amounts update in real-time as transactions are created, reflecting accurate percentages.
- **SC-004**: Savings goal projections accurately calculate estimated completion dates within 1 month accuracy based on contribution history.
- **SC-005**: Debt payoff plans correctly compute amortization schedules matching standard financial formulas.
- **SC-006**: Recurring transactions are automatically generated within 1 minute of their due time.
- **SC-007**: Monthly reports with anomaly detection complete generation within 5 seconds.
- **SC-008**: AI assistant correctly extracts intent and executes actions for at least 80% of well-formed natural language requests.
- **SC-009**: Interest rate data is refreshed hourly with scraping success rate above 90% across all supported banks.
- **SC-010**: Push notifications for bill reminders are delivered at least 24 hours before the configured reminder window.
- **SC-011**: Mobile offline transactions sync successfully within 30 seconds of connectivity restoration.
- **SC-012**: Two-factor authentication setup and verification complete in under 2 minutes.
- **SC-013**: CSV export generates a complete file for up to 50,000 transactions within 10 seconds.
- **SC-014**: The application supports concurrent usage by at least 1,000 users without degradation.
- **SC-015**: System maintains 99% uptime measured monthly.
- **SC-016**: All API requests are traceable end-to-end via distributed tracing with request correlation IDs.
- **SC-017**: Operational dashboards reflect real-time metrics with no more than 1 minute data lag.
- **SC-018**: Error rate alerts fire within 5 minutes of threshold breach.
- **SC-019**: Database backups complete daily and are retained for 30 days in offsite storage.
- **SC-020**: System can be restored from backup within 4 hours with no more than 24 hours of data loss.
