# C4 Container Documentation: WealthPath

## Overview

This document describes the deployment containers in the WealthPath system, mapping components to actual deployment units with their APIs and infrastructure details.

---

## Containers

### 1. Backend API Container

**Name:** wealthpath-backend
**Type:** API Server
**Technology:** Go 1.24, chi/v5
**Image:** `ghcr.io/wealthpathorganization/backend:latest`
**Port:** 8080 (internal)

#### Purpose
Core REST API providing all business logic, authentication, and data management for the WealthPath application.

#### Deployment
```yaml
backend:
  image: ghcr.io/wealthpathorganization/backend:latest
  expose: ["8080"]
  extra_hosts: ["host.docker.internal:host-gateway"]
  environment:
    DATABASE_URL: postgres://...@host.docker.internal:5432/wealthpath
    JWT_SECRET: ${JWT_SECRET}
    ALLOWED_ORIGINS: ${ALLOWED_ORIGINS}
  depends_on:
    flyway: { condition: service_completed_successfully }
  restart: always
```

#### API Interface
- **Protocol:** HTTP REST
- **Format:** JSON
- **Authentication:** JWT Bearer tokens
- **Specification:** [apis/backend-api.yaml](./apis/backend-api.yaml)

#### Components Deployed
- All 17 HTTP handlers
- All 14 business services
- All 10 repositories
- Scheduler (cron jobs)
- Scraper system

#### Environment Variables
| Variable | Required | Purpose |
|----------|----------|---------|
| `DATABASE_URL` | Yes | PostgreSQL connection |
| `JWT_SECRET` | Yes | Token signing |
| `ALLOWED_ORIGINS` | Yes | CORS origins |
| `GOOGLE_CLIENT_ID` | No | OAuth |
| `OPENAI_API_KEY` | No | AI chat |
| `VAPID_PUBLIC_KEY` | No | Push notifications |

---

### 2. Frontend Container

**Name:** wealthpath-frontend
**Type:** Web Application
**Technology:** Next.js 14, Node.js
**Image:** `ghcr.io/wealthpathorganization/frontend:latest`
**Port:** 3000 (internal)

#### Purpose
Server-side rendered web application providing the user interface for desktop and mobile browsers.

#### Deployment
```yaml
frontend:
  image: ghcr.io/wealthpathorganization/frontend:latest
  expose: ["3000"]
  environment:
    NEXT_PUBLIC_API_URL: ${NEXT_PUBLIC_API_URL}
    NEXT_PUBLIC_BASE_URL: ${NEXT_PUBLIC_BASE_URL}
  depends_on: [backend]
  restart: always
```

#### Components Deployed
- Next.js App Router (12 pages)
- React components (40+)
- Zustand auth store
- API client

#### Environment Variables
| Variable | Required | Purpose |
|----------|----------|---------|
| `NEXT_PUBLIC_API_URL` | Yes | Backend API URL |
| `NEXT_PUBLIC_BASE_URL` | Yes | Frontend base URL |

---

### 3. Database Migrations Container

**Name:** wealthpath-migrations
**Type:** Database Migration
**Technology:** Flyway
**Image:** `ghcr.io/wealthpathorganization/migrations:latest`
**Network:** Host (direct DB access)

#### Purpose
One-time container that runs database migrations before application startup.

#### Deployment
```yaml
flyway:
  image: ghcr.io/wealthpathorganization/migrations:latest
  network_mode: "host"
  environment:
    FLYWAY_URL: jdbc:postgresql://localhost:5432/wealthpath
    FLYWAY_CONNECT_RETRIES: 10
    FLYWAY_BASELINE_ON_MIGRATE: "true"
  restart: "no"
```

#### Components Deployed
- SQL migration scripts
- Schema version control

---

### 4. Admin Panel Container

**Name:** wealthpath-admin
**Type:** Admin Dashboard
**Technology:** Java, Spring Boot
**Image:** `ghcr.io/harnguyen/wealthpath-admin:latest`
**Port:** 8081 (internal)

#### Purpose
Administrative dashboard for system management and monitoring.

#### Deployment
```yaml
admin:
  image: ghcr.io/harnguyen/wealthpath-admin:latest
  expose: ["8081"]
  extra_hosts: ["host.docker.internal:host-gateway"]
  environment:
    DATABASE_URL: jdbc:postgresql://host.docker.internal:5432/wealthpath
    ADMIN_PASSWORD: ${ADMIN_PASSWORD}
  depends_on:
    flyway: { condition: service_completed_successfully }
  restart: always
```

#### Environment Variables
| Variable | Required | Purpose |
|----------|----------|---------|
| `DATABASE_URL` | Yes | PostgreSQL JDBC |
| `ADMIN_PASSWORD` | Yes | Admin auth |

---

### 5. Reverse Proxy Container

**Name:** caddy
**Type:** Reverse Proxy / Load Balancer
**Technology:** Caddy
**Image:** `caddy:alpine`
**Ports:** 80, 443 (public)

#### Purpose
HTTP/HTTPS reverse proxy with automatic SSL certificate management.

#### Deployment
```yaml
caddy:
  image: caddy:alpine
  ports: ["80:80", "443:443"]
  volumes:
    - ./Caddyfile:/etc/caddy/Caddyfile:ro
    - caddy_data:/data
    - caddy_config:/config
```

#### Routing Configuration
```caddyfile
{$DOMAIN} {
    @admin path /admin /admin/*
    reverse_proxy @admin admin:8081

    reverse_proxy /api/* backend:8080
    reverse_proxy /* frontend:3000

    header {
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
        -Server
    }
    encode gzip zstd
}
```

#### Features
- Automatic Let's Encrypt SSL
- HTTP → HTTPS redirect
- GZIP/Zstd compression
- Security headers

---

### 6. PostgreSQL Database

**Name:** PostgreSQL
**Type:** Relational Database
**Technology:** PostgreSQL 16
**Deployment:** Host-based (not containerized)
**Port:** 5432

#### Purpose
Primary data storage for all application data.

#### Configuration
- Listen address: 0.0.0.0
- Docker network access: 172.16.0.0/12, 172.17.0.0/16, 172.18.0.0/16

#### Schema
| Table | Purpose |
|-------|---------|
| users | User accounts |
| transactions | Financial transactions |
| budgets | Category budgets |
| debts | Debt records |
| debt_payments | Payment history |
| savings_goals | Savings targets |
| recurring_transactions | Scheduled transactions |
| interest_rates | Bank rate data |
| interest_rate_history | Historical rates |
| rate_subscriptions | User rate alerts |
| rate_notifications | Notification log |
| push_subscriptions | Device registrations |
| notification_preferences | User preferences |
| notification_log | Notification history |

---

### 7. Mobile App (Standalone)

**Name:** WealthPath Mobile
**Type:** Mobile Application
**Technology:** React Native, Expo
**Distribution:** App Store, Google Play

#### Purpose
Native mobile application with offline-first architecture.

#### Local Storage
- SQLite database (Drizzle ORM)
- SecureStore for credentials
- Sync queue for offline operations

---

## Container Diagram

```mermaid
C4Container
    title WealthPath Container Diagram

    Person(user, "User", "Personal finance user")

    System_Boundary(wealthpath, "WealthPath System") {
        Container(caddy, "Caddy", "Reverse Proxy", "SSL, routing")
        Container(frontend, "Frontend", "Next.js", "Web UI")
        Container(backend, "Backend", "Go", "REST API")
        Container(admin, "Admin", "Spring Boot", "Admin UI")
        Container(flyway, "Flyway", "Java", "Migrations")
        ContainerDb(db, "PostgreSQL", "Database", "Data storage")
    }

    Container(mobile, "Mobile App", "React Native", "iOS/Android")

    System_Ext(oauth, "OAuth", "Auth providers")
    System_Ext(openai, "OpenAI", "AI API")
    System_Ext(banks, "Banks", "Rate scraping")
    System_Ext(spaces, "DO Spaces", "Backups")

    Rel(user, caddy, "HTTPS", "443")
    Rel(user, mobile, "Native")
    Rel(caddy, frontend, "HTTP", "3000")
    Rel(caddy, backend, "HTTP", "8080")
    Rel(caddy, admin, "HTTP", "8081")
    Rel(frontend, backend, "HTTP", "8080")
    Rel(backend, db, "TCP", "5432")
    Rel(admin, db, "TCP", "5432")
    Rel(flyway, db, "TCP", "5432")
    Rel(mobile, backend, "HTTPS", "443")
    Rel(backend, oauth, "HTTPS")
    Rel(backend, openai, "HTTPS")
    Rel(backend, banks, "HTTPS")
    Rel(backend, spaces, "HTTPS")
```

---

## Deployment Architecture

```
Internet
    │
    ▼
┌──────────────────────────────────────────────────────────┐
│              DigitalOcean Reserved IP                     │
│                    (Static IP)                            │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│              DigitalOcean Firewall                        │
│         SSH(22), HTTP(80), HTTPS(443)                    │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────┐
│              Droplet (Ubuntu 24.04)                       │
│  ┌────────────────────────────────────────────────────┐  │
│  │                   Docker                            │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │           Caddy (80, 443)                    │  │  │
│  │  │  ┌────────┐ ┌────────┐ ┌────────┐           │  │  │
│  │  │  │Frontend│ │Backend │ │ Admin  │           │  │  │
│  │  │  │ :3000  │ │ :8080  │ │ :8081  │           │  │  │
│  │  │  └────────┘ └────────┘ └────────┘           │  │  │
│  │  │                  │                           │  │  │
│  │  │           Flyway (migrations)                │  │  │
│  │  └──────────────────┬───────────────────────────┘  │  │
│  └─────────────────────┼──────────────────────────────┘  │
│                        │                                  │
│  ┌─────────────────────▼──────────────────────────────┐  │
│  │        PostgreSQL (Host, :5432)                     │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │              Backup Scripts → Spaces                 │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

---

## Infrastructure Details

| Resource | Specification | Cost |
|----------|---------------|------|
| Droplet | s-1vcpu-2gb (1 vCPU, 2GB RAM, 50GB SSD) | $12/mo |
| Reserved IP | Static IPv4 | Included |
| Spaces (Backup) | S3-compatible storage | ~$5/mo |
| **Total** | | **~$17/mo** |

---

## Scaling Considerations

### Vertical Scaling
- Upgrade droplet size: s-2vcpu-4gb ($24/mo)
- Add more RAM for PostgreSQL

### Horizontal Scaling
- Add read replicas for PostgreSQL
- Deploy multiple backend instances
- Add load balancer

### Container Optimization
- Resource limits per container
- Health checks
- Auto-restart policies

---

## Related Documentation

- [c4-component.md](./c4-component.md) - Component index
- [c4-context.md](./c4-context.md) - System context
- [apis/backend-api.yaml](./apis/backend-api.yaml) - API specification
