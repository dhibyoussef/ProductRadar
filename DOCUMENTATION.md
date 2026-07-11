# ProductRadar — Complete Technical Documentation

> Full-stack e-commerce intelligence and price monitoring platform with consumer shopping, B2B analytics, and admin management.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Tech Stack](#2-tech-stack)
3. [Project Structure](#3-project-structure)
4. [Authentication & Authorization](#4-authentication--authorization)
5. [Database Schema (Entities)](#5-database-schema-entities)
6. [Frontend Routes](#6-frontend-routes)
7. [API Routes (Backend-for-Frontend)](#7-api-routes-backend-for-frontend)
8. [Backend Controllers & Endpoints](#8-backend-controllers--endpoints)
9. [Backend Services](#9-backend-services)
10. [Frontend Services](#10-frontend-services)
11. [Components](#11-components)
12. [Design System & UI](#12-design-system--ui)
13. [Caching Strategy](#13-caching-strategy)
14. [Internationalization (i18n)](#14-internationalization-i18n)
15. [Security](#15-security)
16. [ML / Price Prediction](#16-ml--price-prediction)
17. [Deployment & Infrastructure](#17-deployment--infrastructure)
18. [Environment Variables Reference](#18-environment-variables-reference)
19. [Utility Functions & Helpers](#19-utility-functions--helpers)
20. [TypeScript Types & Interfaces](#20-typescript-types--interfaces)

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Clients                               │
│         Browser (B2C / B2B / Admin panels)                   │
└──────────────────────┬──────────────────────────────────────┘
                       │
              ┌────────▼────────┐
              │   Next.js 16    │  ← BFF (Backend-for-Frontend)
              │   App Router    │    - Server-side rendering
              │   Port 3000     │    - API route proxying
              │                 │    - Session management
              │  /app/api/*     │    - Redis caching
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
  ┌───────▼──────┐ ┌──▼───┐ ┌─────▼──────┐
  │   Symfony    │ │Redis │ │  FastAPI   │
  │   Backend    │ │  7   │ │  ML Model  │
  │   Port 8000  │ │      │ │  Port 8001 │
  │              │ │      │ │            │
  │  Doctrine    │ │      │ │  XGBoost   │
  │  PostgreSQL  │ │      │ │  Price     │
  │              │ │      │ │ Prediction │
  └───────┬──────┘ └──────┘ └────────────┘
          │
  ┌───────▼──────┐
  │ PostgreSQL 18│
  │   Database   │
  └──────────────┘
```

**Flow:** Browser → Next.js (SSR + API proxy) → Symfony Backend → PostgreSQL. ML predictions come from FastAPI. Redis provides shared caching. Firebase handles Google OAuth for B2C/B2B.

**Three Portals:**
- **Admin** (`/admin`) — Product quality, user management, scraping, B2B workflows
- **B2C** (`/B2C`) — Consumer shopping with price alerts and subscriptions
- **B2B** (`/B2B`) — Brand/retailer intelligence dashboard

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui |
| **Backend API** | PHP 8.4+, Symfony 8.0, Doctrine ORM |
| **Database** | PostgreSQL 18 |
| **Cache** | Redis 7 |
| **ML Service** | Python, FastAPI, XGBoost (price prediction) |
| **Auth** | Firebase Google OAuth (B2C/B2B), HMAC-SHA256 sessions (Admin/B2C), API keys (Admin backend), HMAC (B2B backend) |
| **Payments** | Stripe |
| **Email Testing** | Mailpit |
| **Scraping Orchestration** | n8n workflows |
| **Infrastructure** | Docker / Docker Compose |

---

## 3. Project Structure

```
ProductRadar/
├── backend/                          # Symfony API
│   ├── src/
│   │   ├── Controller/               # 35 API controllers
│   │   ├── Entity/                   # 29 Doctrine entities
│   │   ├── Repository/               # 23 repositories
│   │   ├── Service/                  # 23 services
│   │   ├── Security/                 # AdminApiGuard, WebhookGuard
│   │   ├── EventSubscriber/          # 4 subscribers
│   │   ├── Command/                  # 7 CLI commands
│   │   └── migrations/               # DB migrations
│   ├── PriceRecomendationModel/      # FastAPI ML microservice
│   └── config/
│       ├── routes.yaml               # Route definitions
│       └── services.yaml             # DI container config
│
├── frontend/                         # Next.js BFF
│   ├── app/                          # App Router pages & API routes
│   │   ├── admin/                    # Admin portal (44 page files)
│   │   ├── B2C/                      # Consumer portal (13 page files)
│   │   ├── B2B/                      # Business portal (40 page files)
│   │   ├── api/                      # API proxy routes (68 route files)
│   │   ├── layout.tsx                # Root layout
│   │   ├── page.tsx                  # Root redirect → /admin/login
│   │   ├── error.tsx                 # Route error boundary
│   │   └── global-error.tsx          # Global error boundary
│   ├── components/                   # React components
│   │   ├── admin/                    # Admin components (~20)
│   │   ├── B2C/                      # Consumer components (15)
│   │   │   └── profile/              # Profile sub-components (5)
│   │   ├── B2B/                      # Business components (10)
│   │   └── ui/                       # shadcn/ui primitives (26)
│   ├── services/                     # Data-fetching functions (13)
│   ├── lib/                          # Shared utilities (16)
│   ├── types/                        # TypeScript interfaces
│   ├── utils/                        # Constants, helpers
│   └── hooks/                        # Custom React hooks
│
├── docker-compose.yml                # Dev infrastructure
└── docker-compose.server.yml         # Production deployment
```

---

## 4. Authentication & Authorization

### 4.1 Three Parallel Auth Systems

| System | Portal | Cookie | Token Format | Secret | TTL |
|--------|--------|--------|-------------|--------|-----|
| **Admin** | `/admin` | `admin_session` | `base64url(payload).base64url(HMAC-SHA256)` | `ADMIN_SESSION_SECRET` | 8 hours |
| **B2C** | `/B2C` | `b2c_session` | Same HMAC pattern | `B2C_SESSION_SECRET` | 8 hours |
| **B2B** | `/B2B` | Reuses `b2c_session` + `X-B2B-Auth` header | `HMAC-SHA256(B2B_AUTH_SECRET, firebaseUid)` | `B2B_AUTH_SECRET` | — |

### 4.2 Admin Authentication

**Login Flow:**
1. Admin enters email + password on `/admin/login`
2. `POST /api/admin/auth/login` validates against `admin` table
3. Rate limited: 10 attempts per 15 minutes per IP
4. Origin header checked; secure cookie flag based on HTTPS
5. On success: HMAC-SHA256 session token set as `admin_session` cookie
6. Token payload: `{ id, email, role, iat }` (issued at timestamp)
7. Session refreshes automatically if <30 minutes remain

**Backend Auth:**
- Next.js API routes forward requests with `X-Admin-Api-Key`, `X-Admin-Role`, `X-Admin-Id` headers
- `AdminApiGuard` in Symfony validates `X-Admin-Api-Key` against `ADMIN_API_KEY` env
- If `ADMIN_ONLY_MODE=true`, restricts to `ROLE_SUPER_ADMIN` only
- Checks admin status: rejects suspended/banned accounts

**Roles:**
| Role | Access |
|------|--------|
| `ROLE_SUPER_ADMIN` | Full access to everything, including system health, admin management, admin-only mode |
| `ROLE_SUB_ADMIN` | Most admin features except: admin CRUD, system health, bulk operations |

### 4.3 B2C Authentication (Firebase Google OAuth)

**Login Flow:**
1. User clicks "Sign in with Google" on B2C portal
2. Firebase Google OAuth returns an ID token
3. `POST /api/b2c/auth/google` sends token to Firebase Identity Toolkit API for verification
4. Backend creates/retrieves user by `firebase_uid`
5. HMAC-SHA256 session token set as `b2c_session` cookie
6. Session payload: `{ id, email, firebaseUid, type, iat }`
7. `type` can be: `customer`, `b2b_company`, or `b2b_market`

**Backend Auth:**
- B2C API routes forward `X-Firebase-Uid` header to Symfony backend
- `B2BAuthSubscriber` intercepts `/api/b2b/workspace/*` routes
- Primary: Firebase ID token via `Authorization: Bearer <token>`
- Fallback: HMAC-SHA256 signed token via `X-B2B-Token` header

### 4.4 B2B Authentication

**Signup Flow:**
1. Partner fills form on `/B2B` (Company or Market type)
2. `POST /api/b2b/partner-request` creates `PartnerRequest` entity
3. Admin reviews and approves via `/admin/b2b-verification`
4. On approval: B2B user account created with `B2B_SILVER` subscription

**Session:**
- B2B reuses Firebase auth from B2C portal
- Additional `X-B2B-Auth` HMAC header for workspace API calls
- `B2BAuthSubscriber` extracts `uid` from request path segment

---

## 5. Database Schema (Entities)

### 5.1 Entity Hierarchy

```
User (base, discriminator: type)
├── Customer          (type = 'customer')
└── B2B               (type = 'b2b', own discriminator)
    ├── B2BCompany    (type = 'b2b_company')
    └── B2BMarket     (type = 'b2b_market')
```

### 5.2 User & Authentication Entities

#### `User` (table: `user`)
| Field | Type | Notes |
|-------|------|-------|
| `id` | int (PK, auto) | |
| `email` | string(255) | |
| `is_active` | bool | |
| `address` | text, nullable | |
| `firebase_uid` | string(255) | |
| `last_login` | DateTimeImmutable, nullable | |
| `account_status` | string(50) | `ACTIVE`, `SUSPENDED`, `BANNED` |
| Relations | `alert` (1:N), `favorite` (1:N), `notifications` (1:N), `subscription` (hydrated by subscriber) |

#### `Customer` (table: `customer`)
| Field | Type |
|-------|------|
| `full_name` | string(255), nullable |
| `joinedAt` | DateTimeImmutable |
| `updatedAt` | DateTimeImmutable, nullable |
| `is_verified` | bool |

#### `Admin` (table: `admin`)
| Field | Type |
|-------|------|
| `id` | int (PK) |
| `email` | string(180), unique |
| `password` | string (hashed) |
| `role` | string(50) | `ROLE_SUB_ADMIN`, `ROLE_SUPER_ADMIN` |
| `status` | string(20) | `active`, `suspended`, `banned` |
| `suspended_at` / `suspended_by` | nullable |
| `banned_at` / `banned_by` | nullable |
| `created_at` / `updated_at` | DateTimeImmutable |

### 5.3 B2B Entities

#### `B2B` (table: `b2b`)
| Field | Type | Notes |
|-------|------|-------|
| `ownerUser` | 1:1 User | On delete SET NULL |
| `seller` | M:1 Seller | On delete SET NULL |
| `full_name` | string(255), nullable | |
| `name` | string(255) | Company/market name |
| `sector` | string(255), nullable | |
| `company_country` | string(2), nullable | ISO country code |
| `company_website` | string(255), nullable | |
| `b2b_status` | string(50) | `PENDING`, `APPROVED`, `REJECTED` |
| `is_verified` | bool | |
| `usage_json` | json, nullable | Monthly quota tracking per `YYYY-MM` |

#### `B2BCompany` (table: `b2b_company`) — Empty, inherits B2B fields

#### `B2BMarket` (table: `b2b_market`)
| Field | Type |
|-------|------|
| `brandEntity` | M:1 Brand |
| `brand_name` | string(255), nullable |
| `brand_keywords` | json, nullable | Populated by `BrandDiscoveryService` |

#### `B2BRequest` (table: `b2b_ads_request`)
| Field | Type |
|-------|------|
| `owner_type` | string(20) | `COMPANY` or `MARKET` |
| `company_id` | int, nullable |
| `market` | M:1 B2BMarket, nullable |
| `request_type` | string(20) | `ADS`, `SPONSORED` |
| `image_url` / `link_url` | text, nullable |
| `image_data` | blob, nullable |
| `image_mime_type` | string(50), nullable |
| `status` | string(20) | `PENDING`, `APPROVED`, `REJECTED` |

#### `B2BWatchlist` (table: `b2b_watchlist`)
| Field | Type |
|-------|------|
| `owner_type` | string(20) |
| `company` / `market` | M:1 (cascade delete) |
| `item_type` | string(20) | `PRODUCT`, `CATEGORY`, `SELLER` |
| `product` / `category` / `seller` | M:1 (cascade delete) |
| `brand` | string(255), nullable |
| `baseline_price` | float, nullable |
| Unique constraint | `(company_id, product_id)` |

#### `B2BAdsCampaign` (table: `b2b_ads_campaign`)
| Field | Type |
|-------|------|
| `adsRequest` | M:1 B2BRequest |
| `status` | string(20) |
| `width` / `height` | int, nullable |
| `starts_at` / `ends_at` | DateTimeImmutable, nullable |
| `active` | bool |

#### `B2BSponsoredArticle` (table: `b2b_sponsored_article`)
| Field | Type |
|-------|------|
| `adsRequest` | M:1 B2BRequest, nullable |
| `productListing` | M:1 ProductListing, nullable |
| `title` | string(255) |
| `content` | text, nullable |
| `url` | text, nullable |
| `status` | string(20) |
| `published_at` / `ends_at` | DateTimeImmutable, nullable |

#### `B2BReport` (table: `b2b_report`)
| Field | Type |
|-------|------|
| `owner_type` | string(20) |
| `company` / `market` | M:1 (cascade delete) |
| `report_type` | string(50) |
| `status` | string(20) |
| `file_path` | text, nullable | Path traversal validated |
| `period_start` / `period_end` | DateTimeImmutable, nullable |

### 5.4 Product & Catalog Entities

#### `Product` (table: `product`)
| Field | Type | Notes |
|-------|------|-------|
| `id` | int (PK) | |
| `name` | string(255) | |
| `brandEntity` | M:1 Brand, nullable | |
| `description` | text | |
| `specs_json` | json, nullable | Normalized by `B2BCompareService` |
| `image_url` | text, nullable | |
| `category` | M:1 Category (required) | |
| Relations | `productListings` (1:N, cascade), `alerts` (1:N), `reviews` (1:N) |

#### `ProductListing` (table: `product_listing`)
| Field | Type | Notes |
|-------|------|-------|
| `id` | int (PK) | |
| `price` | float | |
| `old_price` | float, nullable | |
| `product_url` | text | |
| `availability` | bool, nullable | |
| `is_active` | bool | |
| `ref` | string(255) | Seller-specific SKU |
| `product` | M:1 Product | |
| `seller` | M:1 Seller (required) | |
| Relations | `priceHistories` (1:N, cascade), `favorites` (1:N), `notifications` (1:N) |
| Transient (hydrated by subscriber) | `currentTrustScore`, `currentTrustScoreBreakdown`, `currentTrustScoreUpdatedAt` |

#### `PriceHistory` (table: `price_history`)
| Field | Type | Notes |
|-------|------|-------|
| `id` | int (PK) | |
| `recorded_price` | float | |
| `recorded_at` | DateTimeImmutable | |
| `out_of_stock` | bool | |
| `anomaly` | bool | |
| `productListing` | M:1 ProductListing | |
| `seller` | M:1 Seller, nullable | |
| Indexes | `(product_listing_id, recorded_at)`, `(recorded_at, seller_id)` |

#### `Seller` (table: `seller`)
| Field | Type |
|-------|------|
| `id` | int (PK) |
| `name` | string(255) |
| `url` | text |
| Relations | `productlisting` (1:N) |

#### `Brand` (table: `brand`)
| Field | Type |
|-------|------|
| `id` | int (PK) |
| `name` | string(255), unique |
| `createdAt` | DateTime |

#### `Category` (table: `category`)
| Field | Type |
|-------|------|
| `id` | int (PK) |
| `name` | string(255) |
| `parent` | self M:1 (hierarchical) |
| Relations | `children` (1:N self), `products` (1:N Product) |

#### `CategoryLink` (table: `category_link`)
| Field | Type |
|-------|------|
| `category` | M:1 Category (required) |
| `seller` | M:1 Seller (required) |
| `url` | text |

### 5.5 User Interaction Entities

#### `Review` (table: `review`)
| Field | Type |
|-------|------|
| `client` | M:1 User, nullable |
| `product` | M:1 Product, nullable |
| `rating` | int (1-5, enforced) |
| `comment` | text, nullable |
| `status` | string(20) | `PENDING`, `APPROVED`, `REJECTED` |
| `moderation_note` | text, nullable |
| `created_at` / `updated_at` | DateTimeImmutable |

#### `Alert` (table: `alert`)
| Field | Type |
|-------|------|
| `is_price_notif` | bool, nullable |
| `is_stock_notif` | bool, nullable |
| `cancelled` | bool |
| `product` | M:1 Product (required) |
| `alerter` | M:1 User (required) |

#### `Favorite` (table: `favorite`)
| Field | Type |
|-------|------|
| `created_at` | DateTimeImmutable |
| `product_listing` | M:1 ProductListing (required) |
| `client` | M:1 User (required) |
| Unique | `(client_id, product_listing_id)` |

#### `Notification` (table: `notification`)
| Field | Type |
|-------|------|
| `type` | string(255) | e.g. `MARKET_BRAND_OOS`, `COMPETITOR_UNDERCUT` |
| `message` | text |
| `is_read` | bool |
| `severity` | string(20) | `INFO`, `MEDIUM`, `HIGH` |
| `product_listing` | M:1, nullable |
| `client` | M:1 User, nullable |
| `company` | M:1 B2BCompany, nullable |
| `market` | M:1 B2BMarket, nullable |

#### `Subscription` (table: `subscription`)
| Field | Type | Notes |
|-------|------|-------|
| `owner_type` | string(20) | `USER`, `COMPANY`, `MARKET` |
| `owner_id` | int | Polymorphic FK |
| `plan_type` | string(20) | `FREE`, `PREMIUM_MONTHLY`, `PREMIUM_YEARLY`, `B2B_SILVER`, `B2B_GOLD` |
| `active` | bool | |
| `start_date` / `end_date` | DateTimeImmutable | |
| `duration_months` | int, nullable | |
| `alerts_limit` / `favorites_limit` | int, nullable | |
| `price_history_access` | int, nullable | Months of history |
| `activated_by_admin_id` | int, nullable | |

**Plan Limits:**

| Plan | Favorites | Alerts | Price History | Ads/Month | Reports/Month | Watchlist | Sponsored/Month |
|------|-----------|--------|---------------|-----------|---------------|-----------|-----------------|
| FREE | 5 | 3 | 1 month | — | — | — | — |
| PREMIUM_MONTHLY | 999 | 20 | 6 months | — | — | — | — |
| PREMIUM_YEARLY | 999 | 20 | 6 months | — | — | — | — |
| B2B_SILVER | 999 | 20 | 12 months | 20 | 5 | 5 | 5 |
| B2B_GOLD | 999 | 20 | 12 months | 50 | 20 | 15 | 20 |

### 5.6 Trust Score Entities

#### `TrustScoreWeight` (table: `trust_score_weight`)
| Field | Type |
|-------|------|
| `weight_key` | string(50), unique | e.g. `history_stock_reliability` |
| `weight_label` | string(100) |
| `weight_value` | decimal(5,4) |
| `weight_group` | string(20) |
| `sort_order` | int |

#### `TrustScoreHistory` (table: `trust_score_history`)
| Field | Type |
|-------|------|
| `listing` | M:1 ProductListing (cascade) |
| `score` | float (0-100) |
| `breakdown` | json, nullable | Schema-versioned |
| `created_at` | DateTimeImmutable |

### 5.7 System Entities

#### `ScrapingLog` (table: `scraping_log`)
| Field | Type |
|-------|------|
| `source_name` | string(120) |
| `workflow_name` | string(120) |
| `status` | string(20) | `SUCCESS` default |
| `duration_ms` | int, nullable |
| `records_processed` | int, nullable |
| `error_message` | text, nullable |
| `executed_at` | DateTimeImmutable |

#### `Activity` (table: `activity`)
| Field | Type |
|-------|------|
| `actor_type` | string(50) | e.g. `ADMIN` |
| `actor_id` | int, nullable |
| `verb` | string(50) | e.g. `MODERATE`, `MERGE` |
| `subject_type` | string(50) | e.g. `REVIEW`, `PRODUCT` |
| `subject_id` | int |
| `context` / `metadata` | json, nullable | Before/after state |
| `admin` | M:1 Admin, nullable |
| `action` | string(50), nullable |
| `ip_address` | string(45), nullable | IPv4 or IPv6 |
| `created_at` | DateTimeImmutable |

#### `PartnerRequest` (table: `partner_request`)
| Field | Type |
|-------|------|
| `email` | string(255) |
| `full_name` | string(255), nullable |
| `account_type` | string(50) |
| `company_name` | string(255) |
| `company_market` | string(255) |
| `company_country` | string(2) |
| `company_website` | string(255) |
| `notes` | text, nullable |
| `b2b_password` | text |
| Unique | `(email, account_type)` |

---

## 6. Frontend Routes

### 6.1 Admin Routes (`/admin`)

| Route | Description | Auth |
|-------|-------------|------|
| `/admin/login` | Admin email/password login page | Public |
| `/admin` | Dashboard — stats cards, charts, popular brands, category pies | Admin |
| `/admin/products` | Products data table with category filter | Admin |
| `/admin/products/[id]` | Product detail: info + listings + price history chart | Admin |
| `/admin/products/new` | Create product form | Admin |
| `/admin/product-listings` | All listings data table + Trust Score admin panel | Admin |
| `/admin/product-listings/new` | Create product listing form | Admin |
| `/admin/sellers` | Sellers management table | Admin |
| `/admin/categories` | Category tree + data table | Admin |
| `/admin/categories/[id]` | Edit category form | Admin |
| `/admin/categories/new` | Create category form | Admin |
| `/admin/reviews` | Review moderation queue + analytics dashboard | Admin |
| `/admin/users` | Unified users data table (B2C + B2B) | Admin |
| `/admin/customers` | B2C customer management hub | Admin |
| `/admin/subscriptions` | All/B2C/B2B subscription tabs | Admin |
| `/admin/admins` | Admin CRUD management (Super Admin only) | Super Admin |
| `/admin/admins/new` | Redirects to `/admin/admins?add=1` | Super Admin |
| `/admin/admins/roles` | Role management | Super Admin |
| `/admin/duplicates` | 2-level duplicate detection (REF match + SHA-256) | Admin |
| `/admin/quality-control` | Data quality overview with metric cards | Admin |
| `/admin/quality-control/product-issues` | Missing brand/image, zero-price, inactive, no-listing cleanup | Admin |
| `/admin/quality-control/seller-collisions` | Same-seller-multiple-listings detection | Admin |
| `/admin/data-management` | Data management hub | Admin |
| `/admin/data-management/scraping-logs` | Scraping logs panel | Admin |
| `/admin/data-management/webhook` | Manual scraping trigger (n8n) | Admin |
| `/admin/b2b-management` | B2B intelligence hub | Admin |
| `/admin/b2b-management/brand-scope` | Brand discovery management per market | Admin |
| `/admin/b2b-verification` | B2B account verification queue | Admin |
| `/admin/b2b-workflows` | B2B workflow hub (7 workflow cards) | Admin |
| `/admin/b2b-workflows/renewals` | Subscription renewal approve/reject | Admin |
| `/admin/b2b-workflows/upgrades` | Plan upgrade approve/reject | Admin |
| `/admin/b2b-workflows/ads-requests` | Banner ad request approval | Admin |
| `/admin/b2b-workflows/reports` | Business report archive | Admin |
| `/admin/b2b/sponsored-products` | Sponsored product management | Admin |
| `/admin/b2b/sponsored-products/[productId]` | Sponsored product detail per listing | Admin |
| `/admin/activity-log` | Audit trail with search/pagination | Admin |
| `/admin/system-health` | Live system health monitoring | Super Admin |
| `/admin/export` | CSV/JSON data export | Admin |
| `/admin/bulk-operations` | Bulk listing/product/review updates | Admin |
| `/admin/administration` | Super Admin tools hub | Super Admin |

### 6.2 B2C Routes (`/B2C`)

| Route | Description | Auth |
|-------|-------------|------|
| `/B2C` | Customer dashboard — welcome, banners, quick actions | Firebase |
| `/B2C/products` | Product browsing with category nav, breadcrumbs, filters | Public |
| `/B2C/products/[id]` | Product detail: specs, offers table, price history, reviews, best-time-to-buy, sponsored | Public |
| `/B2C/favorites` | Favorites management | Firebase |
| `/B2C/compare` | Side-by-side product comparison | Firebase |
| `/B2C/alerts` | Price drop / stock alert management | Firebase |
| `/B2C/contact-us` | Contact page | Public |
| `/B2C/profile` | Profile layout (auth-gated) | Firebase |
| `/B2C/profile/informations` | Profile information management | Firebase |
| `/B2C/profile/favorites` | Profile favorites view | Firebase |
| `/B2C/profile/alerts` | Profile alerts view | Firebase |
| `/B2C/profile/plans` | Subscription plans display | Firebase |

### 6.3 B2B Routes (`/B2B`)

| Route | Description | Auth |
|-------|-------------|------|
| `/B2B` | Partner signup form (Company/Market) | Public |
| `/B2B/forgot-password` | Password recovery | Public |
| `/B2B/dashboard` | Dashboard home — workspace summary, key metrics | B2B Auth |
| `/B2B/dashboard/listings` | Listing management for the brand | B2B Auth |
| `/B2B/dashboard/watchlist` | Watchlist monitoring | B2B Auth |
| `/B2B/dashboard/stock-monitoring` | Stock monitoring | B2B Auth |
| `/B2B/dashboard/distribution-coverage` | Distribution coverage analysis | B2B Auth |
| `/B2B/dashboard/competitor-pricing` | Competitor pricing intelligence | B2B Auth |
| `/B2B/dashboard/comparison` | Product comparison vs competitors | B2B Auth |
| `/B2B/dashboard/reports` | Reports generation and download | B2B Auth |
| `/B2B/dashboard/alerts` | B2B alerts | B2B Auth |
| `/B2B/dashboard/product-compare` | Product comparison tool | B2B Auth |
| `/B2B/dashboard/price-dispersion` | Price dispersion analysis | B2B Auth |
| `/B2B/dashboard/price-competitiveness` | Price competitiveness analysis | B2B Auth |
| `/B2B/dashboard/settings` | Account settings | B2B Auth |
| `/B2B/dashboard/reviews-sentiment` | Reviews sentiment analysis | B2B Auth |
| `/B2B/dashboard/brand-intelligence` | Brand intelligence overview | B2B Auth |
| `/B2B/dashboard/sponsored-products` | Sponsored product management | B2B Auth |
| `/B2B/dashboard/share-of-shelf` | Share-of-shelf analytics | B2B Auth |
| `/B2B/dashboard/ads-requests` | Ads request management | B2B Auth |
| `/B2B/demo/*` | Demo versions of all dashboard pages (14 files) | Public |

---

## 7. API Routes (Backend-for-Frontend)

All API routes are in `frontend/app/api/` and proxy requests to the Symfony backend.

### 7.1 Admin API Routes

| Route | Methods | Description |
|-------|---------|-------------|
| `/api/admin/auth/login` | POST | Admin login (rate-limited: 10/15min) |
| `/api/admin/auth/me` | GET | Get current admin info |
| `/api/admin/auth/logout` | POST | Clear admin session |
| `/api/admin/users` | GET | List users (paginated, filtered) |
| `/api/admin/users/[...path]` | GET, PATCH | User detail/update (port fallback 8000→8001) |
| `/api/admin/reviews` | GET | List reviews |
| `/api/admin/reviews/[...path]` | GET, PATCH | Review detail/update |
| `/api/admin/reviews/[id]/auto-moderate` | GET | Auto-moderation suggestion |
| `/api/admin/reviews/batch-status` | PATCH | Batch approve/reject |
| `/api/admin/reviews/analytics` | GET | Review analytics |
| `/api/admin/reviews/export` | GET | CSV export of reviews |
| `/api/admin/sellers` | POST | Create seller |
| `/api/admin/sellers/[id]` | PUT, DELETE | Update/delete seller |
| `/api/admin/categories` | GET, POST | List/create categories |
| `/api/admin/categories/[id]` | PUT | Update category |
| `/api/admin/admins` | GET, POST | List/create admins (Super Admin) |
| `/api/admin/admins/[id]` | DELETE | Delete admin (Super Admin) |
| `/api/admin/admins/[id]/role` | PATCH | Update admin role (Super Admin) |
| `/api/admin/subscriptions` | GET | List subscriptions |
| `/api/admin/subscriptions/[...path]` | GET, POST | Subscription detail/create |
| `/api/admin/b2b-workflows/[...path]` | GET, POST, PATCH | B2B workflow operations |
| `/api/admin/b2b-management/...` | Various | B2B intelligence management |
| `/api/admin/b2b-verification` | Various | B2B verification queue |
| `/api/admin/b2b/sponsored-products` | GET | Sponsored products |
| `/api/admin/export/[dataset]` | GET | CSV/JSON export (products/listings/categories/sellers) |
| `/api/admin/check-image` | POST | Batch image URL validation (HEAD requests) |
| `/api/admin/system-health` | GET | System health (Super Admin) |
| `/api/admin/activity-log` | GET | Audit trail |
| `/api/admin/scraping-logs` | GET | Scraping logs |
| `/api/admin/scraping-logs/[...path]` | GET | Scraping log detail |
| `/api/admin/scraping-logs/webhook` | POST | Ingest scraping webhook (HMAC-signed) |
| `/api/admin/scraping-logs/export` | GET | CSV export of logs |
| `/api/admin/scraping-logs/source/[sourceName]/health` | GET | Source health metrics |
| `/api/admin/scraping/manual/trigger` | POST | Manual scrape trigger |
| `/api/admin/scraping/manual/default-link` | GET | Get default scrape link |
| `/api/admin/quality/products/merge` | POST | Merge duplicate products (Super Admin) |
| `/api/admin/quality/product-listings/[id]/split` | POST | Split listing to new product (Super Admin) |

### 7.2 B2C API Routes

| Route | Methods | Description |
|-------|---------|-------------|
| `/api/b2c/auth/google` | POST | Firebase Google OAuth login |
| `/api/b2c/auth/me` | GET | Get current B2C user |
| `/api/b2c/auth/logout` | POST | Clear B2C session |
| `/api/b2c/profile` | GET, PUT | Get/update profile |
| `/api/b2c/subscription` | GET, PATCH | Subscription management |
| `/api/b2c/reviews` | GET, POST | User reviews |
| `/api/b2c/favorites` | GET, POST | User favorites |
| `/api/b2c/favorites/[id]` | DELETE | Remove favorite |
| `/api/b2c/alerts` | GET, POST | User alerts |
| `/api/b2c/alerts/[id]` | PUT, DELETE | Update/delete alert |
| `/api/b2c/notifications` | GET | User notifications |
| `/api/b2c/notifications/[id]/read` | PUT | Mark notification read |
| `/api/b2c/banners` | GET | Banner carousel data |
| `/api/b2c/sponsored-products` | GET | Sponsored product listings |
| `/api/b2c/payments/checkout` | POST | Create Stripe checkout session |
| `/api/b2c/payments/confirm` | POST | Confirm Stripe payment |
| `/api/b2c/products/search` | GET | Client-side product search |

### 7.3 B2B API Routes

| Route | Methods | Description |
|-------|---------|-------------|
| `/api/b2b/workspace` | GET, POST, PUT, DELETE | Generic B2B proxy (`?endpoint=...` param) |
| `/api/b2b/workspace/upload-banner` | POST | Upload banner image (FormData) |
| `/api/b2b/partner-request` | POST | Partner onboarding request |
| `/api/b2b/sponsored/products` | GET | Sponsored products for B2B |
| `/api/b2b/sponsored/all-eligible` | GET | All eligible products for sponsorship |
| `/api/b2b/admin/[...path]` | All | Full B2B admin proxy (port fallback) |

### 7.4 Shared Data Routes

| Route | Methods | Description |
|-------|---------|-------------|
| `/api/products` | GET, POST | List/create products |
| `/api/products/[id]` | GET, PUT, DELETE | Product CRUD |
| `/api/product-listings` | GET, POST | List/create product listings |
| `/api/product-listings/[id]` | PATCH, PUT, DELETE | Listing CRUD |
| `/api/price-history` | GET | Price history (multi-auth) |
| `/api/sellers` | GET | List sellers |
| `/api/categories` | GET, POST | List/create categories |
| `/api/categories/[id]` | PUT | Update category |
| `/api/brands` | GET | List brands |

### 7.5 Utility Routes

| Route | Methods | Description |
|-------|---------|-------------|
| `/api/mailpit/unread` | GET | Count unread emails (dev) |
| `/api/mailpit/redirect` | GET | Redirect to Mailpit UI (dev) |
| `/api/proxy` | GET | Generic proxy endpoint |

---

## 8. Backend Controllers & Endpoints

The Symfony backend exposes RESTful JSON endpoints. All return `JsonResponse`.

### 8.1 Authentication Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `AdminAuthController` | `/api/admin/auth` | `login` (POST), `me` (GET), `logout` (POST) |
| `B2CAuthController` | `/api/b2c/auth` | `google` (POST — Firebase verify), `me` (GET), `logout` (POST) |

### 8.2 Product & Catalog Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `ProductController` | `/api/products` | `list` (GET), `create` (POST), `get` (GET /{id}), `update` (PUT /{id}), `delete` (DELETE /{id}) |
| `ProductListingController` | `/api/product-listings` | `list` (GET), `create` (POST), `update` (PATCH /{id}), `delete` (DELETE /{id}) |
| `CategoryController` | `/api/categories` | `list` (GET), `create` (POST), `update` (PUT /{id}) |
| `SellerController` | `/api/sellers` | `list` (GET), `create` (POST), `update` (PUT /{id}), `delete` (DELETE /{id}) |
| `BrandController` | `/api/brands` | `list` (GET) |
| `PriceHistoryController` | `/api/price-history` | `list` (GET) |

### 8.3 User & B2B Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `UserController` | `/api/admin/users` | `list` (GET), `update` (PATCH /{id}) |
| `CustomerController` | `/api/admin/customers` | Customer-specific operations |
| `B2BWorkspaceController` | `/api/b2b/workspace` | Full workspace proxy (listings, watchlist, analytics, etc.) |
| `B2BAdminController` | `/api/b2b/admin` | B2B admin operations |
| `PartnerRequestController` | `/api/b2b/partner-request` | Create partner request |

### 8.4 Review Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `ReviewController` | `/api/admin/reviews` | `list` (GET), `update` (PATCH /{id}), `autoModerate` (GET /{id}/auto-moderate), `batchStatus` (PATCH /batch-status), `analytics` (GET /analytics), `export` (GET /export) |
| `B2CReviewController` | `/api/b2c/reviews` | `list` (GET), `create` (POST) |

### 8.5 Subscription Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `SubscriptionController` | `/api/admin/subscriptions` | `list` (GET), `detail` (GET /{id}), `resync` (POST /resync) |
| `B2CSubscriptionController` | `/api/b2c/subscription` | `get` (GET), `update` (PATCH) |

### 8.6 Admin Management Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `AdminController` | `/api/admin/admins` | `list` (GET), `create` (POST), `delete` (DELETE /{id}), `updateRole` (PATCH /{id}/role), `suspend` / `unsuspend`, `ban` / `unban` |

### 8.7 Quality Control Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `QualityController` | `/api/admin/quality` | `mergeProducts` (POST /products/merge), `splitListing` (POST /product-listings/{id}/split) |
| `DuplicateController` | `/api/admin/duplicates` | Duplicate detection and resolution |

### 8.8 Scraping & Data Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `ScrapingLogController` | `/api/admin/scraping-logs` | `list` (GET), `webhook` (POST), `export` (GET /export), `sourceHealth` (GET /source/{name}/health) |
| `ManualScrapeController` | `/api/admin/scraping/manual` | `trigger` (POST), `defaultLink` (GET) |

### 8.9 Export & System Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `ExportController` | `/api/admin/export` | `export` (GET /{dataset}) — products, listings, categories, sellers |
| `SystemHealthController` | `/api/admin/system-health` | `check` (GET) |
| `ActivityLogController` | `/api/admin/activity-log` | `list` (GET) |

### 8.10 B2B Intelligence Controllers

| Controller | Prefix | Actions |
|-----------|--------|---------|
| `B2BWorkspaceController` | `/api/b2b/workspace` | Listings, watchlist, stock monitoring, competitor pricing, distribution, reports, alerts, ads, sponsored products, profile, exports, brand discovery, market intelligence, compare |

---

## 9. Backend Services

### 9.1 Core Scoring

#### `TrustScoreCalculationService`
Computes a 0-100 trust score per `ProductListing` using configurable weights from the `trust_score_weight` table.

**Score Formula:**
1. **History Score** = `stockReliability × w[history_stock_reliability]` + `anomalyReliability × w[history_anomaly_reliability]` + `priceStability × w[history_price_stability]`
2. **Listing Score** = `freshness × w[listing_freshness]` + `availability × w[listing_availability]` + `discountHonesty × w[listing_discount_honesty]` + `competitivePrice × w[listing_competitive_price]` + `sellerScore × w[listing_seller_score]`
3. **Blend** = `historyWeight × historyScore + listingWeight × listingScore` (history weight adapts based on data quality)
4. **Sigmoid** = `1 / (1 + exp(-stretch × (raw - 0.5))) × 100`, clamped 0-100

**Methods:**
- `recalculateAllListings()` — Recompute all active listings
- `recalculateStaleListings()` — Recompute only listings needing update
- `recalculateForSeller(?int $sellerId)` — Recompute all for a seller
- `calculateAndUpdateListing(ProductListing)` — Single listing, persists to `trust_score_history`

#### `TrustScoreExplainer`
Generates human-readable breakdowns with schema versioning (current: v1).

| Component | Weight | Scoring |
|-----------|--------|---------|
| `price_stability` | 0.20 | 0 changes → 95, 1-2 → 85, 3-5 → 70, 5+ → 55 |
| `seller_reliability` | 0.25 | ≥4.5★ → 95, ≥4.0 → 85, ≥3.5 → 70, else → 50 |
| `stock_consistency` | 0.20 | OOS → 40, no history → 60, >95% → 95, >80% → 80, else → 65 |
| `data_freshness` | 0.15 | <1h → 100, <24h → 90, <7d → 75, <30d → 55, else → 30 |
| `anomaly_penalty` | 0.20 | ≤50 → 50, ≤75 → 75, else → 95 |

### 9.2 B2B Intelligence

#### `B2BCompareService`
AI-powered product competitor comparison. Calls external n8n webhook for analysis.

**Pipeline:**
1. Get target product data (name, brand, price, specs, category)
2. Walk category tree upward to find "boundary" (direct child of root)
3. Walk down from boundary to get all category IDs
4. Query candidates: same category, different brand, price within 2× target, with market health
5. Rank candidates per brand by price proximity, keep top 7 per brand
6. Enrich with color variant detection
7. Normalize specs using French/English key alias mapping
8. Build payload and call n8n AI webhook
9. Parse AI response for winners with matchType and reason

**Caching:** PSR-6 with prefix `compare_v3_`, TTL 2 hours.

#### `CompetitorDetectionEngine`
Core intelligence engine for competitor analysis.

**Per-listing analysis:**
- `lowest_price_competitor` — Cheapest competitor with price gap
- `most_frequent_competitor` — Most listed competitor
- `fastest_price_drop` — Competitor with highest anomaly penalty
- `market_position` — Rank, percentile, price gaps
- `visibility_score` — Whether listing appears in top 3 prices
- `anomaly_risk` — `PRICE_DROP_DETECTED`, `HIGH_ISOLATION`, `LOW_VISIBILITY`, or `NONE`

**Batch analysis (`generateVendorIntelligence`):**
- Scans all seller listings, identifies opportunities and risks
- Returns top 5 opportunities and top 5 risks sorted by impact

#### `BrandDiscoveryService`
Discovers brand variations and seller associations for B2BMarket users.

**Pipeline:**
1. Find products where the market's seller sells the market's brand
2. Extract brand name variations (excluding 100+ noise words)
3. Find all sellers who sell those products
4. Store result in `B2BMarket.brand_keywords`

#### `B2BPlanGatingService`
Feature access control for B2B subscriptions.

**All premium features require GOLD plan:**
- `FEATURE_COMPETITOR_PRICING`, `FEATURE_STOCK_INTELLIGENCE`, `FEATURE_REVIEWS_SENTIMENT`, `FEATURE_EXPORT_CSV`, `FEATURE_BRAND_INTELLIGENCE`, `FEATURE_SHARE_OF_SHELF`, `FEATURE_PRICE_DISPERSION`, `FEATURE_PRICE_COMPETITIVENESS`, `FEATURE_MULTI_PRODUCT_COMPARE`
- `FEATURE_SPONSORED_PRODUCTS` is accessible to all plans

#### `B2BAdsQuotaService`
Enforces ads request quotas: GOLD = 15/week, 50/month; Silver = 2/week, 20/month.

#### `B2BIdentityService`
Ownership-based identity binding. Enforces `owner_user_id` match and verified account status.

#### `B2BNotificationService`
Creates notifications and sends emails for 18+ event types including `MARKET_BRAND_OOS`, `COMPETITOR_UNDERCUT`, `STOCK_SHORTAGE`, `SPONSORSHIP_APPROVED`, `ADS_REQUEST_APPROVED`, etc.

### 9.3 Subscription Management

#### `SubscriptionLifecycleService`
- `ensureDefaultFreePlan(User)` — Creates B2B_SILVER for B2B (100-year expiry), FREE for B2C
- `resyncExistingSubscription(Subscription)` — Normalizes plan type and limits
- `applySelectedPlan(User, planType)` — Applies selected subscription plan

#### `SubscriptionContextResolver`
Resolves unified subscription context with B2C/B2B hierarchy:
1. Check B2B subscription (COMPANY or MARKET owner_type)
2. Auto-deactivate expired subscriptions
3. If B2B exists: use as primary (overrides B2C)
4. If no B2B: fall back to B2C subscription

### 9.4 Quality & Moderation

#### `ProductMergeService`
Merges duplicate products, moving listings, alerts, price histories, reviews, favorites, notifications.
**Strategies:** `keep-primary` or `keep-duplicate` for listing conflicts.

#### `ProductSplitService`
Splits a listing off to a new product with custom name, brand, description, image, and category.

#### `AutoModerationService`
- Rating ≥ 4: auto-APPROVED
- Rating ≤ 2: auto-REJECTED
- Flagged keywords (scam, fake, spam, fraud): auto-REJECTED
- Comment < 10 characters: auto-REJECTED
- Otherwise: returns null (manual moderation needed)

#### `URLDuplicateDetector`
Prevents redundant URL scraping. Uses Levenshtein similarity for fuzzy matching.
- HIGH similarity (>0.95): auto-reject
- MEDIUM (0.70-0.95): warning only
- Suggests refresh intervals: MAJOR_RETAILER=6h, MARKETPLACE=12h, SMALL_SELLER=24h

### 9.5 Other Services

| Service | Purpose |
|---------|---------|
| `FirebaseAuthService` | Thin wrapper around `kreait/firebase-php` for ID token verification |
| `AuditService` | Logs admin moderation actions to `Activity` table |
| `AnalyticsService` | Aggregates review analytics and scraping health metrics |
| `CacheVersionManager` | Simple cache versioning for invalidation |
| `ManualScrapeTriggerService` | Triggers n8n scraping workflow via HTTP POST |
| `NotificationService` | Builds notification message payloads (templates) |
| `BestTimeToBuyApiClient` | HTTP client for external ML prediction API |

---

## 10. Frontend Services

All service files are in `frontend/services/` and provide typed, cached functions.

| File | Functions |
|------|-----------|
| `products.ts` | `getProducts(categoryId?, locale?)`, `updateProduct()`, `deleteProduct()` |
| `product-listings.ts` | `getProductListings(...)`, `updateProductListing()`, `setProductListingActive()`, `deleteProductListing()` |
| `price-history.ts` | `getPriceHistory(productId?, listingId?, locale?)` |
| `best-time-to-buy.ts` | `getBestTimeToBuy(productId, alerterId, locale?)` |
| `categories.ts` | `getCategoriesWithParents()`, `getRawCategories()` |
| `sellers.ts` | `getSellers(locale?)` |
| `reviews.ts` | `getReviews()`, `updateReviewStatus()`, `downloadReviewsCsv()` |
| `enhanced-reviews.ts` | `getReviewAnalytics()`, `getAutoModerationSuggestion()`, `batchModerationReviews()` |
| `users.ts` | `getUsers()`, `getUserAdminStats()`, `updateUserStatus()`, `getPendingB2BUsers()`, `updateB2BStatus()` |
| `subscriptions.ts` | `getSubscriptions()`, `getSubscriptionDetail()`, `resyncAllSubscriptions()` |
| `admins.ts` | `getAdmins()`, `createAdmin()`, `updateAdminRole()`, `deleteAdmin()`, `suspendAdmin()`/`unsuspendAdmin()`, `banAdmin()`/`unbanAdmin()` |
| `quality.ts` | `mergeProducts()`, `splitListingToNewProduct()` |
| `scraping-logs.ts` | `getScrapingLogs()`, `getRecentScrapingLogs()`, `getFilteredScrapingLogs()`, `getSourceHealth()`, `downloadScrapingLogsCsv()`, `ingestScrapingWebhook()` |

---

## 11. Components

### 11.1 Admin Components (~20)

| Component | Purpose |
|-----------|---------|
| `admin-context` | Admin context provider |
| `adminNavbar` | Admin top navigation bar |
| `adminSidebar` | Admin sidebar navigation |
| `dashboard-monitor-charts` | Dashboard monitoring charts |
| `dashboard-stats-cards` | Dashboard statistics cards |
| `dashboard-category-pies` | Category distribution pie charts |
| `dashboard-popular-brands` | Popular brands display |
| `users-data-table` | Users data table with filters |
| `customers-monitoring-hub` | Customer monitoring hub |
| `sellers-management-table` | Sellers management table |
| `subscriptions-panel` | Subscription management panel |
| `products-data-table` | Products data table |
| `categories-data-table` | Categories data table |
| `category-tree` | Hierarchical category tree |
| `product-listings-data-table` | Product listings data table |
| `product-price-history-chart` | Price history chart |
| `reviews-data-table` | Reviews data table |
| `AnalyticsDashboard` | Review analytics dashboard |
| `scraping-logs-panel` | Scraping logs display |
| `scraping-webhook-panel` | Scraping webhook management |
| `b2b-admin-monitoring-hub` | B2B admin monitoring |
| `b2b-verification-table` | B2B verification queue |
| `product-issues-panel` | Product quality issues |
| `seller-collision-quality-panel` | Seller collision detection |
| `admins-data-table` | Admin management table |
| `system-health-client` | System health display |
| `duplicates-management-panel` | Duplicate detection panel |

### 11.2 B2C Components (15)

| Component | Purpose |
|-----------|---------|
| `b2c-navbar.tsx` | Consumer top navigation with brand, auth buttons |
| `b2c-nav-auth.tsx` | B2C authentication buttons |
| `b2c-auth-dialog.tsx` | Login/registration dialog |
| `b2c-product-listing.tsx` | Main product listing with search, filters, pagination |
| `b2c-profile-page.tsx` | Profile page container |
| `client-home-page.tsx` | Client-side home page component |
| `product-card.tsx` | Product card for listing grid |
| `banner-carousel.tsx` | Banner image carousel |
| `brand-logos.tsx` | Brand logo display |
| `category-nav-dropdown.tsx` | Category navigation mega-menu |
| `listing-favorite-toggle.tsx` | Favorite toggle button |
| `language-selector.tsx` | FR/EN language toggle |
| `customer-reviews-section.tsx` | Customer review display |
| `price-range-filter.tsx` | Price range slider filter |
| `product-price-history-linear-chart.tsx` | Price history chart with best-time-to-buy |

**B2C Profile Components (5):**

| Component | Purpose |
|-----------|---------|
| `profile-shell.tsx` | Profile layout shell |
| `profile-information-page.tsx` | User info management |
| `profile-favorites-page.tsx` | Favorites management |
| `profile-alerts-page.tsx` | Price/stock alert management |
| `profile-pricing-page.tsx` | Subscription plan display |

### 11.3 B2B Components (10)

| Component | Purpose |
|-----------|---------|
| `b2b-context.tsx` | B2B context provider |
| `b2b-navbar.tsx` | B2B vendor navbar |
| `b2b-sidebar.tsx` | B2B dashboard sidebar |
| `b2b-listing-filters.tsx` | B2B listing filter controls |
| `b2b-plan-gate.tsx` | Plan-gated feature wrapper |
| `b2b-quota-bar.tsx` | Monthly quota progress bar |
| `b2b-subscription-banner.tsx` | Subscription status banner |
| `b2b-error-state.tsx` | B2B error display |
| `b2b-ai-assistant.tsx` | AI assistant integration |
| `b2b-utils.ts` | B2B utility functions |

### 11.4 Shared/UI Components

| Component | Source |
|-----------|--------|
| `error-boundary.tsx` | React error boundary |
| `theme-provider.tsx` | Dark/light theme provider |
| `google-translate-provider.tsx` | Google Translate widget |
| `alert` | shadcn/ui |
| `avatar` | shadcn/ui |
| `badge` | shadcn/ui |
| `breadcrumb` | shadcn/ui |
| `button` | shadcn/ui |
| `card` | shadcn/ui |
| `chart` | shadcn/ui |
| `dialog` | shadcn/ui |
| `input` | shadcn/ui |
| `label` | shadcn/ui |
| `navigation-menu` | shadcn/ui |
| `pagination` | shadcn/ui |
| `select` | shadcn/ui |
| `separator` | shadcn/ui |
| `sheet` | shadcn/ui |
| `sidebar` | shadcn/ui |
| `skeleton` | shadcn/ui |
| `slider` | shadcn/ui |
| `smooth-dropdown` | shadcn/ui |
| `sonner` | shadcn/ui |
| `spinner` | shadcn/ui |
| `switch` | shadcn/ui |
| `table` | shadcn/ui |
| `tabs` | shadcn/ui |
| `textarea` | shadcn/ui |
| `tooltip` | shadcn/ui |

---

## 12. Design System & UI

### 12.1 Styling Stack
- **Tailwind CSS 4** — Utility-first CSS framework
- **shadcn/ui** — Reusable component library built on Radix UI primitives
- **`cn()` helper** — `clsx` + `tailwind-merge` for conditional class names

### 12.2 Theme System
- **Dark/Light mode** via `ThemeProvider` (next-themes)
- System preference detection with manual toggle
- CSS variables for consistent theming

### 12.3 Layout Patterns
- **Admin**: Sidebar + top navbar, role-based visibility
- **B2B Dashboard**: Sidebar navigation with plan-gated sections
- **B2C**: Top navbar with mega-menu category navigation
- **Profile**: Sidebar sub-navigation within profile layout

### 12.4 Key UI Patterns
- **Data Tables**: Paginated, filterable tables using shadcn/ui `Table`
- **Charts**: `recharts` via shadcn/ui `Chart` component
- **Dialogs**: Modal dialogs for forms and confirmations
- **Toast Notifications**: `sonner` for user feedback
- **Skeletons**: Loading placeholders during data fetch
- **Badges**: Status indicators (ACTIVE, PENDING, APPROVED, etc.)
- **Cards**: Metric cards for dashboard statistics
- **Tabs**: Multi-tab views for data organization
- **Breadcrumbs**: Navigation context
- **Pagination**: Page-based data navigation

---

## 13. Caching Strategy

### 13.1 Multi-Layer Caching

```
React Server Component
  └── withCache() [React cache() — request-level dedup]
        └── cachedFetch() [Redis with fallback to in-memory]
              └── Backend HTTP call
```

### 13.2 Layers

| Layer | Implementation | Scope |
|-------|---------------|-------|
| **React `cache()`** | `lib/server-cache.ts` — `withCache()` wrapper | Per-request deduplication |
| **Redis** | `lib/redis-cache.ts` — ioredis with `frontend:` namespace | Shared across requests, 300s default TTL |
| **In-memory** | `lib/fetch-with-cache.ts` — LRU cache, max 200 entries, 60s sweep | Single process fallback |
| **Backend PSR-6** | Symfony cache with lock-based stampede protection | Backend-level, namespace-versioned |
| **Cache Versioning** | `CacheVersionManager` — integer version per namespace | Invalidation via bump |

### 13.3 Cache Prewarming
`lib/prewarm.ts` — On startup, prefetches `/products`, `/sellers`, `/categories`, `/product-listings` into Redis.

### 13.4 Stale-While-Revalidate
`cachedFetch()` returns stale data immediately while refreshing in background. Users always see data; freshness improves silently.

---

## 14. Internationalization (i18n)

### 14.1 Dual System

| System | Scope | Implementation |
|--------|-------|---------------|
| **Custom i18n** | All UI text | `lib/translations.ts` — ~417 keys per language |
| **Google Translate** | User-initiated page translation | `google-translate-provider.tsx` |

### 14.2 Languages
- **French** (default)
- **English**

### 14.3 Translation Keys
Covers: navigation, compare, product cards, listings, homepage, detail pages, trust scores, price history, profile, reviews, alerts, B2B, specs, admin.

### 14.4 Locale Management
- **Client-side**: `I18nProvider` context, persists to `localStorage` + `b2c_locale` cookie
- **Server-side**: `getServerLocale()` reads from cookie, defaults to `fr`
- **API calls**: `useApiUrl()` appends `lang=` parameter to API paths

### 14.5 Category Translations
`lib/category-translations.ts` — French-to-EN category name translation with accent-stripped normalization (handles garbled DB encoding).

---

## 15. Security

### 15.1 Authentication Security
- **HMAC-SHA256** session tokens with expiration timestamps
- **Rate limiting** on admin login (10 attempts / 15 min per IP)
- **Origin header validation** on admin login
- **Secure cookie flags** based on HTTPS detection
- **Session auto-refresh** when <30 minutes remain

### 15.2 Backend Guards
- **`AdminApiGuard`**: Validates `X-Admin-Api-Key`, checks role, checks account status
- **`WebhookGuard`**: Validates `X-Webhook-Api-Key` + optional HMAC-SHA256 signature
- **`B2BAuthSubscriber`**: Firebase ID token verification + HMAC fallback

### 15.3 Data Security
- Passwords hashed with Symfony's `PasswordAuthenticatedUserInterface`
- `admin_session` and `b2c_session` cookies with HMAC integrity
- `X-B2B-Auth` header for workspace authentication
- No secrets in client-side code (all backend env vars)

### 15.4 API Security
- Backend validates all incoming headers before processing
- Path traversal validation on `B2BReport.file_path`
- Subscription ownership validation via `B2BIdentityService`
- Review rating enforced to 1-5 range in setter

### 15.5 Audit Trail
All admin moderation actions logged via `AuditService` / `ActivityLogger`:
- Actor type + ID
- Verb (MODERATE, MERGE, etc.)
- Subject type + ID
- Before/after state (JSON)
- IP address
- Timestamp

---

## 16. ML / Price Prediction

### 16.1 FastAPI Microservice
Located in `backend/PriceRecomendationModel/`

- **Framework**: FastAPI (Python)
- **Model**: XGBoost
- **Endpoint**: `POST /predict` — accepts price history rows, returns predictions
- **Integration**: `BestTimeToBuyApiClient` in Symfony backend

### 16.2 Trust Score System
The trust score (0-100) is computed per `ProductListing` using:
- **10 configurable weights** stored in `trust_score_weight` table
- **Historical data**: stock reliability, anomaly reliability, price stability
- **Current data**: freshness, availability, discount honesty, competitive price, seller score
- **Sigmoid normalization** for final score
- **Schema-versioned breakdown** for explainability

### 16.3 AI-Powered Comparison
`B2BCompareService` calls an n8n webhook for AI-driven competitor analysis with product specification normalization.

---

## 17. Deployment & Infrastructure

### 17.1 Docker Compose (Development)

```bash
docker compose up -d db    # Start PostgreSQL
```

Services: PostgreSQL 18, Redis 7, Mailpit (email testing).

### 17.2 Docker Compose (Production)

```bash
docker compose -f docker-compose.server.yml up -d
```

### 17.3 Local Development

```bash
# Backend
cd backend
composer install
php bin/console doctrine:migrations:migrate
php bin/console cache:clear
php -S 0.0.0.0:8000 -t public

# Frontend
cd frontend
npm install
npm run dev
```

### 17.4 Build Commands

| Command | Purpose |
|---------|---------|
| `npm run build` | Frontend production build |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |
| `npm run typecheck` | TypeScript type checking |
| `php bin/console debug:router` | List backend API routes |
| `php bin/console make:migration` | Create DB migration |
| `php bin/console doctrine:migrations:migrate` | Apply migrations |
| `php bin/console cache:clear` | Clear Symfony cache |

---

## 18. Environment Variables Reference

### Backend (`backend/.env.local`)

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `STRIPE_SECRET_KEY` | Stripe API secret key |
| `FIREBASE_CREDENTIALS` | Path to Firebase service account JSON |
| `B2B_AUTH_SECRET` | HMAC secret for B2B token verification |
| `ADMIN_API_KEY` | API key for admin backend access |
| `WEBHOOK_API_KEY` | API key for webhook callbacks |
| `WEBHOOK_HMAC_SECRET` | HMAC secret for webhook signature verification |
| `N8N_MANUAL_SCRAPE_WEBHOOK_URL` | n8n webhook URL for manual scraping |
| `MAILER_DSN` | SMTP connection string |
| `APP_ENV` | Environment (dev/prod) |
| `ADMIN_ONLY_MODE` | Restrict admin to SUPER_ADMIN only |

### Frontend (`frontend/.env.local`)

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_API_URL` | Backend API URL |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Firebase API key |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Firebase auth domain |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |
| `REDIS_URL` | Redis connection string |
| `SESSION_SECRET` | Session HMAC secret |
| `B2B_AUTH_SECRET` | B2B HMAC secret |
| `ADMIN_SESSION_SECRET` | Admin session HMAC secret |
| `B2C_SESSION_SECRET` | B2C session HMAC secret |
| `ADMIN_API_KEY` | Admin API key for backend |
| `BACKEND_INTERNAL_URL` | Internal backend URL (Docker) |
| `NEXT_PUBLIC_BACKEND_URL` | Public backend URL |

---

## 19. Utility Functions & Helpers

### 19.1 Frontend Lib Utilities

| File | Functions |
|------|-----------|
| `admin-session.ts` | `createSessionToken()`, `verifySessionToken()`, cookie management |
| `admin-api-helper.ts` | `getAdminSession()`, `adminHeaders()`, `handleAdminGet()`, `handleAdminProxy()`, `parseBackendResponse()`, `cacheKeyFor()` |
| `b2c-session.ts` | `verifyB2CSessionToken()`, B2C cookie management |
| `firebase.js` | Firebase app initialization, Google Auth provider |
| `fetch-with-cache.ts` | `cachedFetch()`, `invalidateCache()` — Redis/in-memory with stale-while-revalidate |
| `redis-cache.ts` | `cacheGet()`, `cacheSet()`, `cacheDel()`, `cacheFlush()` — ioredis wrapper |
| `utils.ts` | `cn()` (clsx + tailwind-merge), formatting helpers |
| `translations.ts` | `serverT()` server-side translation function |
| `category-translations.ts` | `translateCategoryName()` — FR→EN with accent normalization |
| `check-image-url.ts` | Image URL validation |
| `get-server-locale.ts` | `getServerLocale()` from cookie |
| `demo-data.ts` | Demo/seed data for B2B dashboard |
| `use-api-url.ts` | `useApiUrl()` — client-side API URL with lang param |
| `prewarm.ts` | Cache prewarming on startup |

### 19.2 Frontend Utils

| File | Functions |
|------|-----------|
| `types.ts` | All TypeScript interfaces for domain objects |
| `specs.ts` | `SPEC_KEY_MAP` (FR/EN normalization), `normalizeSpecs()` |
| `spec-filters.ts` | `SPEC_FILTER_GROUPS`, `computeRelevantSpecGroups()` |
| `admin/constants.ts` | `BACKEND_URL`, `N8N_URL`, `STRIPE_URL`, sidebar constants |
| `b2b/limits.ts` | `getMonthlyLimit()`, `getCurrentUsage()` — tier-based limits |
| `b2b/pdf-export.ts` | `downloadReportAsPdf()` — CSV-to-PDF via jsPDF |

### 19.3 Frontend Hooks

| Hook | Purpose |
|------|---------|
| `useIsMobile()` | Responsive breakpoint detection (768px) |

---

## 20. TypeScript Types & Interfaces

### 20.1 Core Types (`utils/types.ts`)

| Interface | Description |
|-----------|-------------|
| `Product` | id, name, brand, description, specs_json, image_url, category_id |
| `ProductListing` | id, price, old_price, product_url, availability, is_active, ref, product_id, seller_id, currentTrustScore, currentTrustScoreBreakdown |
| `PriceHistoryEntry` | id, recorded_price, recorded_at, out_of_stock, anomaly |
| `BestTimeToBuyPrediction` | Should buy now? Best time, savings estimate, confidence |
| `B2CAlert` | id, is_price_notif, is_stock_notif, cancelled, product |
| `B2CFavorite` | id, created_at, product_listing |
| `CategoryWithParent` | id, name, parent_id, parent_name |
| `CanonicalSpecs` | Normalized spec keys (ram, storage, screen, cpu, gpu, etc.) |
| `SpecGroupRaw` | Raw spec groups before normalization |

### 20.2 B2B Types (`types/b2b.ts`)

| Interface | Description |
|-----------|-------------|
| `B2BListing` | B2B product listing with trust scores and competitor data |
| `B2BPaginationInfo` | page, per_page, total_items, total_pages |
| `B2BListingEntry` | Individual listing entry with all intelligence fields |
| `B2BComparisonData` | AI-generated competitor comparison results |
| `B2BWatchlistItem` | Watchlist item with product/seller/category info |
| `B2BBannerCampaign` | Banner ad campaign with dimensions and dates |
| `B2BReport` | Generated report with file path and status |
| `B2BNotification` | B2B notification with type and severity |
| `B2BWatchlist` | Full watchlist with items array |

### 20.3 Subscription Plans

```typescript
type PlanType = 'FREE' | 'PREMIUM_MONTHLY' | 'PREMIUM_YEARLY' | 'B2B_SILVER' | 'B2B_GOLD';
type OwnerType = 'USER' | 'COMPANY' | 'MARKET';
type B2BStatus = 'PENDING' | 'APPROVED' | 'REJECTED';
type AccountStatus = 'ACTIVE' | 'SUSPENDED' | 'BANNED';
type AdminRole = 'ROLE_SUB_ADMIN' | 'ROLE_SUPER_ADMIN';
type ReviewStatus = 'PENDING' | 'APPROVED' | 'REJECTED';
type NotificationSeverity = 'INFO' | 'MEDIUM' | 'HIGH';
```

---

## Appendix: Backend Repositories with Custom Queries

| Repository | Custom Methods |
|-----------|---------------|
| `UserRepository` | `getAdminStats()`, `paginateForAdmin()`, `findOneWithSubscriptionByFirebaseUid()` |
| `SubscriptionRepository` | `findActiveByOwner()`, `findByOwner()`, `paginateForAdmin()`, `getAdminStats()` |
| `ProductRepository` | `findWithListingsAndSellers()` |
| `ProductListingRepository` | `findListingRows()`, `findListingRowsByBrandId()`, `findBestComparableRowsPerSeller()`, `findByBrandName()` |
| `PriceHistoryRepository` | `findHistoryRows()`, `findRecentRowsByListing()`, `findTrainingRows()` |
| `ReviewRepository` | `paginateForAdmin()`, `exportForAdmin()`, `getAnalytics()`, `getRatingDistribution()`, `getReviewsPerDay()`, `paginateApprovedForProduct()`, `getApprovedSummaryForProduct()`, `getApprovedRatingDistributionForProduct()` |
| `ScrapingLogRepository` | `findRecent()`, `exportAll()`, `paginateWithFilters()`, `getSourceHealth()` |
| `CategoryRepository` | `findChildrenByParentId()` |
| `SellerRepository` | `findOneByWebsiteHost()` |
| `AlertRepository` | `getCountMapByUserIds()` |
| `FavoriteRepository` | `getCountMapByUserIds()` |
| `CustomerRepository` | `paginateForAdmin()`, `paginatePendingB2B()` |
| `PartnerRequestRepository` | `paginatePending()` |

---

## Appendix: Backend Event Subscribers

| Subscriber | Event | Behavior |
|-----------|-------|----------|
| `B2BAuthSubscriber` | `kernel.request` | Intercepts `/api/b2b/workspace/*` — verifies Firebase ID token or HMAC fallback. Dev mode: bypasses auth. |
| `ProductListingChangeSubscriber` | Doctrine `postPersist` / `postUpdate` on `ProductListing` | Recalculates trust score. If score drops >20 pts, sends B2B notification to watchlist owners. |
| `ProductListingTrustScoreSubscriber` | Doctrine `postLoad` on `ProductListing` | Hydrates transient fields: `currentTrustScore`, `currentTrustScoreBreakdown`, `currentTrustScoreUpdatedAt` from `trust_score_history`. |
| `UserSubscriptionSubscriber` | Doctrine `postLoad` on `User` | Auto-loads latest active `Subscription` for the user from polymorphic subscription table. |

---

## Appendix: Backend Commands

| Command | Purpose |
|---------|---------|
| Trust score recalculation | Recompute trust scores for all/stale/seller-specific listings |
| Cache warming | Pre-populate cache on deployment |
| Subscription normalization | Resync existing subscriptions to correct plan types |
| Data export | Export data for analysis |
| Scraping webhook ingestion | Process incoming n8n scraping results |
| Product deduplication | Run duplicate detection and merge suggestions |
| Brand discovery | Run brand keyword discovery for B2BMarket users |

---

## 21. ML Microservice — Full Implementation

### 21.1 FastAPI Application (`backend/PriceRecomendationModel/main.py`)

**Run:** `uvicorn main:app --host 0.0.0.0 --port 8002`

**Endpoints:**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Returns `{ status: "ok", model_version: "2.0.0" }` |
| `POST` | `/predict` | Single product prediction |
| `POST` | `/predict/batch` | Batch prediction for multiple products |

**Request Schema (`PredictRequest`):**
```json
{
  "rows": [
    {
      "recorded_price": 299.99,
      "anomaly": false,
      "out_of_stock": false,
      "recorded_at": "2025-01-15T10:00:00Z"
    }
  ],
  "trust_score": 85.5
}
```
- `rows`: Minimum 2 records required
- `recorded_price`: Must be > 0
- `trust_score`: Optional, 0-100

**Response Schema (`PredictResponse`):**
```json
{
  "prediction": {
    "action": "BUY_NOW" | "WAIT",
    "current_price": 299.99,
    "confidence": 0.8734
  },
  "model_version": "2.0.0",
  "prediction_source": "model" | "fallback"
}
```

### 21.2 Model Metadata (`model_meta.json`)

```json
{
  "features": [
    "price_percentile_rank", "pct_above_min", "pct_below_max",
    "price_zscore", "price_change_pct", "price_lag1", "price_lag2",
    "price_lag3", "oos_rate_hist", "was_oos_last", "n_records_so_far",
    "price_range_pct", "is_new_low", "is_new_high"
  ],
  "model_file": "model.xgb",
  "threshold": 0.15,
  "roc_auc": 0.9427,
  "macro_f1": 0.8098,
  "version": "2.0.0"
}
```

**Model Performance:**
- ROC AUC: 0.9427
- Macro F1: 0.8098
- Wait probability threshold: 0.15

### 21.3 Feature Engineering (`build_features`)

All features are computed for the **last (most recent)** record using only past data:

| Feature | Description |
|---------|-------------|
| `price_percentile_rank` | Where current price sits in history (0.0-1.0) |
| `pct_above_min` | `(current - min) / min` — distance from lowest price |
| `pct_below_max` | `(max - current) / max` — distance from highest price |
| `price_zscore` | `(current - mean) / std` — standard deviations from mean |
| `price_change_pct` | `(current - previous) / previous` — last price change |
| `price_lag1` | Previous price |
| `price_lag2` | Price 2 steps ago |
| `price_lag3` | Price 3 steps ago |
| `oos_rate_hist` | Out-of-stock rate across all history |
| `was_oos_last` | Whether previous record was out of stock |
| `n_records_so_far` | Total number of price records |
| `price_range_pct` | `(max - min) / min` — overall price volatility |
| `is_new_low` | 1 if current price ≤ all-time low |
| `is_new_high` | 1 if current price ≥ all-time high |

### 21.4 Price Forecasting (`_forecast_best_price`)

Linear regression over the price history:
1. Fit `y = slope * x + intercept` using least squares
2. Project forward 14 days (horizon)
3. Find the day with the lowest predicted price
4. Return `(best_day_offset, predicted_best_price, expected_drop_percent)`

### 21.5 Decision Logic

```
should_wait = (wait_probability >= 0.15) AND (predicted_best_price < current_price)
action = "WAIT" if should_wait else "BUY_NOW"
confidence = wait_probability * 0.7 + min(1.0, n/10) * 0.3
if trust_score provided: confidence += (trust_score / 100) * 0.1
```

### 21.6 Fallback Behavior

If XGBoost prediction fails:
- `wait_probability = min(0.95, max(0.05, expected_drop_percent / 12.0))`
- `prediction_source = "fallback"`

### 21.7 Dependencies (`requirements.txt`)

```
fastapi
uvicorn
numpy
xgboost
pydantic
```

---

## 22. Docker Configuration — Full Details

### 22.1 Development (`docker-compose.yml`)

| Service | Image | Container | Ports | Volumes | Healthcheck |
|---------|-------|-----------|-------|---------|-------------|
| `db` | `postgres:18-alpine` | `productrdar-db` | `5432:5432` | `pgdata:/var/lib/postgresql/data` | `pg_isready` every 10s |
| `redis` | `redis:7-alpine` | `productrdar-redis` | `6379:6379` | `redisdata:/data` | `redis-cli ping` every 5s |
| `mailpit` | `axllent/mailpit:v2` | `productrdar-mailpit` | `1025:1025`, `8025:8025` | — | `wget` to `:8025` every 10s |
| `backend` | Build `./backend` | `productrdar-backend` | `8001:8000` | — | — |
| `frontend` | Build `./frontend` | `productrdar-frontend` | `3001:3000` | — | — |

**Backend environment:**
- `APP_ENV=dev`, `DATABASE_URL=postgresql://postgres:0000@db:5432/productRadar`
- `REDIS_URL=redis://redis:6379`, `MAILER_DSN=smtp://mailpit:1025`
- Command: `php -S 0.0.0.0:8000 -t public`

**Frontend environment:**
- `NEXT_PUBLIC_BACKEND_URL=http://localhost:8001`
- `BACKEND_INTERNAL_URL=http://backend:8000`
- `REDIS_URL=redis://redis:6379`

**Default DB credentials:** `postgres:0000` / database `productRadar`

### 22.2 Production (`docker-compose.server.yml`)

| Service | Restart | Key Differences |
|---------|---------|----------------|
| `db` | `unless-stopped` | Env-driven `POSTGRES_PASSWORD`, no exposed ports |
| `redis` | `unless-stopped` | No exposed ports |
| `backend` | `unless-stopped` | `APP_ENV=prod`, env-driven secrets |
| `frontend` | `unless-stopped` | `NODE_ENV=production`, env-driven URLs |

**Production env vars:**
- `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` (from host env)
- `APP_SECRET`, `ADMIN_SESSION_SECRET`, `B2C_SESSION_SECRET` (from host env)
- `NEXT_PUBLIC_BACKEND_URL` defaults to `http://79.137.26.86:8001`
- `COOKIE_SECURE`, `STRICT_ORIGIN_CHECK` (from host env)

---

## 23. Backend Symfony Configuration

### 23.1 Composer Dependencies (`composer.json`)

**Runtime:**
| Package | Version |
|---------|---------|
| `php` | ≥8.4 |
| `doctrine/doctrine-bundle` | ^3.2 |
| `doctrine/doctrine-migrations-bundle` | ^4.0 |
| `doctrine/orm` | ^3.6 |
| `kreait/firebase-php` | ^8.2 |
| `predis/predis` | ^3.4 |
| `stripe/stripe-php` | ^20.0 |
| `symfony/console` | 8.0.* |
| `symfony/dotenv` | 8.0.* |
| `symfony/flex` | ^2 |
| `symfony/framework-bundle` | 8.0.* |
| `symfony/http-client` | 8.0.* |
| `symfony/mailer` | 8.0.* |
| `symfony/runtime` | 8.0.* |
| `symfony/security-bundle` | 8.0.* |
| `symfony/yaml` | 8.0.* |

**Dev:**
| Package | Version |
|---------|---------|
| `symfony/maker-bundle` | ^1.66 |

### 23.2 Doctrine Configuration (`packages/doctrine.yaml`)

- DBAL URL from `DATABASE_URL` env
- ORM naming strategy: `underscore_number_aware`
- Identity generation: PostgreSQL native
- Entity mapping: `App\Entity` prefix, attribute-based
- Query cache: `doctrine.system_cache_pool` (Redis, 3600s TTL)
- Result cache: `doctrine.result_cache_pool` (Redis, 3600s TTL)

### 23.3 Security Configuration (`packages/security.yaml`)

- Password hasher: `argon2id` for `Admin` entity
- Provider: `admin_provider` (entity-based, property: `email`)
- Firewall: `main` (lazy, stateless)
- No access control rules configured (manual guard-based auth)

### 23.4 Cache Configuration (`packages/cache.yaml`)

- Default adapter: `cache.adapter.redis`
- Redis provider: `REDIS_URL` env
- Cache prefix seed: `productradar/app`

**Named Pools:**

| Pool | Default Lifetime |
|------|-----------------|
| `products.cache` | 300s (5 min) |
| `listings.cache` | 300s (5 min) |
| `general.cache` | 3600s (1 hour) |
| `doctrine.result_cache_pool` | 3600s (1 hour) |
| `doctrine.system_cache_pool` | 3600s (1 hour) |

**Dev override:** Uses `cache.adapter.filesystem` instead of Redis.

### 23.5 Mailer Configuration

- DSN from `MAILER_DSN` env (default: `smtp://localhost:1025`)
- B2B notifications from: `B2B_NOTIFICATIONS_FROM` env

### 23.6 Routing

- Routes auto-discovered via `#[Route]` PHP attributes on controller classes
- `routes.yaml` imports `routing.controllers`
- `DEFAULT_URI` env for router base URL

### 23.7 Symfony Bundles

| Bundle | Scope |
|--------|-------|
| `FrameworkBundle` | All |
| `DoctrineBundle` | All |
| `DoctrineMigrationsBundle` | All |
| `MakerBundle` | Dev only |
| `SecurityBundle` | All |

---

## 24. Database Schema — Complete SQL Reference

### 24.1 All Tables (33 total)

| Table | Purpose |
|-------|---------|
| `user` | Base user (discriminator: type) |
| `customer` | B2C customer (extends user) |
| `admin` | Admin accounts |
| `b2b` | B2B users (extends user) |
| `b2b_company` | B2B company type (extends b2b) |
| `b2b_market` | B2B market type (extends b2b) |
| `product` | Product catalog |
| `product_listing` | Seller-specific product offers |
| `price_history` | Historical price records |
| `seller` | E-commerce sellers |
| `brand` | Product brands |
| `category` | Hierarchical categories |
| `category_link` | Seller-specific category URLs |
| `review` | Customer reviews |
| `alert` | Price/stock alerts |
| `favorite` | User favorites |
| `notification` | System notifications |
| `subscription` | Polymorphic subscriptions |
| `trust_score_weight` | Configurable scoring weights |
| `trust_score_history` | Trust score audit trail |
| `scraping_log` | Scraping workflow logs |
| `activity` | Admin audit trail |
| `partner_request` | B2B onboarding requests |
| `b2b_ads_request` | B2B ad/sponsored requests |
| `b2b_ads_campaign` | Ad campaign scheduling |
| `b2b_sponsored_article` | Sponsored content |
| `b2b_report` | Generated reports |
| `b2b_watchlist` | B2B watchlist items |
| `b2b_subscription_renewal` | Subscription renewal requests |
| `market_shelf_snapshot` | Share-of-shelf snapshots |
| `vendor_price_snapshot` | Vendor price snapshots |
| `error_logs` | Product URL error logs |
| `doctrine_migration_versions` | Migration tracking |

### 24.2 PostgreSQL Extensions

- `citext` — Case-insensitive text (used for `brand.name`)
- `pg_trgm` — Trigram similarity (used for fuzzy product name search)

### 24.3 Key Indexes

| Index | Table | Columns | Type |
|-------|-------|---------|------|
| `idx_product_name_trgm` | `product` | `lower(name)` | GIN trigram |
| `idx_price_history_latest` | `price_history` | `(product_listing_id, seller_id, recorded_at DESC)` | B-tree |
| `idx_price_history_listing_recorded` | `price_history` | `(product_listing_id, recorded_at)` | B-tree |
| `idx_product_listing_product_active_price` | `product_listing` | `(product_id, is_active, price)` | B-tree |
| `idx_activity_*` | `activity` | Multiple | B-tree |
| `idx_notification_*` | `notification` | Multiple | B-tree |
| `idx_b2b_watchlist_*` | `b2b_watchlist` | Unique partial | B-tree |

### 24.4 Unique Constraints

| Table | Columns |
|-------|---------|
| `admin` | `email` |
| `brand` | `name` (citext) |
| `product_listing` | `(product_id, seller_id)` |
| `category_link` | `(seller_id, url)` |
| `favorite` | `(client_id, product_listing_id)` |
| `trust_score_weight` | `weight_key` |
| `partner_request` | `(email, account_type)` |

### 24.5 Key Foreign Key Relationships

```
customer.id → user.id (CASCADE)
b2b.id → user.id (CASCADE)
b2b_company.id → b2b.id (CASCADE)
b2b_market.id → b2b.id (CASCADE)

product.category_id → category.id
product.brand_id → brand.id
product_listing.product_id → product.id
product_listing.seller_id → seller.id

price_history.product_listing_id → product_listing.id
price_history.seller_id → seller.id (SET NULL)

review.client_id → user.id (SET NULL)
review.product_id → product.id (SET NULL)

alert.product_id → product.id
alert.alerter_id → user.id

favorite.product_listing_id → product_listing.id
favorite.client_id → user.id

trust_score_history.listing_id → product_listing.id (CASCADE)

notification.client_id → user.id
notification.company_id → b2b_company.id (SET NULL)
notification.market_id → b2b_market.id (SET NULL)

subscription.owner_type + owner_id (polymorphic)
b2b.owner_user_id → user.id (SET NULL)
b2b.seller_id → seller.id (SET NULL)
```

---

## 25. Backend Environment Variables — Full Reference

### 25.1 Default `.env`

| Variable | Default Value |
|----------|---------------|
| `APP_ENV` | `dev` |
| `APP_SECRET` | `dc7557873ac6be8af169013bf880fe189b819a6e7456e5fd2f0cb055951f92f8` |
| `DEFAULT_URI` | `http://localhost` |
| `DATABASE_URL` | `postgresql://postgres:202002@127.0.0.1:5432/productRadar?serverVersion=18&charset=utf8` |
| `N8N_MANUAL_SCRAPE_WEBHOOK_URL` | `http://localhost:5678/webhook/admin-manual-scrape` |
| `N8N_COMPARE_WEBHOOK_URL` | `http://127.0.0.1:5678/webhook/product-compare-v6` |
| `STRIPE_CURRENCY` | `USD` |
| `REDIS_URL` | `redis://127.0.0.1:6379` |
| `MAILER_DSN` | `smtp://localhost:1025` |
| `B2B_NOTIFICATIONS_FROM` | `noreply@productradar.tn` |
| `FIREBASE_WEB_API_KEY` | `AIzaSyBHztYA2cs7XtsOsu1gFWOKzBeT6R2gRG4` |
| `B2B_AUTH_SECRET` | `c8d8ed1bee22adaef74d9eefa19f5e44042cc179fd3e1320c6269e0cb8f4ecc4` |

### 25.2 Service Configuration (`services.yaml`)

| Parameter | Default |
|-----------|---------|
| `app.best_time_to_buy_api_url` | `http://localhost:8002` |
| `app.best_time_to_buy_api_timeout` | `3` seconds |

### 25.3 Backend `.env.example`

| Variable | Example |
|----------|---------|
| `FIREBASE_WEB_API_KEY` | `AIzaSyBHztYA2cs7XtsOsu1gFWOKzBeT6R2gRG4` |
| `MAILER_DSN` | `smtp://your-gmail-address%40gmail.com:your-app-password@smtp.gmail.com:587?encryption=tls` |
| `B2B_NOTIFICATIONS_FROM` | `talelbengharbia213@gmail.com` |
| `DATABASE_URL` | `postgresql://postgres:0000@127.0.0.1:5432/productRadar?serverVersion=18&charset=utf8` |

---

## 26. Complete API Route Reference

### 26.1 Master Route Table

| # | Route | Methods | Auth Level | Cache TTL | Port Fallback | Special |
|---|-------|---------|------------|-----------|---------------|---------|
| 1 | `admin/auth/login` | POST | None | No | No | Rate limit (10/15min) |
| 2 | `admin/auth/me` | GET | Admin cookie | No | No | |
| 3 | `admin/auth/logout` | POST | None | No | No | Clears cookie |
| 4 | `admin/users` | GET | Admin session | 30s | No | |
| 5 | `admin/users/[...path]` | GET, PATCH | Admin session | 30s (GET) | **Yes** | |
| 6 | `admin/admins` | GET, POST | **Super admin** | 30s (GET) | No | |
| 7 | `admin/admins/[id]` | DELETE | **Super admin** | No | No | |
| 8 | `admin/admins/[id]/role` | PATCH | **Super admin** | No | No | |
| 9 | `admin/admins/[id]/[action]` | POST | **Super admin** | No | No | Whitelist: suspend/unsuspend/ban/unban |
| 10 | `admin/reviews` | GET | Admin session | 30s | No | |
| 11 | `admin/reviews/[id]/auto-moderate` | GET | Admin session | No | No | No cache |
| 12 | `admin/reviews/[...path]` | GET, PATCH | Admin session | 30s (GET) | No | |
| 13 | `admin/reviews/batch-status` | PATCH | Admin session | No | No | |
| 14 | `admin/reviews/analytics` | GET | Admin session | 30s | No | |
| 15 | `admin/reviews/export` | GET | Admin session | No | No | CSV binary stream |
| 16 | `admin/sellers` | POST | Admin session | No | No | |
| 17 | `admin/sellers/[id]` | PUT, DELETE | Admin session | No | No | ID validated as number |
| 18 | `admin/scraping-logs` | GET | Admin session | 30s | No | |
| 19 | `admin/scraping-logs/[...path]` | GET | Admin session | 30s | No | |
| 20 | `admin/scraping-logs/webhook` | POST | Admin session | No | No | HMAC-SHA256 signed |
| 21 | `admin/scraping-logs/export` | GET | Admin session | No | No | CSV binary stream |
| 22 | `admin/scraping-logs/source/[name]/health` | GET | Admin session | 30s | No | |
| 23 | `admin/export/[dataset]` | GET | Cookie check | 3600s | No | JSON or CSV |
| 24 | `admin/activity-log` | GET | Admin session | Default | No | |
| 25 | `admin/check-image` | POST | **None** | No | No | Batch HEAD, max 30 |
| 26 | `admin/system-health` | GET | **Super admin** | No | No | No cache |
| 27 | `admin/subscriptions` | GET, POST | Admin session | 30s (GET) | No | |
| 28 | `admin/subscriptions/[...path]` | GET, POST | Admin session | 30s (GET) | No | |
| 29 | `admin/quality/products/merge` | POST | **Super admin** | No | No | |
| 30 | `admin/quality/product-listings/[id]/split` | POST | **Super admin** | No | No | |
| 31 | `admin/scraping/manual/default-link` | GET | Admin session | 30s | No | |
| 32 | `admin/scraping/manual/trigger` | POST | Admin session | No | No | |
| 33 | `admin/b2b-workflows/[...path]` | GET, POST, PATCH | Admin session | 30s (GET) | No | Prefix stripped |
| 34 | `b2c/auth/me` | GET | Optional | No | No | Returns null if unauthed |
| 35 | `b2c/auth/logout` | POST | None | No | No | Deletes cookie |
| 36 | `b2c/auth/google` | POST | None | No | No | Firebase verify |
| 37 | `b2c/profile` | GET, PUT | B2C session | 300s (GET) | No | |
| 38 | `b2c/products/search` | GET | None | No | No | Min 2 chars, max 20 results |
| 39 | `b2c/alerts` | GET, POST | B2C session | 60s (GET) | No | |
| 40 | `b2c/alerts/[id]` | PUT, DELETE | B2C session | No | No | ID validated |
| 41 | `b2c/favorites` | GET, POST | B2C session | 60s (GET) | No | |
| 42 | `b2c/favorites/[id]` | DELETE | B2C session | No | No | |
| 43 | `b2c/reviews` | GET, POST | GET: None, POST: B2C | No | No | |
| 44 | `b2c/banners` | GET | None | No | No | Maps name→company_name |
| 45 | `b2c/sponsored-products` | GET | None | No | No | |
| 46 | `b2c/subscription` | GET, PATCH | B2C session | 300s (GET) | No | |
| 47 | `b2c/notifications` | GET | B2C session | 60s | No | |
| 48 | `b2c/notifications/[id]/read` | PUT | B2C session | No | No | |
| 49 | `b2c/contact` | POST | None | No | No | Sends via Mailpit |
| 50 | `b2c/payments/checkout` | POST | B2C session | No | No | Stripe checkout |
| 51 | `b2c/payments/confirm` | POST | B2C session | No | No | Stripe confirm |
| 52 | `b2b/partner-request` | POST | None | No | **Yes** | |
| 53 | `b2b/workspace` | GET, POST, PUT, DELETE | B2C session | No | No | HMAC X-B2B-Auth |
| 54 | `b2b/workspace/upload-banner` | POST | B2C session | No | No | FormData |
| 55 | `b2b/admin/[...path]` | All 5 | Admin session | No | **Yes** | Full proxy |
| 56 | `b2b/sponsored/products` | GET | X-Firebase-Uid | No | No | |
| 57 | `b2b/sponsored/all-eligible` | GET | X-Firebase-Uid | No | No | |
| 58 | `products` | GET, POST | GET: None, POST: Super | 600s (GET) | No | Cache invalidation |
| 59 | `products/[id]` | GET, PUT, DELETE | GET: None, PUT/DEL: Super | 60s (GET) | No | Cache invalidation |
| 60 | `product-listings` | GET, POST | GET: None, POST: Super | 600s (GET) | No | Cache invalidation |
| 61 | `product-listings/[id]` | PATCH, PUT, DELETE | **Super admin** | No | No | Routes to /active or /availability |
| 62 | `categories` | GET, POST | GET: None, POST: Super | 300s (GET) | No | Cache invalidation |
| 63 | `categories/[id]` | PUT | **Super admin** | No | No | Cache invalidation |
| 64 | `sellers` | GET | None | 300s | No | |
| 65 | `brands` | GET | None | ISR 300s | No | Returns [] on error |
| 66 | `price-history` | GET | B2C/Admin/Header | No | No | 3-tier auth |
| 67 | `mailpit/unread` | GET | None | No | No | Returns count |
| 68 | `mailpit/redirect` | GET | None | No | No | 302 redirect |

**Total: 68 route files, 69 endpoints across 11 route groups.**

### 26.2 Cross-Cutting API Patterns

| Pattern | Routes | Description |
|---------|--------|-------------|
| **Port fallback** | `admin/users/[...path]`, `b2b/partner-request`, `b2b/admin/[...path]` | Tries port 8000 then 8001 (or vice versa) |
| **Webhook HMAC** | `admin/scraping-logs/webhook` | `X-Webhook-Signature: sha256={hmac}` |
| **B2B HMAC** | `b2b/workspace`, `b2b/workspace/upload-banner` | `X-B2B-Auth: hmac-sha256(secret, uid)` |
| **Rate limiting** | `admin/auth/login` | In-memory, 10 attempts / 15 min per IP |
| **Cache invalidation** | `products`, `product-listings`, `categories` | `invalidateCache("pattern:*")` on mutations |
| **Stale-while-revalidate** | All `cachedFetch` routes | Serves stale data while refreshing |
| **CSV export** | `admin/reviews/export`, `admin/scraping-logs/export`, `admin/export/[dataset]` | `ArrayBuffer` with `Content-Disposition` |
| **Firebase verify** | `b2c/auth/google` | Direct call to Google Identity Toolkit API |
| **Mailpit integration** | `b2c/contact`, `mailpit/unread`, `mailpit/redirect` | Send/read/redirect emails |
| **Origin validation** | `admin/auth/login`, `b2c/auth/google` | `Origin` header vs `Host` header |

---

## 27. Auth Flow Diagrams

### 27.1 Admin Login Flow

```
Browser → POST /api/admin/auth/login {email, password}
  → Rate limit check (in-memory Map, 10/15min per IP)
  → Origin header validation (if STRICT_ORIGIN_CHECK)
  → POST BACKEND_URL/admin/api/login
  → Backend: verify password (argon2id hash)
  → Frontend: create HMAC-SHA256 token {id, email, role, exp}
  → Set httpOnly cookie: admin_session = base64(payload).base64(sig)
  → Return {success, admin: {id, email, role}}
```

### 27.2 B2C Google Login Flow

```
Browser → Firebase Google OAuth → idToken
  → POST /api/b2c/auth/google {idToken}
  → POST identitytoolkit.googleapis.com/v1/accounts:lookup?key={FIREBASE_API_KEY}
  → Extract firebaseUid, email, fullName
  → POST BACKEND_URL/api/b2c/auth/firebase {firebaseUid, email, fullName}
  → Backend: create/get user by firebase_uid
  → Frontend: create HMAC-SHA256 token {id, email, firebase_uid, type}
  → Set httpOnly cookie: b2c_session
  → Return {success, customer: {...}}
```

### 27.3 B2B Workspace Request Flow

```
Browser → GET /api/b2b/workspace?endpoint=listings&page=1
  → Read b2c_session cookie → verify HMAC
  → Extract firebase_uid from session
  → Sign: X-B2B-Auth = HMAC-SHA256(B2B_AUTH_SECRET, firebase_uid)
  → GET BACKEND_URL/api/b2b/workspace/{firebase_uid}/listings?page=1
  → Backend: B2BAuthSubscriber verifies X-B2B-Auth or Firebase token
  → Return proxied response
```

### 27.4 Backend Admin Request Flow

```
Next.js API route → Read admin_session cookie → verify HMAC
  → Build headers: X-Admin-Api-Key, X-Admin-Role, X-Admin-Id
  → GET/POST/PATCH/DELETE BACKEND_URL/admin/api/{endpoint}
  → Backend: AdminApiGuard checks X-Admin-Api-Key against ADMIN_API_KEY
  → Backend: checks admin status (not suspended/banned)
  → Return proxied response
```

---

## 28. Constants & Configuration Values

### 28.1 Admin Sidebar Constants (`utils/admin/constants.ts`)

- `BACKEND_INTERNAL_URL` — Docker internal URL
- `NEXT_PUBLIC_BACKEND_URL` — Public backend URL
- `BACKEND_URL` — Resolved URL (internal > public > default)
- `SIDEBAR_CONSTANTS` — Sub-admin sidebar items
- `SUPER_ADMIN_SIDEBAR_CONSTANTS` — Super admin sidebar items (includes extra sections)

### 28.2 B2B Plan Limits (`utils/b2b/limits.ts`)

```typescript
getMonthlyLimit(plan, feature) // Returns monthly limit for plan+feature
getCurrentUsage(ownerId, feature) // Returns current usage count
```

**Tiers:** Bronze, Silver, Gold

### 28.3 Spec Key Mapping (`utils/specs.ts`)

Normalizes French/English spec keys to canonical names:

| Canonical | French Aliases | English Aliases |
|-----------|---------------|-----------------|
| `ram` | `mémoire vive`, `ram`, `mémoire` | `ram`, `memory` |
| `storage` | `stockage`, `espace de stockage`, `capacité` | `storage`, `capacity` |
| `screen` | `écran`, `taille d'écran`, `diagonale` | `screen`, `display`, `size` |
| `cpu` | `processeur`, `cpu`, `chipset` | `processor`, `cpu`, `chipset` |
| `gpu` | `carte graphique`, `gpu` | `gpu`, `graphics` |
| `battery` | `batterie`, `autonomie` | `battery` |
| `os` | `système d'exploitation`, `os` | `os`, `operating system` |
| `camera` | `appareil photo`, `caméra` | `camera` |
| `weight` | `poids` | `weight` |
| `colors` | `couleurs` | `colors` |

**Value normalization:** `GO`→`GB`, `To`→`TB`, `cm`→`inches`, `pouces`→`inches`

### 28.4 Spec Filter Groups (`utils/spec-filters.ts`)

`SPEC_FILTER_GROUPS` — Predefined filter groups for faceted search
`computeRelevantSpecGroups()` — Determines which spec groups are relevant for a given product set

### 28.5 Translation Key Categories

~417 keys per language covering:
- `nav.*` — Navigation labels
- `compare.*` — Comparison page
- `product.*` — Product cards and listings
- `listing.*` — Product listing details
- `home.*` — Homepage
- `detail.*` — Product detail page
- `trust.*` — Trust score display
- `price.*` — Price history
- `profile.*` — User profile
- `review.*` — Reviews
- `alert.*` — Alerts
- `b2b.*` — B2B dashboard
- `specs.*` — Specifications
- `admin.*` — Admin panel

### 28.6 B2B Demo Data

`lib/demo-data.ts` contains comprehensive mock data for B2B dashboard demo mode:
- User profile (Gold plan)
- 8 product listings with trust score breakdowns
- Competitor pricing, stock monitoring, share of shelf
- Price dispersion, competitor brands, stock intelligence
- Reviews sentiment, OOS trends, watchlist
- Ads requests, reports, search insights
- Comparison data, sponsored articles

---

## 29. Error Handling

### 29.1 Frontend Error Boundaries

| File | Scope |
|------|-------|
| `app/error.tsx` | Route-level error boundary (catches errors in page components) |
| `app/global-error.tsx` | Root-level error boundary (catches errors in layout) |
| `components/error-boundary.tsx` | Reusable React error boundary component |

### 29.2 API Error Responses

| Status | Meaning |
|--------|---------|
| `200` | Success |
| `201` | Created (POST success) |
| `401` | Not authenticated / session expired |
| `403` | Forbidden (wrong role / super admin required) |
| `404` | Resource not found |
| `422` | Validation error |
| `429` | Rate limit exceeded |
| `500` | Backend error |
| `502` | Backend unreachable |

### 29.3 Graceful Degradation

- **Brands route:** Returns `[]` on error (never crashes)
- **Mailpit unread:** Returns `{count: 0}` on error
- **B2C auth/me:** Returns `{customer: null}` on error (never 401)
- **Port fallback:** Tries alternative port if primary fails
- **Cache miss:** Falls back to in-memory → direct backend call

---

## 30. Developer Workflow

### 30.1 Code Quality

| Command | Tool | Purpose |
|---------|------|---------|
| `npm run lint` | ESLint | JavaScript/TypeScript linting |
| `npm run format` | Prettier | Code formatting |
| `npm run typecheck` | TypeScript | Type checking |
| `npm run build` | Next.js | Production build |

### 30.2 Backend Development

| Command | Purpose |
|---------|---------|
| `php bin/console debug:router` | List all API routes |
| `php bin/console make:migration` | Create DB migration |
| `php bin/console doctrine:migrations:migrate` | Apply migrations |
| `php bin/console cache:clear` | Clear Symfony cache |
| `php bin/console debug:container` | List all services |

### 30.3 Testing

| Script | Purpose |
|--------|---------|
| `test-admin.ps1` | Admin flow E2E tests |
| `bin/e2e_plan_switch.php` | Subscription plan switching E2E |
| `bin/module1_smoke.php` | Module 1 smoke tests |

### 30.4 Git Workflow

- Branches: `main`, feature branches
- No auto-commit (user must explicitly request)
- Lint/typecheck run before commits

### 30.5 IDE Configuration

- **Prettier:** `.prettierrc` + `.prettierignore`
- **ESLint:** `eslint.config.mjs`
- **TypeScript:** `tsconfig.json` with strict mode

---

*Document generated for ProductRadar. Last updated: July 2026.*
