# Teamleader Focus SDK

Laravel SDK for the [Teamleader Focus API](https://developer.teamleader.eu).

[![Latest Version](https://img.shields.io/packagist/v/mcore-services/teamleader-sdk)](https://packagist.org/packages/mcore-services/teamleader-sdk)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-blue)](https://packagist.org/packages/mcore-services/teamleader-sdk)
[![Laravel](https://img.shields.io/badge/Laravel-10%20%7C%2011%20%7C%2012-red)](https://packagist.org/packages/mcore-services/teamleader-sdk)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/MCore-Services-bv/teamleader-sdk/blob/main/LICENSE.md)

---

## Getting Started

|Guide|Notes|
|---|---|
| [[Installation & Configuration]] | Composer install, `.env` setup, OAuth flow |
| [[Usage]] | Common patterns, filtering, pagination, error handling |
| [[Token Storage & Security]] | How tokens are stored, refreshed, and how to harden for production |

---

## Resources

### General

| Resource | SDK key | Notes |
|---|---|---|
| [[Closing Days]] | `closingDays` | |
| [[Day Off Types]] | `dayOffTypes` | |
| [[Days Off]] | `daysOff` | |
| [[Departments]] | `departments` | |
| [[Custom Fields]] | `customFields` | Endpoint `customFieldDefinitions` |
| [[Document-Templates]] | `documentTemplates` | Requires `department_id` + `document_type` |
| [[Teams]] | `teams` | |
| [[Users]] | `users` | |
| [[Work Types]] | `workTypes` | |

### CRM

| Resource | SDK key | Notes |
|---|---|---|
| [[Addresses]] | `addresses` | |
| [[Business Types]] | `businessTypes` | |
| [[Companies]] | `companies` | |
| [[Contacts]] | `contacts` | |
| [[Tags]] | `tags` | |

### Deals

| Resource | SDK key | Notes |
|---|---|---|
| [[Deal Phases]] | `dealPhases` | |
| [[Deal Pipelines]] | `dealPipelines` | |
| [[Deal Sources]] | `dealSources` | |
| [[Deals]] | `deals` | |
| [[Lost Reasons]] | `lostReasons` | |
| [[Orders]] | `orders` | |
| [[Quotations]] | `quotations` | |

### Calendar

| Resource | SDK key | Notes |
|---|---|---|
| [[Activity Types]] | `activityTypes` | |
| [[Call Outcomes]] | `callOutcomes` | |
| [[Calls]] | `calls` | |
| [[Calendar Events]] | `calenderEvents` | Note: typo in SDK key — one 'a' |
| [[Meetings]] | `meetings` | |

### Invoicing

| Resource | SDK key | Notes |
|---|---|---|
| [[Bookkeeping Submissions]] | `bookkeepingSubmissions` | |
| [[Commercial Discounts]] | `commercialDiscounts` | No `id` on response objects |
| [[Credit Notes]] | `creditNotes` | |
| [[Incoming Credit-Notes]] | `incomingCreditNotes` | `create()` posts to `.add` |
| [[Incoming Invoices]] | `incomingInvoices` | `create()` posts to `.add` |
| [[Invoices]] | `invoices` | |
| [[Payment Methods]] | `payment_methods` | Note: underscore SDK key |
| [[Payment Terms]] | `payment_terms` | Note: underscore SDK key |
| [[Receipts]] | `receipts` | `create()` posts to `.add` |
| [[Subscriptions]] | `subscriptions` | |
| [[Tax Rates]] | `taxRates` | |
| [[Withholding Tax Rates]] | `withholdingTaxRates` | |

### Expenses

| Resource | SDK key | Notes |
|---|---|---|
| [[Expenses]] | `expenses` | Read-only aggregate view |

### Products

| Resource | SDK key | Notes |
|---|---|---|
| [[Price Lists]] | `priceLists` | |
| [[Product Categories]] | `productCategories` | |
| [[Products]] | `products` | `create()` posts to `.add` |
| [[Units of Measure]] | `unitsOfMeasure` | All helpers are client-side |

### Projects (v2)

Requires `Teamleader::accounts()->isUsingProjectsV2()` to return `true`.

| Resource | SDK key | Notes |
|---|---|---|
| [[External Parties]] | `external_parties` | Note: underscore SDK key |
| [[Groups]] | `groups` | `update()` billing_method uses `{value, update_strategy}` |
| [[Materials]] | `materials` | No `delete()`; `create()` returns HTTP 201 |
| [[Project Lines]] | `projectLines` | `list()` throws without `project_id` |
| [[Project Tasks]] | `projectTasks` | `work_type_rate` requires `work_type_id` |
| [[Projects]] | `projects` | Endpoint `projects-v2/projects` |

### Legacy Projects

For accounts that have **not** yet migrated to Projects v2.

| Resource | SDK key | Notes |
|---|---|---|
| [[Legacy Milestones]] | `legacyMilestones` | |
| [[Legacy Projects]] | `legacyProjects` | `forCustomer()` is `(id, type)` — id first |

### Planning

| Resource | SDK key | Notes |
|---|---|---|
| [[Plannable Items]] | `plannable_items` | Read-only; use `infoBySource()` when task UUID known |
| [[Reservations]] | `reservations` | Duration unit must be `minutes` |
| [[User Availability]] | `user_availability` | `list()` throws; use `daily()` / `total()` |

### Files

| Resource | SDK key | Notes |
|---|---|---|
| [[Files]] | `files` | `upload()` / `download()` return URLs — you transfer the file |

### Tasks

| Resource | SDK key | Notes |
|---|---|---|
| [[Tasks]] | `tasks` | Standalone tasks — not the same as Project Tasks |

### Templates

| Resource | SDK key | Notes |
|---|---|---|
| [[Mail Templates]] | `mailTemplates` | `list()` throws without `type` |

### Tickets

| Resource | SDK key | Notes |
|---|---|---|
| [[Ticket Status]] | `ticketStatus` | Read-only; all helpers client-side |
| [[Tickets]] | `tickets` | Assignee type must be `user` (not team) |

### Time Tracking

| Resource | SDK key | Notes |
|---|---|---|
| [[Time Tracking]] | `timeTracking` | `create()` posts to `.add`; three recording variants |
| [[Timers]] | `timers` | `stop()` creates a time tracking entry |

### Other

| Resource | SDK key | Notes |
|---|---|---|
| [[Accounts]] | `accounts` | `list()` throws; use `projectsV2Status()` |
| [[Cloud Platforms]] | `cloudPlatforms` | Valid types: `invoice`, `quotation`, `ticket` |
| [[Migrate]] | `migrate` | `list()` throws; three translation methods |
| [[Webhooks]] | `webhooks` | URL must be HTTPS; payload at `subject.id` |

---

## Recurring Gotchas

A few SDK behaviours that appear across many resources and are worth knowing before you start:

- **`status` filters are arrays** — pass `['open']` not `'open'`
- **`update()` injects `id` into the body** — you don't need to include it in `$data`
- **Sideloading parameter is `includes` (plural)** — not `include`
- **`array_filter()` without flags strips `null`** — use explicit null-preservation if clearing fields (fixed in v1.2.6)
- **429 always throws `RateLimitExceededException`** — catch it before the generic `TeamleaderException`
- **Rate limiter state must be Redis-backed** — file cache does not coordinate across Horizon workers

---

## SDK Version History

See [CHANGELOG](https://github.com/mcore-services/teamleader-sdk/blob/main/CHANGELOG.md) for the full history.

| Version | Highlights |
|---|---|
| v1.2.6 | Fixed `array_filter()` null-stripping bug (field clears now work correctly) |
| v1.2.5 | Fixed `strict_types` `TypeError` on rate limit reset time |
| v1.2.4 | Redis-backed rate limiter; 429 always throws regardless of config |
| v1.2.3 | Fixed `includes` (plural) sideloading parameter |
| v1.1.5 | Fixed token storage schema mismatch; removed migration requirement |