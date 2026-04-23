# Resilience

Resilience is the ability of a system to absorb failures and continue operating. For Symfony 8 applications, this means retries with backoff, circuit breakers for external services, timeouts, rate limiting, and graceful degradation when dependencies fail.

## What You Will Learn

- How to configure retries with exponential backoff for HTTP and Messenger
- How to implement a circuit breaker for external service calls
- How to use Symfony's rate limiter for throttling
- How to apply timeouts and graceful degradation

## Prerequisites

You should understand services, the HTTP client, and Messenger. Familiarity with external API integration is helpful.

---

## Concept: Resilience Patterns

Common patterns for resilient systems:

| Pattern | Purpose |
|---------|---------|
| **Retry with backoff** | Transient failures (network blips, 503) may succeed on retry |
| **Circuit breaker** | Stop calling a failing service; fail fast; periodically probe for recovery |
| **Timeout** | Prevent hanging on slow or dead endpoints |
| **Rate limiting** | Protect your app and downstream services from overload |
| **Graceful degradation** | Return partial or cached data when a dependency is down |

**Context:** External APIs, databases, and message queues fail. Without resilience, a single slow or down dependency can cascade and take your entire application offline. Retries, circuit breakers, and timeouts isolate failures and keep the system responsive.

---

## HTTP Client Retries

Symfony's HTTP client supports automatic retries with configurable delay and multiplier.

=== "The Code"

    ```php
    // config/packages/framework.php
    <?php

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
                ->timeout(30)
            ->end();
    };
    ```

    ```php
    // Scoped client with custom retry (per service)
    // config/services.php
    <?php

    use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;
    use Symfony\Component\HttpClient\ScopingHttpClient;
    use Symfony\Component\HttpClient\RetryableHttpClient;

    return static function (ContainerConfigurator $configurator): void {
        $services = $configurator->services();

        $services->set('app.http_client.payment_gateway', \Symfony\Contracts\HttpClient\HttpClientInterface::class)
            ->factory([\Symfony\Component\HttpClient\HttpClient::class, 'create'])
            ->args([[
                'base_uri' => '%env(PAYMENT_GATEWAY_URL)%',
                'timeout' => 15,
                'retry_failed' => [
                    'http_codes' => [500, 502, 503, 504],
                    'max_retries' => 3,
                    'delay' => 500,
                    'multiplier' => 2,
                ],
            ]]);
    };
    ```

=== "The Explanation"

    - **retryFailed** enables retries. **httpCodes** lists status codes that trigger a retry (server errors).
    - **delay** is the initial delay in milliseconds. **multiplier** increases delay each retry (500, 1000, 2000 ms).
    - **timeout** aborts the request after N seconds. Set per client for long-running endpoints.
    - Do not retry on 4xx (client errors); they will not succeed on retry.

=== "The Terminal Output"

    ```bash
    # Retries happen automatically; no CLI output. Check logs for retry attempts.
    ```

---

## Messenger Retry Strategy

Messenger retries failed messages with configurable backoff. Failed messages can be moved to a failure transport.

=== "The Code"

    ```php
    // config/packages/messenger.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->messenger()
            ->failureTransport('failed')
            ->transport('async')
            ->dsn('%env(MESSENGER_TRANSPORT_DSN)%')
            ->retryStrategy()
                ->maxRetries(5)
                ->delay(1000)
                ->multiplier(2)
            ->end()
            ->transport('failed')
            ->dsn('doctrine://default?queue_name=failed')
        ->end();
    };
    ```

    ```php
    // Custom retry strategy: retry only on transient exceptions
    // src/Retry/TransientRetryStrategy.php
    <?php

    namespace App\Retry;

    use Symfony\Component\Messenger\Envelope;
    use Symfony\Component\Messenger\Retry\RetryStrategyInterface;
    use Symfony\Component\Messenger\Stamp\RedeliveryStamp;

    class TransientRetryStrategy implements RetryStrategyInterface
    {
        private const MAX_RETRIES = 5;
        private const DELAY_MS = 1000;
        private const MULTIPLIER = 2;

        public function isRetryable(Envelope $envelope, \Throwable $throwable): bool
        {
            if ($this->getRetryCount($envelope) >= self::MAX_RETRIES) {
                return false;
            }
            return $this->isTransient($throwable);
        }

        public function getWaitingTime(Envelope $envelope, \Throwable $throwable): int
        {
            $retryCount = $this->getRetryCount($envelope);
            return (int) (self::DELAY_MS * (self::MULTIPLIER ** $retryCount));
        }

        private function getRetryCount(Envelope $envelope): int
        {
            $stamp = $envelope->last(RedeliveryStamp::class);
            return $stamp?->getRetryCount() ?? 0;
        }

        private function isTransient(\Throwable $e): bool
        {
            return $e instanceof \Symfony\Contracts\HttpClient\Exception\TransportExceptionInterface
                || $e instanceof \PDOException
                || ($e->getMessage() !== '' && str_contains($e->getMessage(), 'Connection'));
        }
    }
    ```

=== "The Explanation"

    - **retryStrategy** applies to the transport. **maxRetries**, **delay**, **multiplier** control backoff.
    - **TransientRetryStrategy** retries only on network/DB failures, not validation or business logic errors.
    - **RedeliveryStamp** carries the retry count. Use it in `getWaitingTime` for exponential backoff.
    - **failureTransport** stores messages that exceed max retries for manual inspection.

=== "The Terminal Output"

    ```bash
    php bin/console messenger:failed:show
    # List failed messages

    php bin/console messenger:failed:retry 10
    # Retry up to 10 failed messages
    ```

---

## Circuit Breaker Pattern

A circuit breaker stops calling a failing service after a threshold of failures. It periodically allows a test request to check if the service has recovered.

=== "The Code"

    ```php
    // src/Service/CircuitBreaker.php
    <?php

    namespace App\Service;

    use Psr\Cache\CacheItemPoolInterface;

    class CircuitBreaker
    {
        private const STATE_CLOSED = 'closed';
        private const STATE_OPEN = 'open';
        private const STATE_HALF_OPEN = 'half_open';

        public function __construct(
            private CacheItemPoolInterface $cache,
            private int $failureThreshold = 5,
            private int $resetTimeoutSeconds = 60,
        ) {}

        public function call(string $serviceName, callable $operation): mixed
        {
            $state = $this->getState($serviceName);

            if ($state === self::STATE_OPEN) {
                if ($this->shouldAttemptReset($serviceName)) {
                    $this->setState($serviceName, self::STATE_HALF_OPEN);
                } else {
                    throw new \RuntimeException("Circuit breaker open for {$serviceName}");
                }
            }

            try {
                $result = $operation();
                $this->onSuccess($serviceName);
                return $result;
            } catch (\Throwable $e) {
                $this->onFailure($serviceName);
                throw $e;
            }
        }

        private function getState(string $serviceName): string
        {
            $item = $this->cache->getItem("circuit.{$serviceName}.state");
            return $item->isHit() ? $item->get() : self::STATE_CLOSED;
        }

        private function setState(string $serviceName, string $state): void
        {
            $item = $this->cache->getItem("circuit.{$serviceName}.state");
            $item->set($state);
            $this->cache->save($item);
        }

        private function onSuccess(string $serviceName): void
        {
            $this->setState($serviceName, self::STATE_CLOSED);
            $this->cache->deleteItem("circuit.{$serviceName}.failures");
        }

        private function onFailure(string $serviceName): void
        {
            $item = $this->cache->getItem("circuit.{$serviceName}.failures");
            $count = $item->isHit() ? (int) $item->get() + 1 : 1;
            $item->set($count);
            $this->cache->save($item);

            if ($count >= $this->failureThreshold) {
                $this->setState($serviceName, self::STATE_OPEN);
                $resetItem = $this->cache->getItem("circuit.{$serviceName}.open_until");
                $resetItem->set(time() + $this->resetTimeoutSeconds);
                $resetItem->expiresAfter($this->resetTimeoutSeconds);
                $this->cache->save($resetItem);
            }
        }

        private function shouldAttemptReset(string $serviceName): bool
        {
            $item = $this->cache->getItem("circuit.{$serviceName}.open_until");
            return $item->isHit() && (int) $item->get() <= time();
        }
    }
    ```

    ```php
    // src/Service/ExternalPaymentService.php
    <?php

    namespace App\Service;

    use Symfony\Contracts\HttpClient\HttpClientInterface;

    class ExternalPaymentService
    {
        public function __construct(
            private HttpClientInterface $httpClient,
            private CircuitBreaker $circuitBreaker,
        ) {}

        public function charge(string $orderId, float $amount): array
        {
            return $this->circuitBreaker->call('payment_gateway', function () use ($orderId, $amount) {
                $response = $this->httpClient->request('POST', '/charge', [
                    'json' => ['order_id' => $orderId, 'amount' => $amount],
                ]);
                return $response->toArray();
            });
        }
    }
    ```

=== "The Explanation"

    - **Closed**: Normal operation. Failures increment a counter.
    - **Open**: After `failureThreshold` failures, stop calling. Cache stores `open_until` timestamp.
    - **Half-open**: After `resetTimeoutSeconds`, allow one request. Success closes; failure reopens.
    - Use **CacheItemPoolInterface** (e.g. Redis) for multi-instance deployments so all app servers share state.
    - Inject **CircuitBreaker** around external service calls. Catch `RuntimeException` and return fallback or 503.

=== "The Terminal Output"

    ```bash
    # When circuit opens, the service throws. Handle in controller or listener.
    ```

!!! abstract "Circuit Breaker State Machine"
    Closed -> (failures >= threshold) -> Open -> (timeout elapsed) -> Half-open -> (success) -> Closed. Half-open -> (failure) -> Open.

---

## Rate Limiting

Symfony's RateLimiter component uses a token bucket to throttle requests. Apply it to controllers or API endpoints.

=== "The Code"

    ```bash
    composer require symfony/rate-limiter
    ```

    ```php
    // config/packages/framework.php (add rate_limiter section)
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->rateLimiter()
            ->limiter('api')
            ->policy('sliding_window')
            ->limit(100)
            ->interval('1 minute')
        ->end()
            ->limiter('login')
            ->policy('fixed_window')
            ->limit(5)
            ->interval('15 minutes')
        ->end();
    };
    ```

    Use Redis storage for production so rate limits apply across app instances. Configure via `framework.rate_limiter` storage option.

    ```php
    // src/EventListener/RateLimitListener.php
    <?php

    namespace App\EventListener;

    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\HttpKernel\Event\RequestEvent;
    use Symfony\Component\RateLimiter\RateLimiterFactory;
    use Symfony\Component\RateLimiter\Storage\InMemoryStorage;

    class RateLimitListener
    {
        public function __construct(
            private RateLimiterFactory $apiLimiter,
        ) {}

        public function onKernelRequest(RequestEvent $event): void
        {
            $request = $event->getRequest();
            if (!str_starts_with($request->getPathInfo(), '/api/')) {
                return;
            }

            $limiter = $this->apiLimiter->create($request->getClientIp() ?? 'anonymous');
            $limit = $limiter->consume(1);

            if (!$limit->isAccepted()) {
                $event->setResponse(new Response('Too Many Requests', 429, [
                    'Retry-After' => (string) $limit->getRetryAfter()->getTimestamp(),
                ]));
            }
        }
    }
    ```

=== "The Explanation"

    - **sliding_window**: 100 requests per minute, sliding. **fixed_window**: 5 per 15 minutes, fixed.
    - **create($id)** creates a limiter per identifier (IP, user ID). **consume(1)** uses one token.
    - **isAccepted()** returns false when limit exceeded. **getRetryAfter()** for `Retry-After` header.
    - Use **RedisStorage** in production so rate limits apply across app instances.

=== "The Terminal Output"

    ```bash
    # After exceeding limit, requests return 429 with Retry-After header
    curl -i http://localhost:8000/api/products
    # HTTP/1.1 429 Too Many Requests
    # Retry-After: 45
    ```

---

## Timeouts and Graceful Degradation

Set timeouts on all external calls. When a dependency fails, return cached or partial data instead of failing the request.

=== "The Code"

    ```php
    // src/Service/ProductCatalogService.php
    <?php

    namespace App\Service;

    use Symfony\Contracts\Cache\CacheInterface;
    use Symfony\Contracts\HttpClient\HttpClientInterface;

    class ProductCatalogService
    {
        public function __construct(
            private HttpClientInterface $httpClient,
            private CacheInterface $cache,
        ) {}

        public function getFeaturedProducts(): array
        {
            try {
                $response = $this->httpClient->request('GET', 'https://api.catalog.example/featured', [
                    'timeout' => 5,
                ]);
                $data = $response->toArray();
                $this->cache->get('catalog.featured', fn () => $data);
                return $data;
            } catch (\Throwable $e) {
                $cached = $this->cache->get('catalog.featured', fn () => null);
                return $cached ?? ['products' => [], 'fallback' => true];
            }
        }
    }
    ```

=== "The Explanation"

    - **timeout** aborts the request after 5 seconds. Prevents one slow API from blocking the response.
    - **CacheInterface::get** with callback caches on success. On failure, return cached data or empty array.
    - **fallback** key signals to the frontend that data may be stale. Consider a banner or reduced features.
    - Log the exception for monitoring; do not expose internal errors to the user.

---

## Database Connection Resilience

Doctrine can be configured to retry connections. Use a short timeout and fail fast for health checks.

=== "The Code"

    ```php
    // config/packages/doctrine.php
    <?php

    use Symfony\Config\DoctrineConfig;

    return static function (DoctrineConfig $doctrine): void {
        $doctrine->dbal()
            ->defaultConnection('default')
            ->connection('default', [
                'url' => '%env(resolve:DATABASE_URL)%',
                'options' => [
                    \PDO::ATTR_TIMEOUT => 5,
                ],
            ]);
    };
    ```

    ```php
    // For connection retries, wrap repository calls in a retry loop (or use Messenger for async)
    // src/Service/ResilientOrderRepository.php
    <?php

    namespace App\Service;

    use App\Repository\OrderRepository;

    class ResilientOrderRepository
    {
        private const MAX_ATTEMPTS = 3;

        public function __construct(
            private OrderRepository $orderRepository,
        ) {}

        public function findRecent(int $days): array
        {
            $attempt = 0;
            while (true) {
                try {
                    return $this->orderRepository->findSinceDays($days);
                } catch (\Throwable $e) {
                    $attempt++;
                    if ($attempt >= self::MAX_ATTEMPTS) {
                        throw $e;
                    }
                    usleep(100_000 * $attempt);
                }
            }
        }
    }
    ```

=== "The Explanation"

    - **PDO::ATTR_TIMEOUT** sets connection timeout in seconds. Prevents hanging on unreachable DB.
    - **ResilientOrderRepository** retries with linear backoff (100ms, 200ms, 300ms). Use for read-heavy paths.
    - For writes, prefer failing fast and surfacing the error. Retries can cause duplicate operations.
    - Consider connection pooling (PgBouncer, ProxySQL) for high concurrency.

---

## Resilience Checklist

| Area | Action |
|------|--------|
| HTTP client | Retry on 5xx, exponential backoff, timeout per request |
| Messenger | Retry strategy, failure transport, custom strategy for transient only |
| External APIs | Circuit breaker, timeout, graceful degradation with cache |
| Rate limiting | Sliding/fixed window, Redis storage, Retry-After header |
| Database | Connection timeout, retry for reads, fail fast for writes |

---

## Summary

- **Retries** with exponential backoff handle transient failures. Configure per HTTP client and Messenger transport.
- **Circuit breaker** stops calling failing services. Implement with cache-backed state (closed, open, half-open).
- **Timeouts** prevent hanging. Set on HTTP client, DB connection, and any blocking call.
- **Rate limiting** protects your app. Use Symfony RateLimiter with Redis in production.
- **Graceful degradation** returns cached or partial data when dependencies fail. Log and monitor fallbacks.
