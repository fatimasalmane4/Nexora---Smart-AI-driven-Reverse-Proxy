# Nexora: Smart AI-Driven Reverse Proxy

**Nexora** is a security-focused reverse proxy with AI-driven intelligence. It sits in front of your web applications, inspects every request, blocks malicious traffic with WAF and IDS/IPS controls, and uses an AI inference service to make smarter decisions about traffic compression and optimization, all managed from a single admin dashboard.

It combines a Go-based security proxy, Suricata for network-level detection, a Python AI inference service, an Express/SQLite management backend, and a React frontend.

**Live demo:** https://nexora-pied-chi.vercel.app/

---

## The problem

Securing and accelerating web traffic usually means stitching together several separate tools: a reverse proxy for routing, a WAF for application-layer protection, an IDS/IPS for network threats, and a monitoring stack to see what is happening. Each has its own configuration and its own dashboard, and static rules alone struggle to adapt to the traffic they see.

Nexora brings these together in one platform:

- one reverse proxy that terminates TLS, filters requests, and actively blocks attacks
- centralized WAF and IDS/IPS rule management
- AI-driven decisions that adapt compression and optimization to the traffic
- real-time logging, analytics, and alerting in a single place

---

## What it does

- **Reverse proxying with TLS termination:** the Go security proxy receives public traffic, inspects it, and forwards clean requests to your backend services.
- **WAF protection:** request filtering driven by configurable WAF rules, managed from the admin dashboard.
- **IDS/IPS with Suricata:** Suricata rules and alerts are ingested and enriched, with support for active blocking.
- **AI-driven optimization:** an AI inference service (`services/ai-compression-service`) helps decide how traffic is compressed, working alongside a deduplication cache to reduce bandwidth and latency.
- **Monitoring and analytics:** request logs, traffic analytics, alerts, and Prometheus/Grafana dashboards give visibility into both security events and performance.
- **Access control:** JWT authentication with separate admin and user roles.

---

## Features

### Security

- WAF rule management with a rules API and import/export tooling
- IDS/IPS rule and alert management backed by Suricata
- Active request blocking at the proxy layer
- Rate limiting, Helmet security headers, and CORS controls on the backend
- Secure internal service communication using a shared internal API token

### AI and optimization

- AI inference service for compression decisions
- Deduplication cache in the Go proxy to avoid redundant transfers
- Admin controls for compression and deduplication behavior

### Operations and visibility

- Real-time request logging with search and export
- Traffic analytics and security alerts
- User-facing dashboard, alerts, and traffic log views
- Admin user management with audit logging
- Prometheus and Grafana monitoring stack, plus k6 load-testing scripts

### User and admin workflows

- Signup and login with JWT sessions
- Role-based access for admins and standard users
- Protected routes across the React application
- Admin proxy management, alert management, and user management screens

---

## Architecture

```
                 Internet
                    │
                    ▼
        ┌───────────────────────┐
        │  Go Security Proxy    │  TLS termination, WAF filtering,
        │  (security-proxy/)    │  active blocking, dedup cache
        └───────┬───────┬───────┘
                │       │
      ┌─────────┘       └──────────┐
      ▼                            ▼
┌──────────────┐          ┌────────────────────┐
│  Suricata    │          │  AI Compression    │
│  IDS/IPS     │          │  Inference Service │
└──────┬───────┘          └────────────────────┘
       │ alerts
       ▼
┌──────────────────────────┐       ┌─────────────────────┐
│  Express + SQLite Backend│◄─────►│  React Frontend     │
│  (server/)               │       │  (frontend/)        │
└──────────────────────────┘       └─────────────────────┘
```

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Backend | Node.js, Express, SQLite |
| Security proxy | Go |
| AI service | Python (inference service) |
| IDS/IPS | Suricata |
| Security middleware | Helmet, express-rate-limit, JWT, CORS |
| Monitoring | Prometheus, Grafana, k6, SSE event streaming |

---

## Project structure

```
frontend/                 React application (dashboards, login, admin views)
server/                   Express backend, routes, middleware, SQLite setup
security-proxy/           Go reverse proxy, TLS termination, dedup cache
services/
  ai-compression-service/ AI inference service for compression decisions
  firewall/               WAF rules
  suricata/               Suricata config, rules, and integration service
  perf/                   k6 tests, Prometheus, and Grafana dashboards
scripts/                  Helper scripts (admin bootstrap, client rules API)
docs/                     Deployment guides and architecture notes
```

---

## Getting started

### Prerequisites

- Node.js 18+ and npm
- Go 1.20+ (security proxy)
- Python 3.9+ (AI compression service)
- Optional: Suricata (IDS/IPS integration)
- Optional: Docker (monitoring stack)

### 1. Clone the repository

```bash
git clone https://github.com/fatimasalmane4/Nexora---Smart-AI-driven-Reverse-Proxy.git
cd Nexora---Smart-AI-driven-Reverse-Proxy
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the environment

```bash
cp .env.production.example .env
```

Key settings:

| Variable | Purpose |
|---|---|
| `JWT_SECRET` | Strong secret used to sign auth tokens |
| `INTERNAL_API_TOKEN` | Shared token between the backend and the proxy |
| `SECURITY_PROXY_URL` / `BACKEND_URL` | Internal service URLs |
| `TLS_CERT` / `TLS_KEY` | Paths to the proxy's TLS certificate and key |

---

## Running locally

### Backend

```bash
npm run server
```

Starts the Express backend on `http://localhost:3001`.

### Frontend

```bash
npm run dev
```

Starts the Vite app on `http://localhost:3000` and proxies `/api` to the backend.

### Security proxy

```bash
cd security-proxy
go run main.go
```

For a production-style build:

```bash
go build -o nexora-security-proxy ./main.go
```

### AI compression service

```bash
cd services/ai-compression-service
python inference_service.py
```

### Monitoring stack (optional)

```bash
cd services/perf
docker compose -f docker-compose-monitoring.yml up -d
```

This starts Prometheus and Grafana with the bundled Nexora dashboard.

---

## Usage

1. Open the app at `http://localhost:3000`
2. Register or log in
3. As an admin, manage WAF rules, IDS/IPS settings, proxy configuration, and compression/deduplication
4. Review request logs, analytics, and security alerts
5. Watch performance in Grafana, or load-test with the k6 scripts in `services/perf/`

---

## Security notes

- Never expose the Node.js backend directly to the public internet; route traffic through the Go security proxy.
- Keep `INTERNAL_API_TOKEN` and `JWT_SECRET` private, and never commit `.env` files.
- Use valid TLS certificates for the security proxy in production.
- After creating the bootstrap admin account, remove the bootstrap password variables.

---


This project is released under the MIT License. See `LICENSE` for details.
