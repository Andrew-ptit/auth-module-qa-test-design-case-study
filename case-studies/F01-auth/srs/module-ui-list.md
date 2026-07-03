# Danh sách Module có UI trên Web

> Cập nhật: 2026-05-10 | Trích xuất từ `find ... -name "page.tsx"`

---

## Modules có UI (Backend Admin Panel)

### Nhóm CRM & Sales

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 1 | **customers** | @open-mercato/core | People, Companies, Deals, Pipeline, Config |
| 2 | **sales** | @open-mercato/core | Orders, Quotes, Channels, Offers, Documents, Config |
| 3 | **catalog** | @open-mercato/core | Products, Categories, Config |
| 4 | **currencies** | @open-mercato/core | Currencies, Exchange Rates, Config |

### Nhóm Hệ thống & Cấu hình

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 5 | **auth** | @open-mercato/core | Users, Roles, Profile, Settings |
| 6 | **configs** | @open-mercato/core | System Status, Cache |
| 7 | **entities** | @open-mercato/core | Custom Entities, Records, Encryption |
| 8 | **dictionaries** | @open-mercato/core | Config dictionaries |
| 9 | **feature_toggles** | @open-mercato/core | Global toggles, Overrides |
| 10 | **translations** | @open-mercato/core | Config translations |
| 11 | **api_keys** | @open-mercato/core | API Keys |
| 12 | **api_docs** | @open-mercato/core | API docs (frontend public) |

### Nhóm Operations

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 13 | **directory** | @open-mercato/core | Tenants, Organizations |
| 14 | **audit_logs** | @open-mercato/core | Audit logs |
| 15 | **query_index** | @open-mercato/core | Query indexes |
| 16 | **attachments** | @open-mercato/core | Storage, Config |
| 17 | **notifications** | @open-mercato/core | Config notifications |
| 18 | **business_rules** | @open-mercato/core | Rules, Sets, Logs |
| 19 | **integrations** | @open-mercato/core | Integration marketplace, Bundles |
| 20 | **data_sync** | @open-mercato/core | Data sync runs |
| 21 | **payment_gateways** | @open-mercato/core | Payment gateways |

### Nhóm Workflow & AI

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 22 | **workflows** | @open-mercato/core | Definitions, Instances, Tasks, Events, Visual Editor |
| 23 | **ai_assistant** | @open-mercato/ai-assistant | Config AI assistant |

### Nhóm Staff & Resources

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 24 | **staff** | @open-mercato/core | Team Members, Teams, Roles, Leave Requests, Availability |
| 25 | **resources** | @open-mercato/core | Resources, Resource Types |
| 26 | **planner** | @open-mercato/core | Availability Rulesets |

### Nhóm Messaging & Inbox

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 27 | **messages** | @open-mercato/core | Compose, View (+ frontend public view) |
| 28 | **inbox_ops** | @open-mercato/core | Inbox, Proposals, Log, Settings |

### Nhóm Search & Scheduler

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 29 | **search** | @open-mercato/search | Config search |
| 30 | **scheduler** | @open-mercato/scheduler | Scheduled Jobs |

### Nhóm Customer Portal (Frontend Public)

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 31 | **portal** | @open-mercato/core | Login, Signup, Dashboard, Profile |
| 32 | **customer_accounts** | @open-mercato/core | Customer accounts, Roles |

### Enterprise Only

| # | Module | Package | Màn hình chính |
|---|--------|---------|----------------|
| 33 | **sso** | @open-mercato/enterprise | SSO Config |
| 34 | **record_locks** | @open-mercato/enterprise | Settings |

---

## Modules KHÔNG có UI riêng (Infrastructure / API only)

| Module | Package | Lý do |
|--------|---------|-------|
| events | @open-mercato/events | Event bus — không có màn hình |
| cache | @open-mercato/cache | Package nội bộ |
| queue | @open-mercato/queue | Package nội bộ |
| onboarding | @open-mercato/onboarding | Wizard nhúng vào app, không có page riêng |
| content | @open-mercato/content | Static pages (privacy, terms) — không phải admin UI |
| perspectives | @open-mercato/core | Widget/injection — không có page riêng |
| progress | @open-mercato/core | Progress tracking nội bộ |
| shipping_carriers | @open-mercato/core | Chưa có UI riêng |
| gateway_stripe | @open-mercato/gateway-stripe | Provider — UI nằm trong integrations |
| sync_akeneo | @open-mercato/sync-akeneo | Provider — UI nằm trong integrations |
| example | @app | Template demo, không phải feature thật |
