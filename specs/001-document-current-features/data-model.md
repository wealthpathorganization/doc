# Data Model: WealthPath

**Branch**: `001-document-current-features`
**Date**: 2026-02-19

## Entity Relationship Overview

```
User 1──* Transaction
User 1──* Budget
User 1──* Debt 1──* DebtPayment
User 1──* SavingsGoal
User 1──* RecurringTransaction
User 1──* PushSubscription
User 1──1 NotificationPreferences
User 1──* RefreshToken

InterestRate (public, no user association)
```

## Entities

### User

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK, auto-generated |
| email | string | Unique, required |
| password_hash | string | Nullable (OAuth users have no password) |
| name | string | Required |
| currency | string | Default: "USD", validated against supported currencies |
| oauth_provider | string | Nullable ("google", "facebook") |
| oauth_id | string | Nullable |
| avatar_url | string | Nullable |
| totp_secret | string | Nullable (set during 2FA setup) |
| totp_enabled | boolean | Default: false |
| totp_backup_codes | string[] | Nullable (10 codes generated on 2FA enable) |
| totp_verified_at | timestamp | Nullable |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

**Identity**: Unique by `email`.
**State transitions**: Registered -> Active (on first login); Active -> 2FA-Enabled (on TOTP verify); Active -> Deleted (on account deletion, cascade all data).

### Transaction

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User, required |
| type | enum | "income" or "expense" |
| amount | decimal | Required, positive |
| currency | string | Required, validated |
| category | string | Required |
| description | string | Optional |
| date | date | Required |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

### Budget

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User |
| category | string | Required |
| amount | decimal | Required, positive |
| currency | string | Required |
| period | enum | "weekly", "monthly", "yearly" |
| start_date | date | Required |
| end_date | date | Nullable |
| enable_rollover | boolean | Default: false |
| max_rollover_amount | decimal | Nullable |
| rollover_amount | decimal | Default: 0 |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

**Computed fields**: `spent` (sum of matching expense transactions in period), `remaining` (amount + rollover - spent), `percentage` (spent / effective budget * 100).

### Debt

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User |
| name | string | Required |
| type | enum | "mortgage", "auto_loan", "student_loan", "credit_card", "personal_loan", "other" |
| original_amount | decimal | Required |
| current_balance | decimal | Required |
| interest_rate | decimal | APR percentage |
| minimum_payment | decimal | Required |
| currency | string | Required |
| due_day | int | 1-31 |
| start_date | date | Required |
| expected_payoff | date | Nullable |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

### DebtPayment

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| debt_id | UUID | FK -> Debt |
| amount | decimal | Total payment |
| principal | decimal | Portion applied to principal |
| interest | decimal | Portion covering interest |
| paid_at | timestamp | When payment was made |

### SavingsGoal

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User |
| name | string | Required |
| target_amount | decimal | Required |
| current_amount | decimal | Default: 0 |
| currency | string | Required |
| target_date | date | Nullable |
| color | string | Hex color for UI |
| icon | string | Icon identifier |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

**Computed fields**: `monthly_contribution_rate`, `estimated_completion_date`, `months_to_completion`, `is_on_track`.

### RecurringTransaction

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User |
| type | enum | "income" or "expense" |
| amount | decimal | Required |
| currency | string | Required |
| category | string | Required |
| description | string | Optional |
| frequency | enum | "daily", "weekly", "biweekly", "monthly", "yearly" |
| start_date | date | Required |
| end_date | date | Nullable |
| next_occurrence | date | Calculated |
| last_generated | timestamp | Nullable |
| is_active | boolean | Default: true |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

**State transitions**: Active -> Paused (on pause); Paused -> Active (on resume); Active -> Expired (when end_date passed).

### InterestRate

| Field | Type | Constraints |
|-------|------|-------------|
| id | int64 | PK, auto-increment |
| bank_code | string | Required |
| bank_name | string | Required |
| bank_logo | string | URL |
| product_type | string | "deposit" |
| term_months | int | Required |
| term_label | string | Display label (e.g., "12 thang") |
| rate | decimal | Interest rate value |
| min_amount | decimal | Minimum deposit |
| max_amount | decimal | Maximum deposit |
| currency | string | Default: "VND" |
| effective_date | date | Rate effective date |
| scraped_at | timestamp | When data was scraped |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

**Note**: Public data, not associated with any user.

### PushSubscription

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User |
| endpoint | string | VAPID endpoint URL |
| p256dh | string | Push key |
| auth | string | Auth secret |
| user_agent | string | Device info |
| created_at | timestamp | Auto-set |

### NotificationPreferences

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User, unique |
| bill_reminders_enabled | boolean | Default: true |
| bill_reminder_days_before | int | Default: 3 |
| budget_alerts_enabled | boolean | Default: true |
| budget_alert_threshold | int | Default: 80 (percent) |
| goal_milestones_enabled | boolean | Default: true |
| weekly_summary_enabled | boolean | Default: true |
| created_at | timestamp | Auto-set |
| updated_at | timestamp | Auto-set |

### RefreshToken

| Field | Type | Constraints |
|-------|------|-------------|
| id | UUID | PK |
| user_id | UUID | FK -> User |
| token_hash | string | Hashed refresh token |
| expires_at | timestamp | 7 days from creation |
| revoked | boolean | Default: false |
| created_at | timestamp | Auto-set |

## Supported Currencies

USD, EUR, GBP, JPY, CNY, VND, CAD, AUD, CHF, SGD

## Supported Vietnamese Banks (Interest Rate Scraping)

Vietcombank (vcb), Techcombank (tcb), MB Bank (mb), BIDV (bidv), VPBank (vpbank), TPBank (tpbank), ACB (acb), Agribank (agribank), Sacombank (sacombank), HDBank (hdbank)
