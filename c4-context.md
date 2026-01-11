# C4 Context Documentation: WealthPath

## System Overview

### Short Description
WealthPath is a personal finance management application that helps users track income, expenses, budgets, savings goals, and debts across web and mobile platforms.

### Long Description
WealthPath is a comprehensive personal finance application designed to help individuals take control of their financial lives. The system provides:

- **Transaction Tracking**: Record and categorize income and expenses with advanced filtering and search
- **Budget Management**: Set category-based spending limits with rollover support and alerts
- **Savings Goals**: Create and track progress toward financial goals with automated projections
- **Debt Management**: Track loans and credit with payoff planning and amortization calculations
- **Recurring Transactions**: Automate bill tracking and income scheduling
- **Financial Reports**: Monthly analytics with anomaly detection and trend analysis
- **AI Assistant**: Natural language interface for quick financial actions and advice
- **Interest Rate Comparison**: Compare Vietnamese bank deposit rates
- **Multi-platform**: Web application and mobile apps with offline support
- **Security**: Two-factor authentication and OAuth integration

The application targets Vietnamese users with support for VND currency and Vietnamese language, while also supporting international users with multiple currencies.

---

## Personas

### 1. Individual User (Primary)

**Type:** Human User
**Description:** A person who wants to manage their personal finances, track spending, and achieve financial goals.

**Goals:**
- Track daily income and expenses easily
- Stay within budget for different spending categories
- Save toward specific financial goals
- Pay off debts strategically
- Understand spending patterns and trends
- Get alerts for upcoming bills and budget overages

**Key Features Used:**
- Transactions (daily)
- Dashboard (daily)
- Budgets (weekly)
- Savings Goals (monthly)
- Reports (monthly)
- Calendar (weekly)

### 2. Mobile User

**Type:** Human User
**Description:** A user who primarily uses the mobile app for quick financial tracking on the go.

**Goals:**
- Quick expense entry after purchases
- Check account balances and budgets
- Record transactions offline
- Use biometric authentication for security
- Receive push notifications for bills

**Key Features Used:**
- Mobile app
- Offline transaction entry
- Biometric authentication
- Push notifications
- Quick dashboard view

### 3. Premium User (Future)

**Type:** Human User
**Description:** A power user who needs advanced features and integrations.

**Goals:**
- Access detailed analytics and forecasting
- Export data for tax preparation
- Connect bank accounts (future)
- Multi-currency management
- Family/shared budgeting (future)

**Key Features Used:**
- Reports (advanced)
- Data export (CSV, PDF)
- Multiple currencies
- Interest rate comparison

### 4. System Administrator

**Type:** Human User
**Description:** Technical administrator responsible for system management.

**Goals:**
- Monitor system health
- Manage user issues
- View system metrics
- Perform database maintenance
- Manage backups

**Key Features Used:**
- Admin panel
- Health endpoints
- Log monitoring
- Backup management

### 5. Mobile App (Programmatic)

**Type:** Programmatic User
**Description:** The WealthPath mobile application accessing the API.

**Goals:**
- Authenticate users
- Sync local data with server
- Receive push notifications
- Fetch dashboard data

**Integration Pattern:**
- REST API calls with JWT authentication
- Background sync operations
- Push notification registration

### 6. Scheduled Jobs (Programmatic)

**Type:** Programmatic User (Internal)
**Description:** Cron-based scheduled tasks within the system.

**Goals:**
- Scrape bank interest rates hourly
- Process due recurring transactions
- Send notification reminders
- Generate scheduled reports

**Integration Pattern:**
- Internal scheduler triggers
- Database operations
- External API calls (bank websites)

---

## System Features

| Feature | Description | Users |
|---------|-------------|-------|
| User Authentication | Email/password, OAuth, 2FA login | All users |
| Transaction Management | Create, edit, delete, filter transactions | Individual, Mobile |
| Budget Tracking | Category budgets with alerts | Individual, Mobile |
| Savings Goals | Goal creation and contribution tracking | Individual |
| Debt Management | Debt tracking with payoff calculations | Individual |
| Recurring Transactions | Scheduled bills and income | Individual, Mobile |
| Financial Dashboard | Overview of financial status | All users |
| Reports & Analytics | Monthly reports with anomalies | Individual, Premium |
| AI Financial Assistant | Natural language financial help | Individual |
| Interest Rate Comparison | Bank rate comparison (Vietnam) | Individual |
| Push Notifications | Bill reminders, budget alerts | Mobile |
| Data Export | CSV and PDF export | Premium |
| Offline Support | Mobile offline transaction entry | Mobile |
| Biometric Authentication | Face ID, Touch ID | Mobile |
| Admin Dashboard | System monitoring | Administrator |

---

## User Journeys

### Journey 1: Daily Expense Tracking (Individual User)

**Scenario:** User records a purchase after buying groceries

1. **Open App**: User opens WealthPath on mobile
2. **Quick Entry**: Taps "Add Transaction" button
3. **Enter Details**: Selects "Expense", enters amount (150,000 VND)
4. **Categorize**: Selects "Food & Dining" category
5. **Add Note**: Adds description "Weekly groceries"
6. **Save**: Transaction saved (synced if online, queued if offline)
7. **View Update**: Dashboard updates to show new expense
8. **Budget Alert**: If over budget, receives notification

### Journey 2: Monthly Budget Review (Individual User)

**Scenario:** User reviews monthly spending at end of month

1. **Open Reports**: Navigate to Reports page
2. **Select Month**: Choose current month
3. **View Summary**: See total income, expenses, savings rate
4. **Review Categories**: Check top spending categories
5. **Anomaly Check**: Review any flagged unusual spending
6. **Compare**: Compare to previous month
7. **Adjust Budgets**: Go to Budgets and adjust limits if needed
8. **Export**: Optionally export PDF report

### Journey 3: Savings Goal Progress (Individual User)

**Scenario:** User checks progress on vacation savings goal

1. **Open Savings**: Navigate to Savings Goals page
2. **View Goals**: See all active goals with progress bars
3. **Check Projection**: View estimated completion date
4. **Add Contribution**: Add monthly contribution amount
5. **See Update**: Progress bar and projection update
6. **Set Reminder**: Enable notification for milestone

### Journey 4: Debt Payoff Planning (Individual User)

**Scenario:** User plans strategy to pay off credit card

1. **Open Debts**: Navigate to Debts page
2. **View Summary**: See total debt and debt-free date
3. **Select Debt**: Click on credit card debt
4. **View Payoff Plan**: See amortization schedule
5. **Adjust Payment**: Enter higher monthly payment
6. **Compare Plans**: See how faster payment saves interest
7. **Record Payment**: When payment made, record it

### Journey 5: Mobile Offline Transaction (Mobile User)

**Scenario:** User records expense while traveling with no internet

1. **Open Mobile App**: Open app on phone
2. **No Connection**: App detects offline status
3. **Add Transaction**: Enter expense details
4. **Save Locally**: Transaction saved to local SQLite
5. **Queue Sync**: Transaction added to sync queue
6. **Continue Using**: App works normally offline
7. **Reconnect**: When back online, app auto-syncs
8. **Verify**: Transaction appears on web dashboard

### Journey 6: Interest Rate Comparison (Individual User - Vietnam)

**Scenario:** User compares bank deposit rates

1. **Open Rates**: Navigate to Interest Rates page
2. **Select Term**: Choose 12-month deposit
3. **View Comparison**: See rates from all banks
4. **Sort by Best**: Sort by highest rate
5. **View History**: Check rate trend over time
6. **Bank Details**: Click for bank information

### Journey 7: AI Assistant Interaction (Individual User)

**Scenario:** User asks AI to create a transaction

1. **Open Chat**: Click AI chat button
2. **Send Message**: Type "Add expense 50k for coffee"
3. **AI Processes**: AI extracts intent and amount
4. **Confirm Action**: AI creates transaction and confirms
5. **View Result**: Transaction appears in list
6. **Follow-up**: User asks "How much did I spend on coffee this month?"
7. **AI Response**: AI provides spending summary

### Journey 8: System Administration (Administrator)

**Scenario:** Admin checks system health after deployment

1. **Access Admin**: Navigate to admin panel
2. **View Dashboard**: Check system metrics
3. **Health Check**: Verify all services healthy
4. **Check Logs**: Review recent error logs
5. **Backup Status**: Verify backup completion
6. **User Metrics**: Check active user count
7. **Rate Scraper**: Verify interest rate scraper status

---

## External Systems and Dependencies

### Databases
| System | Type | Purpose |
|--------|------|---------|
| PostgreSQL | Database | Primary data storage |
| SQLite | Database | Mobile offline storage |

### Authentication Providers
| System | Type | Purpose |
|--------|------|---------|
| Google OAuth | External API | Social authentication |
| Facebook OAuth | External API | Social authentication |

### AI Services
| System | Type | Purpose |
|--------|------|---------|
| OpenAI (GPT-4) | External API | AI chat functionality |

### Cloud Services
| System | Type | Purpose |
|--------|------|---------|
| DigitalOcean Droplets | Cloud | Application hosting |
| DigitalOcean Spaces | Cloud Storage | Database backups |
| GitHub Container Registry | Container Registry | Docker images |
| Let's Encrypt | Certificate Authority | SSL certificates |

### Notification Services
| System | Type | Purpose |
|--------|------|---------|
| Web Push (VAPID) | Notification | Browser notifications |
| Apple Push Service | Notification | iOS notifications |
| Firebase Cloud Messaging | Notification | Android notifications |

### Data Sources
| System | Type | Purpose |
|--------|------|---------|
| Vietnamese Bank Websites | Web Scraping | Interest rate data |

---

## System Context Diagram

```mermaid
C4Context
    title WealthPath System Context

    Person(individual, "Individual User", "Personal finance management")
    Person(mobile_user, "Mobile User", "On-the-go tracking")
    Person(admin, "Administrator", "System management")

    System(wealthpath, "WealthPath", "Personal finance management application")

    System_Ext(google, "Google OAuth", "Authentication")
    System_Ext(facebook, "Facebook OAuth", "Authentication")
    System_Ext(openai, "OpenAI", "AI assistant")
    System_Ext(banks, "Vietnamese Banks", "Interest rates")
    System_Ext(push, "Push Services", "Notifications")
    System_Ext(do, "DigitalOcean", "Cloud hosting")

    Rel(individual, wealthpath, "Uses", "HTTPS")
    Rel(mobile_user, wealthpath, "Uses", "HTTPS/Native")
    Rel(admin, wealthpath, "Manages", "HTTPS")

    Rel(wealthpath, google, "Authenticates via", "OAuth 2.0")
    Rel(wealthpath, facebook, "Authenticates via", "OAuth 2.0")
    Rel(wealthpath, openai, "AI queries", "REST API")
    Rel(wealthpath, banks, "Scrapes rates", "HTTP")
    Rel(wealthpath, push, "Sends notifications", "Push Protocol")
    Rel(wealthpath, do, "Hosted on", "Infrastructure")
```

---

## Related Documentation

- [c4-container.md](./c4-container.md) - Container-level documentation
- [c4-component.md](./c4-component.md) - Component index
- [apis/backend-api.yaml](./apis/backend-api.yaml) - API specification

---

## Document History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2025-01-11 | 1.0 | Claude Code | Initial documentation |
