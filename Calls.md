# Calls

Manage call activities in Teamleader Focus Calendar.

## Overview

The Calls resource provides management of call activities in your Teamleader account. Calls represent phone conversations with clients, prospects, or other contacts, and can be linked to companies and tracked with outcomes.

## Navigation

- [Endpoint](#endpoint)
- [Capabilities](#capabilities)
- [Available Methods](#available-methods)
    - [list()](#list)
    - [info()](#info)
    - [create()](#create)
    - [update()](#update)
    - [complete()](#complete)
- [Helper Methods](#helper-methods)
- [Filtering](#filtering)
- [Response Structure](#response-structure)
- [Usage Examples](#usage-examples)
- [Common Use Cases](#common-use-cases)
- [Best Practices](#best-practices)
- [Error Handling](#error-handling)
- [Related Resources](#related-resources)

## Endpoint

`calls`

## Capabilities

- **Pagination**: ✅ Supported
- **Filtering**: ✅ Supported
- **Sorting**: ❌ Not Supported
- **Sideloading**: ❌ Not Supported
- **Creation**: ✅ Supported
- **Update**: ✅ Supported
- **Deletion**: ❌ Not Supported

## Available Methods

### `list()`

Get a list of calls with optional filtering and pagination.

**Parameters:**
- `filters` (array): Optional filters to apply
- `options` (array): Additional options for pagination

**Example:**
```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

// Get all calls
$calls = Teamleader::calls()->list();

// Get calls with filters
$calls = Teamleader::calls()->list([
    'scheduled_after'  => '2025-02-01',
    'scheduled_before' => '2025-02-28'
]);

// With pagination
$calls = Teamleader::calls()->list([], [
    'page_size'   => 50,
    'page_number' => 2
]);
```

### `info()`

Get detailed information about a specific call.

**Parameters:**
- `id` (string): The call UUID

**Example:**
```php
$call = Teamleader::calls()->info('call-uuid');
```

### `create()`

Create a new call record.

**Required fields:**
- `participant` (object): The participant in the call
    - `customer` (object): Related customer entity
        - `type` (string): `'company'`
        - `id` (string): Company UUID
- `due_at` (string): Scheduled datetime in ISO 8601 format
- `assignee` (object): The user responsible for the call
    - `type` (string): `'user'`
    - `id` (string): User UUID

**Optional fields:**
- `description` (string): Call description/notes
- `call_outcome_id` (string): Call outcome UUID (for completed calls)

**Example:**
```php
$call = Teamleader::calls()->create([
    'participant' => [
        'customer' => [
            'type' => 'company',
            'id'   => 'company-uuid'
        ]
    ],
    'due_at'  => '2025-02-20T14:00:00+00:00',
    'assignee' => [
        'type' => 'user',
        'id'   => 'user-uuid'
    ],
    'description' => 'Follow-up on proposal — discuss pricing and timeline'
]);
```

### `update()`

Update an existing call.

**Parameters:**
- `id` (string): The call UUID
- `data` (array): Fields to update (all optional except id)

**Example:**
```php
$call = Teamleader::calls()->update('call-uuid', [
    'description'     => 'Updated notes',
    'call_outcome_id' => 'outcome-uuid'
]);
```

### `complete()`

Mark a call as complete, optionally recording an outcome.

**Parameters:**
- `id` (string): The call UUID
- `outcomeId` (string|null): Optional call outcome UUID
- `outcomeSummary` (string|null): Optional summary of the call outcome

**Example:**
```php
// Mark as complete
Teamleader::calls()->complete('call-uuid');

// Mark as complete with outcome
Teamleader::calls()->complete(
    'call-uuid',
    'outcome-uuid',
    'Client confirmed interest — sending proposal next week'
);
```

## Helper Methods

The Calls resource provides convenient helper methods for common operations:

### `forCompany()`

Get calls for a specific company.

```php
$calls = Teamleader::calls()->forCompany('company-uuid');

// With additional filters
$calls = Teamleader::calls()->forCompany('company-uuid', [
    'filters' => [
        'scheduled_after'  => '2025-02-01',
        'scheduled_before' => '2025-02-28'
    ]
]);
```

### `betweenDates()`

Get calls scheduled within a specific date range.

```php
$calls = Teamleader::calls()->betweenDates(
    '2025-02-01',
    '2025-02-28'
);
```

### `upcoming()`

Get calls scheduled after today.

```php
$upcomingCalls = Teamleader::calls()->upcoming();
```

### `overdue()`

Get calls scheduled before today (not yet completed).

```php
$overdueCalls = Teamleader::calls()->overdue();
```

### `today()`

Get calls scheduled for today.

```php
$todayCalls = Teamleader::calls()->today();
```

### `thisWeek()`

Get calls scheduled for the current week.

```php
$weekCalls = Teamleader::calls()->thisWeek();
```

### `withOutcome()`

Get calls with a specific outcome.

```php
$successfulCalls = Teamleader::calls()->withOutcome('outcome-uuid');
```

### `schedule()`

Schedule a new call (alias for `create()`).

```php
$call = Teamleader::calls()->schedule([
    'participant' => [
        'customer' => ['type' => 'company', 'id' => 'company-uuid']
    ],
    'due_at'   => '2025-02-20T14:00:00+00:00',
    'assignee' => ['type' => 'user', 'id' => 'user-uuid']
]);
```

### `reschedule()`

Update only the `due_at` field of an existing call.

```php
Teamleader::calls()->reschedule('call-uuid', '2025-02-25T10:00:00+00:00');
```

## Filtering

Available filters:

- `scheduled_after` (string): Filter calls occurring on or after a date (`YYYY-MM-DD`)
- `scheduled_before` (string): Filter calls occurring on or before a date (`YYYY-MM-DD`)
- `relates_to` (object): Filter by related entity
    - `type` (string): `'company'`
    - `id` (string): Company UUID
- `call_outcome_id` (string): Filter completed calls by outcome UUID

**Filter Examples:**
```php
// Filter by date range
$calls = Teamleader::calls()->list([
    'scheduled_after'  => '2025-02-01',
    'scheduled_before' => '2025-02-28'
]);

// Filter by company
$calls = Teamleader::calls()->list([
    'relates_to' => [
        'type' => 'company',
        'id'   => 'company-uuid'
    ]
]);

// Filter by outcome
$calls = Teamleader::calls()->list([
    'call_outcome_id' => 'outcome-uuid'
]);
```

## Response Structure

### Call Object

```php
[
    'id'          => 'call-uuid',
    'description' => 'Follow-up on proposal',
    'due_at'      => '2025-02-20T14:00:00+00:00',
    'completed'   => false,
    'participant' => [
        'customer' => [
            'type' => 'company',
            'id'   => 'company-uuid'
        ]
    ],
    'assignee' => [
        'type' => 'user',
        'id'   => 'user-uuid'
    ],
    'call_outcome' => null // or ['id' => 'outcome-uuid', 'name' => 'Successful']
]
```

## Usage Examples

### Schedule a Call

```php
$call = Teamleader::calls()->create([
    'participant' => [
        'customer' => [
            'type' => 'company',
            'id'   => 'company-uuid'
        ]
    ],
    'due_at'      => '2025-02-20T14:00:00+00:00',
    'assignee'    => [
        'type' => 'user',
        'id'   => 'user-uuid'
    ],
    'description' => 'Initial sales discussion'
]);

echo "Call created: {$call['data']['id']}";
```

### Get Overdue Calls for Follow-Up

```php
$overdue = Teamleader::calls()->overdue();

foreach ($overdue['data'] as $call) {
    echo "Overdue: {$call['description']} — due {$call['due_at']}\n";
}
```

### Complete a Call with Outcome

```php
// Find the successful outcome
$outcome = Teamleader::callOutcomes()->findByName('Successful');

// Mark call as complete
Teamleader::calls()->complete(
    'call-uuid',
    $outcome['id'],
    'Client confirmed. Sending contract tomorrow.'
);
```

### Weekly Call Summary

```php
$weekCalls = Teamleader::calls()->thisWeek();

$total     = count($weekCalls['data']);
$completed = count(array_filter($weekCalls['data'], fn($c) => $c['completed']));

echo "This week: {$total} calls, {$completed} completed";
```

### Call Management Service

```php
class CallManager
{
    public function scheduleFollowUp($companyId, $userId, $notes, $dueAt)
    {
        return Teamleader::calls()->create([
            'participant' => [
                'customer' => ['type' => 'company', 'id' => $companyId]
            ],
            'due_at'      => $dueAt,
            'assignee'    => ['type' => 'user', 'id' => $userId],
            'description' => $notes
        ]);
    }

    public function getCompanyCallHistory($companyId)
    {
        return Teamleader::calls()->forCompany($companyId);
    }

    public function getDailyDigest($userId)
    {
        return [
            'today'    => Teamleader::calls()->today(),
            'overdue'  => Teamleader::calls()->overdue(),
            'upcoming' => Teamleader::calls()->upcoming(),
        ];
    }
}
```

## Common Use Cases

### Call Reminder System

```php
class CallReminderSystem
{
    public function getOverdueCalls()
    {
        return Teamleader::calls()->overdue()['data'];
    }

    public function getTodaysCalls()
    {
        return Teamleader::calls()->today()['data'];
    }

    public function getUpcomingThisWeek()
    {
        return Teamleader::calls()->thisWeek()['data'];
    }
}
```

## Best Practices

### 1. Always Link Calls to a Company

Calls require a participant with a customer reference:

```php
$call = Teamleader::calls()->create([
    'participant' => [
        'customer' => [
            'type' => 'company',
            'id'   => 'company-uuid' // Required
        ]
    ],
    'due_at'  => now()->addDays(2)->toIso8601String(),
    'assignee' => ['type' => 'user', 'id' => 'user-uuid']
]);
```

### 2. Use ISO 8601 Format for due_at

```php
// Good
'due_at' => '2025-02-20T14:00:00+00:00'

// Using Carbon
'due_at' => now()->addDays(2)->toIso8601String()
```

### 3. Record Call Outcomes

After a call completes, log the outcome using `complete()`:

```php
Teamleader::calls()->complete(
    'call-uuid',
    'outcome-uuid',
    'Summary of what was discussed'
);
```

### 4. Use Helper Methods for Common Queries

```php
// Prefer
$calls = Teamleader::calls()->forCompany('company-uuid');
$calls = Teamleader::calls()->betweenDates($start, $end);
$calls = Teamleader::calls()->overdue();

// Over raw list()
$calls = Teamleader::calls()->list([
    'relates_to' => ['type' => 'company', 'id' => 'company-uuid']
]);
```

### 5. Monitor Overdue Calls

```php
$overdue = Teamleader::calls()->overdue();

if (count($overdue['data']) > 0) {
    // Notify team or trigger reminders
}
```

## Error Handling

```php
try {
    $call = Teamleader::calls()->create([
        'participant' => [
            'customer' => ['type' => 'company', 'id' => 'company-uuid']
        ],
        'due_at'  => '2025-02-20T14:00:00+00:00',
        'assignee' => ['type' => 'user', 'id' => 'user-uuid']
    ]);
} catch (\InvalidArgumentException $e) {
    // Missing required field: participant, due_at, or assignee
    Log::error('Validation error: ' . $e->getMessage());
} catch (\Exception $e) {
    Log::error('API error: ' . $e->getMessage());
}
```

**Missing Required Field:**
```php
// This will throw InvalidArgumentException — due_at is required
$call = Teamleader::calls()->create([
    'participant' => ['customer' => ['type' => 'company', 'id' => 'uuid']],
    'assignee'    => ['type' => 'user', 'id' => 'user-uuid']
    // Missing: due_at
]);
```

**Invalid Participant Structure:**
```php
// This will throw — participant.customer must have type and id
$call = Teamleader::calls()->create([
    'participant' => [], // Missing customer
    'due_at'      => '2025-02-20T14:00:00+00:00',
    'assignee'    => ['type' => 'user', 'id' => 'uuid']
]);
```

## Related Resources

- [[Call-Outcomes]] — Outcome definitions for completed calls
- [[Events]] — General calendar events
- [[Meetings]] — Meeting activities
- [[Activity-Types]] — Activity categorization
- [[Companies]] — Company records linked to calls