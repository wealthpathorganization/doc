# Research: WealthPath Feature Gap Analysis

**Branch**: `001-document-current-features`
**Date**: 2026-02-19

## Research Summary

All NEEDS CLARIFICATION items have been resolved. The spec was clarified during `/speckit.clarify` session. This research documents findings from cross-repo implementation verification.

---

## Decision 1: Implementation Verification Methodology

**Decision**: Verified FR implementation status by exploring all 5 organization repos (backend, frontend, mobile, infra-terraform, infra-ansible) using code search across handlers, services, components, and infrastructure scripts.

**Rationale**: The spec documents an existing application, so the primary research task was verifying what is already built vs. what remains.

**Alternatives considered**:
- Running the application and testing endpoints manually (too slow, requires full environment)
- Relying solely on C4 documentation (risk of docs being outdated vs. code)

---

## Decision 2: FR-015 Public Calculator Route Fix

**Decision**: Move the `/api/debts/calculator` route from the authenticated group to the public routes section in `main.go`.

**Rationale**: The spec explicitly states "no authentication required" for the interest calculator. The handler and service logic are already complete -- only the route registration needs to change.

**Alternatives considered**:
- Creating a duplicate public endpoint (unnecessary complexity)
- Keeping it authenticated (violates spec requirement)

---

## Decision 3: FR-035 Account Deletion Approach

**Decision**: Implement cascade hard-delete of all user data across all entity tables (transactions, budgets, debts, savings_goals, recurring_transactions, push_subscriptions, notification_preferences, refresh_tokens).

**Rationale**: The clarification session established "no formal retention policy; data persists indefinitely until user deletes their account" with permanent, irreversible removal.

**Alternatives considered**:
- Soft delete with grace period (rejected -- clarification explicitly chose no retention)
- Anonymization instead of deletion (rejected -- spec says "permanently removing all associated data")

---

## Decision 4: FR-037 Distributed Tracing

**Decision**: Integrate OpenTelemetry SDK for Go backend with trace propagation to frontend via W3C Trace Context headers.

**Rationale**: OpenTelemetry is the industry standard, vendor-neutral, and supports Go + JavaScript. The backend already has request ID propagation via chi middleware which can be extended.

**Alternatives considered**:
- Jaeger client directly (vendor-locked, OpenTelemetry is the successor)
- AWS X-Ray (vendor-locked to AWS, project uses DigitalOcean)
- Zipkin (less ecosystem support than OpenTelemetry)

---

## Decision 5: FR-038 Operational Dashboards

**Decision**: Add Prometheus metrics exporter to Go backend and deploy Grafana for dashboards. Expose `/metrics` endpoint with standard Go runtime metrics plus custom business metrics.

**Rationale**: Prometheus + Grafana is the most common open-source observability stack, fits the single-server DigitalOcean deployment model, and has minimal resource overhead.

**Alternatives considered**:
- Datadog (paid, overkill for single-server deployment)
- Custom admin dashboard page (not standard, harder to maintain)
- InfluxDB + Chronograf (less community support)

---

## Decision 6: FR-039 Error Rate Alerting

**Decision**: Configure Grafana alerting with Prometheus alert rules for error rate thresholds. Deliver alerts via configured notification channels (email, Slack, or webhook).

**Rationale**: Since FR-038 introduces Prometheus + Grafana, alerting is a natural extension using Grafana's built-in alerting capabilities. No additional infrastructure needed.

**Alternatives considered**:
- Prometheus Alertmanager standalone (adds another component)
- PagerDuty/OpsGenie integration (paid, overkill for current scale)
- Custom cron-based health checks (fragile, non-standard)

---

## Decision 7: FR-033 Admin Panel Status

**Decision**: The C4 architecture docs reference a Java Spring Boot admin panel on port 8081. This is likely a separate, undocumented repo or not yet built. Recommend clarifying with the project owner whether to build a new admin panel in the frontend repo or locate the existing Spring Boot app.

**Rationale**: Building a duplicate admin panel in Next.js when a Spring Boot one may already exist would waste effort. The health endpoint and scraper health endpoint already provide basic monitoring.

**Alternatives considered**:
- Build admin pages in the existing Next.js frontend (possible but scope unclear)
- Use a third-party admin tool like AdminJS or Retool (adds dependency)
