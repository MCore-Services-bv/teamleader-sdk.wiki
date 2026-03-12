# Events

Manage calendar events in Teamleader Focus.

## Overview

The Events resource provides comprehensive management of calendar events in your Teamleader account. Events represent scheduled activities with start and end times, attendees, and can be linked to various entities like contacts, companies, and deals.

## Navigation

- [Endpoint](#endpoint)
- [Capabilities](#capabilities)
- [Available Methods](#available-methods)
    - [list()](#list)
    - [info()](#info)
    - [create()](#create)
    - [update()](#update)
    - [cancel()](#cancel)
- [Helper Methods](#helper-methods)
- [Filtering](#filtering)
- [Sorting](#sorting)
- [Response Structure](#response-structure)
- [Usage Examples](#usage-examples)
- [Common Use Cases](#common-use-cases)
- [Best Practices](#best-practices)
- [Error Handling](#error-handling)
- [Related Resources](#related-resources)

## Endpoint

`events`

## Capabilities

- **Pagination**: ✅ Supported
- **Filtering**: ✅ Supported
- **Sorting**: ✅ Supported
- **Sideloading**: ❌ Not Supported
- **Creation**: ✅ Supported
- **Update**: ✅ Supported
- **Deletion**: ✅ Supported (via `cancel()`)

## Available Methods

### `list()`

Get a list of calendar events with optional filtering, sorting, and pagination.

**Parameters:**
- `filters` (array): Optional filters to apply
- `options` (array): Additional options for pagination and sorting

**Example:**
```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

// Get all events
$events = Teamleader::events()->list();

// Get events with filters
$events = Teamleader::events()->list([
    'user_id'       => 'user-uuid',
    'ends_after'    => '2025-01-01T00:00:00+00:00',
    'starts_before' => '2025-12-31T23:59:59+00:00'
]);

// With pagination
$events = Teamleader::events()->list([], [
    'page_size'   => 50,
    'page_number' => 2
]);
```

### `info()`

Get detailed information about a specific event.

**Parameters:**
- `id` (string): The event UUID

**Example:**
```php
$event = Teamleader::events()->info('event-uuid');
```

### `create()`

Create a new calendar event.

**Required fields:**
- `title` (string): Event title
- `activity_type_id` (string): Activity type UUID
- `starts_at` (string): Start datetime in ISO 8601 format
- `ends_at` (string): End datetime in ISO 8601 format

**Optional fields:**
- `description` (string): Event description
- `location` (string): Event location
- `attendees` (array): Array of attendees
- `links` (array): Array of linked entities
- `task_id` (string): Associated task UUID

**Example:**
```php
$event = Teamleader::events()->create([
    'title'            => 'Client Meeting',
    'activity_type_id' => 'activity-type-uuid',
    'starts_at'        => '2025-02-15T14:00:00+00:00',
    'ends_at'          => '2025-02-15T15:30:00+00:00',
    'description'      => 'Quarterly review meeting',
    'location'         => 'Conference Room A',
    'attendees'        => [
        ['type' => 'user',    'id' => 'user-uuid'],
        ['type' => 'contact', 'id' => 'contact-uuid']
    ],
    'links' => [
        ['type' => 'company', 'id' => 'company-uuid']
    ]
]);
```

### `update()`

Update an existing calendar event.

**Parameters:**
- `id` (string): The event UUID
- `data` (array): Fields to update (all optional except id)

**Example:**
```php
$event = Teamleader::events()->update('event-uuid', [
    'title'     => 'Updated Meeting Title',
    'starts_at' => '2025-02-15T15:00:00+00:00',
    'ends_at'   => '2025-02-15T16:00:00+00:00'
]);
```

### `cancel()`

Cancel an event for all attendees. This is the delete operation for events.

**Parameters:**
- `id` (string): The event UUID

**Example:**
```php
$result = Teamleader::events()->cancel('event-uuid');

// Also callable as delete() — internally calls cancel()
$result = Teamleader::events()->delete('event-uuid');
```

## Helper Methods

### `forUser()`

Get events for a specific user.

```php
$events = Teamleader::events()->forUser('user-uuid');

// With additional options
$events = Teamleader::events()->forUser('user-uuid', [
    'filters'   => ['done' => false],
    'page_size' => 25
]);
```

### `forActivityType()`

Get events of a specific activity type.

```php
$events = Teamleader::events()->forActivityType('activity-type-uuid');
```

### `search()`

Search events by term (searches title and description).

```php
$events = Teamleader::events()->search('project meeting');

// With additional filters
$events = Teamleader::events()->search('client', [
    'filters' => [
        'ends_after' => '2025-01-01T00:00:00+00:00'
    ]
]);
```

### `betweenDates()`

Get events within a specific date range.

```php
$events = Teamleader::events()->betweenDates(
    '2025-02-01T00:00:00+00:00',
    '2025-02-28T23:59:59+00:00'
);

// With pagination
$events = Teamleader::events()->betweenDates(
    '2025-02-01T00:00:00+00:00',
    '2025-02-28T23:59:59+00:00',
    ['page_size' => 50]
);
```

### `byIds()`

Get specific events by their UUIDs.

```php
$events = Teamleader::events()->byIds([
    'event-uuid-1',
    'event-uuid-2',
    'event-uuid-3'
]);
```

### `forAttendee()`

Get events for a specific attendee.

```php
$events = Teamleader::events()->forAttendee('user',    'user-uuid');
$events = Teamleader::events()->forAttendee('contact', 'contact-uuid');
```

### `forLink()`

Get events linked to a specific entity.

```php
$events = Teamleader::events()->forLink('company', 'company-uuid');
$events = Teamleader::events()->forLink('deal',    'deal-uuid');
$events = Teamleader::events()->forLink('contact', 'contact-uuid');
```

### `forTask()`

Get events associated with a specific task.

```php
$events = Teamleader::events()->forTask('task-uuid');
```

### `completed()`

Get completed events.

```php
$events = Teamleader::events()->completed();

// For a specific user
$events = Teamleader::events()->completed('user-uuid');
```

### `pending()`

Get pending (not completed) events.

```php
$events = Teamleader::events()->pending();

// For a specific user
$events = Teamleader::events()->pending('user-uuid');
```

## Filtering

Available filters:

- `ids` (array): Array of event UUIDs
- `user_id` (string): Filter events by user UUID
- `activity_type_id` (string): Filter by activity type UUID
- `ends_after` (string): Start of period (ISO 8601 format)
- `starts_before` (string): End of period (ISO 8601 format)
- `term` (string): Search term for title or description
- `attendee` (object): Filter by attendee
    - `type` (string): `'user'` or `'contact'`
    - `id` (string): Attendee UUID
- `link` (object): Filter by linked entity
    - `type` (string): `'contact'`, `'company'`, or `'deal'`
    - `id` (string): Entity UUID
- `task_id` (string): Filter events by task UUID
- `done` (boolean): Filter by completion status

**Filter Examples:**
```php
// Filter by date range
$events = Teamleader::events()->list([
    'ends_after'    => '2025-02-01T00:00:00+00:00',
    'starts_before' => '2025-02-28T23:59:59+00:00'
]);

// Filter by attendee
$events = Teamleader::events()->list([
    'attendee' => ['type' => 'user', 'id' => 'user-uuid']
]);

// Filter by linked company
$events = Teamleader::events()->list([
    'link' => ['type' => 'company', 'id' => 'company-uuid']
]);

// Search and filter
$events = Teamleader::events()->list([
    'term'    => 'client',
    'done'    => false,
    'user_id' => 'user-uuid'
]);
```

## Sorting

Events can be sorted by:
- `starts_at`: Sort by event start date/time

**Sorting Examples:**
```php
// Sort by start date ascending
$events = Teamleader::events()->list([], [
    'sort' => [['field' => 'starts_at', 'order' => 'asc']]
]);

// Sort by start date descending
$events = Teamleader::events()->list([], [
    'sort' => [['field' => 'starts_at', 'order' => 'desc']]
]);
```

## Response Structure

### Event Object

```php
[
    'id'               => 'event-uuid',
    'title'            => 'Client Meeting',
    'description'      => 'Quarterly review',
    'location'         => 'Conference Room A',
    'starts_at'        => '2025-02-15T14:00:00+00:00',
    'ends_at'          => '2025-02-15T15:30:00+00:00',
    'done'             => false,
    'activity_type'    => ['id' => 'type-uuid', 'name' => 'Client Meeting'],
    'attendees'        => [
        ['type' => 'user',    'id' => 'user-uuid'],
        ['type' => 'contact', 'id' => 'contact-uuid']
    ],
    'links' => [
        ['type' => 'company', 'id' => 'company-uuid']
    ]
]
```

## Usage Examples

### Get This Week's Events

```php
$startOfWeek = now()->startOfWeek()->toIso8601String();
$endOfWeek   = now()->endOfWeek()->toIso8601String();

$weekEvents = Teamleader::events()->list([
    'user_id'       => 'user-uuid',
    'ends_after'    => $startOfWeek,
    'starts_before' => $endOfWeek,
], [
    'sort' => [['field' => 'starts_at', 'order' => 'asc']]
]);

foreach ($weekEvents['data'] as $event) {
    echo "{$event['title']} — {$event['starts_at']}\n";
}
```

### Create Client Meeting with Follow-up

```php
// Create the meeting event
$meeting = Teamleader::events()->create([
    'title'            => 'Q1 Business Review',
    'activity_type_id' => 'client-meeting-type-uuid',
    'starts_at'        => '2025-02-20T14:00:00+00:00',
    'ends_at'          => '2025-02-20T16:00:00+00:00',
    'description'      => 'Review Q1 performance and discuss Q2 goals',
    'attendees'        => [
        ['type' => 'user',    'id' => 'account-manager-uuid'],
        ['type' => 'contact', 'id' => 'client-contact-uuid']
    ],
    'links' => [
        ['type' => 'company', 'id' => 'client-company-uuid'],
        ['type' => 'deal',    'id' => 'deal-uuid']
    ]
]);
```

### Find All Events for a Deal

```php
$dealEvents = Teamleader::events()->forLink('deal', 'deal-uuid');

echo "Found " . count($dealEvents['data']) . " events for this deal";
```

### Update Event Time

```php
$event = Teamleader::events()->update('event-uuid', [
    'starts_at' => '2025-02-15T15:00:00+00:00',
    'ends_at'   => '2025-02-15T16:30:00+00:00'
]);
```

### Event Analytics Dashboard

```php
class EventAnalytics
{
    public function getMonthlyStats($userId, $month, $year)
    {
        $start = "{$year}-{$month}-01T00:00:00+00:00";
        $end   = date('Y-m-t', strtotime("{$year}-{$month}-01")) . 'T23:59:59+00:00';

        $events = Teamleader::events()->list([
            'user_id'       => $userId,
            'ends_after'    => $start,
            'starts_before' => $end
        ]);

        $total     = count($events['data']);
        $completed = count(array_filter($events['data'], fn($e) => $e['done']));
        $pending   = $total - $completed;

        $byType = [];
        foreach ($events['data'] as $event) {
            $typeId          = $event['activity_type']['id'];
            $byType[$typeId] = ($byType[$typeId] ?? 0) + 1;
        }

        return [
            'total'     => $total,
            'completed' => $completed,
            'pending'   => $pending,
            'by_type'   => $byType,
        ];
    }
}
```

## Common Use Cases

### Calendar View for a User

```php
$events = Teamleader::events()->list([
    'user_id'       => $userId,
    'ends_after'    => now()->startOfWeek()->toIso8601String(),
    'starts_before' => now()->endOfWeek()->toIso8601String(),
], [
    'sort' => [['field' => 'starts_at', 'order' => 'asc']]
]);
```

### Find All Events Linked to a Company

```php
$companyEvents = Teamleader::events()->forLink('company', 'company-uuid');
```

## Best Practices

### 1. Use ISO 8601 Format for Dates

```php
// Good
'starts_at' => '2025-02-15T14:00:00+00:00'

// Using Carbon
'starts_at' => now()->addDays(5)->toIso8601String()
```

### 2. Include At Least One User Attendee

```php
$event = Teamleader::events()->create([
    // ...
    'attendees' => [
        ['type' => 'user',    'id' => 'user-uuid'],     // At least one user required
        ['type' => 'contact', 'id' => 'contact-uuid']
    ]
]);
```

### 3. Link Events to Relevant Entities

```php
$event = Teamleader::events()->create([
    // ...
    'links' => [
        ['type' => 'company', 'id' => 'company-uuid'],
        ['type' => 'deal',    'id' => 'deal-uuid']
    ]
]);
```

### 4. Use forLink() to Query by Entity

```php
// All events for a deal
$events = Teamleader::events()->forLink('deal', 'deal-uuid');

// All events for a company
$events = Teamleader::events()->forLink('company', 'company-uuid');
```

### 5. Cancel Rather Than Delete

```php
// Correct — use cancel() for events
$result = Teamleader::events()->cancel('event-uuid');

// Also valid — delete() calls cancel() internally
$result = Teamleader::events()->delete('event-uuid');
```

## Error Handling

```php
try {
    $event = Teamleader::events()->create([
        'title'            => 'Meeting',
        'activity_type_id' => 'type-uuid',
        'starts_at'        => '2025-02-15T14:00:00+00:00',
        'ends_at'          => '2025-02-15T15:00:00+00:00',
    ]);
} catch (\InvalidArgumentException $e) {
    Log::error('Validation error: ' . $e->getMessage());
} catch (\Exception $e) {
    Log::error('API error: ' . $e->getMessage());
}
```

## Related Resources

- [[Meetings]] — Meeting-specific activities with time tracking
- [[Calls]] — Call activities
- [[Activity-Types]] — Activity type definitions
- [[Call-Outcomes]] — Outcomes for completed calls
- [[Companies]] — Company entities that can be linked
- [[Contacts]] — Contact entities that can be linked
- [[Deals]] — Deal entities that can be linked