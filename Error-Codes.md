<html><head></head><body><h1>Error Codes Reference</h1>
<p>Complete reference for all HTTP status codes and exceptions used by the Teamleader SDK.</p>
<h2>📊 Quick Reference Table</h2>

Code | Exception | Description | Retry? | Common Causes
-- | -- | -- | -- | --
400 | TeamleaderException | Bad Request | ❌ No | Invalid request format, missing required fields
401 | AuthenticationException | Unauthorized | ❌ No | Invalid or expired credentials, missing token
403 | AuthorizationException | Forbidden | ❌ No | Insufficient permissions, scope issues
404 | NotFoundException | Not Found | ❌ No | Resource doesn't exist, wrong UUID
422 | ValidationException | Validation Failed | ❌ No | Invalid field values, data type mismatch
429 | RateLimitExceededException | Too Many Requests | ✅ Yes | Rate limit exceeded
500 | ServerException | Internal Server Error | ✅ Yes | Teamleader server issue
502 | ServerException | Bad Gateway | ✅ Yes | Teamleader gateway issue
503 | ServerException | Service Unavailable | ✅ Yes | Teamleader maintenance or overload
504 | ServerException | Gateway Timeout | ✅ Yes | Request timeout at gateway
0 | ConnectionException | Connection Failed | ✅ Yes | Network issue, DNS failure


<h2>🔴 Client Errors (4xx)</h2>
<h3>400 - Bad Request</h3>
<p><strong>Exception:</strong> <code>TeamleaderException</code><br>
<strong>Retry:</strong> No<br>
<strong>Description:</strong> The request was malformed or contains invalid syntax.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Invalid JSON syntax</li>
<li>Missing required parameters</li>
<li>Incorrect parameter types</li>
<li>Malformed date formats</li>
</ul>
<p><strong>Example Response:</strong></p>
<pre><code class="language-json">{
  "errors": [
    {
      "title": "Invalid JSON format"
    }
  ]
}
</code></pre>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">try {
    $company = Teamleader::companies()-&gt;create($data);
} catch (TeamleaderException $e) {
    if ($e-&gt;getCode() === 400) {
        Log::error('Bad request', [
            'errors' =&gt; $e-&gt;getAllErrors(),
            'data' =&gt; $data
        ]);
        
        // Fix the data structure and retry
    }
}
</code></pre>
<hr>
<h3>401 - Unauthorized</h3>
<p><strong>Exception:</strong> <code>AuthenticationException</code><br>
<strong>Retry:</strong> No<br>
<strong>Description:</strong> Authentication failed or access token is invalid/expired.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Access token expired</li>
<li>Invalid access token</li>
<li>Access token revoked</li>
<li>Missing Authorization header</li>
<li>Failed token refresh</li>
</ul>
<p><strong>Example Response:</strong></p>
<pre><code class="language-json">{
  "error": "invalid_token",
  "error_description": "The access token provided is invalid"
}
</code></pre>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\AuthenticationException;

try {
    $companies = Teamleader::companies()-&gt;list();
} catch (AuthenticationException $e) {
    // Redirect to re-authenticate
    Log::warning('Authentication failed, redirecting to OAuth');
    return redirect()-&gt;route('teamleader.authorize');
}
</code></pre>
<p><strong>Prevention:</strong></p>
<ul>
<li>The SDK automatically refreshes tokens</li>
<li>Use <code>Teamleader::isAuthenticated()</code> before making requests</li>
<li>Handle authentication in middleware</li>
</ul>
<hr>
<h3>403 - Forbidden</h3>
<p><strong>Exception:</strong> <code>AuthorizationException</code><br>
<strong>Retry:</strong> No<br>
<strong>Description:</strong> Request was valid but server refuses to authorize it.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Insufficient OAuth scopes</li>
<li>Account doesn't have feature enabled</li>
<li>User lacks permission for the resource</li>
<li>Attempting to modify read-only data</li>
</ul>
<p><strong>Example Response:</strong></p>
<pre><code class="language-json">{
  "errors": [
    {
      "title": "Insufficient permissions"
    }
  ]
}
</code></pre>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\AuthorizationException;

try {
    $invoice = Teamleader::invoices()-&gt;book($invoiceId);
} catch (AuthorizationException $e) {
    Log::warning('User lacks permission', [
        'user_id' =&gt; auth()-&gt;id(),
        'action' =&gt; 'book_invoice',
        'invoice_id' =&gt; $invoiceId
    ]);
    
    return response()-&gt;json([
        'error' =&gt; 'You do not have permission to book invoices'
    ], 403);
}
</code></pre>
<p><strong>Resolution:</strong></p>
<ul>
<li>Check OAuth scopes in your Teamleader app settings</li>
<li>Verify user permissions in Teamleader</li>
<li>Contact Teamleader support if feature should be available</li>
</ul>
<hr>
<h3>404 - Not Found</h3>
<p><strong>Exception:</strong> <code>NotFoundException</code><br>
<strong>Retry:</strong> No<br>
<strong>Description:</strong> The requested resource doesn't exist.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Incorrect UUID</li>
<li>Resource was deleted</li>
<li>Typo in endpoint or ID</li>
<li>Wrong resource type for ID</li>
</ul>
<p><strong>Example Response:</strong></p>
<pre><code class="language-json">{
  "errors": [
    {
      "title": "Resource not found"
    }
  ]
}
</code></pre>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\NotFoundException;

try {
    $company = Teamleader::companies()-&gt;info($companyId);
} catch (NotFoundException $e) {
    Log::info('Company not found', ['id' =&gt; $companyId]);
    
    // Try to find by alternative identifier
    $companies = Teamleader::companies()-&gt;byVatNumber($vatNumber);
    
    if (empty($companies['data'])) {
        abort(404, 'Company not found');
    }
}
</code></pre>
<hr>
<h3>422 - Unprocessable Entity</h3>
<p><strong>Exception:</strong> <code>ValidationException</code><br>
<strong>Retry:</strong> No<br>
<strong>Description:</strong> Request was well-formed but contains semantic errors.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Invalid field values</li>
<li>Business rule violations</li>
<li>Required field missing</li>
<li>Field value out of range</li>
<li>Invalid email format</li>
<li>Invalid date format</li>
</ul>
<p><strong>Example Response:</strong></p>
<pre><code class="language-json">{
  "errors": [
    {
      "title": "Validation failed",
      "detail": {
        "email": ["The email field must be a valid email address"]
      }
    }
  ]
}
</code></pre>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\ValidationException;

try {
    $contact = Teamleader::contacts()-&gt;create($data);
} catch (ValidationException $e) {
    // Get all validation errors
    $errors = $e-&gt;getAllErrors();
    
    // Log for debugging
    Log::error('Validation failed', [
        'errors' =&gt; $errors,
        'data' =&gt; $data
    ]);
    
    // Return to user
    return back()-&gt;withErrors([
        'teamleader' =&gt; 'Validation failed: ' . implode(', ', $errors)
    ])-&gt;withInput();
}
</code></pre>
<p><strong>Prevention:</strong></p>
<ul>
<li>Validate data before sending to API</li>
<li>Check required fields</li>
<li>Validate email formats</li>
<li>Validate date formats (ISO 8601)</li>
<li>Check data types match API expectations</li>
</ul>
<hr>
<h3>429 - Too Many Requests</h3>
<p><strong>Exception:</strong> <code>RateLimitExceededException</code><br>
<strong>Retry:</strong> Yes (after delay)<br>
<strong>Description:</strong> Rate limit exceeded.</p>
<p><strong>Rate Limits:</strong></p>
<ul>
<li><strong>200 requests per minute</strong> (sliding window)</li>
<li>Headers indicate limit status</li>
<li>SDK automatically throttles</li>
</ul>
<p><strong>Response Headers:</strong></p>
<pre><code>X-RateLimit-Limit: 200
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1634567890
Retry-After: 30
</code></pre>
<p><strong>Example Response:</strong></p>
<pre><code class="language-json">{
  "errors": [
    {
      "title": "Rate limit exceeded"
    }
  ]
}
</code></pre>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\RateLimitExceededException;

try {
    $companies = Teamleader::companies()-&gt;list();
} catch (RateLimitExceededException $e) {
    $retryAfter = $e-&gt;getRetryAfter(); // seconds
    $resetTime = $e-&gt;getResetTime(); // Unix timestamp
    
    Log::warning('Rate limit exceeded', [
        'retry_after' =&gt; $retryAfter,
        'reset_time' =&gt; date('Y-m-d H:i:s', $resetTime)
    ]);
    
    // Wait and retry
    sleep($retryAfter);
    return Teamleader::companies()-&gt;list();
}
</code></pre>
<p><strong>Prevention:</strong>
The SDK automatically handles rate limiting:</p>
<ul>
<li>Monitors request count</li>
<li>Applies throttling at 70% capacity</li>
<li>Respects <code>Retry-After</code> headers</li>
<li>Implements exponential backoff</li>
</ul>
<p>Check rate limit status:</p>
<pre><code class="language-php">$stats = Teamleader::getRateLimitStats();

if ($stats['usage_percentage'] &gt; 80) {
    Log::warning('Approaching rate limit', $stats);
}
</code></pre>
<h2>🔴 Server Errors (5xx)</h2>
<h3>500 - Internal Server Error</h3>
<p><strong>Exception:</strong> <code>ServerException</code><br>
<strong>Retry:</strong> Yes (with exponential backoff)<br>
<strong>Description:</strong> Teamleader server encountered an error.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Teamleader API bug</li>
<li>Database issue on Teamleader side</li>
<li>Unexpected error in Teamleader's code</li>
</ul>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\ServerException;

try {
    $deal = Teamleader::deals()-&gt;create($data);
} catch (ServerException $e) {
    Log::critical('Teamleader server error', [
        'status_code' =&gt; $e-&gt;getCode(),
        'message' =&gt; $e-&gt;getMessage()
    ]);
    
    // The SDK automatically retries
    // If retries exhausted, queue for later
    dispatch(new CreateDealJob($data))-&gt;delay(now()-&gt;addMinutes(5));
}
</code></pre>
<hr>
<h3>502 - Bad Gateway</h3>
<p><strong>Exception:</strong> <code>ServerException</code><br>
<strong>Retry:</strong> Yes<br>
<strong>Description:</strong> Teamleader gateway received invalid response.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Teamleader backend server issue</li>
<li>Load balancer problem</li>
<li>Gateway configuration issue</li>
</ul>
<hr>
<h3>503 - Service Unavailable</h3>
<p><strong>Exception:</strong> <code>ServerException</code><br>
<strong>Retry:</strong> Yes<br>
<strong>Description:</strong> Teamleader service temporarily unavailable.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Scheduled maintenance</li>
<li>Temporary overload</li>
<li>Deployment in progress</li>
</ul>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">try {
    $result = Teamleader::invoices()-&gt;list();
} catch (ServerException $e) {
    if ($e-&gt;getCode() === 503) {
        // Service temporarily unavailable
        // Schedule for later processing
        Cache::put('teamleader_unavailable', true, 300);
        
        return response()-&gt;json([
            'message' =&gt; 'Teamleader is temporarily unavailable. Please try again in a few minutes.'
        ], 503);
    }
}
</code></pre>
<hr>
<h3>504 - Gateway Timeout</h3>
<p><strong>Exception:</strong> <code>ServerException</code><br>
<strong>Retry:</strong> Yes<br>
<strong>Description:</strong> Gateway timeout waiting for Teamleader response.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Request took too long to process</li>
<li>Network latency</li>
<li>Large dataset processing</li>
</ul>
<h2>🔌 Connection Errors</h2>
<h3>Connection Failed</h3>
<p><strong>Exception:</strong> <code>ConnectionException</code><br>
<strong>Retry:</strong> Yes<br>
<strong>Description:</strong> Failed to establish connection to Teamleader.</p>
<p><strong>Common Causes:</strong></p>
<ul>
<li>Network connectivity issues</li>
<li>DNS resolution failure</li>
<li>Firewall blocking requests</li>
<li>SSL/TLS handshake failure</li>
</ul>
<p><strong>Handling:</strong></p>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\ConnectionException;

try {
    $companies = Teamleader::companies()-&gt;list();
} catch (ConnectionException $e) {
    Log::error('Connection failed', [
        'message' =&gt; $e-&gt;getMessage(),
        'context' =&gt; $e-&gt;getContext()
    ]);
    
    // Check network connectivity
    // Notify monitoring system
    // Queue for retry
}
</code></pre>
<h2>🎯 Best Practices</h2>
<h3>Error Handling Strategy</h3>
<pre><code class="language-php">use McoreServices\TeamleaderSDK\Exceptions\{
    AuthenticationException,
    ValidationException,
    RateLimitExceededException,
    ServerException,
    TeamleaderException
};

try {
    $result = Teamleader::companies()-&gt;create($data);
    
} catch (ValidationException $e) {
    // User error - show validation messages
    return back()-&gt;withErrors($e-&gt;getAllErrors());
    
} catch (AuthenticationException $e) {
    // Auth issue - redirect to reconnect
    return redirect()-&gt;route('teamleader.authorize');
    
} catch (RateLimitExceededException $e) {
    // Rate limit - wait and retry or queue
    dispatch(new ProcessLater($data))-&gt;delay($e-&gt;getRetryAfter());
    
} catch (ServerException $e) {
    // Server issue - SDK auto-retries, then queue
    Log::critical('Server error after retries', ['error' =&gt; $e-&gt;getMessage()]);
    dispatch(new ProcessLater($data))-&gt;delay(now()-&gt;addMinutes(5));
    
} catch (TeamleaderException $e) {
    // General error - log and notify
    Log::error('Teamleader API error', [
        'code' =&gt; $e-&gt;getCode(),
        'message' =&gt; $e-&gt;getMessage()
    ]);
}
</code></pre>
<h3>Retry Logic</h3>
<p>The SDK implements automatic retry with exponential backoff for:</p>
<ul>
<li><code>ServerException</code> (500, 502, 503, 504)</li>
<li><code>RateLimitExceededException</code> (429)</li>
<li><code>ConnectionException</code></li>
</ul>
<p><strong>Default retry configuration:</strong></p>
<pre><code class="language-php">'api' =&gt; [
    'retry_attempts' =&gt; 3,
    'retry_delay' =&gt; 1000, // Base delay in milliseconds
]
</code></pre>
<p><strong>Exponential backoff formula:</strong></p>
<pre><code>delay = min(baseDelay * (2 ^ attempt) + jitter, maxDelay)
</code></pre>
<h3>Logging Strategy</h3>
<pre><code class="language-php">// Critical errors (requires immediate attention)
Log::critical('Authentication completely failed');

// Errors (abnormal conditions)
Log::error('API request failed after retries', $context);

// Warnings (unusual but handled)
Log::warning('Rate limit approaching', $stats);

// Info (notable events)
Log::info('Resource created successfully', ['id' =&gt; $id]);

// Debug (detailed information)
Log::debug('API request details', $requestData);
</code></pre>
<h3>Monitoring</h3>
<p>Track these metrics:</p>
<ul>
<li>Authentication failures</li>
<li>Rate limit hits</li>
<li>Server error frequency</li>
<li>Average response times</li>
<li>Retry success rates</li>
</ul>
<pre><code class="language-php">// Example monitoring
$stats = Teamleader::getRateLimitStats();

if ($stats['usage_percentage'] &gt; 90) {
    // Alert monitoring system
    alert('Teamleader rate limit critical');
}
</code></pre>
<h2>🆘 Getting Help</h2>
<p>If you encounter errors not covered here:</p>
<ol>
<li><strong>Check Logs</strong>: Review Laravel logs for detailed error information</li>
<li><strong>SDK Status</strong>: Run <code>php artisan teamleader:health</code></li>
<li><strong>Teamleader Status</strong>: Check <a href="https://status.teamleader.eu/">status.teamleader.eu</a></li>
<li><strong>Documentation</strong>: See <a href="https://developer.focus.teamleader.eu/">official API docs</a></li>
<li><strong>GitHub Issues</strong>: Search or create an issue</li>
<li><strong>Support</strong>: Contact help@mcore-services.be</li>
</ol>
<hr>
<p><strong>Last Updated:</strong> March 2026<br>
<strong>SDK Version:</strong> 1.2.0</p></body></html># Error Codes Reference

Complete reference for all HTTP status codes and exceptions used by the Teamleader SDK.

## 📊 Quick Reference Table

| Code | Exception | Description | Retry? | Common Causes |
|------|-----------|-------------|--------|---------------|
| 400 | `TeamleaderException` | Bad Request | ❌ No | Invalid request format, missing required fields |
| 401 | `AuthenticationException` | Unauthorized | ❌ No | Invalid or expired credentials, missing token |
| 403 | `AuthorizationException` | Forbidden | ❌ No | Insufficient permissions, scope issues |
| 404 | `NotFoundException` | Not Found | ❌ No | Resource doesn't exist, wrong UUID |
| 422 | `ValidationException` | Validation Failed | ❌ No | Invalid field values, data type mismatch |
| 429 | `RateLimitExceededException` | Too Many Requests | ✅ Yes | Rate limit exceeded |
| 500 | `ServerException` | Internal Server Error | ✅ Yes | Teamleader server issue |
| 502 | `ServerException` | Bad Gateway | ✅ Yes | Teamleader gateway issue |
| 503 | `ServerException` | Service Unavailable | ✅ Yes | Teamleader maintenance or overload |
| 504 | `ServerException` | Gateway Timeout | ✅ Yes | Request timeout at gateway |
| 0 | `ConnectionException` | Connection Failed | ✅ Yes | Network issue, DNS failure |

## 🔴 Client Errors (4xx)

### 400 - Bad Request

**Exception:** `TeamleaderException`  
**Retry:** No  
**Description:** The request was malformed or contains invalid syntax.

**Common Causes:**
- Invalid JSON syntax
- Missing required parameters
- Incorrect parameter types
- Malformed date formats

**Example Response:**
```json
{
  "errors": [
    {
      "title": "Invalid JSON format"
    }
  ]
}
```

**Handling:**
```php
try {
    $company = Teamleader::companies()->create($data);
} catch (TeamleaderException $e) {
    if ($e->getCode() === 400) {
        Log::error('Bad request', [
            'errors' => $e->getAllErrors(),
            'data' => $data
        ]);
        
        // Fix the data structure and retry
    }
}
```

---

### 401 - Unauthorized

**Exception:** `AuthenticationException`  
**Retry:** No  
**Description:** Authentication failed or access token is invalid/expired.

**Common Causes:**
- Access token expired
- Invalid access token
- Access token revoked
- Missing Authorization header
- Failed token refresh

**Example Response:**
```json
{
  "error": "invalid_token",
  "error_description": "The access token provided is invalid"
}
```

**Handling:**
```php
use McoreServices\TeamleaderSDK\Exceptions\AuthenticationException;

try {
    $companies = Teamleader::companies()->list();
} catch (AuthenticationException $e) {
    // Redirect to re-authenticate
    Log::warning('Authentication failed, redirecting to OAuth');
    return redirect()->route('teamleader.authorize');
}
```

**Prevention:**
- The SDK automatically refreshes tokens
- Use `Teamleader::isAuthenticated()` before making requests
- Handle authentication in middleware

---

### 403 - Forbidden

**Exception:** `AuthorizationException`  
**Retry:** No  
**Description:** Request was valid but server refuses to authorize it.

**Common Causes:**
- Insufficient OAuth scopes
- Account doesn't have feature enabled
- User lacks permission for the resource
- Attempting to modify read-only data

**Example Response:**
```json
{
  "errors": [
    {
      "title": "Insufficient permissions"
    }
  ]
}
```

**Handling:**
```php
use McoreServices\TeamleaderSDK\Exceptions\AuthorizationException;

try {
    $invoice = Teamleader::invoices()->book($invoiceId);
} catch (AuthorizationException $e) {
    Log::warning('User lacks permission', [
        'user_id' => auth()->id(),
        'action' => 'book_invoice',
        'invoice_id' => $invoiceId
    ]);
    
    return response()->json([
        'error' => 'You do not have permission to book invoices'
    ], 403);
}
```

**Resolution:**
- Check OAuth scopes in your Teamleader app settings
- Verify user permissions in Teamleader
- Contact Teamleader support if feature should be available

---

### 404 - Not Found

**Exception:** `NotFoundException`  
**Retry:** No  
**Description:** The requested resource doesn't exist.

**Common Causes:**
- Incorrect UUID
- Resource was deleted
- Typo in endpoint or ID
- Wrong resource type for ID

**Example Response:**
```json
{
  "errors": [
    {
      "title": "Resource not found"
    }
  ]
}
```

**Handling:**
```php
use McoreServices\TeamleaderSDK\Exceptions\NotFoundException;

try {
    $company = Teamleader::companies()->info($companyId);
} catch (NotFoundException $e) {
    Log::info('Company not found', ['id' => $companyId]);
    
    // Try to find by alternative identifier
    $companies = Teamleader::companies()->byVatNumber($vatNumber);
    
    if (empty($companies['data'])) {
        abort(404, 'Company not found');
    }
}
```

---

### 422 - Unprocessable Entity

**Exception:** `ValidationException`  
**Retry:** No  
**Description:** Request was well-formed but contains semantic errors.

**Common Causes:**
- Invalid field values
- Business rule violations
- Required field missing
- Field value out of range
- Invalid email format
- Invalid date format

**Example Response:**
```json
{
  "errors": [
    {
      "title": "Validation failed",
      "detail": {
        "email": ["The email field must be a valid email address"]
      }
    }
  ]
}
```

**Handling:**
```php
use McoreServices\TeamleaderSDK\Exceptions\ValidationException;

try {
    $contact = Teamleader::contacts()->create($data);
} catch (ValidationException $e) {
    // Get all validation errors
    $errors = $e->getAllErrors();
    
    // Log for debugging
    Log::error('Validation failed', [
        'errors' => $errors,
        'data' => $data
    ]);
    
    // Return to user
    return back()->withErrors([
        'teamleader' => 'Validation failed: ' . implode(', ', $errors)
    ])->withInput();
}
```

**Prevention:**
- Validate data before sending to API
- Check required fields
- Validate email formats
- Validate date formats (ISO 8601)
- Check data types match API expectations

---

### 429 - Too Many Requests

**Exception:** `RateLimitExceededException`  
**Retry:** Yes (after delay)  
**Description:** Rate limit exceeded.

**Rate Limits:**
- **200 requests per minute** (sliding window)
- Headers indicate limit status
- SDK automatically throttles

**Response Headers:**
```
X-RateLimit-Limit: 200
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1634567890
Retry-After: 30
```

**Example Response:**
```json
{
  "errors": [
    {
      "title": "Rate limit exceeded"
    }
  ]
}
```

**Handling:**
```php
use McoreServices\TeamleaderSDK\Exceptions\RateLimitExceededException;

try {
    $companies = Teamleader::companies()->list();
} catch (RateLimitExceededException $e) {
    $retryAfter = $e->getRetryAfter(); // seconds
    $resetTime = $e->getResetTime(); // Unix timestamp
    
    Log::warning('Rate limit exceeded', [
        'retry_after' => $retryAfter,
        'reset_time' => date('Y-m-d H:i:s', $resetTime)
    ]);
    
    // Wait and retry
    sleep($retryAfter);
    return Teamleader::companies()->list();
}
```

**Prevention:**
The SDK automatically handles rate limiting:
- Monitors request count
- Applies throttling at 70% capacity
- Respects `Retry-After` headers
- Implements exponential backoff

Check rate limit status:
```php
$stats = Teamleader::getRateLimitStats();

if ($stats['usage_percentage'] > 80) {
    Log::warning('Approaching rate limit', $stats);
}
```

## 🔴 Server Errors (5xx)

### 500 - Internal Server Error

**Exception:** `ServerException`  
**Retry:** Yes (with exponential backoff)  
**Description:** Teamleader server encountered an error.

**Common Causes:**
- Teamleader API bug
- Database issue on Teamleader side
- Unexpected error in Teamleader's code

**Handling:**
```php
use McoreServices\TeamleaderSDK\Exceptions\ServerException;

try {
    $deal = Teamleader::deals()->create($data);
} catch (ServerException $e) {
    Log::critical('Teamleader server error', [
        'status_code' => $e->getCode(),
        'message' => $e->getMessage()
    ]);
    
    // The SDK automatically retries
    // If retries exhausted, queue for later
    dispatch(new CreateDealJob($data))->delay(now()->addMinutes(5));
}
```

---

### 502 - Bad Gateway

**Exception:** `ServerException`  
**Retry:** Yes  
**Description:** Teamleader gateway received invalid response.

**Common Causes:**
- Teamleader backend server issue
- Load balancer problem
- Gateway configuration issue

---

### 503 - Service Unavailable

**Exception:** `ServerException`  
**Retry:** Yes  
**Description:** Teamleader service temporarily unavailable.

**Common Causes:**
- Scheduled maintenance
- Temporary overload
- Deployment in progress

**Handling:**
```php
try {
    $result = Teamleader::invoices()->list();
} catch (ServerException $e) {
    if ($e->getCode() === 503) {
        // Service temporarily unavailable
        // Schedule for later processing
        Cache::put('teamleader_unavailable', true, 300);
        
        return response()->json([
            'message' => 'Teamleader is temporarily unavailable. Please try again in a few minutes.'
        ], 503);
    }
}
```

---

### 504 - Gateway Timeout

**Exception:** `ServerException`  
**Retry:** Yes  
**Description:** Gateway timeout waiting for Teamleader response.

**Common Causes:**
- Request took too long to process
- Network latency
- Large dataset processing

## 🔌 Connection Errors

### Connection Failed

**Exception:** `ConnectionException`  
**Retry:** Yes  
**Description:** Failed to establish connection to Teamleader.

**Common Causes:**
- Network connectivity issues
- DNS resolution failure
- Firewall blocking requests
- SSL/TLS handshake failure

**Handling:**
```php
use McoreServices\TeamleaderSDK\Exceptions\ConnectionException;

try {
    $companies = Teamleader::companies()->list();
} catch (ConnectionException $e) {
    Log::error('Connection failed', [
        'message' => $e->getMessage(),
        'context' => $e->getContext()
    ]);
    
    // Check network connectivity
    // Notify monitoring system
    // Queue for retry
}
```

## 🎯 Best Practices

### Error Handling Strategy

```php
use McoreServices\TeamleaderSDK\Exceptions\{
    AuthenticationException,
    ValidationException,
    RateLimitExceededException,
    ServerException,
    TeamleaderException
};

try {
    $result = Teamleader::companies()->create($data);
    
} catch (ValidationException $e) {
    // User error - show validation messages
    return back()->withErrors($e->getAllErrors());
    
} catch (AuthenticationException $e) {
    // Auth issue - redirect to reconnect
    return redirect()->route('teamleader.authorize');
    
} catch (RateLimitExceededException $e) {
    // Rate limit - wait and retry or queue
    dispatch(new ProcessLater($data))->delay($e->getRetryAfter());
    
} catch (ServerException $e) {
    // Server issue - SDK auto-retries, then queue
    Log::critical('Server error after retries', ['error' => $e->getMessage()]);
    dispatch(new ProcessLater($data))->delay(now()->addMinutes(5));
    
} catch (TeamleaderException $e) {
    // General error - log and notify
    Log::error('Teamleader API error', [
        'code' => $e->getCode(),
        'message' => $e->getMessage()
    ]);
}
```

### Retry Logic

The SDK implements automatic retry with exponential backoff for:
- `ServerException` (500, 502, 503, 504)
- `RateLimitExceededException` (429)
- `ConnectionException`

**Default retry configuration:**
```php
'api' => [
    'retry_attempts' => 3,
    'retry_delay' => 1000, // Base delay in milliseconds
]
```

**Exponential backoff formula:**
```
delay = min(baseDelay * (2 ^ attempt) + jitter, maxDelay)
```

### Logging Strategy

```php
// Critical errors (requires immediate attention)
Log::critical('Authentication completely failed');

// Errors (abnormal conditions)
Log::error('API request failed after retries', $context);

// Warnings (unusual but handled)
Log::warning('Rate limit approaching', $stats);

// Info (notable events)
Log::info('Resource created successfully', ['id' => $id]);

// Debug (detailed information)
Log::debug('API request details', $requestData);
```

### Monitoring

Track these metrics:
- Authentication failures
- Rate limit hits
- Server error frequency
- Average response times
- Retry success rates

```php
// Example monitoring
$stats = Teamleader::getRateLimitStats();

if ($stats['usage_percentage'] > 90) {
    // Alert monitoring system
    alert('Teamleader rate limit critical');
}
```

## 🆘 Getting Help

If you encounter errors not covered here:

1. **Check Logs**: Review Laravel logs for detailed error information
2. **SDK Status**: Run `php artisan teamleader:health`
3. **Teamleader Status**: Check [[status.teamleader.eu](https://status.teamleader.eu/)](https://status.teamleader.eu)
4. **Documentation**: See [[official API docs](https://developer.focus.teamleader.eu/)](https://developer.focus.teamleader.eu/)
5. **GitHub Issues**: Search or create an issue
6. **Support**: Contact help@mcore-services.be

---

**Last Updated:** March 2026  
**SDK Version:** 1.2.0