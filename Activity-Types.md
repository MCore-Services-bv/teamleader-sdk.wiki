# Activity Types

Manage activity type definitions in Teamleader Focus.

## Overview

The Activity Types resource provides read-only access to activity type definitions in your Teamleader account. Activity types are used to categorize calendar events, meetings, and other activities, helping organize and filter your team's work.

**Important:** This resource is read-only. You cannot create, update, or delete activity types through the API.

## Navigation

- [Endpoint](#endpoint)
- [Capabilities](#capabilities)
- [Available Methods](#available-methods)
    - [list()](#list)
    - [info()](#info)
- [Helper Methods](#helper-methods)
- [Response Structure](#response-structure)
- [Usage Examples](#usage-examples)
- [Common Use Cases](#common-use-cases)
- [Best Practices](#best-practices)
- [Error Handling](#error-handling)
- [Related Resources](#related-resources)

## Endpoint

`activityTypes`

## Capabilities

- **Pagination**: ✅ Supported
- **Filtering**: ✅ Supported (`ids` only)
- **Sorting**: ❌ Not Supported
- **Sideloading**: ❌ Not Supported
- **Creation**: ❌ Not Supported
- **Update**: ❌ Not Supported
- **Deletion**: ❌ Not Supported

## Available Methods

### `list()`

Get all activity type definitions available in your Teamleader account.

**Parameters:**
- `filters` (array): Optional filters to apply
- `options` (array): Optional pagination options

**Example:**
```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

// Get all activity types
$activityTypes = Teamleader::activityTypes()->list();

foreach ($activityTypes['data'] as $type) {
    echo "{$type['name']}\n";
}

// Filter by specific IDs
$activityTypes = Teamleader::activityTypes()->list([
    'ids' => ['type-uuid-1', 'type-uuid-2']
]);

// With pagination
$activityTypes = Teamleader::activityTypes()->list([], [
    'page_size' => 50,
    'page_number' => 1
]);
```

### `info()`

Get detailed information about a specific activity type.

**Parameters:**
- `id` (string): The activity type UUID

**Example:**
```php
$activityType = Teamleader::activityTypes()->info('activity-type-uuid');

echo "Type: {$activityType['data']['name']}";
```

## Helper Methods

The Activity Types resource provides convenient helper methods for common operations:

### `byIds()`

Get specific activity types by their UUIDs.

```php
$activityTypes = Teamleader::activityTypes()->byIds([
    'type-uuid-1',
    'type-uuid-2'
]);
```

### `findByName()`

Find an activity type by name (case-insensitive).

```php
$type = Teamleader::activityTypes()->findByName('Meeting');
// Returns the matching activity type array, or null if not found
```

### `all()`

Get all activity types (fetches with a large page size in one call).

```php
$all = Teamleader::activityTypes()->all();
```

### `exists()`

Check if an activity type exists by ID.

```php
$exists = Teamleader::activityTypes()->exists('type-uuid');
// Returns: true or false
```

### `selectOptions()`

Get activity types formatted for form dropdowns.

```php
$options = Teamleader::activityTypes()->selectOptions();
// Returns: [['value' => 'uuid', 'label' => 'Meeting'], ...]
```

## Response Structure

### Activity Type Object

```php
[
    'id'   => 'activity-type-uuid',
    'name' => 'Client Meeting',
]
```

### List Response

```php
[
    'data' => [
        [
            'id'   => 'type-uuid-1',
            'name' => 'Client Meeting',
        ],
        [
            'id'   => 'type-uuid-2',
            'name' => 'Internal Meeting',
        ],
        [
            'id'   => 'type-uuid-3',
            'name' => 'Phone Call',
        ]
    ]
]
```

## Usage Examples

### Get All Activity Types

```php
$activityTypes = Teamleader::activityTypes()->list();

echo "Available activity types:\n";
foreach ($activityTypes['data'] as $type) {
    echo "- {$type['name']} (ID: {$type['id']})\n";
}
```

### Build Activity Type Selector for UI

```php
$options = Teamleader::activityTypes()->selectOptions();
// [['value' => 'uuid', 'label' => 'Meeting'], ...]

// Use in a Blade select
```

```blade
<select name="activity_type_id">
    @foreach($options as $option)
        <option value="{{ $option['value'] }}">{{ $option['label'] }}</option>
    @endforeach
</select>
```

### Find Type by Name

```php
$meetingType = Teamleader::activityTypes()->findByName('Client Meeting');

if ($meetingType) {
    $typeId = $meetingType['id'];
    // Use in event or meeting creation
}
```

### Check if Type Exists Before Using

```php
$typeId = $request->input('activity_type_id');

if (!Teamleader::activityTypes()->exists($typeId)) {
    return back()->withErrors(['activity_type_id' => 'Invalid activity type']);
}

// Proceed with creation
Teamleader::events()->create([
    'activity_type_id' => $typeId,
    // ...
]);
```

## Common Use Cases

### Activity Type Cache Service

```php
class ActivityTypeService
{
    protected $types = null;

    public function getAll()
    {
        if ($this->types === null) {
            $this->types = Teamleader::activityTypes()->list()['data'];
        }

        return $this->types;
    }

    public function findByName($name)
    {
        return Teamleader::activityTypes()->findByName($name);
    }

    public function getSelectOptions()
    {
        return Teamleader::activityTypes()->selectOptions();
    }
}
```

### Cache Activity Types

```php
$activityTypes = Cache::remember('activity_types', 86400, function () {
    return Teamleader::activityTypes()->list()['data'];
});
```

## Best Practices

### 1. Cache Activity Types

Activity types rarely change — cache them aggressively:

```php
$types = Cache::remember('teamleader_activity_types', 86400, function () {
    return Teamleader::activityTypes()->list()['data'];
});
```

### 2. Build Lookup Maps

For repeated lookups, build an ID-keyed map:

```php
$types = Teamleader::activityTypes()->list()['data'];

$typeMap = array_column($types, null, 'id');

// Quick lookup by ID
$typeName = $typeMap[$typeId]['name'] ?? 'Unknown';
```

### 3. Use selectOptions() for Forms

```php
$options = Teamleader::activityTypes()->selectOptions();
// Returns [['value' => 'uuid', 'label' => 'Name'], ...]
```

### 4. Validate Before Use

Always confirm an activity type ID is valid before passing it to event or meeting creation:

```php
if (!Teamleader::activityTypes()->exists($activityTypeId)) {
    throw new InvalidArgumentException('Invalid activity type ID');
}
```

## Error Handling

```php
try {
    $type = Teamleader::activityTypes()->info('invalid-uuid');
} catch (\Exception $e) {
    Log::warning('Activity type not found', ['id' => 'invalid-uuid']);
}
```

```php
try {
    $types = Teamleader::activityTypes()->list();
} catch (\Exception $e) {
    // Fallback to cached data
    $types = ['data' => Cache::get('activity_types_backup', [])];
}
```

## Related Resources

- [[Events]] — Calendar events that use activity types
- [[Meetings]] — Meetings that use activity types
- [[Calls]] — Call activities
- [[Call-Outcomes]] — Outcomes for completed calls