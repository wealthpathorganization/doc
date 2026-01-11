# C4 Code-Level Documentation: Infrastructure

## Overview

**Locations:** `/infra-terraform`, `/infra-ansible`
**Cloud Provider:** DigitalOcean
**Purpose:** Infrastructure provisioning and application deployment

---

## 1. Terraform Infrastructure

### Provider Configuration (`main.tf`)

```terraform
terraform {
  required_version = ">= 1.0"
  required_providers {
    digitalocean = {
      source  = "digitalocean/digitalocean"
      version = "~> 2.34"
    }
  }
}

provider "digitalocean" {}  # Uses DIGITALOCEAN_TOKEN env var
```

### Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `droplet_name` | string | "wealthpath" | VM instance name |
| `region` | string | "sgp1" | DO region |
| `size` | string | "s-1vcpu-2gb" | Droplet size ($12/mo) |
| `image` | string | "ubuntu-24-04-x64" | OS image |
| `ssh_key_name` | string | "wealthpath-key" | SSH key identifier |
| `ssh_public_key` | string | REQUIRED | SSH public key |
| `domain` | string | "" | Domain (uses sslip.io if empty) |
| `use_ssl` | bool | true | Enable HTTPS |
| `enable_reserved_ip` | bool | true | Static IP |

### Resources Created (`digitalocean.tf`)

**SSH Key**
```terraform
resource "digitalocean_ssh_key" "wealthpath" {
  name       = var.ssh_key_name
  public_key = var.ssh_public_key
}
```

**Droplet**
```terraform
resource "digitalocean_droplet" "wealthpath" {
  name     = var.droplet_name
  region   = var.region
  size     = var.size
  image    = var.image
  ssh_keys = [digitalocean_ssh_key.wealthpath.fingerprint]
  tags     = [local.app_name, "production"]

  lifecycle {
    create_before_destroy = true
  }
}
```

**Firewall**
```terraform
resource "digitalocean_firewall" "wealthpath" {
  name = "${var.droplet_name}-firewall"

  # Inbound: SSH (22), HTTP (80), HTTPS (443)
  # Outbound: All traffic (TCP, UDP, ICMP)
}
```

**Reserved IP** (conditional)
```terraform
resource "digitalocean_reserved_ip" "wealthpath" {
  count  = var.enable_reserved_ip ? 1 : 0
  region = var.region
}
```

### Outputs (`outputs.tf`)

| Output | Description |
|--------|-------------|
| `server_ip` | Public IP address |
| `droplet_id` | DigitalOcean droplet ID |
| `ssh_command` | SSH connection command |
| `app_url` | Application URL |
| `app_domain` | Domain name |

---

## 2. Ansible Deployment

### Playbook Structure (`playbook.yml`)

```yaml
- name: Deploy WealthPath
  hosts: wealthpath
  become: yes
  vars:
    docker_compose_version: "2.24.0"
```

**Task Execution Order:**
1. System Setup (packages, updates)
2. Docker Installation
3. PostgreSQL Setup
4. Application Setup (clone repo)
5. Configuration (.env generation)
6. Deploy Application (Docker Compose)
7. Health Checks
8. Backup Setup

### Task Files

#### `tasks/system.yml`
- Update apt cache
- Install packages: curl, git, jq, python3-pip, gnupg

#### `tasks/docker.yml`
- Add Docker GPG key and repository
- Install Docker CE, CLI, containerd, compose-plugin
- Start Docker service

#### `tasks/postgresql.yml`
- Install PostgreSQL + contrib
- Configure to listen on all interfaces
- Allow Docker network connections (172.16-18.0.0/12)
- Create database and user

#### `tasks/app.yml`
- Create `/opt/wealthpath` directory
- Clone repository from GitHub
- Force update on each run

#### `tasks/config.yml`
- Get server public IP
- Set domain and SSL configuration
- Generate or preserve secrets (JWT, Postgres password)
- Create `.env` file from template

#### `tasks/deploy.yml`
- Pull Docker images (async, 600s timeout)
- Stop and start services atomically
- List running containers
- Check logs

#### `tasks/health.yml`
- Wait for backend health endpoint (30 retries, 5s interval)
- Display deployment info

#### `tasks/backup.yml`
- Install s3cmd, gzip
- Create backup directory
- Deploy backup/restore scripts
- Configure S3 for DigitalOcean Spaces

### Templates

#### `templates/env.j2`
```jinja2
POSTGRES_USER=wealthpath
POSTGRES_PASSWORD={{ postgres_password }}
POSTGRES_DB=wealthpath
JWT_SECRET={{ jwt_secret }}
DOMAIN={{ final_domain }}
FRONTEND_URL={{ protocol }}://{{ final_domain }}
ALLOWED_ORIGINS={{ protocol }}://{{ final_domain }}

{% if google_client_id %}
GOOGLE_CLIENT_ID={{ google_client_id }}
...
{% endif %}
```

#### `templates/s3cfg.j2`
```jinja2
[default]
access_key = {{ do_spaces_key }}
secret_key = {{ do_spaces_secret }}
host_base = {{ do_spaces_region }}.digitaloceanspaces.com
```

---

## 3. Docker Compose (`docker-compose.deploy.yaml`)

### Services

```yaml
services:
  caddy:
    image: caddy:alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data

  flyway:
    image: ghcr.io/wealthpathorganization/migrations:latest
    network_mode: "host"
    environment:
      FLYWAY_URL: jdbc:postgresql://localhost:5432/wealthpath
    restart: "no"

  backend:
    image: ghcr.io/wealthpathorganization/backend:latest
    expose: ["8080"]
    extra_hosts: ["host.docker.internal:host-gateway"]
    environment:
      DATABASE_URL: postgres://...@host.docker.internal:5432/wealthpath
    depends_on:
      flyway: { condition: service_completed_successfully }

  frontend:
    image: ghcr.io/wealthpathorganization/frontend:latest
    expose: ["3000"]
    depends_on: [backend]

  admin:
    image: ghcr.io/harnguyen/wealthpath-admin:latest
    expose: ["8081"]
```

### Service Dependencies
```
caddy (80, 443)
├── frontend (3000)
│   └── backend (8080)
│       └── flyway (migrations)
│           └── PostgreSQL (host:5432)
├── backend
└── admin (8081)
```

---

## 4. Caddy Configuration (`Caddyfile`)

```caddyfile
{$DOMAIN:localhost} {
    # Admin panel
    @admin path /admin /admin/*
    reverse_proxy @admin admin:8081

    # API routes
    reverse_proxy /api/* backend:8080

    # Frontend
    reverse_proxy /* frontend:3000

    # Security headers
    header {
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
        -Server
    }

    encode gzip zstd
}
```

---

## 5. GitHub Actions Workflows

### Deploy Workflow (`.github/workflows/deploy.yml`)

**Triggers:**
- Push to `main` branch
- Manual workflow_dispatch
- Repository dispatch webhook

**Steps:**
1. Checkout code
2. Setup Python 3.11
3. Install Ansible
4. Setup SSH key from secrets
5. Run Ansible playbook
6. Health check
7. Cleanup

**Required Secrets:**
| Secret | Purpose |
|--------|---------|
| `SERVER_IP` | Target server |
| `SSH_PRIVATE_KEY` | SSH access |
| `DOMAIN` | Application domain |
| `ADMIN_PASSWORD` | Admin panel |
| `GOOGLE_CLIENT_ID` | OAuth |
| `OPENAI_API_KEY` | AI features |
| `DO_SPACES_*` | Backup storage |

### Backup Workflow (`.github/workflows/backup-db.yml`)

**Schedule:**
- Hourly: `0 * * * *` (1-day retention)
- Daily: `0 2 * * *` (7-day retention)
- Weekly: `0 3 * * 0` (30-day retention)

---

## 6. Backup Scripts

### `scripts/backup-db.sh`

```bash
#!/bin/bash
BACKUP_TYPE="${1:-daily}"  # hourly, daily, weekly

# Create dump
pg_dump -U wealthpath -d wealthpath --clean | gzip > $BACKUP_FILE

# Upload to Spaces
s3cmd put $BACKUP_FILE s3://wealthpath-backups/${BACKUP_TYPE}/

# Cleanup old backups based on retention
```

**Retention:**
- Hourly: 1 day
- Daily: 7 days
- Weekly: 30 days

### `scripts/restore-db.sh`

```bash
#!/bin/bash
# Usage: ./restore-db.sh [backup_file | s3://path | latest]

# Download from S3 if needed
# Stop services
# Restore: gunzip -c $BACKUP | psql
# Restart services
```

---

## 7. Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                     DigitalOcean                        │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Droplet (Ubuntu 24.04, s-1vcpu-2gb)             │  │
│  │  ┌─────────────────────────────────────────────┐ │  │
│  │  │ Docker                                      │ │  │
│  │  │ ┌────────────────────────────────────────┐ │ │  │
│  │  │ │ Caddy (80, 443)                        │ │ │  │
│  │  │ ├────────────────────────────────────────┤ │ │  │
│  │  │ │ Frontend│Backend│Admin│Flyway          │ │ │  │
│  │  │ └────────────────────────────────────────┘ │ │  │
│  │  └─────────────────────────────────────────────┘ │  │
│  │  ┌─────────────────────────────────────────────┐ │  │
│  │  │ PostgreSQL (Host, 5432)                    │ │  │
│  │  └─────────────────────────────────────────────┘ │  │
│  │  ┌─────────────────────────────────────────────┐ │  │
│  │  │ Backups → DigitalOcean Spaces              │ │  │
│  │  └─────────────────────────────────────────────┘ │  │
│  │                                                   │  │
│  │  Firewall: SSH(22), HTTP(80), HTTPS(443)        │  │
│  └───────────────────────────────────────────────────┘  │
│  Reserved IP: Static                                    │
└─────────────────────────────────────────────────────────┘

CI/CD:
GitHub Actions → Ansible → Docker Compose
```

---

## 8. Deployment Workflow

### Initial Setup (Terraform)
```bash
cd infra-terraform
terraform init
terraform plan
terraform apply
# Output: server_ip, app_url
```

### Application Deployment (Ansible)
```bash
cd infra-ansible
export SERVER_IP="..."
export DOMAIN="..."
ansible-playbook playbook.yml -v
```

### Automated (GitHub Actions)
```bash
git push origin main  # Triggers deploy workflow
```

---

## Summary

- **Terraform:** Single-command infrastructure provisioning
- **Ansible:** Idempotent application deployment
- **Docker Compose:** Microservices orchestration
- **Caddy:** Automatic SSL, reverse proxy
- **PostgreSQL:** Host-based for performance
- **Backups:** Hourly/Daily/Weekly to DigitalOcean Spaces
- **CI/CD:** GitHub Actions automation
- **Cost:** ~$12/month (s-1vcpu-2gb droplet)
