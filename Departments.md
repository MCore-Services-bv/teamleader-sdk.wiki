# Departments

Manage departments in Teamleader Focus.

## Overview

The Departments resource provides read-only access to department information in your Teamleader account. Departments are used to organize your team and can be assigned to various resources like deals, invoices, and projects.

**Important:** The Departments resource is read-only. You cannot create, update, or delete departments through the API. Departments must be managed through the Teamleader interface.

## Navigation

- [Endpoint](#endpoint)
- [Capabilities](#capabilities)
- [Available Methods](#available-methods)
    - [list()](#list)
    - [info()](#info)
- [Helper Methods](#helper-methods)
- [Filters](#filters)
- [Sorting](#sorting)
- [Response Structure](#response-structure)
- [Usage Examples](#usage-examples)
- [Common Use Cases](#common-use-cases)
- [Best Practices](#best-practices)
- [Error Handling](#error-handling)
- [Related Resources](#related-resources)

## Endpoint

`departments`

## Capabilities

- **Pagination**: ✅ Supported
- **Filtering**: ✅ Supported
- **Sorting**: ✅ Supported
- **Sideloading**: ❌ Not Supported
- **Creation**: ❌ Not Supported
- **Update**: ❌ Not Supported
- **Deletion**: ❌ Not Supported

## Available Methods

### `list()`

Get a list of departments with optional filtering and sorting.

**Parameters:**
- `filters` (array): Filters to apply
- `options` (array): Sorting and pagination options

**Example:**
```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

// Get all departments
$departments = Teamleader::departments()->list();

// Get active departments only
$activeDepartments = Teamleader::departments()->list([
    'status' => ['active']
]);

// Get departments sorted by name
$departments = Teamleader::departments()->list([], [
    'sort' => [['field' => 'name', 'order' => 'asc']]
]);
```

### `info()`

Get detailed information about a specific department.

**Parameters:**
- `id` (string): Department UUID

**Example:**
```php
// Get department information
$department = Teamleader::departments()->info('department-uuid');

// Access department properties
$name = $department['data']['name'];
$status = $department['data']['status'];
$isDefault = $department['data']['default'];
```

## Helper Methods

The Departments resource provides convenient helper methods for common operations.

### `active()`

Get only active departments.

```php
$activeDepartments = Teamleader::departments()->active();
```

### `archived()`

Get only archived departments.

```php
$archivedDepartments = Teamleader::departments()->archived();
```

### `byIds()`

Get specific departments by their UUIDs.

```php
$departments = Teamleader::departments()->byIds([
    'department-uuid-1',
    'department-uuid-2',
    'department-uuid-3'
]);
```

## Filters

### Available Filters

#### `ids`
Filter by specific department UUIDs.

```php
$departments = Teamleader::departments()->list([
    'ids' => ['department-uuid-1', 'department-uuid-2']
]);
```

#### `status`
Filter by department status. Must be passed as an array.

**Values:** `active`, `archived`

```php
// Active departments only
$departments = Teamleader::departments()->list([
    'status' => ['active']
]);

// Archived departments only
$departments = Teamleader::departments()->list([
    'status' => ['archived']
]);

// Both active and archived
$departments = Teamleader::departments()->list([
    'status' => ['active', 'archived']
]);
```

## Sorting

### Available Sort Fields

- `name` — Sort by department name
- `created_at` — Sort by department creation date
- `default_department` — When sorting ascending, the default department is listed first

### Sort Examples

```php
// Sort by name ascending
$departments = Teamleader::departments()->list([], [
    'sort' => [['field' => 'name', 'order' => 'asc']]
]);

// Sort by creation date descending
$departments = Teamleader::departments()->list([], [
    'sort' => [['field' => 'created_at', 'order' => 'desc']]
]);

// Default department first, then alphabetical
$departments = Teamleader::departments()->list([], [
    'sort' => [
        ['field' => 'default_department', 'order' => 'asc'],
        ['field' => 'name', 'order' => 'asc']
    ]
]);
```

## Response Structure

### Department Object

```php
[
    'id'            => 'department-uuid',
    'name'          => 'Sales Department',
    'status'        => 'active',
    'default'       => false,
    'currency'      => 'EUR',
    'vat_number'    => 'BE0123456789',
    'email_address' => 'sales@company.com',
    'created_at'    => '2024-01-01T10:00:00+00:00'
]
```

## Usage Examples

### Get All Active Departments

```php
// Using helper method (recommended)
$activeDepartments = Teamleader::departments()->active();

// Using list() directly
$activeDepartments = Teamleader::departments()->list([
    'status' => ['active']
]);
```

### Build a Department Dropdown

```php
$departments = Teamleader::departments()->active();

$dropdown = [];
foreach ($departments['data'] as $department) {
    $dropdown[$department['id']] = $department['name'];
}
```

```blade
<select name="department_id">
    @foreach($dropdown as $id => $name)
        <option value="{{ $id }}">{{ $name }}</option>
    @endforeach
</select>
```

### Find the Default Department

```php
$departments = Teamleader::departments()->active();

$defaultDepartment = null;
foreach ($departments['data'] as $department) {
    if ($department['default'] === true) {
        $defaultDepartment = $department;
        break;
    }
}

if ($defaultDepartment) {
    echo "Default department: " . $defaultDepartment['name'];
}
```

### Get Department by Name

```php
function findDepartmentByName(string $name): ?array
{
    $departments = Teamleader::departments()->active();

    foreach ($departments['data'] as $department) {
        if (strcasecmp($department['name'], $name) === 0) {
            return $department;
        }
    }

    return null;
}

$salesDept = findDepartmentByName('Sales');
```

### Paginate Through Departments

```php
$allDepartments = [];
$page = 1;
$pageSize = 100;

do {
    $response = Teamleader::departments()->list([], [
        'page_size'   => $pageSize,
        'page_number' => $page
    ]);

    $allDepartments = array_merge($allDepartments, $response['data']);
    $hasMore = count($response['data']) === $pageSize;
    $page++;

} while ($hasMore);
```

## Common Use Cases

### Department Selection in Forms

```php
class DealController extends Controller
{
    public function create()
    {
        $departments = Teamleader::departments()->list(
            ['status' => ['active']],
            ['sort' => [['field' => 'name', 'order' => 'asc']]]
        );

        return view('deals.create', [
            'departments' => $departments['data']
        ]);
    }
}
```

### Cache Departments

```php
use Illuminate\Support\Facades\Cache;

class DepartmentService
{
    public function getActiveDepartments(): array
    {
        return Cache::remember('active_departments', 3600, function () {
            return Teamleader::departments()->active();
        });
    }

    public function getDepartmentById(string $departmentId): array
    {
        return Cache::remember("department.{$departmentId}", 3600, function () use ($departmentId) {
            return Teamleader::departments()->info($departmentId);
        });
    }

    public function clearCache(): void
    {
        Cache::forget('active_departments');
    }
}
```

### Sync Departments to Local Database

```php
use App\Models\Department;
use Illuminate\Console\Command;

class SyncDepartmentsCommand extends Command
{
    protected $signature = 'teamleader:sync-departments';

    public function handle(): void
    {
        $this->info('Syncing departments...');

        $departments = Teamleader::departments()->list([
            'status' => ['active']
        ]);

        foreach ($departments['data'] as $deptData) {
            Department::updateOrCreate(
                ['teamleader_id' => $deptData['id']],
                [
                    'name'       => $deptData['name'],
                    'status'     => $deptData['status'],
                    'is_default' => $deptData['default'],
                    'currency'   => $deptData['currency'],
                    'vat_number' => $deptData['vat_number'] ?? null,
                    'email'      => $deptData['email_address'] ?? null,
                ]
            );
        }

        $this->info('Departments synced successfully!');
    }
}
```

### Department Statistics Dashboard

```php
class DepartmentDashboard
{
    public function getStatistics(): array
    {
        $departments = Teamleader::departments()->active();

        $stats = [];
        foreach ($departments['data'] as $department) {
            $stats[$department['id']] = [
                'name'            => $department['name'],
                'deals_count'     => $this->getDealsCount($department['id']),
                'total_revenue'   => $this->getTotalRevenue($department['id']),
                'active_projects' => $this->getActiveProjects($department['id'])
            ];
        }

        return $stats;
    }

    private function getDealsCount(string $departmentId): int
    {
        $deals = Teamleader::deals()->list([
            'department_id' => $departmentId
        ]);

        return count($deals['data']);
    }
}
```

### Validate Department Access

```php
class DepartmentValidator
{
    public function isValidDepartment(string $departmentId): bool
    {
        try {
            $department = Teamleader::departments()->info($departmentId);
            return $department['data']['status'] === 'active';
        } catch (TeamleaderException $e) {
            return false;
        }
    }

    public function getUserAllowedDepartments(User $user): array
    {
        $allDepartments = Teamleader::departments()->active();

        if ($user->is_admin) {
            return $allDepartments['data'];
        }

        return array_filter($allDepartments['data'], function ($dept) use ($user) {
            return in_array($dept['id'], $user->allowed_department_ids ?? []);
        });
    }
}
```

## Best Practices

### 1. Cache Department Data

Departments change infrequently — caching avoids unnecessary API calls on every request.

```php
// Good: Cache for 1 hour
$departments = Cache::remember('active_departments', 3600, function () {
    return Teamleader::departments()->active();
});
```

### 2. Use Helper Methods

```php
// Good: clear and readable
$activeDepartments = Teamleader::departments()->active();

// Less ideal: manual filter array
$activeDepartments = Teamleader::departments()->list(['status' => ['active']]);
```

### 3. Sort Results for User-Facing Lists

```php
// Good: sorted alphabetically
$departments = Teamleader::departments()->list(
    ['status' => ['active']],
    ['sort' => [['field' => 'name', 'order' => 'asc']]]
);
```

### 4. Handle Missing Departments

```php
try {
    $department = Teamleader::departments()->info($departmentId);
} catch (TeamleaderException $e) {
    // Department may have been archived or deleted
    Log::warning("Department not found: {$departmentId}");
    return null;
}
```

### 5. Show Default Department First in Dropdowns

```php
$departments = Teamleader::departments()->list(
    ['status' => ['active']],
    ['sort' => [
        ['field' => 'default_department', 'order' => 'asc'],
        ['field' => 'name', 'order' => 'asc']
    ]]
);
```

## Error Handling

```php
use McoreServices\TeamleaderSDK\Exceptions\TeamleaderException;

try {
    $department = Teamleader::departments()->info($departmentId);
} catch (TeamleaderException $e) {
    if ($e->getCode() === 404) {
        return response()->json(['error' => 'Department not found'], 404);
    }

    Log::error('Error fetching department', [
        'department_id' => $departmentId,
        'error'         => $e->getMessage()
    ]);

    throw $e;
}
```

## Department Assignment

When creating or updating other resources, pass the department as a typed object:

```php
// Assign a department when creating a deal
$deal = Teamleader::deals()->create([
    'title'      => 'New Sales Opportunity',
    'department' => [
        'type' => 'department',
        'id'   => 'department-uuid'
    ],
    // ... other fields
]);

// Assign a department when creating an invoice
$invoice = Teamleader::invoices()->create([
    'department' => [
        'type' => 'department',
        'id'   => 'department-uuid'
    ],
    // ... other fields
]);
```

## Related Resources

- [[Users]] — Users are often associated with departments
- [[Teams]] — Related organisational structure
- [[Deals]] — Deals can be assigned to departments
- [[Invoices]] — Invoices are created under departments
- [[Projects]] — Projects can be assigned to departments

## See Also

- [[Usage]] — General SDK usage
- [[Filtering]] — Advanced filtering techniques