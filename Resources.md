<html><head></head><body><h1>Resources</h1>
<p>Understanding the resource architecture of the Teamleader SDK.</p>
<h2>Overview</h2>
<p>The Teamleader SDK is built around a resource-based architecture. Each resource represents a specific entity type in Teamleader (companies, contacts, deals, invoices, etc.) and provides methods to interact with that entity through the Teamleader API.</p>
<p>This document explains how resources work, common patterns across all resources, and how to effectively use them in your application.</p>
<h2>Navigation</h2>
<ul>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#what-is-a-resource">What is a Resource?</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#common-methods">Common Methods</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#resource-capabilities">Resource Capabilities</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#method-patterns">Method Patterns</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#fluent-interface">Fluent Interface</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#error-handling">Error Handling</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#resource-categories">Resource Categories</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#best-practices">Best Practices</a></li>
<li><a href="https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#advanced-usage">Advanced Usage</a></li>
</ul>
<h2>What is a Resource?</h2>
<p>A resource is a PHP class that represents a specific entity type in Teamleader and provides methods to interact with it. Each resource extends the base <code>Resource</code> class and implements specific functionality for its entity type.</p>
<h3>Resource Structure</h3>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Facades\Teamleader;

// Access a resource
$companies = Teamleader::companies();

// Call methods on the resource
$allCompanies = $companies-&gt;list();
$singleCompany = $companies-&gt;info('company-uuid');
</code></pre>
<h3>Base Resource Class</h3>
<p>All resources inherit from the <code>Resource</code> base class, which provides:</p>
<ul>
<li>Common CRUD methods (<code>list</code>, <code>info</code>, <code>create</code>, <code>update</code>, <code>delete</code>)</li>
<li>Filtering capabilities via <code>FilterTrait</code></li>
<li>Sideloading support</li>
<li>Pagination handling</li>
<li>Error handling</li>
<li>Resource capability introspection</li>
</ul>
<h2>Common Methods</h2>
<p>Most resources implement these standard methods:</p>
<h3><code>list()</code></h3>
<p>Retrieve a list of resources with optional filtering, sorting, and pagination.</p>
<pre><code class="language-php">$resources = Teamleader::companies()-&gt;list(
    // Filters
    ['status' =&gt; 'active'],
    // Options
    ['page_size' =&gt; 50, 'page_number' =&gt; 1, 'sort' =&gt; 'name']
);
</code></pre>
<h3><code>info()</code></h3>
<p>Get detailed information about a specific resource.</p>
<pre><code class="language-php">$resource = Teamleader::companies()-&gt;info('uuid');

// With includes (sideloading)
$resource = Teamleader::companies()-&gt;info('uuid', 'responsible_user,addresses');
</code></pre>
<h3><code>create()</code></h3>
<p>Create a new resource.</p>
<pre><code class="language-php">$resource = Teamleader::companies()-&gt;create([
    'name' =&gt; 'Acme Corporation',
    'vat_number' =&gt; 'BE0123456789'
]);
</code></pre>
<h3><code>update()</code></h3>
<p>Update an existing resource.</p>
<pre><code class="language-php">$resource = Teamleader::companies()-&gt;update('uuid', [
    'name' =&gt; 'Acme Corp Ltd'
]);
</code></pre>
<h3><code>delete()</code></h3>
<p>Delete a resource.</p>
<pre><code class="language-php">Teamleader::companies()-&gt;delete('uuid');
</code></pre>
<h2>Resource Capabilities</h2>
<p>Not all resources support all methods. Each resource declares its capabilities:</p>
<pre><code class="language-php">// Check resource capabilities
$capabilities = Teamleader::companies()-&gt;getCapabilities();

// Returns:
[
    'supports_pagination' =&gt; true,
    'supports_filtering' =&gt; true,
    'supports_sorting' =&gt; true,
    'supports_sideloading' =&gt; true,
    'supports_creation' =&gt; true,
    'supports_update' =&gt; true,
    'supports_deletion' =&gt; true,
    'supports_batch' =&gt; false,
    'default_includes' =&gt; [],
    'endpoint' =&gt; 'companies'
]
</code></pre>
<h3>Capability Matrix</h3>

Resource | Create | Read | Update | Delete | Filter | Sort | Sideload
-- | -- | -- | -- | -- | -- | -- | --
Companies | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅
Contacts | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅
Deals | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅
Users | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅
Departments | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌
Custom Fields | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌


<h2>Method Patterns</h2>
<h3>Filtering Pattern</h3>
<p>Resources use a consistent filtering pattern:</p>
<pre><code class="language-php">// Basic filter
$companies = Teamleader::companies()-&gt;list([
    'status' =&gt; 'active'
]);

// Multiple filters
$companies = Teamleader::companies()-&gt;list([
    'status' =&gt; 'active',
    'tags' =&gt; ['vip', 'enterprise'],
    'updated_since' =&gt; '2024-01-01'
]);

// Complex filters
$companies = Teamleader::companies()-&gt;list([
    'email' =&gt; [
        'type' =&gt; 'primary',
        'email' =&gt; 'info@example.com'
    ]
]);
</code></pre>
<h3>Sorting Pattern</h3>
<pre><code class="language-php">// Simple sort
$companies = Teamleader::companies()-&gt;list([], [
    'sort' =&gt; 'name'
]);

// Detailed sort
$companies = Teamleader::companies()-&gt;list([], [
    'sort' =&gt; [
        ['field' =&gt; 'name', 'order' =&gt; 'asc']
    ]
]);

// Multiple sort fields
$companies = Teamleader::companies()-&gt;list([], [
    'sort' =&gt; [
        ['field' =&gt; 'status', 'order' =&gt; 'asc'],
        ['field' =&gt; 'name', 'order' =&gt; 'asc']
    ]
]);
</code></pre>
<h3>Pagination Pattern</h3>
<pre><code class="language-php">// Custom page size
$companies = Teamleader::companies()-&gt;list([], [
    'page_size' =&gt; 100
]);

// Specific page
$companies = Teamleader::companies()-&gt;list([], [
    'page_size' =&gt; 50,
    'page_number' =&gt; 2
]);

// Paginate through all results
$allItems = [];
$page = 1;

do {
    $response = Teamleader::companies()-&gt;list([], [
        'page_size' =&gt; 100,
        'page_number' =&gt; $page
    ]);
    
    $allItems = array_merge($allItems, $response['data']);
    $hasMore = count($response['data']) === 100;
    $page++;
} while ($hasMore);
</code></pre>
<h3>Sideloading Pattern</h3>
<pre><code class="language-php">// Single include
$company = Teamleader::companies()
    -&gt;with('responsible_user')
    -&gt;info('uuid');

// Multiple includes
$company = Teamleader::companies()
    -&gt;with('responsible_user,addresses,business_type')
    -&gt;info('uuid');

// Chained includes
$company = Teamleader::companies()
    -&gt;with('responsible_user')
    -&gt;with('addresses')
    -&gt;info('uuid');

// Array of includes
$company = Teamleader::companies()
    -&gt;with(['responsible_user', 'addresses'])
    -&gt;info('uuid');
</code></pre>
<h2>Fluent Interface</h2>
<p>Resources support a fluent interface for readable, chainable operations:</p>
<pre><code class="language-php">// Chain multiple operations
$companies = Teamleader::companies()
    -&gt;with('responsible_user,addresses')
    -&gt;list(['status' =&gt; 'active'], [
        'page_size' =&gt; 50,
        'sort' =&gt; 'name'
    ]);

// Build queries progressively
$query = Teamleader::deals()
    -&gt;withCustomer()
    -&gt;withResponsibleUser();

if ($includePhase) {
    $query-&gt;with('phase');
}

$deals = $query-&gt;list(['status' =&gt; 'open']);
</code></pre>
<h3>Helper Methods</h3>
<p>Many resources provide convenience methods:</p>
<pre><code class="language-php">// Status helpers
$activeUsers = Teamleader::users()-&gt;active();
$archivedDepartments = Teamleader::departments()-&gt;archived();

// Search helpers
$companies = Teamleader::companies()-&gt;search('Acme');
$contacts = Teamleader::contacts()-&gt;byEmail('john@example.com');

// Relationship helpers
$contacts = Teamleader::contacts()-&gt;forCompany('company-uuid');
$notes = Teamleader::notes()-&gt;forDeal('deal-uuid');

// Sideloading helpers
$company = Teamleader::companies()
    -&gt;withAddresses()
    -&gt;withResponsibleUser()
    -&gt;info('uuid');
</code></pre>
<h2>Error Handling</h2>
<p>All resources use consistent error handling:</p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\TeamleaderException;

try {
    $company = Teamleader::companies()-&gt;create([
        'name' =&gt; 'Acme Corp'
    ]);
} catch (TeamleaderException $e) {
    // Access error details
    $statusCode = $e-&gt;getCode();
    $message = $e-&gt;getMessage();
    $details = $e-&gt;getDetails();
    
    // Handle specific errors
    if ($statusCode === 422) {
        // Validation error
        Log::warning('Validation failed', $details);
    } elseif ($statusCode === 404) {
        // Resource not found
        return response()-&gt;json(['error' =&gt; 'Not found'], 404);
    } else {
        // Other error
        Log::error('API error', [
            'code' =&gt; $statusCode,
            'message' =&gt; $message
        ]);
    }
}
</code></pre>
<h2>Resource Categories</h2>
<p>Resources are organized into logical categories:</p>
<h3>CRM Resources</h3>
<ul>
<li><code>companies()</code> - Company management</li>
<li><code>contacts()</code> - Contact management</li>
<li><code>businessTypes()</code> - Business type information</li>
<li><code>tags()</code> - Tag management</li>
<li><code>addresses()</code> - Address/location information</li>
</ul>
<blockquote>
<p><strong>New in v1.2:</strong> <code>contacts()</code> exposes <code>uploadAvatar(string $id, string $fileId)</code> and <code>companies()</code> exposes <code>uploadLogo(string $id, string $fileId)</code> for attaching files as profile images.</p>
</blockquote>
<h3>Deal Resources</h3>
<ul>
<li><code>deals()</code> - Deal/opportunity management</li>
<li><code>quotations()</code> - Quotation management</li>
<li><code>orders()</code> - Order management</li>
<li><code>dealPhases()</code> - Deal phase configuration</li>
<li><code>dealPipelines()</code> - Pipeline management</li>
<li><code>dealSources()</code> - Deal source tracking</li>
<li><code>lostReasons()</code> - Lost reason management</li>
</ul>
<h3>Invoicing Resources</h3>
<ul>
<li><code>invoices()</code> - Invoice management</li>
<li><code>creditnotes()</code> - Credit note management</li>
<li><code>paymentMethods()</code> - Payment method information</li>
<li><code>paymentTerms()</code> - Payment term configuration</li>
<li><code>subscriptions()</code> - Subscription management</li>
<li><code>taxRates()</code> - Tax rate information</li>
<li><code>withholdingTaxRates()</code> - Withholding tax rates</li>
<li><code>commercialDiscounts()</code> - Discount management</li>
</ul>
<h3>General Resources</h3>
<ul>
<li><code>users()</code> - User management</li>
<li><code>departments()</code> - Department information</li>
<li><code>teams()</code> - Team management</li>
<li><code>customFields()</code> - Custom field definitions</li>
<li><code>workTypes()</code> - Work type categories</li>
<li><code>notes()</code> - Note management</li>
</ul>
<h3>Project Resources</h3>
<ul>
<li><code>projects()</code> - Project management</li>
<li><code>projectLines()</code> - Project line items</li>
<li><code>tasks()</code> - Task management</li>
<li><code>materials()</code> - Material tracking</li>
</ul>
<h3>Planning Resources</h3>
<ul>
<li><code>reservations()</code> - Planning reservation management (list, create, update, delete)</li>
<li><code>userAvailability()</code> - User availability queries (daily and total)</li>
<li><code>plannableItems()</code> - Browse plannable items available for scheduling</li>
</ul>
<h3>Other Resources</h3>
<ul>
<li><code>webhooks()</code> - Webhook management</li>
<li><code>files()</code> - File management</li>
<li><code>tickets()</code> - Ticket system</li>
</ul>
<h2>Best Practices</h2>
<h3>1. Check Capabilities Before Use</h3>
<pre><code class="language-php">$capabilities = Teamleader::customFields()-&gt;getCapabilities();

if ($capabilities['supports_creation']) {
    // Can create
    $field = Teamleader::customFields()-&gt;create($data);
} else {
    // Cannot create
    Log::info('Custom fields cannot be created via API');
}
</code></pre>
<h3>2. Use Helper Methods</h3>
<pre><code class="language-php">// Good: Readable and clear
$activeCompanies = Teamleader::companies()-&gt;active();

// Less ideal: More verbose
$activeCompanies = Teamleader::companies()-&gt;list([
    'status' =&gt; 'active'
]);
</code></pre>
<h3>3. Leverage Sideloading</h3>
<pre><code class="language-php">// Good: One API call
$company = Teamleader::companies()
    -&gt;with('responsible_user,addresses')
    -&gt;info('uuid');

// Bad: Three API calls
$company = Teamleader::companies()-&gt;info('uuid');
$user = Teamleader::users()-&gt;info($company['data']['responsible_user']['id']);
$addresses = $company['data']['addresses']; // If even available
</code></pre>
<h3>4. Handle Pagination Properly</h3>
<pre><code class="language-php">// Good: Handle all pages
function getAllDeals() {
    $allDeals = [];
    $page = 1;
    
    do {
        $response = Teamleader::deals()-&gt;list([], [
            'page_size' =&gt; 100,
            'page_number' =&gt; $page
        ]);
        
        $allDeals = array_merge($allDeals, $response['data']);
        $page++;
    } while (!empty($response['data']) &amp;&amp; count($response['data']) === 100);
    
    return $allDeals;
}

// Bad: Only first page
$deals = Teamleader::deals()-&gt;list();
</code></pre>
<h3>5. Cache Read-Only Resources</h3>
<pre><code class="language-php">// Good: Cache static data
$businessTypes = Cache::remember('business_types', 7200, function() {
    return Teamleader::businessTypes()-&gt;list();
});

// Bad: Fetch every time
$businessTypes = Teamleader::businessTypes()-&gt;list();
</code></pre>
<h2>Advanced Usage</h2>
<h3>Dynamic Resource Access</h3>
<pre><code class="language-php">// Access resources dynamically
$resourceName = 'companies';
$resource = Teamleader::$resourceName();

// Or using magic method
$resource = Teamleader::{$resourceName}();
</code></pre>
<h3>Custom Resource Wrappers</h3>
<pre><code class="language-php">class CompanyRepository
{
    public function findByVatNumber($vatNumber)
    {
        $companies = Teamleader::companies()-&gt;byVatNumber($vatNumber);
        return $companies['data'][0] ?? null;
    }
    
    public function getActiveWithUsers()
    {
        return Teamleader::companies()
            -&gt;withResponsibleUser()
            -&gt;list(['status' =&gt; 'active']);
    }
}
</code></pre>
<h3>Resource Introspection</h3>
<pre><code class="language-php">// Get resource documentation
$docs = Teamleader::companies()-&gt;getDocumentation();

// Returns comprehensive information:
[
    'resource' =&gt; 'Companies',
    'endpoint' =&gt; 'companies',
    'description' =&gt; 'Manage companies in Teamleader Focus',
    'capabilities' =&gt; [...],
    'methods' =&gt; [...],
    'common_filters' =&gt; [...],
    'available_includes' =&gt; [...],
    'usage_examples' =&gt; [...]
]
</code></pre>
<h3>Batch Operations</h3>
<p>Some resources support batch operations:</p>
<pre><code class="language-php">// Check if batch is supported
if (Teamleader::companies()-&gt;getCapabilities()['supports_batch']) {
    // Perform batch operation
    $result = Teamleader::companies()-&gt;batch('create', [
        ['name' =&gt; 'Company 1'],
        ['name' =&gt; 'Company 2'],
        ['name' =&gt; 'Company 3']
    ]);
}
</code></pre>
<h2>Testing with Resources</h2>
<pre><code class="language-php">use Tests\TestCase;
use McoreServices\TeamleaderSDK\Facades\Teamleader;

class CompanyResourceTest extends TestCase
{
    public function test_can_list_companies()
    {
        $companies = Teamleader::companies()-&gt;list();
        
        $this-&gt;assertIsArray($companies);
        $this-&gt;assertArrayHasKey('data', $companies);
    }
    
    public function test_can_filter_companies()
    {
        $activeCompanies = Teamleader::companies()-&gt;list([
            'status' =&gt; 'active'
        ]);
        
        foreach ($activeCompanies['data'] as $company) {
            $this-&gt;assertEquals('active', $company['status']);
        }
    }
    
    public function test_can_sideload_relationships()
    {
        $company = Teamleader::companies()
            -&gt;withResponsibleUser()
            -&gt;info('test-company-uuid');
        
        $this-&gt;assertArrayHasKey('responsible_user', $company['data']);
    }
}
</code></pre>
<h2>Resource Development</h2>
<p>When extending the SDK with custom resources:</p>
<pre><code class="language-php">namespace App\TeamleaderResources;

use McoreServices\TeamleaderSDK\Resources\Resource;

class CustomResource extends Resource
{
    protected string $description = 'My custom resource';
    
    // Set capabilities
    protected bool $supportsCreation = true;
    protected bool $supportsUpdate = true;
    protected bool $supportsDeletion = false;
    
    // Define available includes
    protected array $availableIncludes = [
        'related_data'
    ];
    
    // Define common filters
    protected array $commonFilters = [
        'status' =&gt; 'Filter by status',
        'type' =&gt; 'Filter by type'
    ];
    
    // Implement required method
    protected function getBasePath(): string
    {
        return 'customResource';
    }
    
    // Add custom methods
    public function customMethod()
    {
        return $this-&gt;api-&gt;request('POST', $this-&gt;getBasePath() . '.customAction');
    }
}
</code></pre>
<h2>See Also</h2>
<ul>
<li>[[Usage]] - General SDK usage</li>
<li>[[Filtering]] - Advanced filtering techniques</li>
<li>[[Sideloading]] - Efficiently load related data</li>
<li>Individual resource documentation in their respective categories</li>
</ul></body></html># Resources

Understanding the resource architecture of the Teamleader SDK.

## Overview

The Teamleader SDK is built around a resource-based architecture. Each resource represents a specific entity type in Teamleader (companies, contacts, deals, invoices, etc.) and provides methods to interact with that entity through the Teamleader API.

This document explains how resources work, common patterns across all resources, and how to effectively use them in your application.

## Navigation

- [[What is a Resource?](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#what-is-a-resource)](#what-is-a-resource)
- [[Common Methods](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#common-methods)](#common-methods)
- [[Resource Capabilities](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#resource-capabilities)](#resource-capabilities)
- [[Method Patterns](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#method-patterns)](#method-patterns)
- [[Fluent Interface](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#fluent-interface)](#fluent-interface)
- [[Error Handling](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#error-handling)](#error-handling)
- [[Resource Categories](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#resource-categories)](#resource-categories)
- [[Best Practices](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#best-practices)](#best-practices)
- [[Advanced Usage](https://claude.ai/chat/632b5cba-9076-4a82-8bc1-4155de25aaf8#advanced-usage)](#advanced-usage)

## What is a Resource?

A resource is a PHP class that represents a specific entity type in Teamleader and provides methods to interact with it. Each resource extends the base `Resource` class and implements specific functionality for its entity type.

### Resource Structure

```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

// Access a resource
$companies = Teamleader::companies();

// Call methods on the resource
$allCompanies = $companies->list();
$singleCompany = $companies->info('company-uuid');
```

### Base Resource Class

All resources inherit from the `Resource` base class, which provides:
- Common CRUD methods (`list`, `info`, `create`, `update`, `delete`)
- Filtering capabilities via `FilterTrait`
- Sideloading support
- Pagination handling
- Error handling
- Resource capability introspection

## Common Methods

Most resources implement these standard methods:

### `list()`

Retrieve a list of resources with optional filtering, sorting, and pagination.

```php
$resources = Teamleader::companies()->list(
    // Filters
    ['status' => 'active'],
    // Options
    ['page_size' => 50, 'page_number' => 1, 'sort' => 'name']
);
```

### `info()`

Get detailed information about a specific resource.

```php
$resource = Teamleader::companies()->info('uuid');

// With includes (sideloading)
$resource = Teamleader::companies()->info('uuid', 'responsible_user,addresses');
```

### `create()`

Create a new resource.

```php
$resource = Teamleader::companies()->create([
    'name' => 'Acme Corporation',
    'vat_number' => 'BE0123456789'
]);
```

### `update()`

Update an existing resource.

```php
$resource = Teamleader::companies()->update('uuid', [
    'name' => 'Acme Corp Ltd'
]);
```

### `delete()`

Delete a resource.

```php
Teamleader::companies()->delete('uuid');
```

## Resource Capabilities

Not all resources support all methods. Each resource declares its capabilities:

```php
// Check resource capabilities
$capabilities = Teamleader::companies()->getCapabilities();

// Returns:
[
    'supports_pagination' => true,
    'supports_filtering' => true,
    'supports_sorting' => true,
    'supports_sideloading' => true,
    'supports_creation' => true,
    'supports_update' => true,
    'supports_deletion' => true,
    'supports_batch' => false,
    'default_includes' => [],
    'endpoint' => 'companies'
]
```

### Capability Matrix

| Resource | Create | Read | Update | Delete | Filter | Sort | Sideload |
|----------|--------|------|--------|--------|--------|------|----------|
| Companies | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Contacts | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Deals | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Users | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Departments | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Custom Fields | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |

## Method Patterns

### Filtering Pattern

Resources use a consistent filtering pattern:

```php
// Basic filter
$companies = Teamleader::companies()->list([
    'status' => 'active'
]);

// Multiple filters
$companies = Teamleader::companies()->list([
    'status' => 'active',
    'tags' => ['vip', 'enterprise'],
    'updated_since' => '2024-01-01'
]);

// Complex filters
$companies = Teamleader::companies()->list([
    'email' => [
        'type' => 'primary',
        'email' => 'info@example.com'
    ]
]);
```

### Sorting Pattern

```php
// Simple sort
$companies = Teamleader::companies()->list([], [
    'sort' => 'name'
]);

// Detailed sort
$companies = Teamleader::companies()->list([], [
    'sort' => [
        ['field' => 'name', 'order' => 'asc']
    ]
]);

// Multiple sort fields
$companies = Teamleader::companies()->list([], [
    'sort' => [
        ['field' => 'status', 'order' => 'asc'],
        ['field' => 'name', 'order' => 'asc']
    ]
]);
```

### Pagination Pattern

```php
// Custom page size
$companies = Teamleader::companies()->list([], [
    'page_size' => 100
]);

// Specific page
$companies = Teamleader::companies()->list([], [
    'page_size' => 50,
    'page_number' => 2
]);

// Paginate through all results
$allItems = [];
$page = 1;

do {
    $response = Teamleader::companies()->list([], [
        'page_size' => 100,
        'page_number' => $page
    ]);
    
    $allItems = array_merge($allItems, $response['data']);
    $hasMore = count($response['data']) === 100;
    $page++;
} while ($hasMore);
```

### Sideloading Pattern

```php
// Single include
$company = Teamleader::companies()
    ->with('responsible_user')
    ->info('uuid');

// Multiple includes
$company = Teamleader::companies()
    ->with('responsible_user,addresses,business_type')
    ->info('uuid');

// Chained includes
$company = Teamleader::companies()
    ->with('responsible_user')
    ->with('addresses')
    ->info('uuid');

// Array of includes
$company = Teamleader::companies()
    ->with(['responsible_user', 'addresses'])
    ->info('uuid');
```

## Fluent Interface

Resources support a fluent interface for readable, chainable operations:

```php
// Chain multiple operations
$companies = Teamleader::companies()
    ->with('responsible_user,addresses')
    ->list(['status' => 'active'], [
        'page_size' => 50,
        'sort' => 'name'
    ]);

// Build queries progressively
$query = Teamleader::deals()
    ->withCustomer()
    ->withResponsibleUser();

if ($includePhase) {
    $query->with('phase');
}

$deals = $query->list(['status' => 'open']);
```

### Helper Methods

Many resources provide convenience methods:

```php
// Status helpers
$activeUsers = Teamleader::users()->active();
$archivedDepartments = Teamleader::departments()->archived();

// Search helpers
$companies = Teamleader::companies()->search('Acme');
$contacts = Teamleader::contacts()->byEmail('john@example.com');

// Relationship helpers
$contacts = Teamleader::contacts()->forCompany('company-uuid');
$notes = Teamleader::notes()->forDeal('deal-uuid');

// Sideloading helpers
$company = Teamleader::companies()
    ->withAddresses()
    ->withResponsibleUser()
    ->info('uuid');
```

## Error Handling

All resources use consistent error handling:

```php
use McoreServices\TeamleaderSDK\Exceptions\TeamleaderException;

try {
    $company = Teamleader::companies()->create([
        'name' => 'Acme Corp'
    ]);
} catch (TeamleaderException $e) {
    // Access error details
    $statusCode = $e->getCode();
    $message = $e->getMessage();
    $details = $e->getDetails();
    
    // Handle specific errors
    if ($statusCode === 422) {
        // Validation error
        Log::warning('Validation failed', $details);
    } elseif ($statusCode === 404) {
        // Resource not found
        return response()->json(['error' => 'Not found'], 404);
    } else {
        // Other error
        Log::error('API error', [
            'code' => $statusCode,
            'message' => $message
        ]);
    }
}
```

## Resource Categories

Resources are organized into logical categories:

### CRM Resources
- `companies()` - Company management
- `contacts()` - Contact management
- `businessTypes()` - Business type information
- `tags()` - Tag management
- `addresses()` - Address/location information

> **New in v1.2:** `contacts()` exposes `uploadAvatar(string $id, string $fileId)` and `companies()` exposes `uploadLogo(string $id, string $fileId)` for attaching files as profile images.

### Deal Resources
- `deals()` - Deal/opportunity management
- `quotations()` - Quotation management
- `orders()` - Order management
- `dealPhases()` - Deal phase configuration
- `dealPipelines()` - Pipeline management
- `dealSources()` - Deal source tracking
- `lostReasons()` - Lost reason management

### Invoicing Resources
- `invoices()` - Invoice management
- `creditnotes()` - Credit note management
- `paymentMethods()` - Payment method information
- `paymentTerms()` - Payment term configuration
- `subscriptions()` - Subscription management
- `taxRates()` - Tax rate information
- `withholdingTaxRates()` - Withholding tax rates
- `commercialDiscounts()` - Discount management

### General Resources
- `users()` - User management
- `departments()` - Department information
- `teams()` - Team management
- `customFields()` - Custom field definitions
- `workTypes()` - Work type categories
- `notes()` - Note management

### Project Resources
- `projects()` - Project management
- `projectLines()` - Project line items
- `tasks()` - Task management
- `materials()` - Material tracking

### Planning Resources
- `reservations()` - Planning reservation management (list, create, update, delete)
- `userAvailability()` - User availability queries (daily and total)
- `plannableItems()` - Browse plannable items available for scheduling

### Other Resources
- `webhooks()` - Webhook management
- `files()` - File management
- `tickets()` - Ticket system

## Best Practices

### 1. Check Capabilities Before Use

```php
$capabilities = Teamleader::customFields()->getCapabilities();

if ($capabilities['supports_creation']) {
    // Can create
    $field = Teamleader::customFields()->create($data);
} else {
    // Cannot create
    Log::info('Custom fields cannot be created via API');
}
```

### 2. Use Helper Methods

```php
// Good: Readable and clear
$activeCompanies = Teamleader::companies()->active();

// Less ideal: More verbose
$activeCompanies = Teamleader::companies()->list([
    'status' => 'active'
]);
```

### 3. Leverage Sideloading

```php
// Good: One API call
$company = Teamleader::companies()
    ->with('responsible_user,addresses')
    ->info('uuid');

// Bad: Three API calls
$company = Teamleader::companies()->info('uuid');
$user = Teamleader::users()->info($company['data']['responsible_user']['id']);
$addresses = $company['data']['addresses']; // If even available
```

### 4. Handle Pagination Properly

```php
// Good: Handle all pages
function getAllDeals() {
    $allDeals = [];
    $page = 1;
    
    do {
        $response = Teamleader::deals()->list([], [
            'page_size' => 100,
            'page_number' => $page
        ]);
        
        $allDeals = array_merge($allDeals, $response['data']);
        $page++;
    } while (!empty($response['data']) && count($response['data']) === 100);
    
    return $allDeals;
}

// Bad: Only first page
$deals = Teamleader::deals()->list();
```

### 5. Cache Read-Only Resources

```php
// Good: Cache static data
$businessTypes = Cache::remember('business_types', 7200, function() {
    return Teamleader::businessTypes()->list();
});

// Bad: Fetch every time
$businessTypes = Teamleader::businessTypes()->list();
```

## Advanced Usage

### Dynamic Resource Access

```php
// Access resources dynamically
$resourceName = 'companies';
$resource = Teamleader::$resourceName();

// Or using magic method
$resource = Teamleader::{$resourceName}();
```

### Custom Resource Wrappers

```php
class CompanyRepository
{
    public function findByVatNumber($vatNumber)
    {
        $companies = Teamleader::companies()->byVatNumber($vatNumber);
        return $companies['data'][0] ?? null;
    }
    
    public function getActiveWithUsers()
    {
        return Teamleader::companies()
            ->withResponsibleUser()
            ->list(['status' => 'active']);
    }
}
```

### Resource Introspection

```php
// Get resource documentation
$docs = Teamleader::companies()->getDocumentation();

// Returns comprehensive information:
[
    'resource' => 'Companies',
    'endpoint' => 'companies',
    'description' => 'Manage companies in Teamleader Focus',
    'capabilities' => [...],
    'methods' => [...],
    'common_filters' => [...],
    'available_includes' => [...],
    'usage_examples' => [...]
]
```

### Batch Operations

Some resources support batch operations:

```php
// Check if batch is supported
if (Teamleader::companies()->getCapabilities()['supports_batch']) {
    // Perform batch operation
    $result = Teamleader::companies()->batch('create', [
        ['name' => 'Company 1'],
        ['name' => 'Company 2'],
        ['name' => 'Company 3']
    ]);
}
```

## Testing with Resources

```php
use Tests\TestCase;
use McoreServices\TeamleaderSDK\Facades\Teamleader;

class CompanyResourceTest extends TestCase
{
    public function test_can_list_companies()
    {
        $companies = Teamleader::companies()->list();
        
        $this->assertIsArray($companies);
        $this->assertArrayHasKey('data', $companies);
    }
    
    public function test_can_filter_companies()
    {
        $activeCompanies = Teamleader::companies()->list([
            'status' => 'active'
        ]);
        
        foreach ($activeCompanies['data'] as $company) {
            $this->assertEquals('active', $company['status']);
        }
    }
    
    public function test_can_sideload_relationships()
    {
        $company = Teamleader::companies()
            ->withResponsibleUser()
            ->info('test-company-uuid');
        
        $this->assertArrayHasKey('responsible_user', $company['data']);
    }
}
```

## Resource Development

When extending the SDK with custom resources:

```php
namespace App\TeamleaderResources;

use McoreServices\TeamleaderSDK\Resources\Resource;

class CustomResource extends Resource
{
    protected string $description = 'My custom resource';
    
    // Set capabilities
    protected bool $supportsCreation = true;
    protected bool $supportsUpdate = true;
    protected bool $supportsDeletion = false;
    
    // Define available includes
    protected array $availableIncludes = [
        'related_data'
    ];
    
    // Define common filters
    protected array $commonFilters = [
        'status' => 'Filter by status',
        'type' => 'Filter by type'
    ];
    
    // Implement required method
    protected function getBasePath(): string
    {
        return 'customResource';
    }
    
    // Add custom methods
    public function customMethod()
    {
        return $this->api->request('POST', $this->getBasePath() . '.customAction');
    }
}
```

## See Also

- [[Usage]] - General SDK usage
- [[Filtering]] - Advanced filtering techniques
- [[Sideloading]] - Efficiently load related data
- Individual resource documentation in their respective categories