# Invoices

Manage invoices in Teamleader Focus.

## Overview

The Invoices resource covers the full invoice lifecycle: drafting, booking, crediting, sending (email and Peppol), payments, and downloads.

Access via `Teamleader::invoices()`.

> **`create()` drafts an invoice** (posts to `invoices.draft`). The `draft()` helper *lists* draft invoices and is **deprecated** in favour of `listDrafts()` — don't confuse the two.

## Endpoint

`invoices`

## Capabilities

| Capability | Supported |
|---|---|
| Pagination | ✅ Supported |
| Filtering | ✅ Supported |
| Sorting | ✅ Supported (`invoice_number`, `invoice_date`) |
| Sideloading | ✅ Supported (`late_fees`) |
| Creation | ✅ Supported (draft) |
| Update | ✅ Supported |
| Deletion | ✅ Supported |

---

## Methods

### `list(array $filters = [], array $options = [])`

The `status` filter is validated against `draft`, `outstanding`, `matched` (a lone string is coerced to an array).

```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

$invoices = Teamleader::invoices()->list(['status' => ['outstanding']]);

$invoices = Teamleader::invoices()->list(
    ['department_id' => 'dept-uuid'],
    ['sort' => 'invoice_date', 'sort_order' => 'desc', 'page_size' => 50]
);
```

---

### `info(string $id, mixed $includes = null)`

```php
$invoice = Teamleader::invoices()->info('invoice-uuid');
$invoice = Teamleader::invoices()->info('invoice-uuid', 'late_fees');
```

---

### `create(array $data)`

Drafts an invoice (`invoices.draft`). Required: `invoicee` (`customer.type` + `customer.id`), `department_id`, `payment_term` (`type`), `grouped_lines`.

Notable optional fields: `currency`, `project_id`, `quotation_id`, `purchase_order_number`, `invoice_date`, `note`, `expected_payment_method`, `custom_fields`, `delivery_date`.

> **`quotation_id` (v1.2.8):** links the created invoice to a source quotation and its deal, and marks the deal as won.

```php
$invoice = Teamleader::invoices()->create([
    'department_id' => 'dept-uuid',
    'invoicee'      => ['customer' => ['type' => 'company', 'id' => 'company-uuid']],
    'payment_term'  => ['type' => 'after_invoice_date', 'days' => 30],
    'grouped_lines' => [[
        'section'    => ['title' => 'Services'],
        'line_items' => [[
            'quantity' => 5, 'description' => 'Consulting',
            'unit_price' => ['amount' => 150.0, 'tax' => 'excluding'],
            'tax_rate_id' => 'tax-rate-uuid',
        ]],
    ]],
    'quotation_id'  => 'quotation-uuid',   // links to quotation + deal, marks deal won
]);
```

---

### `update(mixed $id, array $data)` / `updateBooked(string $id, array $data)`

`update()` edits a draft; `updateBooked()` edits a booked invoice (only when enabled in Teamleader settings). Both validate `expected_payment_method` when present (see [Expected Payment Method](#expected-payment-method)).

```php
Teamleader::invoices()->update('invoice-uuid', ['note' => 'Updated note']);

Teamleader::invoices()->updateBooked('invoice-uuid', [
    'expected_payment_method' => ['method' => 'sepa_direct_debit', 'reference' => 'MND-2026-000123'],
]);
```

---

### `book(string $id, string $on)` / `copy(string $id)` / `delete(mixed $id)`

```php
Teamleader::invoices()->book('invoice-uuid', '2025-04-01');
$draft = Teamleader::invoices()->copy('invoice-uuid');
Teamleader::invoices()->delete('invoice-uuid'); // draft or last booked only
```

---

### `credit(string $id, string $creditNoteDate)` / `creditPartially(string $id, string $creditNoteDate, array $groupedLines, ?array $discounts = null)`

```php
Teamleader::invoices()->credit('invoice-uuid', '2025-04-15');
Teamleader::invoices()->creditPartially('invoice-uuid', '2025-04-15', $groupedLines);
```

---

### `download(string $id, string $format = 'pdf')`

Valid formats: `pdf`, `ubl/e-fff`, `ubl/peppol_bis_3`, `ubl/xrechnung` *(the last added in v1.2.8)*. Returns a temporary download URL.

```php
$download = Teamleader::invoices()->download('invoice-uuid', 'ubl/xrechnung');
```

---

### `send(string $id, array $content, array $recipients = [], ?array $attachments = null)`

Sends an invoice by email. `content` requires `subject` and `body` (optional `mail_template_id`). **`recipients` is optional** (v1.2.8) — when omitted, the invoice is sent to the invoicee's email. Each recipient in `to`/`cc`/`bcc` must include an `email`.

```php
Teamleader::invoices()->send('invoice-uuid', [
    'subject' => 'Your invoice',
    'body'    => 'Please find your invoice attached.',
]);
```

---

### `sendViaPeppol(string $id)`

```php
Teamleader::invoices()->sendViaPeppol('invoice-uuid');
```

---

### `registerPayment(string $id, array $payment, string $paidAt, ?string $paymentMethodId = null)` / `removePayments(string $id)`

```php
Teamleader::invoices()->registerPayment(
    'invoice-uuid',
    ['amount' => 250.00, 'currency' => 'EUR'],
    '2025-04-10',
    'payment-method-uuid'
);
Teamleader::invoices()->removePayments('invoice-uuid');
```

---

## Helper Methods

| Method | Filter applied |
|---|---|
| `listDrafts(array $filters = [], array $options = [])` | `status: ['draft']` *(replaces deprecated `draft()`)* |
| `outstanding(...)` | `status: ['outstanding']` |
| `matched(...)` | `status: ['matched']` |
| `forCustomer(string $type, string $id, ...)` | `customer` |
| `forProject(string $projectId, ...)` | `project_id` |
| `forDeal(string $dealId, ...)` | `deal_id` |
| `forDepartment(string $departmentId, ...)` | `department_id` |
| `search(string $term, ...)` | `term` |
| `updatedSince(string $datetime, ...)` | `updated_since` |

### Introspection

```php
$statuses = Teamleader::invoices()->getValidPeppolStatuses(); // possible peppol_status values
```

---

## Expected Payment Method

`expected_payment_method` is validated on `create()`, `update()` and `updateBooked()`.

**Valid `method` values:** `direct_debit`, `credit_card`, `cash`, `cheque`, `bankers_draft`, `bank_transfer`, `payment_card`, `sepa_direct_debit`.

> **When `method` is `sepa_direct_debit`, `reference` is required.**

```php
// Valid
['method' => 'sepa_direct_debit', 'reference' => 'MND-2026-000123']
['method' => 'credit_card']

// Throws InvalidArgumentException — sepa_direct_debit without reference
['method' => 'sepa_direct_debit']
```

---

## Filters

| Filter | Type | Description |
|---|---|---|
| `ids` | array | Invoice UUIDs |
| `term` | string | Invoice number, PO number, payment reference, invoicee |
| `invoice_number` | string | Full invoice number (fiscal year / number) |
| `department_id` | string | Department (company entity) |
| `deal_id` | string | Deal UUID |
| `project_id` | string | Project UUID |
| `subscription_id` | string | Subscription UUID |
| `status` | array | `draft`, `outstanding`, `matched` (validated) |
| `updated_since` | string | ISO 8601 datetime |
| `purchase_order_number` | string | PO number |
| `payment_reference` | string | Structured payment reference |
| `invoice_date_after` | string | Date (inclusive, `YYYY-MM-DD`) |
| `invoice_date_before` | string | Date (inclusive, `YYYY-MM-DD`) |
| `customer` | object | Customer `{type, id}` |

## Sorting

Fields: `invoice_number`, `invoice_date` (default order `desc`).

## Sideloading

| Include | Description |
|---|---|
| `late_fees` | Adds `totals.due_incasso_inclusive`, `totals.fixed_late_fee`, `totals.interest` |

---

## Response Notes

- `list()` / `info()` responses include `peppol_status` (nullable) — see `getValidPeppolStatuses()` for the possible values.

---

## Related Resources

- [[Credit-Notes]] — Created via `credit()` / `creditPartially()`
- [[Subscriptions]] — Can generate invoices
- [[Quotations]] — `quotation_id` source on draft
- [[Deals]] — Linked deal
- [[Filtering]] — Filter and pagination reference