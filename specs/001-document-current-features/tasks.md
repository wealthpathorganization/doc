# Tasks: WealthPath Gap Remediation

**Input**: Design documents from `/specs/001-document-current-features/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, quickstart.md

**Context**: 33 of 41 functional requirements are already fully implemented. This task list covers the 8 remaining items (5 PARTIAL, 3 NOT IMPL) organized by user story relevance and priority.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US4, US8)
- US1 = Transaction Tracking, US4 = Debt Management, US8 = Auth/Security, US13 = Admin, US14 = Tracing, US15 = Dashboards
- Cross-cutting tasks have no story label

## Path Conventions

- **Backend**: `backend/cmd/api/main.go`, `backend/internal/{handler,service,repository,model}/`
- **Frontend**: `frontend/src/app/[locale]/`, `frontend/src/components/`, `frontend/src/lib/`
- **Mobile**: `mobile/app/`, `mobile/src/`
- **Infra**: `infra-ansible/`, `infra-terraform/`

---

## Phase 1: Setup

**Purpose**: No project initialization needed -- all repos exist. Verify development environments.

- [x] T001 Verify backend builds and tests pass by running `go build ./...` and `go test ./...` in backend/
- [x] T002 [P] Verify frontend builds by running `npm run build` in frontend/
- [x] T003 [P] Verify mobile builds by running `npx expo export` in mobile/

**Checkpoint**: All repos build successfully. Ready to make changes.

---

## Phase 2: Foundational (Quick Fixes)

**Purpose**: Trivial fixes to PARTIAL items that unblock other work. No story dependencies.

- [x] T004 [US4] Move debt calculator route to public group in backend/cmd/api/main.go -- relocate `r.Get("/debts/calculator", debtHandler.InterestCalculator)` from the authenticated `r.Group` to the public routes section alongside interest-rate endpoints (FR-015 fix)
- [x] T005 [P] [US8] Add OAuth buttons (Google, Facebook) to the registration page in frontend/src/app/[locale]/(auth)/register/page.tsx -- replicate the OAuth button pattern from the login page (FR-001 fix)
- [x] T006 [P] [US1] Add transaction edit dialog/modal to frontend/src/app/[locale]/(dashboard)/transactions/page.tsx -- add an edit button per transaction row that opens a pre-filled form dialog, calling `api.updateTransaction()`. Include i18n translation keys in frontend/src/messages/en.json and frontend/src/messages/vi.json for all new UI strings (FR-005 fix)

**Checkpoint**: FR-001, FR-005, and FR-015 are now fully implemented. All quick fixes verified.

---

## Phase 3: User Story 8 - Account Deletion (Priority: P1 - Security) 🎯 MVP

**Goal**: Allow users to permanently delete their account and all associated data (FR-035).

**Independent Test**: Register a test user, create transactions/budgets/debts, delete account, verify all data is removed and login fails.

### Implementation for User Story 8

- [ ] T007 [US8] Add `DeleteAccount` method to user repository interface and implementation in backend/internal/repository/user_repository.go -- cascade delete all user data across tables: transactions, budgets, debts, debt_payments, savings_goals, recurring_transactions, push_subscriptions, notification_preferences, refresh_tokens
- [ ] T008 [US8] Add `DeleteAccount` method to UserService in backend/internal/service/user_service.go -- accept userID + password confirmation, verify credentials, call repository cascade delete, revoke all tokens
- [ ] T009 [US8] Add `DELETE /api/auth/account` endpoint to AuthHandler in backend/internal/handler/auth_handler.go -- require Bearer auth + password confirmation in request body, call UserService.DeleteAccount
- [ ] T010 [US8] Register the delete account route in backend/cmd/api/main.go inside the authenticated auth routes group
- [ ] T011 [P] [US8] Add account deletion UI to settings page in frontend/src/app/[locale]/(dashboard)/settings/page.tsx -- add danger zone section with "Delete Account" button, confirmation dialog requiring password entry, call `api.deleteAccount()`, redirect to login on success. Include i18n translation keys in frontend/src/messages/en.json and frontend/src/messages/vi.json for all new UI strings
- [ ] T012 [P] [US8] Add `deleteAccount` API method to frontend/src/lib/api.ts
- [ ] T013 [P] [US8] Add account deletion screen to mobile settings in mobile/app/(stack)/settings.tsx -- danger zone with delete button, password confirmation alert, call API, clear local data, navigate to login

**Checkpoint**: Users can delete their account from web and mobile. All user data is cascade-deleted.

---

## Phase 4: User Story 14 - Distributed Tracing (Priority: P2 - Observability)

**Goal**: Enable end-to-end request tracing across backend and frontend (FR-037).

**Independent Test**: Make an API request, verify a trace ID is generated and propagated in logs and response headers. View trace in collector.

### Implementation for User Story 14

- [ ] T014 [US14] Add OpenTelemetry SDK dependencies to backend/go.mod -- `go.opentelemetry.io/otel`, `go.opentelemetry.io/otel/sdk`, `go.opentelemetry.io/otel/exporters/otlp/otlptrace`
- [ ] T015 [US14] Create tracing initialization module in backend/internal/tracing/tracing.go -- initialize TracerProvider with OTLP exporter, configure resource attributes (service.name, service.version), set global TracerProvider
- [ ] T016 [US14] Add OpenTelemetry HTTP middleware to backend/cmd/api/main.go -- use `otelhttp` handler wrapper to auto-instrument all routes, propagate W3C Trace Context headers
- [ ] T017 [US14] Update backend/internal/logger/logger.go to include trace_id and span_id in structured log output by extracting from span context
- [ ] T018 [P] [US14] Add trace context propagation to frontend API client in frontend/src/lib/api.ts -- include `traceparent` header from response in subsequent requests (if available)
- [ ] T019 [P] [US14] Add docker-compose service for Jaeger (or OTEL Collector) to infra-ansible/ for trace collection and UI viewing
- [ ] T020 [US14] Add OTEL_EXPORTER_OTLP_ENDPOINT environment variable to backend/internal/config/config.go and document in quickstart.md

**Checkpoint**: API requests generate trace IDs visible in logs and Jaeger UI.

---

## Phase 5: User Story 15 - Operational Dashboards & Alerting (Priority: P2 - Observability)

**Goal**: Expose application metrics via Prometheus and visualize in Grafana with error rate alerting (FR-038, FR-039).

**Independent Test**: Start the backend, scrape `/metrics` endpoint, verify Prometheus targets are up, view Grafana dashboards with live data, trigger an error rate threshold and verify alert fires.

### Implementation for User Story 15

- [ ] T021 [US15] Add Prometheus client library to backend/go.mod -- `github.com/prometheus/client_golang`
- [ ] T022 [US15] Create metrics module in backend/internal/metrics/metrics.go -- define counters (http_requests_total, http_errors_total), histograms (http_request_duration_seconds), gauges (active_users, scraper_healthy_banks). Register custom collectors.
- [ ] T023 [US15] Add Prometheus metrics middleware to backend/cmd/api/main.go -- instrument all routes to record request count, duration, and error rate. Expose `GET /metrics` endpoint using `promhttp.Handler()`
- [ ] T024 [US15] Add custom business metrics collection -- instrument TransactionService (transactions_created_total), DashboardService (dashboard_loads_total), scraper orchestrator (scraper_runs_total, scraper_bank_success/failure)
- [ ] T025 [P] [US15] Create Prometheus configuration in infra-ansible/ -- prometheus.yml targeting backend:8080/metrics with 15s scrape interval
- [ ] T026 [P] [US15] Create Grafana dashboard provisioning in infra-ansible/ -- JSON dashboard with panels: request rate, error rate, response time p50/p95/p99, active users, transactions/day, scraper success rate
- [ ] T027 [US15] Configure Grafana alerting rules in infra-ansible/ -- alert when error rate exceeds 5% over 5-minute window, when scraper success rate drops below 80%, when p95 latency exceeds 2 seconds. Configure notification channel (email or Slack webhook)
- [ ] T028 [US15] Add Prometheus and Grafana services to deployment in infra-ansible/ -- docker-compose or ansible tasks for prometheus:latest and grafana:latest containers, persistent volumes for data

**Checkpoint**: Grafana dashboards show live application metrics. Alerts fire on threshold breaches.

---

## Phase 6: User Story 13 - Admin Panel Verification (Priority: P3)

**Goal**: Clarify and complete admin panel status (FR-033).

**Independent Test**: Access admin panel URL, verify system health, user metrics, and scraper status are visible.

### Implementation for User Story 13

- [ ] T029 [US13] Investigate whether a Spring Boot admin panel exists in a separate repo (the C4 docs reference Java/Spring Boot on port 8081) -- check with project owner or search GitHub org for admin-related repos
- [ ] T030 [US13] If no admin panel exists: create minimal admin dashboard page at frontend/src/app/[locale]/(dashboard)/admin/page.tsx -- display health endpoint data, scraper health, active user count (admin-only access). Include i18n translation keys in frontend/src/messages/en.json and frontend/src/messages/vi.json for all new UI strings
- [ ] T031 [US13] If admin panel exists elsewhere: document its location and access URL in specs/001-document-current-features/quickstart.md and update FR-033 status to [DONE] in spec.md

**Checkpoint**: Admin panel is accessible and shows system health, user metrics, and scraper status.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final validation and documentation updates

- [ ] T032 [P] Update spec.md implementation status markers -- change all completed PARTIAL/NOT IMPL FRs to [DONE]
- [ ] T033 [P] Update C4 documentation in doc/ if any new components were added (tracing, metrics, admin)
- [ ] T034 Run full integration test -- register user, create transactions/budgets/debts/goals/recurring, verify dashboard, check reports, test notifications, export CSV/PDF, delete account
- [ ] T035 Update quickstart.md with new environment variables (OTEL_EXPORTER_OTLP_ENDPOINT, Grafana/Prometheus URLs)
- [ ] T036 Review and close any open TODO items across all repos

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies -- verify builds immediately
- **Quick Fixes (Phase 2)**: Depends on Setup -- trivial changes, can be done first
- **Account Deletion (Phase 3)**: Depends on Setup -- no dependency on Phase 2
- **Distributed Tracing (Phase 4)**: Depends on Setup -- independent of Phases 2-3
- **Dashboards & Alerting (Phase 5)**: Depends on Setup -- independent of Phases 2-4
- **Admin Panel (Phase 6)**: Depends on investigation outcome -- can start anytime
- **Polish (Phase 7)**: Depends on all previous phases

### User Story Dependencies

- **US8 (Account Deletion)**: Independent -- backend + frontend + mobile changes only
- **US14 (Tracing)**: Independent -- backend + frontend + infra changes only
- **US15 (Dashboards)**: Independent -- backend + infra changes only. Can share infra work with US14
- **US13 (Admin)**: Independent -- investigation-dependent

### Within Each User Story

- Backend changes before frontend/mobile changes (API must exist first)
- Repository layer before service layer before handler layer
- Configuration/dependency additions before implementation code

### Parallel Opportunities

- **Phase 2**: T004, T005, T006 can all run in parallel (different repos, different files)
- **Phase 3**: T011, T012, T013 can run in parallel after T010 (different repos)
- **Phase 4**: T018, T019 can run in parallel after T016 (different repos)
- **Phase 5**: T025, T026 can run in parallel after T024 (different concerns)
- **Phases 3, 4, 5**: Can be worked on simultaneously by different developers

---

## Parallel Example: Phase 2 Quick Fixes

```bash
# All three fixes touch different repos/files -- run in parallel:
Task: "Move calculator route to public in backend/cmd/api/main.go"
Task: "Add OAuth buttons to register page in frontend/src/app/[locale]/(auth)/register/page.tsx"
Task: "Add transaction edit dialog in frontend/src/app/[locale]/(dashboard)/transactions/page.tsx"
```

## Parallel Example: Phase 3 Account Deletion (after backend is done)

```bash
# Frontend and mobile can proceed in parallel:
Task: "Add deleteAccount API method in frontend/src/lib/api.ts"
Task: "Add account deletion UI in frontend/src/app/[locale]/(dashboard)/settings/page.tsx"
Task: "Add account deletion screen in mobile/app/(stack)/settings.tsx"
```

---

## Implementation Strategy

### MVP First (Quick Fixes Only)

1. Complete Phase 1: Verify builds
2. Complete Phase 2: Fix FR-001, FR-005, FR-015 (< 4 hours total)
3. **STOP and VALIDATE**: All 3 PARTIAL items now [DONE], bringing total to 37/41 fully implemented
4. Deploy quick fixes

### Incremental Delivery

1. Quick Fixes (Phase 2) → 37/41 [DONE] (90%)
2. Account Deletion (Phase 3) → 38/41 [DONE] (93%)
3. Distributed Tracing (Phase 4) → 39/41 [DONE] (95%)
4. Dashboards & Alerting (Phase 5) → 41/41 [DONE] (100%)
5. Admin Panel (Phase 6) → Verification/completion
6. Polish (Phase 7) → Final validation

### Estimated Total Effort

| Phase | Effort |
|-------|--------|
| Phase 1: Setup | 30 min |
| Phase 2: Quick Fixes | 3-4 hours |
| Phase 3: Account Deletion | 4-8 hours |
| Phase 4: Distributed Tracing | 2-3 days |
| Phase 5: Dashboards & Alerting | 2-3 days |
| Phase 6: Admin Panel | TBD (investigation) |
| Phase 7: Polish | 2-4 hours |
| **Total** | **~6-8 days** |

---

## Notes

- [P] tasks = different files/repos, no dependencies
- [Story] label maps task to specific user story for traceability
- Most work is in Phases 4-5 (observability) which are new capabilities
- Quick fixes (Phase 2) deliver immediate value with minimal effort
- Each phase can be committed and deployed independently
