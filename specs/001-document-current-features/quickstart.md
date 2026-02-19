# Quickstart: WealthPath Development

**Branch**: `001-document-current-features`
**Date**: 2026-02-19

## Prerequisites

- Go 1.24+
- Node.js 18+ with npm/bun
- PostgreSQL 16
- Expo CLI (for mobile)
- Docker (optional, for containerized development)

## Repository Setup

```bash
# Clone all repos
git clone https://github.com/wealthpathorganization/backend.git
git clone https://github.com/wealthpathorganization/frontend.git
git clone https://github.com/wealthpathorganization/mobile.git  # if exists, or WealthPath
git clone https://github.com/wealthpathorganization/doc.git
git clone https://github.com/wealthpathorganization/infra-terraform.git
git clone https://github.com/wealthpathorganization/infra-ansible.git
```

## Backend (Go)

```bash
cd backend

# Set environment variables
export DATABASE_URL="postgres://user:pass@localhost:5432/wealthpath?sslmode=disable"
export JWT_SECRET="your-dev-secret"
export ENV="development"

# Run database migrations (Flyway)
# Ensure PostgreSQL is running and database exists

# Start the API server
go run cmd/api/main.go
# Server starts on :8080
```

**Key endpoints for verification:**
- Health: `GET http://localhost:8080/api/health`
- Register: `POST http://localhost:8080/api/auth/register`
- Interest rates: `GET http://localhost:8080/api/interest-rates`

## Frontend (Next.js)

```bash
cd frontend

# Install dependencies
npm install  # or bun install

# Set environment variables
export NEXT_PUBLIC_API_URL="http://localhost:8080"
export NEXT_PUBLIC_BASE_URL="http://localhost:3000"

# Start development server
npm run dev
# Frontend starts on :3000
```

## Mobile (Expo)

```bash
cd mobile

# Install dependencies
npm install  # or bun install

# Set API URL
export EXPO_PUBLIC_API_URL="http://localhost:8080"

# Start Expo development server
npx expo start
# Scan QR code with Expo Go app
```

## Remaining Implementation Tasks

See [plan.md](./plan.md) for the list of PARTIAL and NOT IMPLEMENTED items that need work.

### Quick Fixes (< 2 hours each)
1. FR-015: Move calculator route to public in `backend/cmd/api/main.go`
2. FR-005: Add transaction edit dialog in `frontend/src/app/[locale]/(dashboard)/transactions/page.tsx`
3. FR-001: Add OAuth buttons to `frontend/src/app/[locale]/(auth)/register/page.tsx`

### New Features (1-3 days each)
4. FR-035: Account deletion endpoint + UI
5. FR-037: OpenTelemetry distributed tracing
6. FR-038: Prometheus metrics + Grafana dashboards
7. FR-039: Grafana alerting rules
