# 🔨 Live Auction Management System (LAMS)

> A modern, secure and real-time **Live Auction Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> List, bid, win, pay, ship and review, all in one place, live. ⚡

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache%20%26%20Pub%2FSub-DC382D?logo=redis&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-010101?logo=socketdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [⚡ Real-Time Bidding Design](#-real-time-bidding-design)
10. [🔐 Security & Fraud Prevention](#-security--fraud-prevention)
11. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
12. [📚 API Documentation](#-api-documentation)
13. [🧪 Testing](#-testing)
14. [🐳 Docker](#-docker)
15. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
16. [🩹 Troubleshooting](#-troubleshooting)
17. [🗺️ Roadmap](#️-roadmap)
18. [👨‍💻 Author](#-author)
19. [📄 License](#-license)

---

## 📖 Overview

LAMS lets sellers list items, auctioneers run live and timed auctions, and bidders compete in **real time**. It handles the whole lifecycle: registration, verification, listing, bidding, winner selection, payment, shipping, disputes and reviews. All of it is auditable, fair and secure, for one marketplace or a network of auction houses.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages auction houses, roles, fees and settings |
| 🏢 **Admin / Moderator** | Approves listings and sellers, moderates content, resolves disputes, reviews fraud alerts |
| 🎙️ **Auctioneer** | Schedules and runs live auctions, controls lots, pauses/extends/closes bidding |
| 🏷️ **Seller** | Lists items, sets starting and reserve prices, tracks bids, ships sold items, receives payouts |
| 🙋 **Bidder / Buyer** | Browses, watches items, places bids (manual or automatic), pays and tracks orders |
| 💰 **Finance Officer** | Reviews payments, commissions, refunds, payouts and financial reports |
| 🎧 **Support Agent** | Handles tickets, disputes and account issues |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵 (bidders and sellers)
- [ ] Registration with email verification, plus forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change for staff accounts
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `ADMIN`, `AUCTIONEER`, `SELLER`, `BIDDER`, `FINANCE_OFFICER`, `SUPPORT_AGENT`
- [ ] Method-level security (`@PreAuthorize`) and ownership rules (a seller manages **only their own listings**, a bidder sees **only their own bids and orders**)
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] Optional 2FA (strongly recommended for sellers, finance and admin accounts)

### 👤 2. User Profiles & Verification (KYC)
- [ ] Profile with name, avatar, contact details, shipping and billing addresses
- [ ] Seller verification (identity and business documents stored in MinIO) 🪪
- [ ] Bidder verification before high-value bidding (payment method on file or deposit)
- [ ] Seller and bidder **ratings and reputation score** ⭐
- [ ] Suspend, ban and reinstate accounts with a recorded reason
- [ ] Notification and privacy preferences

### 🗂️ 3. Categories & Item Catalogue
- [ ] Hierarchical categories and tags (art, antiques, electronics, vehicles, jewellery, collectibles…)
- [ ] Item details: title, description, condition, provenance, dimensions, weight, attributes
- [ ] Multiple images and documents per item, with certificates of authenticity (MinIO) 🖼️
- [ ] Draft → pending review → approved/rejected listing workflow
- [ ] Prohibited-item rules and moderation queue 🚫
- [ ] Full-text search, filters and sorting (price, ending soon, category, location)

### 🔨 4. Auction Management
- [ ] Auction types: **English (ascending)**, **timed**, **live (auctioneer-led)**, **sealed-bid**, **Dutch (descending)** *(Dutch and sealed-bid can ship later)*
- [ ] Starting price, **reserve price**, **bid increment** rules and **Buy-It-Now** price
- [ ] Start/end schedule with automatic open and close 🕒
- [ ] **Anti-sniping**: a bid in the last minutes extends the auction by a configurable time
- [ ] Lots and catalogues: group items into a single live auction event with lot order
- [ ] Pause, resume, extend, cancel and withdraw lots (always with a reason)
- [ ] Auction status: `DRAFT → SCHEDULED → LIVE → CLOSED → SOLD / UNSOLD / CANCELLED`
- [ ] Relist unsold items in one click

### 💸 5. Bidding Engine
- [ ] Place bids with strict validation (amount ≥ current price + increment, auction is live, bidder is eligible)
- [ ] **Real-time** bid updates to every viewer over WebSocket ⚡
- [ ] **Proxy / auto-bidding**: the system bids on the user's behalf up to their maximum
- [ ] Highest-bidder and **outbid** detection with instant notification
- [ ] **Concurrency-safe**: two simultaneous bids never both win; every bid gets a strict order
- [ ] Complete **bid history** per auction (bidder shown as an alias for privacy)
- [ ] Bid retraction rules (restricted, reasoned and audited)
- [ ] Reserve-met indicator without revealing the reserve price
- [ ] Server time is the single source of truth (clients sync their countdown)

### 🏆 6. Winning, Orders & Checkout
- [ ] Automatic winner selection when an auction closes
- [ ] Reserve-not-met handling: offer to the top bidder, or mark as unsold
- [ ] **Second-chance offers** when the winner fails to pay
- [ ] Order creation with item price, buyer's premium, taxes, shipping and fees
- [ ] Payment deadline with reminders and automatic escalation ⏰
- [ ] Non-paying winner penalties and strikes
- [ ] Order status: `PENDING_PAYMENT → PAID → SHIPPED → DELIVERED → COMPLETED` (plus `CANCELLED`, `REFUNDED`, `DISPUTED`)

### 💳 7. Payments, Deposits & Payouts
- [ ] Online payments through a gateway (e.g. **Stripe**) with card and wallet support 💵
- [ ] **Bidding deposits / pre-authorisation** for high-value auctions
- [ ] Escrow-style holding of funds until delivery is confirmed
- [ ] Seller **payouts** after delivery (e.g. Stripe Connect), minus commission
- [ ] Configurable commission, buyer's premium and listing fees
- [ ] Full and partial **refunds**
- [ ] Automatic **invoice and receipt generation (PDF)** stored in MinIO 🧾
- [ ] Idempotent payment handling and verified webhooks
- [ ] Ledger of every money movement (never edited, only reversed by a new entry)

### 🚚 8. Shipping & Fulfilment
- [ ] Shipping options, rates and pickup/collection support
- [ ] Seller enters tracking number and carrier
- [ ] Buyer confirms delivery; automatic confirmation after a deadline
- [ ] Shipping label and packing-slip generation (PDF)
- [ ] Delivery status tracking and notifications 📦
- [ ] Insurance and signature-required flags for high-value lots

### 👀 9. Watchlist, Alerts & Discovery
- [ ] Watch items and auctions ❤️
- [ ] Saved searches with new-listing alerts
- [ ] Alerts: **outbid**, **ending soon**, **auction started**, **you won**, **payment due**
- [ ] Recommendations based on watched and bid categories
- [ ] Featured, trending and "ending soon" sections on the home page 🔥

### 🔔 10. Notifications & Communication
- [ ] Transactional emails via **Resend** (verification, outbid, won, payment due, shipped, payout sent)
- [ ] **Real-time in-app notifications** over WebSocket
- [ ] Notification centre with read/unread state
- [ ] Per-user channel preferences (email, in-app; SMS / push in the future)
- [ ] Buyer–seller messaging per item (moderated) 💬
- [ ] Platform announcements

### ⚖️ 11. Disputes, Returns & Trust
- [ ] Open a dispute (item not received, not as described, non-payment)
- [ ] Evidence upload (photos, documents) from both parties
- [ ] Moderator review with a recorded decision and outcome (refund, release funds, penalty)
- [ ] Return requests and refund workflow
- [ ] Two-way **reviews and ratings** after completed orders
- [ ] Report listing / report user, with moderation workflow 🚩

### 🕵️ 12. Fraud & Abuse Prevention
- [ ] **Shill-bidding detection**: related accounts, repeated bids on one seller, suspicious patterns
- [ ] Bid-velocity and bot detection with rate limiting
- [ ] Duplicate and multiple-account detection (device, IP, payment fingerprint)
- [ ] Suspicious-activity alerts for admins and manual review queue
- [ ] Blocklists (users, emails, devices) and automatic temporary holds
- [ ] Listing fraud checks (stolen images, price anomalies, prohibited items)

### 🛠️ 13. Auctioneer Console (Live Auction Room)
- [ ] Live room with the current lot, current bid, bidders online and the countdown 🎙️
- [ ] Controls: start lot, next lot, pause, extend, close, **"going once, going twice, sold"** 🔔
- [ ] Accept floor / phone bids on behalf of a registered paddle number
- [ ] Live viewer count and chat (moderated)
- [ ] Automatic recording of every action for later audit

### 📊 14. Reporting & Analytics
- [ ] Auction performance: sell-through rate, average hammer price vs. estimate
- [ ] Bidding activity: bids per auction, unique bidders, peak times
- [ ] Revenue: commission, fees, payouts and refunds
- [ ] Top categories, sellers and buyers
- [ ] Non-payment and dispute rates
- [ ] Seller dashboards (views, watchers, bids, sales)
- [ ] Export to CSV / Excel / PDF

### 🛠️ 15. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable commission rates, fees, currencies, taxes, increment tables and anti-sniping rules
- [ ] **Audit logs** of sensitive actions: who, what, when and why 📜
- [ ] Content management: banners, help pages, terms and policies
- [ ] Data backup, disaster recovery and retention policies
- [ ] Feature flags for gradual rollouts

### 🧱 16. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Fairness**: every bid is ordered, timestamped by the server and never silently altered
- [ ] **Real-time performance**: bid acknowledged and broadcast in well under a second (target: p95 < 300 ms)
- [ ] **Concurrency**: no lost updates under heavy bidding on a single auction
- [ ] **Reliability**: transactional bidding, orders and payments; idempotent operations
- [ ] **Availability**: backup strategy and a documented procedure for incidents during live auctions
- [ ] **Observability**: structured logging, Actuator health and metrics (bid rate, WebSocket sessions, latency)
- [ ] **Privacy**: encryption of sensitive fields and alignment with applicable data-protection law (e.g. GDPR)
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker, WebSocket fan-out through Redis

### ➕ 17. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔌 Real-time | **Spring WebSocket (STOMP)** | Live bid and auction updates |
| 🔵 Social login | **Firebase** | Google authentication (optional) |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache & messaging | **Redis** | Caching, rate-limit counters, pub/sub for multi-node broadcast |
| 🗂️ Storage | **MinIO** (S3-compatible) | Item images, certificates, invoices, KYC documents |
| 💳 Payments | **Stripe** | Payments, deposits, refunds and seller payouts |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Listing assistant, chatbot, fraud-review hints |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Bidder site, seller dashboard, auctioneer console, admin panel |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────────┐
                    │        Angular 22 SPA       │
                    │ (Bidder / Seller / Admin)   │
                    └───────┬─────────────┬───────┘
                 HTTPS + JWT│             │WebSocket (STOMP) + JWT
                    ┌───────▼─────────────▼───────┐
                    │     Spring Boot 4.2 API     │
                    │ Controller → Service →      │
                    │ Repository  (+ DTO/Mapper)  │
                    │  + Bidding Engine + Jobs    │
                    └───┬─────┬─────┬─────┬───────┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │ cache/pubsub│ │  (files)   │   │ Resend·Firebase│
 └────────────┘  └─────────────┘ └────────────┘   │ Stripe·AI LLM  │
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP / WebSocket) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

**Scheduled jobs** open scheduled auctions, close finished ones, pick winners, send payment reminders and expire unpaid orders.

---

## 📂 Project Structure

```
liveAuction/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohAuction/liveAuction/
│   │   │   ├── 📁 config/            # Security, CORS, WebSocket, Redis, MinIO, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, auction/order/payment status, etc.)
│   │   │   ├── 📁 controller/        # REST + WebSocket controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 scheduler/         # Auction open/close, reminders, expiry jobs
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, date, file, fee & increment calculators…)
│   │   │   └── 📄 LiveAuctionApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, invoice & receipt templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Developer machine / shared dev
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 .gitattributes
├── 📄 .gitignore
├── 📄 HELP.md
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `live-auction-ui/`) and talks to this API over REST and WebSocket.
> 📌 `scheduler/` is a new package you will add as the project grows. Adjust package and class names to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd liveAuction

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "dev" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| WebSocket endpoint | ws://localhost:8080/ws |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd live-auction-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → LiveAuctionApplication**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **test card numbers and test API keys only** in dev. Never use live payment keys on a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop or the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=live_auction
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=auction-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔨 Auction rules (defaults, can be overridden in system settings)
AUCTION_ANTI_SNIPING_WINDOW_SECONDS=120
AUCTION_ANTI_SNIPING_EXTENSION_SECONDS=120
AUCTION_PAYMENT_DEADLINE_HOURS=48
AUCTION_DEFAULT_COMMISSION_PERCENT=10

# 💳 Stripe
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx

# 🌐 CORS
ALLOWED_ORIGINS=http://localhost:4200
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_users_auctions_and_bids.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how the database itself helps keep bidding **consistent**: money is `NUMERIC`, a bid must be positive, and an auction carries a `version` column for optimistic locking.

```sql
-- V1__create_users_auctions_and_bids.sql
CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    email         VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    display_name  VARCHAR(100) NOT NULL,
    bidder_alias  VARCHAR(50)  NOT NULL UNIQUE,   -- shown publicly instead of the real name
    role          VARCHAR(30)  NOT NULL,
    status        VARCHAR(30)  NOT NULL DEFAULT 'ACTIVE',
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE auctions (
    id              BIGSERIAL PRIMARY KEY,
    seller_id       BIGINT         NOT NULL REFERENCES users(id),
    title           VARCHAR(200)   NOT NULL,
    description     TEXT,
    currency        CHAR(3)        NOT NULL DEFAULT 'USD',
    starting_price  NUMERIC(14,2)  NOT NULL CHECK (starting_price >= 0),
    reserve_price   NUMERIC(14,2)  CHECK (reserve_price >= 0),
    bid_increment   NUMERIC(14,2)  NOT NULL CHECK (bid_increment > 0),
    current_price   NUMERIC(14,2)  NOT NULL,
    highest_bid_id  BIGINT,
    starts_at       TIMESTAMPTZ    NOT NULL,
    ends_at         TIMESTAMPTZ    NOT NULL,
    status          VARCHAR(30)    NOT NULL DEFAULT 'DRAFT',
    version         BIGINT         NOT NULL DEFAULT 0,   -- optimistic locking
    created_at      TIMESTAMPTZ    NOT NULL DEFAULT NOW(),
    CHECK (ends_at > starts_at)
);

CREATE TABLE bids (
    id          BIGSERIAL PRIMARY KEY,
    auction_id  BIGINT        NOT NULL REFERENCES auctions(id),
    bidder_id   BIGINT        NOT NULL REFERENCES users(id),
    amount      NUMERIC(14,2) NOT NULL CHECK (amount > 0),
    is_auto     BOOLEAN       NOT NULL DEFAULT FALSE,    -- placed by proxy bidding
    placed_at   TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    -- two bids of the same amount on one auction are never accepted
    UNIQUE (auction_id, amount)
);

CREATE INDEX idx_auctions_status_ends_at ON auctions (status, ends_at);
CREATE INDEX idx_bids_auction_amount     ON bids (auction_id, amount DESC);
CREATE INDEX idx_bids_bidder             ON bids (bidder_id, placed_at DESC);
```

---

## ⚡ Real-Time Bidding Design

Bidding is the heart of the system, so it follows a few strict rules:

- 🕒 **Server time is the truth.** Clients show a countdown, but the server alone decides whether a bid arrived in time.
- 🔒 **Atomic bid placement.** A bid is validated and saved in **one transaction** while the auction row is protected (pessimistic lock or optimistic `@Version` with retry). Two bids can never both become the highest.
- 🧮 **Strict validation order:** auction is `LIVE` → bidder is eligible and is not the seller → amount ≥ `current_price + bid_increment` → save bid → update `current_price` and `highest_bid_id` → apply anti-sniping extension if needed.
- 🤖 **Proxy bidding.** The user's maximum is stored privately; the engine raises the bid by the minimum increment only as far as needed to stay ahead.
- 📡 **Broadcast after commit.** Updates are published to WebSocket subscribers only **after** the transaction commits, so no one ever sees a bid that was rolled back.
- 🔁 **Multi-node fan-out.** Redis pub/sub relays updates so every API instance can notify its own connected clients.
- 🔁 **Idempotency.** Each bid request carries a client-generated key, so a retry (double-click, network resend) does not create a second bid.
- 🔔 **Closing is a job, not a request.** A scheduler closes finished auctions exactly once, picks the winner, checks the reserve and creates the order.

WebSocket conventions:

| Direction | Destination | Purpose |
|---|---|---|
| Client → server | `/app/auctions/{id}/bid` | Place a bid |
| Server → clients | `/topic/auctions/{id}` | New bid, price, time extension, status change |
| Server → one user | `/user/queue/notifications` | Outbid, won, payment due |

---

## 🔐 Security & Fraud Prevention

Money and fairness are on the line. 🛡️ Treat both accordingly.

- 🔑 **JWT**: short-lived access token + refresh token; the WebSocket handshake is authenticated with the same token
- 🛡️ **RBAC + ownership checks**: roles enforced with `@PreAuthorize`, plus "is this your listing / bid / order?" checks in services
- 🙈 **Bidder privacy**: public screens show an alias, never the real name or email
- 🚫 **No self-bidding**: sellers (and accounts linked to them) cannot bid on their own items
- 🕵️ **Shill-bid detection**: monitor repeated bidding between related accounts, unusual bid timing and bid velocity
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens
- 🔒 **Encryption**: identity documents and payout details protected at rest; TLS everywhere in transit
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 🧯 Rate limiting on login, password reset, registration and **bid endpoints** (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 📜 **Audit trail** for bids, auction state changes, payments, payouts, refunds, disputes and admin actions (who, what, when, why)
- 🚫 Never log tokens, passwords, card details or personal identifiers
- 🔗 Private files (KYC documents, invoices) are served via **short-lived pre-signed URLs**
- 🧪 Use synthetic data outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ✍️ **Listing assistant**: draft titles and descriptions from a seller's notes and photos; the seller always reviews and edits
- 💬 **Buyer chatbot**: answers about how bidding, fees, payment and shipping work, using approved help content only
- 🏷️ **Price guidance**: suggest a starting price or estimate range from similar sold items *(assistive only)*
- 🕵️ **Fraud review hints**: summarise why an account or listing was flagged, to help moderators *(a human makes the decision)*
- ⚠️ **AI never places bids, sets final prices, bans users or approves payments on its own**
- ⚠️ Do not send private personal data (real names, emails, addresses, payment data) to an external model
- Label AI-generated content clearly in the UI
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block bidding or checkout

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

> 📡 WebSocket destinations are not part of OpenAPI. Keep the table in [Real-Time Bidding Design](#-real-time-bidding-design) up to date instead.

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=BidServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldRejectBid_whenAmountIsBelowMinimumIncrement()`
- 📐 Follow **Arrange → Act → Assert**
- 🔨 Test auction rules thoroughly: reserve not met, anti-sniping extension, bid at the exact closing second, seller bidding on own item, proxy-bid chains, Buy-It-Now
- 🔁 **Test concurrency**: many threads bidding the same amount on one auction must produce exactly one winner of that bid
- 🧮 Test fee, commission, tax, refund and payout calculations with many edge cases (rounding, currencies, partial refunds)
- 🔐 Test access rules: a bidder cannot edit another seller's listing, a user cannot read another user's orders
- 🚫 No real network calls (Resend, Firebase, Stripe and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: live_auction
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t live-auction-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe **test** key, Firebase service account, AI key…)
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and [Real-Time Bidding Design](#-real-time-bidding-design)
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/LAMS-21-proxy-bidding` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(bidding): add proxy bidding up to a maximum amount
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(payment): cover buyer's premium calculation
refactor(auction): extract anti-sniping rule
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals**, resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on service methods that modify data
- 🧮 Use `BigDecimal` for money, never `double`; always store the **currency** with the amount
- 🌍 Store timestamps in UTC (convert for display); always compare auction times on the **server**
- 🔒 Bids and ledger entries are **append-only**: corrections create new records, never overwrites or hard deletes
- 📡 Publish WebSocket events only **after** the transaction commits
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/auctions`, `/api/v1/auctions/{id}/bids`
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `404`, `409` for bid conflicts, `422`)
- Paginate lists: `?page=0&size=20&sort=endsAt,asc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-12T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Bid of 250.00 is too low. Minimum next bid is 260.00",
  "path": "/api/v1/auctions/42/bids"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (categories, fee settings, increment tables, public catalogue pages)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Live price and bid count may be mirrored in Redis for speed, but **PostgreSQL is the source of truth**
- **Never cache user-private data** (orders, payment info) without a user-scoped key and a short TTL

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload (images: JPEG/PNG/WebP, documents: PDF)
- Store files under structured keys: `auctions/{auctionId}/images/{uuid}.jpg`, `users/{userId}/kyc/{uuid}.pdf`
- Use opaque keys: no names or ID numbers in file paths
- Save only the object key in the database
- Serve private documents through **pre-signed URLs** with short expiry, after an access check

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] No personal or payment data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles, ownership) reviewed for new endpoints
- [ ] Bidding, order and payment flows checked for **concurrency and idempotency**
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no personal data)
- 🔐 Report security issues privately to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `409 Conflict` when placing a bid | Someone bid first or the amount is below the minimum increment; refresh and bid again |
| `ObjectOptimisticLockingFailureException` on bids | Two bids hit the same auction at once. This is expected; retry logic should handle it |
| WebSocket connects then disconnects immediately | Missing or expired JWT on the handshake, or the origin is not in `ALLOWED_ORIGINS` |
| Countdown in the UI differs from the server | Sync the client clock with the server time returned by the API |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling, audit logs
- [ ] 👤 Profiles, KYC and verification
- [ ] 🗂️ Categories, items and listing moderation
- [ ] 🔨 Auction scheduling and 💸 bidding engine (REST)
- [ ] ⚡ Real-time bidding over WebSocket, proxy bidding and anti-sniping
- [ ] 🏆 Winner selection, orders and 💳 payments, deposits and payouts
- [ ] 🚚 Shipping and delivery confirmation
- [ ] 🔔 Notifications, watchlist and alerts
- [ ] ⚖️ Disputes, returns and reviews
- [ ] 🕵️ Fraud detection and moderation tools
- [ ] 🎙️ Auctioneer live-room console
- [ ] 🤖 AI listing assistant and buyer chatbot
- [ ] 📊 Analytics & reporting
- [ ] 📱 Mobile app (Flutter) and push notifications
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy bidding! 🔨</p>