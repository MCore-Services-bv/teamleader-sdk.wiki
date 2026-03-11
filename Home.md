# Teamleader Focus SDK for Laravel

A production-ready Laravel package for integrating with the [[Teamleader Focus API](https://developer.focus.teamleader.eu/)](https://developer.focus.teamleader.eu/). Built by [[MCore Services](https://mcore-services.be/)](https://mcore-services.be).

[![Latest Version](https://img.shields.io/packagist/v/mcore-services/teamleader-sdk)](https://packagist.org/packages/mcore-services/teamleader-sdk)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-blue)](https://packagist.org/packages/mcore-services/teamleader-sdk)
[![Laravel](https://img.shields.io/badge/Laravel-10%20%7C%2011%20%7C%2012-red)](https://packagist.org/packages/mcore-services/teamleader-sdk)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/MCore-Services-bv/teamleader-sdk/blob/main/LICENSE.md)

---

## What is this SDK?

This package gives your Laravel application a clean, fluent interface to the entire Teamleader Focus API — handling OAuth 2.0 authentication, rate limiting, error handling, and resource sideloading automatically so you can focus on building your integration.

```php
// A taste of what it looks like
$companies = Teamleader::companies()
    ->with('responsible_user,addresses')
    ->list(['status' => 'active'], ['page_size' => 50]);

$deal = Teamleader::deals()->create([
    'title' => 'New Enterprise Deal',
    'lead' => ['customer' => ['type' => 'company', 'id' => $companyId]],
    'estimated_value' => ['amount' => 5000, 'currency' => 'EUR'],
]);
```

---

## Requirements

| Requirement | Version |
|---|---|
| PHP | 8.2 or higher |
| Laravel | 10.x, 11.x, or 12.x |
| Guzzle | 7.0+ |
| Database | MySQL 5.7+ / PostgreSQL 10+ / SQLite 3.8+ |

---

## Installation

```bash
composer require mcore-services/teamleader-sdk
```

```bash
php artisan vendor:publish --tag=teamleader-config
```

Add your credentials to `.env`:

```env
TEAMLEADER_CLIENT_ID=your_client_id
TEAMLEADER_CLIENT_SECRET=your_client_secret
TEAMLEADER_REDIRECT_URI=${APP_URL}/teamleader/callback
```

The SDK creates its token storage table automatically on first use — no `php artisan migrate` needed.

---

## Key Features

- **OAuth 2.0** — Authorization, callback handling, and automatic token refresh
- **Rate Limiting** — Sliding window limiter (200 req/min) with automatic throttling and exponential backoff
- **Sideloading** — Load related resources in a single API call using a fluent `->with()` interface
- **Full API Coverage** — CRM, Deals, Invoicing, Projects, Expenses, Planning, Calendar, Products, Time Tracking, and more
- **Artisan Commands** — `teamleader:status`, `teamleader:health`, `teamleader:export-uuids`, and others
- **Laravel Conventions** — Facade, service provider, config file, and dependency injection all work as expected

---

## Documentation

| Page | Description |
|---|---|
| [[Usage]] | Installation, authentication, common operations, and best practices |
| [[Resources]] | How the resource architecture works, capabilities, and patterns |
| [[Filtering]] | Filtering resources by status, date, tags, relationships, and more |
| [[Sideloading]] | Loading related data efficiently in a single API call |
| [[Error-Codes]] | All HTTP error codes, exceptions, and how to handle them |

---

## Quick Examples

### List active companies with their responsible user

```php
$companies = Teamleader::companies()
    ->withResponsibleUser()
    ->list(['status' => 'active']);
```

### Find a company by email

```php
$company = Teamleader::companies()->byEmail('info@acme.com');
```

### Create an invoice

```php
$invoice = Teamleader::invoices()->create([
    'invoicee' => ['customer' => ['type' => 'company', 'id' => $companyId]],
    'payment_term_id' => config('teamleader.payment_terms.net_30'),
    'grouped_lines' => [[
        'line_items' => [[
            'quantity' => 1,
            'description' => 'Consulting',
            'unit_price' => ['amount' => 1500, 'currency' => 'EUR', 'tax' => 'excluding'],
            'tax_rate_id' => config('teamleader.tax_rates.vat_21'),
        ]]
    ]]
]);
```

### Handle errors gracefully

```php
use McoreServices\TeamleaderSDK\Exceptions\ValidationException;
use McoreServices\TeamleaderSDK\Exceptions\RateLimitExceededException;

try {
    $contact = Teamleader::contacts()->create($data);
} catch (ValidationException $e) {
    return back()->withErrors($e->getAllErrors());
} catch (RateLimitExceededException $e) {
    dispatch(new RetryJob($data))->delay($e->getRetryAfter());
}
```

---

## Available Resources

**CRM** — `companies`, `contacts`, `businessTypes`, `tags`, `addresses`

**Deals & Sales** — `deals`, `quotations`, `orders`, `dealPhases`, `dealPipelines`, `dealSources`, `lostReasons`

**Invoicing** — `invoices`, `creditnotes`, `subscriptions`, `paymentMethods`, `paymentTerms`, `taxRates`, `withholdingTaxRates`, `commercialDiscounts`

**Expenses** — `expenses`, `incomingInvoices`, `incomingCreditnotes`, `receipts`, `bookkeepingSubmissions`

**Projects** — `projects`, `projectLines`, `tasks`, `materials`

**Planning** — `reservations`, `userAvailability`, `plannableItems`

**Calendar** — `meetings`, `calls`, `callOutcomes`, `calendarEvents`, `activityTypes`

**Products** — `products`, `productCategories`, `priceLists`, `unitsOfMeasure`

**Time Tracking** — `timeTracking`, `timers`, `workTypes`

**General** — `users`, `departments`, `teams`, `customFields`, `notes`, `files`, `webhooks`, `currencies`

---

## Support

- **Email**: [[help@mcore-services.be](mailto:help@mcore-services.be)](mailto:help@mcore-services.be)
- **Issues**: [[GitHub Issues](https://github.com/MCore-Services-bv/teamleader-sdk/issues)](https://github.com/MCore-Services-bv/teamleader-sdk/issues)
- **Discussions**: [[GitHub Discussions](https://github.com/MCore-Services-bv/teamleader-sdk/discussions)](https://github.com/MCore-Services-bv/teamleader-sdk/discussions)
- **Changelog**: [[CHANGELOG.md](https://github.com/MCore-Services-bv/teamleader-sdk/blob/main/CHANGELOG.md)](https://github.com/MCore-Services-bv/teamleader-sdk/blob/main/CHANGELOG.md)
- **Teamleader API Docs**: [[developer.focus.teamleader.eu](https://developer.focus.teamleader.eu/)](https://developer.focus.teamleader.eu/)

---

*Current version: **v1.2.0** — Made with ❤️ by [[MCore Services](https://mcore-services.be/)](https://mcore-services.be)*