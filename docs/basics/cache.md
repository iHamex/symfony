# Cache

Symfony's Cache component provides a unified API for storing and retrieving cached data. It supports multiple adapters (filesystem, Redis, APCu, etc.) and integrates with HTTP caching.

## What You Will Learn

- How to use the cache in services and controllers
- How to choose and configure cache adapters
- How to invalidate and tag cached items
- How cache warming fits into deployment

**Prerequisites:** You should understand services and dependency injection. Basic HTTP knowledge helps for HTTP caching.

---

## Concept: Cache Pools and Adapters

A **cache pool** is a named cache store. Each pool uses an **adapter** (filesystem, Redis, etc.) for storage. You inject `CacheInterface` and use a simple get/set API. Symfony abstracts the backend.

**Context:** Repeated expensive operations (database queries, API calls, computed data) can be cached. The cache returns stored data instantly instead of recomputing.

---

## Basic Cache Usage

=== "The Code"

    ```php
    // src/Service/WeatherService.php
    <?php

    namespace App\Service;

    use Symfony\Contracts\Cache\CacheInterface;
    use Symfony\Contracts\Cache\ItemInterface;
    use Symfony\Contracts\HttpClient\HttpClientInterface;

    class WeatherService
    {
        public function __construct(
            private CacheInterface $cache,
            private HttpClientInterface $httpClient,
        ) {}

        public function getTemperature(string $city): float
        {
            $cacheKey = 'weather_' . md5($city);

            return $this->cache->get($cacheKey, function (ItemInterface $item) use ($city): float {
                $item->expiresAfter(3600); // 1 hour

                $response = $this->httpClient->request(
                    'GET',
                    "https://api.example.com/weather?city={$city}"
                );
                $data = $response->toArray();

                return $data['temperature'];
            });
        }
    }
    ```

=== "The Explanation"

    - **`CacheInterface`** is injected. The default pool is `cache.app`.
    - **`get($key, callable $callback)`** returns the cached value or runs the callback and stores the result.
    - **`ItemInterface`** lets you set `expiresAfter` (TTL in seconds). The callback runs only on cache miss.
    - The callback must return the value to cache. Exceptions in the callback are not cached.

=== "The Terminal Output"

    ```bash
    # First call: fetches from API and caches result
    # Subsequent calls within 1 hour: returns cached value
    ```

---

## Configuring Cache Pools

=== "The Code"

    ```php
    // config/packages/cache.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->cache()
            ->app('cache.adapter.filesystem')
            ->system('cache.adapter.system');

        $framework->cache()
            ->pool('cache.weather')
            ->adapter('cache.adapter.redis')
            ->provider('redis://localhost');
    };
    ```

=== "The Explanation"

    - **`app`** is the default pool. **`system`** is used for internal Symfony caches.
    - **`pool('cache.weather')`** defines a custom pool. **`adapter`** and **`provider`** configure Redis.
    - Inject the pool by name: use `#[Autowire(service: 'cache.weather')]` on the `CacheInterface` parameter.

=== "The Terminal Output"

    ```bash
    # In a service:
    public function __construct(
        #[Autowire(service: 'cache.weather')] CacheInterface $cache,
    ) {}
    ```

---

## Cache Tags and Invalidation

Tags let you invalidate groups of items. Useful when a product category changes and all related caches should be cleared.

=== "The Code"

    ```php
    // src/Service/ProductCacheService.php
    <?php

    namespace App\Service;

    use Symfony\Contracts\Cache\ItemInterface;
    use Symfony\Contracts\Cache\TagAwareCacheInterface;

    class ProductCacheService
    {
        public function __construct(
            private TagAwareCacheInterface $cache,
        ) {}

        public function getProductList(string $category): array
        {
            $key = 'products_' . $category;

            return $this->cache->get($key, function (ItemInterface $item) use ($category): array {
                $item->tag(['products', 'category_' . $category]);
                $item->expiresAfter(3600);

                return []; // Fetch from database...
            });
        }

        public function invalidateCategory(string $category): void
        {
            $this->cache->invalidateTags(['category_' . $category]);
        }

        public function invalidateAllProducts(): void
        {
            $this->cache->invalidateTags(['products']);
        }
    }
    ```

=== "The Explanation"

    - **`TagAwareCacheInterface`** extends `CacheInterface` with tag support. Not all adapters support tags (Redis and Filesystem do).
    - **`$item->tag([...])`** associates the item with tags. **`invalidateTags`** removes all items with those tags.
    - Use tags for coarse-grained invalidation when related data changes.

=== "The Terminal Output"

    ```bash
    # When a product in "electronics" is updated:
    $this->productCacheService->invalidateCategory('electronics');
    # All cached product lists for that category are cleared
    ```

---

## Cache Warming

Cache warming pre-populates the cache during deployment so the first request does not hit cold caches.

=== "The Code"

    ```php
    // src/CacheWarmer/ConfigCacheWarmer.php
    <?php

    namespace App\CacheWarmer;

    use Symfony\Contracts\Cache\CacheInterface;
    use Symfony\Contracts\Cache\ItemInterface;
    use Symfony\Component\HttpKernel\CacheWarmer\CacheWarmerInterface;

    class ConfigCacheWarmer implements CacheWarmerInterface
    {
        public function __construct(
            private CacheInterface $cache,
        ) {}

        public function warmUp(string $cacheDir, ?string $buildDir = null): array
        {
            $this->cache->get('app_config', function (ItemInterface $item) {
                $item->expiresAfter(86400);
                return ['warmed' => true];
            });

            return [];
        }

        public function isOptional(): bool
        {
            return true;
        }
    }
    ```

=== "The Explanation"

    - **`CacheWarmerInterface`** defines `warmUp` and `isOptional`. Warmers run during `cache:clear` or `cache:warmup`.
    - **`isOptional()`** returns `true` if the warmer can be skipped when warming fails.
    - Register the warmer as a service. Symfony discovers it automatically if it implements the interface.

=== "The Terminal Output"

    ```bash
    php bin/console cache:warmup
    # Warms the application cache, including custom warmers
    ```

---

## HTTP Caching (ESI and Page Cache)

Symfony supports HTTP caching with Edge-Side Includes (ESI) and full-page cache. Use `HttpCache` or reverse-proxy cache (Varnish, CDN) for public pages.

=== "The Code"

    ```php
    // public/index.php - wrap kernel with HttpCache
    $kernel = new Kernel($_SERVER['APP_ENV'], (bool) $_SERVER['APP_DEBUG']);
    $store = new \Symfony\Component\HttpKernel\HttpCache\Store(__DIR__ . '/../var/http_cache');
    $kernel = new \Symfony\Component\HttpKernel\HttpCache\HttpCache($kernel, $store);

    $request = Request::createFromGlobals();
    $response = $kernel->handle($request);
    ```

=== "The Explanation"

    - **HttpCache** wraps the kernel and caches responses based on `Cache-Control` and `Vary` headers.
    - Controllers set `$response->setPublic()` and `$response->setMaxAge(3600)` for cacheable responses.
    - For production, use Varnish or a CDN in front of the app for better performance.

---

## RedisTagAwareAdapter and Marshaller Tuning

For Redis-backed caches with tag support, use `RedisTagAwareAdapter`. It stores tag-to-key relationships in Redis Sets, enabling efficient bulk invalidation. Custom marshallers control serialization: `DeflateMarshaller` compresses data; a custom `MsgPackMarshaller` (or igbinary) can reduce payload size and improve throughput.

!!! symfony8 "RedisTagAwareAdapter"
    `RedisTagAwareAdapter` extends `RedisAdapter` and adds tag-based invalidation. Tag metadata is stored separately from cache values; tags survive Redis eviction when using `volatile-*` policies.

=== "The Code"

    ```php
    // config/packages/cache.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->cache()
            ->pool('cache.app.redis')
            ->adapter('cache.adapter.redis_tag_aware')
            ->provider('redis://localhost:6379');
    };
    ```

    ```php
    // Custom MsgPackMarshaller (requires ext-msgpack: composer require ext-msgpack)
    <?php

    namespace App\Cache\Marshaller;

    use Symfony\Component\Cache\Marshaller\MarshallerInterface;

    final class MsgPackMarshaller implements MarshallerInterface
    {
        public function marshall(array $values, ?array &$failed): array
        {
            $failed = [];
            $marshalled = [];
            foreach ($values as $id => $value) {
                try {
                    $marshalled[$id] = msgpack_pack($value);
                } catch (\Throwable $e) {
                    $failed[] = $id;
                }
            }
            return $marshalled;
        }

        public function unmarshall(string $value): mixed
        {
            return msgpack_unpack($value);
        }
    }
    ```

    ```php
    // DeflateMarshaller for compression (built-in)
    use Symfony\Component\Cache\Marshaller\DeflateMarshaller;
    use Symfony\Component\Cache\Marshaller\TagAwareMarshaller;

    $marshaller = new TagAwareMarshaller(new DeflateMarshaller());
    $adapter = new RedisTagAwareAdapter($redis, 'app', 0, $marshaller);
    ```

=== "The Explanation"

    - **RedisTagAwareAdapter**: Accepts a Redis client (Predis or Redis extension), namespace, default TTL, and optional `MarshallerInterface`.
    - **TagAwareMarshaller**: Wraps another marshaller and adds tag metadata. Use with `DeflateMarshaller` for compression: `new TagAwareMarshaller(new DeflateMarshaller())`.
    - **MsgPackMarshaller**: Uses `ext-msgpack` for compact binary serialization. Smaller payloads mean less Redis memory and faster network transfer.
    - **DeflateMarshaller**: Built-in; compresses values. Use when values are large (HTML, JSON). Saves space at the cost of CPU.

=== "Practical Tuning"

    | Goal | Approach |
    |------|----------|
    | Reduce memory | Use `DeflateMarshaller` or `MsgPackMarshaller`; shorten TTLs |
    | Faster serialization | Use igbinary (DefaultMarshaller uses it when available) or MsgPack |
    | Tag invalidation | Ensure adapter is `RedisTagAwareAdapter`; tags are stored in Redis Sets |
    | Eviction safety | Set Redis `maxmemory-policy` to `volatile-lru`; tags in separate keys survive eviction |

!!! note "MsgPack Compatibility"
    MsgPack does not support PHP resources or some object graphs. Use for arrays, scalars, and simple objects. For complex entities, prefer `DeflateMarshaller` with default PHP serialization.

---

## Cache Adapters Comparison

| Adapter | Use Case | Persistence |
|---------|----------|-------------|
| `ArrayAdapter` | Unit tests | In-memory |
| `FilesystemAdapter` | Single server, simple | Disk |
| `RedisAdapter` | Multi-server, high performance | Redis |
| `RedisTagAwareAdapter` | Redis with tag invalidation | Redis |
| `ApcuAdapter` | Single server, shared memory | APCu |
| `DoctrineDbalAdapter` | When Redis unavailable | Database |

!!! note "Adapter Selection"
    Use Redis or APCu for production when available. Filesystem is fine for small deployments. ArrayAdapter is only for tests.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Redis** | Use Redis for cache in production; configure connection pooling |
| **Cache warming** | Run `cache:warmup` after deploy; add custom warmers for app-specific data |
| **Invalidation** | Use tags for coarse-grained invalidation; avoid cache stampede with early expiration |
| **Memory** | Monitor Redis memory; set `maxmemory` and eviction policy |

---

## Testing Strategy

- Use `ArrayAdapter` in tests so each test has a fresh cache.
- Configure `cache.app` to use `cache.adapter.array` in `config/packages/test/framework.php`.
- For integration tests that need Redis, use a test Redis instance or `Predis` with a test database.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Cache not invalidating | Check tag support; Redis and Filesystem support tags; ArrayAdapter does not |
| "Failed to save key" | Check filesystem permissions for FilesystemAdapter; Redis connection for RedisAdapter |
| Stale data after deploy | Run `cache:clear` or `cache:pool:clear`; ensure warmup runs |
| High memory in Redis | Set `maxmemory-policy` (e.g. `volatile-lru`); use separate pools for different TTLs |

!!! abstract "Cache Debugging"
    Use `cache:pool:list` and `cache:pool:clear cache.app` to inspect and clear pools. The profiler shows cache hits/misses in dev.

---

## Summary

- **`CacheInterface::get($key, $callback)`** fetches or computes and stores values.
- **`ItemInterface`** provides `expiresAfter` and `tag` for TTL and invalidation.
- **`TagAwareCacheInterface`** supports tag-based invalidation.
- Configure pools in `config/packages/cache.php` or `framework.yaml`.
- Use **Redis** or **APCu** for production; **ArrayAdapter** for tests.
- **HTTP caching** with HttpCache or reverse proxy for public pages.
