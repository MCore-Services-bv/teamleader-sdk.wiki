# Call Outcomes

Manage call outcome definitions in Teamleader Focus.

## Overview

The Call Outcomes resource provides read-only access to call outcome definitions in your Teamleader account. Call outcomes are used to categorize the results of completed calls, helping track success rates and call effectiveness.

**Important:** This resource is read-only. You cannot create, update, or delete call outcomes through the API.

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

`callOutcomes`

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

Get all call outcome definitions available in your Teamleader account.

**Parameters:**
- `filters` (array): Optional filters to apply
- `options` (array): Optional pagination options

**Example:**
```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

// Get all call outcomes
$outcomes = Teamleader::callOutcomes()->list();

foreach ($outcomes['data'] as $outcome) {
    echo "{$outcome['name']}\n";
}

// Filter by specific IDs
$outcomes = Teamleader::callOutcomes()->list([
    'ids' => ['outcome-uuid-1', 'outcome-uuid-2']
]);

// With pagination
$outcomes = Teamleader::callOutcomes()->list([], [
    'page_size' => 50,
    'page_number' => 1
]);
```

### `info()`

Get detailed information about a specific call outcome.

**Parameters:**
- `id` (string): The call outcome UUID

**Example:**
```php
$outcome = Teamleader::callOutcomes()->info('outcome-uuid');

echo "Outcome: {$outcome['data']['name']}";
```

## Helper Methods

The Call Outcomes resource provides convenient helper methods for common operations:

### `byIds()`

Get specific call outcomes by their UUIDs.

```php
$outcomes = Teamleader::callOutcomes()->byIds([
    'outcome-uuid-1',
    'outcome-uuid-2'
]);
```

### `findByName()`

Find a call outcome by name (case-insensitive).

```php
$outcome = Teamleader::callOutcomes()->findByName('Successful');
// Returns the matching outcome array, or null if not found
```

## Response Structure

### Call Outcome Object

```php
[
    'id'          => 'outcome-uuid',
    'name'        => 'Successful',
    'description' => 'Call was successful and resulted in positive action',
    'color'       => '#4CAF50',
    'is_positive' => true,
    'created_at'  => '2024-01-15T10:30:00+00:00',
    'updated_at'  => '2024-01-20T14:15:00+00:00'
]
```

### List Response

```php
[
    'data' => [
        [
            'id'          => 'outcome-uuid-1',
            'name'        => 'Successful',
            'is_positive' => true
        ],
        [
            'id'          => 'outcome-uuid-2',
            'name'        => 'No Answer',
            'is_positive' => false
        ],
        [
            'id'          => 'outcome-uuid-3',
            'name'        => 'Callback Requested',
            'is_positive' => null
        ]
    ]
]
```

## Usage Examples

### Get All Outcomes

```php
$outcomes = Teamleader::callOutcomes()->list();

echo "Available call outcomes:\n";
foreach ($outcomes['data'] as $outcome) {
    echo "- {$outcome['name']} (ID: {$outcome['id']})\n";
}
```

### Get Specific Outcome Details

```php
$outcome = Teamleader::callOutcomes()->info('outcome-uuid');

echo "Outcome: {$outcome['data']['name']}\n";
echo "Description: {$outcome['data']['description']}\n";
echo "Positive: " . ($outcome['data']['is_positive'] ? 'Yes' : 'No');
```

### Filter Positive Outcomes

```php
$outcomes = Teamleader::callOutcomes()->list();

$positiveOutcomes = array_filter($outcomes['data'], function ($outcome) {
    return $outcome['is_positive'] === true;
});

foreach ($positiveOutcomes as $outcome) {
    echo "- {$outcome['name']}\n";
}
```

### Build Outcome Selection for UI

```php
$outcomes = Teamleader::callOutcomes()->list();

$outcomeOptions = [];
foreach ($outcomes['data'] as $outcome) {
    $outcomeOptions[$outcome['id']] = $outcome['name'];
}

// ['outcome-uuid-1' => 'Successful', 'outcome-uuid-2' => 'No Answer', ...]
```

## Common Use Cases

### Outcome Selector Service

```php
class CallOutcomeSelector
{
    protected $outcomes = null;

    public function getAll()
    {
        if ($this->outcomes === null) {
            $this->outcomes = Teamleader::callOutcomes()->list()['data'];
        }

        return $this->outcomes;
    }

    public function getPositiveOutcomes()
    {
        return array_filter($this->getAll(), fn($o) => $o['is_positive'] === true);
    }

    public function getNegativeOutcomes()
    {
        return array_filter($this->getAll(), fn($o) => $o['is_positive'] === false);
    }

    public function getNeutralOutcomes()
    {
        return array_filter($this->getAll(), fn($o) => $o['is_positive'] === null);
    }

    public function findByName($name)
    {
        return Teamleader::callOutcomes()->findByName($name);
    }

    public function getForDropdown()
    {
        $options = [];
        foreach ($this->getAll() as $outcome) {
            $options[$outcome['id']] = $outcome['name'];
        }
        return $options;
    }
}

// Usage
$selector  = new CallOutcomeSelector();
$positive  = $selector->getPositiveOutcomes();
$dropdown  = $selector->getForDropdown();
```

### Call Outcome Cache

```php
class CallOutcomeCache
{
    protected $cacheKey      = 'teamleader_call_outcomes';
    protected $cacheDuration = 86400; // 24 hours

    public function get()
    {
        return Cache::remember($this->cacheKey, $this->cacheDuration, function () {
            return Teamleader::callOutcomes()->list()['data'];
        });
    }

    public function getById($id)
    {
        foreach ($this->get() as $outcome) {
            if ($outcome['id'] === $id) {
                return $outcome;
            }
        }
        return null;
    }

    public function refresh()
    {
        Cache::forget($this->cacheKey);
        return $this->get();
    }

    public function getGrouped()
    {
        $outcomes = $this->get();

        return [
            'positive' => array_filter($outcomes, fn($o) => $o['is_positive'] === true),
            'negative' => array_filter($outcomes, fn($o) => $o['is_positive'] === false),
            'neutral'  => array_filter($outcomes, fn($o) => $o['is_positive'] === null),
        ];
    }
}
```

### Call Analytics with Outcomes

```php
class CallOutcomeAnalytics
{
    public function analyzeCallsBetweenDates($startDate, $endDate)
    {
        $calls    = Teamleader::calls()->betweenDates($startDate, $endDate);
        $outcomes = Teamleader::callOutcomes()->list()['data'];

        $outcomeMap = [];
        foreach ($outcomes as $outcome) {
            $outcomeMap[$outcome['id']] = [
                'name'        => $outcome['name'],
                'is_positive' => $outcome['is_positive'],
                'count'       => 0,
            ];
        }

        $totalCalls     = 0;
        $completedCalls = 0;

        foreach ($calls['data'] as $call) {
            $totalCalls++;

            if (isset($call['call_outcome']['id'])) {
                $completedCalls++;
                $outcomeId = $call['call_outcome']['id'];

                if (isset($outcomeMap[$outcomeId])) {
                    $outcomeMap[$outcomeId]['count']++;
                }
            }
        }

        $successfulCalls = 0;
        foreach ($outcomeMap as $outcome) {
            if ($outcome['is_positive'] === true) {
                $successfulCalls += $outcome['count'];
            }
        }

        return [
            'total_calls'     => $totalCalls,
            'completed_calls' => $completedCalls,
            'success_rate'    => $completedCalls > 0
                ? round(($successfulCalls / $completedCalls) * 100, 2)
                : 0,
            'outcomes'        => $outcomeMap,
        ];
    }
}
```

## Best Practices

### 1. Cache Call Outcomes

Since call outcomes rarely change, cache them to reduce API calls:

```php
$outcomes = Cache::remember('call_outcomes', 86400, function () {
    return Teamleader::callOutcomes()->list()['data'];
});
```

### 2. Use findByName() for Lookups

```php
$successOutcome = Teamleader::callOutcomes()->findByName('Successful');

if ($successOutcome) {
    $outcomeId = $successOutcome['id'];
}
```

### 3. Build Lookup Maps

For repeated access, build an ID-keyed map:

```php
$outcomes   = Teamleader::callOutcomes()->list()['data'];
$outcomeMap = array_column($outcomes, null, 'id');

// Quick lookup
$outcomeName = $outcomeMap[$outcomeId]['name'] ?? 'Unknown';
```

### 4. Group Outcomes by Type

Organize outcomes by positive/negative/neutral for better UX:

```php
$outcomes = Teamleader::callOutcomes()->list()['data'];

$grouped = ['positive' => [], 'negative' => [], 'neutral' => []];

foreach ($outcomes as $outcome) {
    if ($outcome['is_positive'] === true) {
        $grouped['positive'][] = $outcome;
    } elseif ($outcome['is_positive'] === false) {
        $grouped['negative'][] = $outcome;
    } else {
        $grouped['neutral'][] = $outcome;
    }
}
```

### 5. Handle Missing Outcomes Gracefully

```php
function getOutcome($outcomeId)
{
    try {
        return Teamleader::callOutcomes()->info($outcomeId);
    } catch (Exception $e) {
        return [
            'data' => [
                'id'          => $outcomeId,
                'name'        => 'Unknown Outcome',
                'is_positive' => null,
            ]
        ];
    }
}
```

## Error Handling

```php
try {
    $outcome = Teamleader::callOutcomes()->info('invalid-uuid');
} catch (\Exception $e) {
    Log::warning('Call outcome not found', ['id' => 'invalid-uuid']);
}
```

```php
try {
    $outcomes = Teamleader::callOutcomes()->list();
} catch (\Exception $e) {
    // Fallback to cached data
    $outcomes = Cache::get('call_outcomes_backup', ['data' => []]);
}
```

## Related Resources

- [[Calls]] — Call activities that use outcomes
- [[Events]] — General calendar events
- [[Activity-Types]] — Activity categorization