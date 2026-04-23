# HTTP Client

Symfony's **HTTP Client** component provides a flexible, async-capable client for making HTTP requests. It supports multiple adapters (cURL, native streams), handles redirects, retries, proxies, and integrates with the Symfony ecosystem. This chapter covers installation, configuration, scoping, authentication, uploads, cookies, redirects, retries, proxies, progress callbacks, certificates, SSRF handling, profiling, URI templates, performance, response processing, streaming, concurrency, caching, throttling, SSE, interoperability, extensibility, and testing.

## What You Will Learn

- How to install and configure the HTTP client
- How to make GET, POST, and other HTTP requests with full option control
- How to use scoped clients, authentication, query params, headers, and uploads
- How to handle cookies, redirects, retries, proxies, and progress callbacks
- How to secure against SSRF and configure certificates
- How to use profiling, URI templates, streaming, and concurrency
- How to integrate with PSR-18, test with mocks, and extend the client

## Prerequisites

You should understand HTTP basics (methods, headers, status codes). Familiarity with dependency injection is assumed.

---

## Concept: The HTTP Client

An HTTP client sends requests to remote servers and receives responses. Symfony's client wraps connection handling, timeouts, redirects, and retries behind a simple interface. You inject `HttpClientInterface`, call `request()`, and get a `ResponseInterface`. The client is asynchronous by default: `request()` returns immediately; blocking occurs only when you access response data.

---

## Context: Why Symfony's HTTP Client

PHP's `file_get_contents()` and raw cURL lack a consistent API and robust error handling. Symfony's client provides:

- A unified interface regardless of the underlying adapter (cURL or native streams)
- Streaming responses for large payloads
- Integration with the Symfony profiler and debugging tools
- Scoped clients for different services (base URLs, headers, auth)
- Automatic retries, proxy support, and SSRF protection

---

## Installation

```bash
composer require symfony/http-client
```

The component is often installed as a dependency of other bundles. In a Symfony application, the `http_client` service is autowired when you type-hint `HttpClientInterface`.

---

## Basic Usage

=== "The Code"

    ```php
    <?php

    namespace App\Service;

    use Symfony\Contracts\HttpClient\HttpClientInterface;

    class WeatherService
    {
        public function __construct(
            private readonly HttpClientInterface $httpClient,
        ) {}

        public function getTemperature(string $city): float
        {
            $response = $this->httpClient->request('GET', 'https://api.weather.example/v1/current', [
                'query' => ['city' => $city],
            ]);

            $data = $response->toArray();
            return $data['temperature'];
        }
    }
    ```

=== "The Explanation"

    - **HttpClientInterface**: Injected by Symfony. Use the interface, not a concrete class.
    - **request('GET', $url, $options)**: Sends a GET request. Options can include `query`, `headers`, `body`, `json`, etc.
    - **toArray()**: Decodes JSON response body and returns an array. Throws `ClientExceptionInterface` on non-2xx status or invalid JSON.

=== "The Terminal Output"

    ```bash
    # No direct output. The service can be used in a controller or command.
    ```

---

## Configuration

Configure global options in `config/packages/framework.php`:

=== "The Code"

    ```php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->httpClient()
            ->defaultOptions()
                ->maxRedirects(7)
                ->timeout(30)
            ->end()
            ->maxHostConnections(10);
    };
    ```

=== "The Explanation"

    - **defaultOptions**: Applied to all requests. Per-request options override these.
    - **maxRedirects**: Maximum redirects to follow (default 20). Set to 0 to disable.
    - **timeout**: Request timeout in seconds.
    - **maxHostConnections**: Maximum concurrent connections per host. Cannot be overridden per request.

---

## Scoped Clients

For APIs with a fixed base URL and common headers, define a scoped client:

=== "The Code"

    ```php
    <?php

    // config/packages/framework.php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->httpClient()
            ->scopedClient('api.weather')
                ->baseUri('https://api.weather.example')
                ->header('Accept', 'application/json')
                ->header('X-Api-Key', '%env(WEATHER_API_KEY)%')
            ->end()
            ->scopedClient('api.github')
                ->baseUri('https://api.github.com')
                ->header('Accept', 'application/vnd.github.v3+json')
                ->header('Authorization', 'token %env(GITHUB_TOKEN)%')
            ->end();
    };
    ```

=== "The Explanation"

    - **scopedClient($name)**: Creates a named client. Inject by service name or autowire alias.
    - **baseUri**: Relative URLs (e.g. `/v1/current`) are resolved against this.
    - **header**: Headers added to every request. Use `scope` instead of `baseUri` to match URLs by regex.

Inject and use:

```php
use Symfony\Component\DependencyInjection\Attribute\Autowire;

public function __construct(
    #[Autowire(service: 'api.weather')]
    private readonly HttpClientInterface $weatherClient,
) {}

// Relative URL resolved against base_uri
$response = $this->weatherClient->request('GET', '/v1/current', [
    'query' => ['city' => $city],
]);
```

---

## Authentication

=== "The Code"

    ```php
    <?php

    // HTTP Basic
    $response = $this->httpClient->request('GET', 'https://api.example.com/data', [
        'auth_basic' => ['username', 'password'],
        // or: 'auth_basic' => 'username:password',
    ]);

    // Bearer token
    $response = $this->httpClient->request('GET', 'https://api.example.com/data', [
        'auth_bearer' => $token,
    ]);

    // NTLM (requires cURL transport)
    $response = $this->httpClient->request('GET', 'https://api.example.com/data', [
        'auth_ntlm' => ['username', 'password'],
    ]);
    ```

=== "The Explanation"

    - **auth_basic**: Sends `Authorization: Basic base64(user:pass)`.
    - **auth_bearer**: Sends `Authorization: Bearer <token>`.
    - **auth_ntlm**: Microsoft NTLM. Use `HttpClient::createForBaseUri()` to restrict credentials to one host.

---

## Query String Parameters

Use the `query` option to add URL-encoded query parameters:

```php
$response = $this->httpClient->request('GET', 'https://httpbin.org/get', [
    'query' => [
        'token' => 'abc123',
        'page' => 1,
        'filter' => ['status' => 'active'],
    ],
]);
// Requests: https://httpbin.org/get?token=abc123&page=1&filter%5Bstatus%5D=active
```

---

## Headers

Set headers globally, per scoped client, or per request:

```php
// Per request (overrides scoped/default)
$response = $this->httpClient->request('POST', 'https://api.example.com/upload', [
    'headers' => [
        'Content-Type' => 'application/octet-stream',
        'X-Custom-Header' => 'value',
    ],
]);
```

---

## Uploading Data

=== "The Code"

    ```php
    <?php

    // JSON body (sets Content-Type automatically)
    $response = $this->httpClient->request('POST', 'https://api.example.com/users', [
        'json' => [
            'email' => 'user@example.com',
            'name' => 'Jane Doe',
        ],
    ]);

    // Raw body
    $response = $this->httpClient->request('POST', 'https://api.example.com/upload', [
        'body' => 'raw string content',
    ]);

    // Form data (application/x-www-form-urlencoded)
    $response = $this->httpClient->request('POST', 'https://api.example.com/form', [
        'body' => ['key1' => 'value1', 'key2' => 'value2'],
    ]);

    // Multipart form with file
    use Symfony\Component\Mime\Part\DataPart;
    use Symfony\Component\Mime\Part\Multipart\FormDataPart;

    $formData = new FormDataPart([
        'name' => 'Product',
        'file' => DataPart::fromPath('/path/to/file.pdf'),
    ]);
    $response = $this->httpClient->request('POST', 'https://api.example.com/upload', [
        'body' => $formData->bodyToString(),
        'headers' => $formData->getPreparedHeaders()->toArray(),
    ]);
    ```

=== "The Explanation"

    - **json**: Encodes array as JSON and sets `Content-Type: application/json`.
    - **body** (string): Raw request body.
    - **body** (array): Form-encoded. Content-Type set automatically.
    - **FormDataPart**: For multipart/form-data with files. Use `bodyToString()` if the server requires Content-Length.

---

## Cookies

The HTTP client is stateless and does not handle cookies automatically. Send cookies via the `Cookie` header:

```php
$response = $this->httpClient->request('GET', 'https://example.com', [
    'headers' => [
        'Cookie' => 'session=abc123; preference=dark',
    ],
]);
```

For stateful cookie handling (e.g. browser-like flows), use the BrowserKit component with HttpClient.

---

## Redirects

By default, the client follows up to 20 redirects. Configure with `max_redirects`:

```php
$response = $this->httpClient->request('GET', 'https://example.com', [
    'max_redirects' => 5,
]);

// Disable redirects
$response = $this->httpClient->request('GET', 'https://example.com', [
    'max_redirects' => 0,
]);
```

Exceeding the limit throws `RedirectionException`.

---

## Retries

Enable automatic retries for transient failures:

=== "The Code"

    ```php
    <?php

    // config/packages/framework.php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->httpClient()
            ->defaultOptions()
                ->retryFailed()
                    ->httpCodes([500, 502, 503, 504])
                    ->maxRetries(3)
                    ->delay(1000)
                    ->multiplier(2)
                ->end()
            ->end();
    };
    ```

=== "The Explanation"

    - **retryFailed()**: Enables automatic retries for failed requests.
    - **httpCodes**: Status codes that trigger a retry.
    - **maxRetries**: Number of retry attempts.
    - **delay**: Initial delay in milliseconds.
    - **multiplier**: Exponential backoff multiplier.

Standalone usage with `RetryableHttpClient`:

```php
use Symfony\Component\HttpClient\RetryableHttpClient;
use Symfony\Component\HttpClient\HttpClient;

$client = new RetryableHttpClient(HttpClient::create());
```

Retry over multiple base URIs for failover:

```php
$response = $client->request('GET', 'api/data', [
    'base_uri' => [
        'https://primary.example.com/',
        'https://fallback.example.com/',
    ],
]);
```

---

## Proxies

The client honors `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variables. Override per request:

```php
$response = $this->httpClient->request('GET', 'https://api.example.com', [
    'proxy' => 'http://proxy.example.com:8080',
    'no_proxy' => 'localhost,127.0.0.1',
]);
```

---

## Progress Callback

Track upload and download progress with `on_progress`:

```php
$response = $this->httpClient->request('GET', 'https://example.com/large-file.zip', [
    'on_progress' => function (int $dlNow, int $dlSize, array $info): void {
        $percent = $dlSize > 0 ? round(100 * $dlNow / $dlSize, 1) : 0;
        // $info contains response metadata (url, http_code, etc.)
    },
]);

$content = $response->getContent();
```

The callback is called on DNS resolution, header arrival, completion, and when new data is transferred (at least once per second).

---

## HTTPS Certificates

The client uses the system certificate store. For self-signed certs in development, add your CA to the system store or disable verification (not for production):

```php
$client = HttpClient::create([
    'verify_peer' => false,
    'verify_host' => false,
]);
```

---

## SSRF Handling

When accepting user-provided URLs, protect against Server-Side Request Forgery with `NoPrivateNetworkHttpClient`:

=== "The Code"

    ```php
    <?php

    use Symfony\Component\HttpClient\HttpClient;
    use Symfony\Component\HttpClient\NoPrivateNetworkHttpClient;

    $client = new NoPrivateNetworkHttpClient(HttpClient::create());

    // Public URLs work
    $client->request('GET', 'https://example.com/');

    // Private/local URLs are blocked
    // $client->request('GET', 'http://localhost/'); // TransportException

    // Custom blocklist (CIDR)
    $client = new NoPrivateNetworkHttpClient(HttpClient::create(), ['104.26.14.0/23']);
    ```

=== "The Explanation"

    - **NoPrivateNetworkHttpClient**: Wraps the client and blocks requests to private IP ranges (localhost, 10.x, 172.16.x, 192.168.x).
    - Second argument: Optional array of CIDR ranges to block. Default blocks all private networks.

---

## Profiling

In Symfony, the `TraceableHttpClient` wraps the default client when the profiler is enabled. HTTP requests appear in the Symfony profiler. For large responses, disable content tracing to avoid memory exhaustion:

```php
$response = $this->httpClient->request('GET', 'https://example.com/large', [
    'extra' => ['trace_content' => false],
]);
```

---

## URI Templates

Use `UriTemplateHttpClient` for RFC 6570 URI templates:

```php
use Symfony\Component\HttpClient\UriTemplateHttpClient;

$client = new UriTemplateHttpClient();

$response = $client->request('GET', 'http://example.org/{resource}{?page}', [
    'vars' => [
        'resource' => 'users',
        'page' => 1,
    ],
]);
// Requests: http://example.org/users?page=1
```

---

## Performance: cURL and HTTP/2

The client prefers the cURL adapter when available (faster, HTTP/2 support). Force the native adapter:

```php
use Symfony\Component\HttpClient\NativeHttpClient;

$client = new NativeHttpClient();
```

For HTTP/2 multiplexing, ensure the cURL extension is built with HTTP/2 support (`php -i | grep "HTTP2"`).

---

## Response Processing

=== "The Code"

    ```php
    <?php

    $response = $this->httpClient->request('GET', $url);

    $statusCode = $response->getStatusCode();
    $headers = $response->getHeaders();
    $contentType = $headers['content-type'][0] ?? null;

    $content = $response->getContent(); // Full body as string
    $data = $response->toArray();      // JSON decoded to array

    $info = $response->getInfo();       // e.g. url, http_code, total_time
    $response->getInfo('url');
    ```

=== "The Explanation"

    - **getStatusCode()**: HTTP status code.
    - **getHeaders()**: Array of header names to arrays of values.
    - **getContent()**: Blocks until body is received. Use `getContent(false)` to get body even on 4xx/5xx.
    - **toArray()**: Decodes JSON. Throws on non-2xx or invalid JSON.
    - **getInfo()**: Request metadata (url, http_code, total_time, etc.).

---

## Streaming and Canceling

Stream response chunks without loading the full body:

```php
$response = $this->httpClient->request('GET', $url, ['buffer' => false]);

foreach ($this->httpClient->stream($response) as $chunk) {
    $content = $chunk->getContent();
    // Process chunk
    if ($someCondition) {
        $response->cancel();
        break;
    }
}
```

`$response->cancel()` aborts the request.

---

## Exceptions

| Exception | When |
|-----------|------|
| `TransportExceptionInterface` | Network errors, timeouts, connection failures |
| `ClientExceptionInterface` | HTTP 4xx |
| `ServerExceptionInterface` | HTTP 5xx |
| `RedirectionException` | Too many redirects |

By default, `getContent()` and `toArray()` throw on non-2xx. Use `getContent(false)` to read the body even on error responses.

---

## Concurrency and Multiplexing

Make multiple requests in parallel; they are multiplexed over the same connection when possible:

```php
$responses = [];

$responses['a'] = $this->httpClient->request('GET', 'https://api.example.com/a');
$responses['b'] = $this->httpClient->request('GET', 'https://api.example.com/b');
$responses['c'] = $this->httpClient->request('GET', 'https://api.example.com/c');

foreach ($responses as $key => $response) {
    $data[$key] = $response->toArray();
}
```

Blocking occurs when you first access each response. Use `HttpClient::stream()` to process responses as they complete.

---

## Timeouts and Errors

```php
$response = $this->httpClient->request('GET', $url, [
    'timeout' => 10,
    'max_duration' => 30,
]);
```

- **timeout**: Idle time before abort (default 0 = no limit).
- **max_duration**: Total request duration including retries.

---

## Caching

Symfony does not include built-in HTTP response caching. Use the Cache component or a reverse proxy (Varnish) for response caching. For caching at the application layer, wrap your service with a cache decorator that caches `toArray()` or `getContent()` results by URL.

---

## Throttling

Use `RateLimiter` (Symfony 6.3+) or a custom decorator to limit request rate:

```php
use Symfony\Component\RateLimiter\RateLimiterFactory;

// In a service, acquire a token before each request
$limiter = $this->rateLimiter->create('api_calls');
$limiter->consume(1)->ensureAccepted();
$response = $this->httpClient->request('GET', $url);
```

---

## Server-Sent Events (SSE)

Consume SSE streams by iterating over chunks and parsing `data:` lines:

```php
$response = $this->httpClient->request('GET', 'https://api.example.com/events', [
    'buffer' => false,
]);

$buffer = '';
foreach ($this->httpClient->stream($response) as $chunk) {
    $buffer .= $chunk->getContent();
    while (($pos = strpos($buffer, "\n\n")) !== false) {
        $message = substr($buffer, 0, $pos);
        $buffer = substr($buffer, $pos + 2);
        if (str_starts_with($message, 'data: ')) {
            $data = json_decode(substr($message, 6), true);
            // Process SSE event
        }
    }
}
```

---

## Interoperability

The client implements PSR-18 (`Psr\Http\Client\ClientInterface`). Use `HttplugClient` for HTTPlug compatibility. Symfony autowires `HttpClientInterface` by default; you can also autowire PSR-18 when the bridge is installed:

```bash
composer require symfony/http-client symfony/psr-http-message-bridge
```

---

## Extensibility

Create decorators to add cross-cutting behavior:

```php
use Symfony\Contracts\HttpClient\HttpClientInterface;
use Symfony\Contracts\HttpClient\ResponseInterface;

final class LoggingHttpClient implements HttpClientInterface
{
    public function __construct(
        private readonly HttpClientInterface $decorated,
        private readonly LoggerInterface $logger,
    ) {}

    public function request(string $method, string $url, array $options = []): ResponseInterface
    {
        $this->logger->info('HTTP request', ['method' => $method, 'url' => $url]);
        return $this->decorated->request($method, $url, $options);
    }
}
```

---

## Testing and Mocks

Use `MockHttpClient` for tests:

=== "The Code"

    ```php
    <?php

    use Symfony\Component\HttpClient\MockHttpClient;
    use Symfony\Component\HttpClient\Response\MockResponse;

    $responses = [
        new MockResponse('{"temperature": 22.5}', ['http_code' => 200]),
        new MockResponse('', ['http_code' => 404]),
    ];

    $client = new MockHttpClient($responses);

    $r1 = $client->request('GET', 'https://api.example.com/current');
    assert($r1->toArray()['temperature'] === 22.5);

    $r2 = $client->request('GET', 'https://api.example.com/missing');
    assert($r2->getStatusCode() === 404);
    ```

=== "The Explanation"

    - **MockHttpClient**: Accepts an array of `MockResponse` or a callable that returns responses.
    - **MockResponse**: First argument is body; second is options (http_code, response_headers, etc.).

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use scoped clients for APIs | Centralizes base_uri, headers, auth |
| Set timeouts | Prevents hanging on slow or dead endpoints |
| Use `NoPrivateNetworkHttpClient` for user URLs | Mitigates SSRF |
| Prefer `json` over manual `body` for JSON | Sets Content-Type and encoding correctly |
| Use `getContent(false)` when handling errors | Allows reading error response body |
| Queue webhooks with Messenger | Decouples dispatch from request lifecycle |
