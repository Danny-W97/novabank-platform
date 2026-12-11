# NovaBank & NovaTech Shop

[![Java 25](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)](pom.xml)
[![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?logo=springboot&logoColor=white)](pom.xml)
[![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)](docker-compose.demo.yaml)
[![Redis 7.4](https://img.shields.io/badge/Redis-7.4-DC382D?logo=redis&logoColor=white)](docker-compose.demo.yaml)
[![Docker Compose](https://img.shields.io/badge/Docker-1--Command%20Demo-2496ED?logo=docker&logoColor=white)](docker-compose.demo.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) | [Polski](README.pl.md)

An educational demonstration platform consisting of two integrated Spring Boot 4 applications and a local DevOps operator console:

- **NovaBank** (`:8080`) — online banking application with accounts, transfers, scheduled payments, demo cards, multi-currency exchange, transaction history, 2FA/TOTP, PDF confirmations and an admin audit panel;
- **NovaTech Shop** (`:8081`) — e-commerce store with a product catalog, independent customer accounts, shopping cart, orders, idempotent payment authorization through NovaBank (or Stripe Sandbox) and refunds;
- **NovaBank Control Center** (`:18110`, optional host UI) — local operator console for DEV/TEST/PROD-like workflows (secret management, Vault AppRole/Secret ID rotation, backups/DR, TOTP recovery verification, load/security audits and payment reconciliation).

> **Scope note:** This project demonstrates multi-service payment integration, idempotency, distributed sessions, database migrations, automated testing and observability. It is not a real bank, payment operator or production system.

---

## Quick Start

Choose one of two independent startup modes (stop one before starting the other so ports `8080`, `8081`, `5300`, `5400`, `6379` do not conflict).

### Option 1 (Recommended for quick review): One-Command Docker Demo

Runs **both Spring Boot apps + 2× PostgreSQL 18 + Redis 7.4 + Mailpit** inside isolated containers — **no local JDK 25, Maven, Python or WSL required**, only Docker Engine + Docker Compose:

```bash
docker compose -f docker-compose.demo.yaml up --build
```

- Uses isolated demo volumes (`novabank_demo_*`) and synthetic local-only demo settings so it never touches DEV configuration or data.
- Automatically runs all Flyway migrations (31 bank + 17 shop migrations) and seeds the NovaTech Shop settlement account (`10000000000000000000000001`), so end-to-end shop checkout and bank payment authorization work out of the box.
- First build downloads Maven dependencies inside the builder container (~2–3 min); subsequent starts take ~30–40 seconds.
- If a default port is already in use on your host, override it inline (for example `DEMO_SHOP_PORT=18081 docker compose -f docker-compose.demo.yaml up --build`).
- Stop and clean up demo containers and volumes:

```bash
docker compose -f docker-compose.demo.yaml down -v
```

**Default demo addresses:**

| Service | URL |
|---|---|
| NovaBank (Client & Login) | <http://localhost:8080/login> |
| NovaBank Admin Panel | <http://localhost:8080/admin> (requires `ADMIN` role) |
| NovaTech Shop | <http://localhost:8081/novatech_shop.html> |
| Mailpit (Local Inbox / Verification Links) | <http://localhost:18026> |
| NovaBank Actuator Health | <http://localhost:8082/actuator/health> |
| NovaTech Shop Actuator Health | <http://localhost:8083/actuator/health> |

> **Try an end-to-end payment in 2 minutes:** register a user in NovaBank (`/register`, starting balance `10 000 PLN`), activate the account using the link in Mailpit (`:18026`), then register in NovaTech Shop (`:8081`), add a product to the cart and pay via NovaBank.

### Option 2 (Optional — Full DevOps / Operator Mode): Local Control Center

To explore the operator console (DEV secret generation, HashiCorp Vault integration, backups/DR, TOTP key rotation, payment reconciliation and automated security/load suites), launch Control Center on the host (requires WSL 2/Linux/macOS, Python 3.10+, JDK 25 and Docker):

```bash
bash ./scripts/start.sh
```

The web UI opens at `http://127.0.0.1:18110` (CLI menu: `bash ./scripts/start.sh --cli`). Use Bash `.sh` rather than PowerShell `.ps1` inside WSL.

- **DEV Setup & Secrets:** configure isolated `.novabank/env/project.env` and `.novabank/env/dev.env` without committing secrets (`.novabank/` is git-ignored).
- **DEV Balance Adjustments & Payment Reconciliation:** audited, idempotent balance adjustments and historical payment case resolution.
- **Vault & PROD-like Procedures:** status, AppRole/Secret ID rotation, TLS keystores and PROD builds with explicit typed `PROD` confirmation (local verified HTTPS Vault only; never stores input secrets in job history).
- **Notifications & Diagnostics:** aggregates bank/shop WARN/ERROR logs and panel job status. Navigation supports PL/EN switching. Full reference: [Control Center in the main operating guide](docs/General_Instruction.md#control-center).

---

## Architecture

```mermaid
flowchart TB
    User["Browser / Client"]
    Bank["NovaBank :8080\nSpring Boot 4.1 · JPA · Flyway · Spring Security"]
    Shop["NovaTech Shop :8081\nSpring Boot 4.1 · JDBC · Flyway · Spring Security"]
    BankDB[("PostgreSQL 18\nbankdb :5300")]
    ShopDB[("PostgreSQL 18\nshopdb :5400")]
    Redis[("Redis 7.4\nSessions & Rate Limiting :6379")]
    Mailpit["Mailpit\nSMTP :11026 · Web :18026"]
    Obs["Actuator :8082 / :8083\nPrometheus · Grafana · Alertmanager"]

    User -->|Banking UI & Payment Auth| Bank
    User -->|Storefront & Checkout| Shop
    Shop -->|Payment Auth, Status & Refund API| Bank
    Bank --> BankDB
    Bank --> Redis
    Bank --> Mailpit
    Shop --> ShopDB
    Shop --> Redis
    Bank -.->|Metrics| Obs
    Shop -.->|Metrics| Obs
```

NovaBank uses PostgreSQL, JPA, Flyway, Spring Security and indexed Spring Sessions stored in Redis. NovaTech Shop uses PostgreSQL/JDBC, Flyway, Spring Security and JDBC sessions, with Redis supporting rate limiting and auxiliary state. The `prod` profile integrates with HashiCorp Vault for external secret management.

---

## Visual Showcase

### NovaBank Dashboard & Login

![NovaBank Client Dashboard](scripts/control-center/guide/guide-assets/bank-dashboard.png)

![NovaBank Login](scripts/control-center/guide/guide-assets/bank-login.png)

### NovaTech Shop Storefront

![NovaTech Shop Home](scripts/control-center/guide/guide-assets/shop-home.png)

### Administration, Control Center & Observability

![NovaBank Admin Panel](scripts/control-center/guide/guide-assets/admin-overview.png)

![NovaBank Control Center](scripts/control-center/guide/guide-assets/control-center.png)

![Grafana Monitoring Dashboard](scripts/control-center/guide/guide-assets/grafana.png)

---

## Main Capabilities

**NovaBank:**
- registration with email verification, login, password changes and login history;
- bank accounts, balances, standard and scheduled transfers, and saved recipients;
- demo cards, online payments, refunds and shop payment authorization with idempotency keys;
- multi-currency exchange, configurable user limits, distributed rate limiting and 2FA/TOTP (AES-GCM encrypted keyring with rotation support);
- administrative auditing, technical data retention and PDF confirmation export.

**NovaTech Shop:**
- product catalog (30+ seeded products), customer accounts, delivery addresses and shopping cart;
- orders, payments via NovaBank or Stripe Sandbox, and refunds;
- durable payment attempts, automatic reconciliation with the bank and signed payment-provider webhooks;
- independent customer authentication and CSRF protection.

---

## Technology Stack

- **Backend:** Java 25, Spring Boot 4.1.0, Spring Security, Spring Data JPA / JDBC, Spring Session, Thymeleaf, Maven Wrapper;
- **Data & Messaging:** PostgreSQL 18 (database-per-service), Flyway (31 bank + 17 shop migrations), Redis 7.4, Mailpit;
- **Observability & Docs:** Spring Boot Actuator, Micrometer, Prometheus, Grafana, Alertmanager, Springdoc OpenAPI;
- **Security & Testing:** JUnit 5, Testcontainers, HTTP E2E smoke suite, Gitleaks & OSV dependency scans in GitHub Actions, HashiCorp Vault (`prod` profile), non-root multi-stage Docker images (`USER 10001`).

---

## Manual DEV Startup (Without Docker Demo)

Local host development requires JDK 25, Docker Engine with Docker Compose, Git, Bash/`curl`/`jq`, and on Windows WSL 2 with Python 3.10+ and JDK 25 installed in WSL.

1. Generate the two separated DEV env files via `bash ./scripts/start.sh` (DEV Setup) or:
   ```bash
   python3 -B scripts/control-center/web/dev_env_layout.py prepare
   ```
   `project.env` owns non-sensitive infrastructure ports/settings; `dev.env` owns local DEV passwords and keys (do not copy the legacy `.env.example` wholesale into `project.env`; see [configuration conflict handling](docs/General_Instruction.md#manual-conflict)).
2. Start local infrastructure containers only:
   ```bash
   docker compose --env-file .novabank/env/project.env --env-file .novabank/env/dev.env up -d postgres shop-postgres redis mailpit
   docker compose --env-file .novabank/env/project.env --env-file .novabank/env/dev.env ps
   ```
3. Build and launch both applications from Control Center or IntelliJ IDEA (`dev` profile). Local infrastructure ports bind strictly to `127.0.0.1` (`5300`, `5400`, `6379`, `11026`, `18026`).

### Unlocking Administrator Privileges

Registration via web forms creates standard `USER` accounts. To unlock `/admin`:

1. Register an account at `/register` and activate it via Mailpit (<http://localhost:18026>).
2. Assign the `ADMIN` role:
   - **Docker Demo mode:**
     ```bash
     docker exec -it novabank-demo-postgres psql -U bankuser -d bankdb -c "UPDATE users SET role = 'ADMIN' WHERE email = 'your_email@example.test';"
     ```
     (Or pass `DEMO_ADMIN_EMAIL=your_email@example.test` when starting `docker-compose.demo.yaml`.)
   - **DEV mode:** set `ADMIN_EMAIL=your_email@example.test` in `.novabank/env/dev.env` and restart Bank, or run the same SQL against container `bank-postgres`.
3. Sign out and sign back in, then open <http://localhost:8080/admin>. Full instructions: [docs/General_Instruction.md](docs/General_Instruction.md#42-bank-administrator).

---

## Spring Profiles

- **`dev`** — local host development using `.novabank/env/*.env`, local PostgreSQL/Redis/Mailpit and HTTP (no Vault/Stripe required).
- **`test`** — automated testing with isolated Testcontainers PostgreSQL and Redis instances.
- **`prod`** — requires external secret management (HashiCorp Vault + AppRole), TLS and secure cookies.

---

## Tests and CI/CD

Tests follow Maven naming conventions (`*Test.java` for fast unit/MVC tests without Docker; `*IT.java` for Testcontainers and integration flows via Failsafe):

```bash
# Unit tests (no Docker required)
./mvnw -Punit-tests test
./mvnw -f shop-app/pom.xml -Punit-tests test

# Integration tests (requires Docker Engine)
./mvnw -Pintegration-tests verify
./mvnw -f shop-app/pom.xml -Pintegration-tests verify
```

The HTTP E2E smoke test in [scripts/e2e-smoke.sh](scripts/e2e-smoke.sh) verifies bank/shop health, customer registration, login, CSRF rotation, cart operations, order creation and idempotent shop-to-bank payment authorization.

The GitHub Actions pipeline in [.github/workflows/ci.yml](.github/workflows/ci.yml) runs Mermaid validation, Gitleaks secret scans, OSV dependency scans, Control Center Python/JS tests, bank & shop unit and Testcontainers integration tests, and the full HTTP E2E flow.

---

## Secret Configuration & Monitoring

- Never commit `.novabank/`, real database passwords, `BANK_API_KEY` / `BANK_API_KEYS`, Stripe keys, `TOTP_ENCRYPTION_KEY`, Vault AppRole credentials, keystores, backups or logs.
- Optional Prometheus, Grafana and Alertmanager stack:
  ```bash
  bash scripts/monitoring/monitoring.sh setup
  bash scripts/monitoring/monitoring.sh start
  bash scripts/monitoring/monitoring.sh status
  ```
  Requires `.novabank/monitoring/.env.monitoring` created from [infra/monitoring/.env.monitoring.example](infra/monitoring/.env.monitoring.example).

---

## Documentation

The complete operating manual for the entire platform — **NovaBank, NovaTech Shop and Control Center** — is maintained in two equivalent language versions:

- [General_Instruction.md — English](docs/General_Instruction.md);
- [General_Instruction.pl.md — Polish](docs/General_Instruction.pl.md).

These are the only documents in `docs/`. They cover first-time setup, DEV/TEST/PROD profiles, bank and shop usage, Control Center actions, payments/Stripe TEST, Vault/TOTP/TLS, monitoring, backups/restore/DR, testing and troubleshooting. An optional local interactive guide is also available via `bash scripts/control-center/interactive-guide.sh`.

---

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
