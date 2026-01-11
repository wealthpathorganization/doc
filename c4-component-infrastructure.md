# C4 Component Documentation: Infrastructure

## Overview

**Name:** WealthPath Infrastructure
**Type:** Cloud Infrastructure & Deployment
**Technology:** Terraform, Ansible, Docker, Caddy
**Location:** `/infra-terraform`, `/infra-ansible`

---

## Purpose

The Infrastructure component provides:

- Cloud resource provisioning (DigitalOcean)
- Automated application deployment
- SSL/TLS certificate management
- Database management and backups
- CI/CD pipeline automation
- Monitoring and health checks

---

## Software Features

| Feature | Description |
|---------|-------------|
| Infrastructure as Code | Terraform for DigitalOcean resources |
| Configuration Management | Ansible for server setup and deployment |
| Container Orchestration | Docker Compose for service management |
| Reverse Proxy | Caddy with automatic SSL |
| Database Management | PostgreSQL on host with backups |
| Backup Automation | Hourly/daily/weekly to Spaces |
| CI/CD | GitHub Actions workflows |
| Health Monitoring | Endpoint checks and alerts |

---

## Code Elements

This component synthesizes the following code-level documentation:

| File | Description |
|------|-------------|
| [c4-code-infrastructure.md](./c4-code-infrastructure.md) | Complete infrastructure documentation |

---

## Sub-Components

### 1. Terraform (Provisioning)

**Location:** `/infra-terraform`

**Resources Created:**
| Resource | Purpose |
|----------|---------|
| Droplet | Ubuntu 24.04 VM (s-1vcpu-2gb) |
| SSH Key | Passwordless server access |
| Firewall | Port restrictions (22, 80, 443) |
| Reserved IP | Static public IP address |

**Outputs:**
- `server_ip` - Public IP address
- `app_url` - Application URL
- `ssh_command` - SSH connection command

### 2. Ansible (Deployment)

**Location:** `/infra-ansible`

**Playbook Tasks:**
1. System Setup - Packages, updates
2. Docker Installation - Engine + Compose
3. PostgreSQL Setup - Database, users, networking
4. Application Setup - Clone repository
5. Configuration - Generate .env secrets
6. Deploy - Docker Compose orchestration
7. Health Checks - Service verification
8. Backup Setup - Scripts and S3 config

**Templates:**
- `env.j2` - Environment configuration
- `s3cfg.j2` - Backup storage config

### 3. Docker Compose (Orchestration)

**Services:**
| Service | Image | Port |
|---------|-------|------|
| Caddy | caddy:alpine | 80, 443 |
| Backend | ghcr.io/.../backend | 8080 |
| Frontend | ghcr.io/.../frontend | 3000 |
| Admin | ghcr.io/.../admin | 8081 |
| Flyway | ghcr.io/.../migrations | - |

### 4. Caddy (Reverse Proxy)

**Routing:**
| Path | Target |
|------|--------|
| `/admin/*` | admin:8081 |
| `/api/*` | backend:8080 |
| `/*` | frontend:3000 |

**Features:**
- Automatic Let's Encrypt SSL
- GZIP compression
- Security headers

### 5. Backup System

**Schedule:**
| Type | Schedule | Retention |
|------|----------|-----------|
| Hourly | Every hour | 1 day |
| Daily | 2 AM UTC | 7 days |
| Weekly | Sunday 3 AM | 30 days |

**Storage:** DigitalOcean Spaces (S3-compatible)

---

## Interfaces

### GitHub Actions API

**Triggers:**
- Push to `main` branch
- Manual workflow dispatch
- Repository dispatch webhook

### SSH Interface

**Protocol:** SSH (port 22)
**Authentication:** Key-based
**Purpose:** Ansible deployment

### HTTP/HTTPS Interface

**Ports:** 80 (redirect), 443 (SSL)
**Purpose:** Application access

---

## Dependencies

### External Systems

| System | Purpose |
|--------|---------|
| DigitalOcean | Cloud infrastructure |
| GitHub Container Registry | Docker images |
| GitHub Actions | CI/CD automation |
| Let's Encrypt | SSL certificates |
| DigitalOcean Spaces | Backup storage |

---

## Deployment Flow

```
Code Push to main
    │
    ▼
GitHub Actions Triggered
    │
    ├── Setup SSH key
    ├── Install Ansible
    │
    ▼
Ansible Playbook Execution
    │
    ├── System preparation
    ├── Docker image pull
    ├── Service deployment
    └── Health verification
    │
    ▼
Application Live
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    DigitalOcean Cloud                        │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Droplet (Ubuntu 24.04)                  │    │
│  │                                                      │    │
│  │  ┌─────────────────────────────────────────────┐    │    │
│  │  │              Docker Engine                   │    │    │
│  │  │  ┌─────────────────────────────────────┐    │    │    │
│  │  │  │ Caddy (80, 443)                     │    │    │    │
│  │  │  │   ├── Frontend (3000)               │    │    │    │
│  │  │  │   ├── Backend (8080)                │    │    │    │
│  │  │  │   └── Admin (8081)                  │    │    │    │
│  │  │  └─────────────────────────────────────┘    │    │    │
│  │  └─────────────────────────────────────────────┘    │    │
│  │                                                      │    │
│  │  ┌─────────────────────────────────────────────┐    │    │
│  │  │ PostgreSQL (Host, 5432)                     │    │    │
│  │  └─────────────────────────────────────────────┘    │    │
│  │                                                      │    │
│  │  ┌─────────────────────────────────────────────┐    │    │
│  │  │ Backup Scripts → Spaces                     │    │    │
│  │  └─────────────────────────────────────────────┘    │    │
│  │                                                      │    │
│  │  Firewall: SSH(22), HTTP(80), HTTPS(443)           │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Reserved IP: Static                                        │
│  DNS: Custom domain or sslip.io                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Cost

| Resource | Cost/Month |
|----------|------------|
| Droplet (s-1vcpu-2gb) | $12 |
| Reserved IP | Included |
| Spaces (backup) | ~$5 |
| **Total** | **~$17** |

---

## Component Diagram

```mermaid
C4Component
    title Infrastructure Component Diagram

    Container_Boundary(infra, "Infrastructure") {
        Component(terraform, "Terraform", "HCL", "Provisioning")
        Component(ansible, "Ansible", "YAML", "Deployment")
        Component(compose, "Docker Compose", "YAML", "Orchestration")
        Component(caddy, "Caddy", "Config", "Reverse proxy")
        Component(backup, "Backup Scripts", "Bash", "Database backups")
    }

    System_Ext(do, "DigitalOcean", "Cloud")
    System_Ext(ghcr, "GitHub Registry", "Images")
    System_Ext(gh, "GitHub Actions", "CI/CD")
    System_Ext(spaces, "DO Spaces", "Backup storage")

    Rel(terraform, do, "Provisions")
    Rel(ansible, compose, "Deploys")
    Rel(compose, ghcr, "Pulls from")
    Rel(gh, ansible, "Triggers")
    Rel(backup, spaces, "Uploads to")
```
