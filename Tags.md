# Tags

Read tags in Teamleader Focus.

## Overview

The Tags resource lets you list and paginate through the tags that exist in your account. Tags have no UUID — they are identified only by their string value. They are created automatically when you apply them to an entity (company or contact) and are removed automatically when no longer used by any entity.

You cannot create, update, or delete tags through this resource.

Access via `Teamleader::tags()`.

> **`tags.list` has no filter object at all.** Passing filters throws since v2.2.0. Search is client-side — see [`search()`](#searchstring-query-bool-exactmatch--false).
>
> **The only sort field is `tag`, and the only order is `asc`.** Anything else throws. Before v2.2.0 the SDK silently rewrote your input to the supported value, so asking for descending order returned ascending with no indication.
>
> **There is no `info()` endpoint.** Individual tags cannot be fetched.

## Endpoint

`tags`

## Capabilities

| Capability | Supported |
|---|---|
| Pagination | ✅ Supported |
| Filtering | ❌ Not supported |
| Sorting | ✅ Supported (`tag` ascending only) |
| Sideloading | ❌ Not supported |
| Creation | ❌ (created via entity tagging) |
| Update | ❌ Not supported |
| Deletion | ❌ (removed when unused) |

---

## Methods

### `list(array $filters = [], array $options = [])`

Returns tags with pagination and sorting.

```php
use McoreServices\TeamleaderSDK\Facades\Teamleader;

// All tags (first page)
$tags = Teamleader::tags()->list();

// With pagination
$tags = Teamleader::tags()->list([], [
    'page_size'   => 50,
    'page_number' => 2,
]);

// Sorted — 'tag' / 'asc' are the only accepted values
$tags = Teamleader::tags()->list([], [
    'sort'       => 'tag',
    'sort_order' => 'asc',
]);
```

Filters throw, because the endpoint has no filter object:

```php
Teamleader::tags()->list(['tag' => 'VIP']);
// InvalidArgumentException: tags.list does not support filtering. Passed: tag.
// Call list() without filters; the endpoint returns every record.
```

So do unsupported sort values:

```php
Teamleader::tags()->list([], ['sort_order' => 'desc']);
// InvalidArgumentException: Invalid sort order: desc. tags.list accepts only
// 'asc' — the API does not support descending order on this endpoint.
```

### `info()`

**Not available.** Throws `InvalidArgumentException` — `tags.info` does not exist. Use `list()` or `search()`.

---

## Helper Methods

All search helpers are **client-side**: they call `all()` first, then filter in PHP. Each one therefore costs as many API requests as it takes to page through every tag.

### `all()`

Pages through everything automatically and returns a merged array. Uses page size 100 with a safety limit of 50 pages. Returns a custom structure, not the standard API response:

```php
$result = Teamleader::tags()->all();
// ['data' => [...all tags...], 'total_count' => 312]
```

### `search(string $query, bool $exactMatch = false)`

Partial matching by default; pass `true` for exact match. An empty query returns everything.

```php
// Partial match (default)
$tags = Teamleader::tags()->search('VIP');
// Matches: 'VIP', 'VIP Customer', 'VIP Partner'

// Exact match
$tags = Teamleader::tags()->search('VIP', true);
// Matches: 'VIP' only
```

Returns `['data' => [...], 'total_count' => n, 'query' => ..., 'exact_match' => bool]`.

### `containing(string $text)`

Alias for `search($text, false)`.

### `startingWith(string $prefix)`

Client-side prefix match.

```php
$tags = Teamleader::tags()->startingWith('VIP');
// ['data' => [...], 'total_count' => n, 'prefix' => 'VIP']
```

### `paginate(int $pageSize = 20, int $pageNumber = 1)`

Wraps `list()` and adds a computed `pagination` block:

```php
$page = Teamleader::tags()->paginate(50, 2);

$page['pagination'];
// [
//     'current_page'    => 2,
//     'per_page'        => 50,
//     'total_on_page'   => 50,
//     'has_more_pages'  => true,
// ]
```

> That `pagination` key is **computed client-side** from the page size and the row count. The API sends no pagination metadata for tags, so `has_more_pages` is an inference from a full page, not a fact from the server. A complete final page reports `has_more_pages = true` and costs one extra empty request to disprove.

### `getStatistics()`

Client-side aggregate over `all()` — total count, average tag length, shortest and longest tag, and the five most common three-character prefixes.

```php
$stats = Teamleader::tags()->getStatistics();
// ['total_count' => 312, 'average_length' => 8.4, 'shortest_tag' => 'B2B',
//  'longest_tag' => 'Enterprise Customer 2026', 'most_common_prefixes' => [...]]
```

---

## Response Structure

### `list()` response

```php
[
    'data' => [
        ['tag' => 'Customer'],
        ['tag' => 'Decision Maker'],
        ['tag' => 'Enterprise'],
        ['tag' => 'Partner'],
        ['tag' => 'VIP'],
    ],
    'headers' => ['X-RateLimit-Remaining' => ['199'], /* ... */],
]
```

> **No UUID.** Tags have only a `tag` string field. Use the tag name as the identifier.
>
> **There is no `meta` block.** Earlier versions of this page showed one with `page` and `matches` — `tags.list` does not return pagination metadata. There is no total count, so the end of a list is a page shorter than the requested page size. `all()` handles this for you.

---

## How Tags Work

Tags are not managed through this resource. They are created when applied to an entity:

```php
// Creates the 'VIP' tag if it doesn't exist
Teamleader::companies()->tag('company-uuid', ['VIP']);

// Now visible via the Tags resource
$tags = Teamleader::tags()->list(); // includes 'VIP'
```

Tags are removed from the Tags list when no entity uses them any more.

### Entities that support tagging

| Entity | Methods |
|---|---|
| Companies | `tag()`, `untag()`, `manageTags()` |
| Contacts | `tag()`, `untag()`, `manageTags()` |

> **Deals cannot be tagged through the API.** Earlier versions of this page listed `Teamleader::deals()->tag()`, but `deals.tag` and `deals.untag` do not exist in the Teamleader API, and `deals.list` has no `tags` filter. Those methods were removed from the SDK — see [[Deals]].
>
> You can still set `tags` in the payload when creating a company or contact.

---

## Usage Examples

### Get all tags for a select list

```php
$result  = Teamleader::tags()->all();
$options = array_column($result['data'], 'tag', 'tag');
// ['VIP' => 'VIP', 'Partner' => 'Partner', ...]
```

### Cache the list

Every client-side helper pages through all tags, so on an account with hundreds of them this is worth caching:

```php
$tags = Cache::remember('tl_tags', 3600, fn () =>
    Teamleader::tags()->all()['data']
);
```

### Paginate manually

```php
$all  = [];
$page = 1;

do {
    $response = Teamleader::tags()->list([], [
        'page_size'   => 100,
        'page_number' => $page,
    ]);

    $all = array_merge($all, $response['data']);
    $page++;
} while (count($response['data']) === 100);
```

### Check whether a tag exists

```php
$result = Teamleader::tags()->search('VIP', true); // exact match
$exists = ! empty($result['data']);
```

---

## Error Handling

```php
use InvalidArgumentException;
use McoreServices\TeamleaderSDK\Exceptions\TeamleaderException;

// Filtering is not supported
try {
    Teamleader::tags()->list(['tag' => 'VIP']);
} catch (InvalidArgumentException $e) {
    // 'tags.list does not support filtering. Passed: tag. ...'
}

// Only 'tag' is sortable
try {
    Teamleader::tags()->list([], ['sort' => 'name']);
} catch (InvalidArgumentException $e) {
    // "Invalid sort field: name. tags.list accepts only 'tag'."
}

// Only ascending order
try {
    Teamleader::tags()->list([], ['sort_order' => 'desc']);
} catch (InvalidArgumentException $e) {
    // "Invalid sort order: desc. tags.list accepts only 'asc' ..."
}

// No info endpoint
try {
    Teamleader::tags()->info('VIP');
} catch (InvalidArgumentException $e) {
    // 'Tags do not support individual info requests. Use list() or search()
    //  to get tag information.'
}

try {
    $tags = Teamleader::tags()->list();
} catch (TeamleaderException $e) {
    Log::error('Teamleader error', ['message' => $e->getMessage()]);
}
```

---

## Related Resources

- [[Companies]] — `tag()`, `untag()`, `manageTags()` on companies
- [[Contacts]] — `tag()`, `untag()`, `manageTags()` on contacts
- [[Deals]] — Deals **cannot** be tagged; see the note above
- [[Units of Measure]] — Another read-only reference resource with client-side helpers
- [[Filtering]] — General filter reference