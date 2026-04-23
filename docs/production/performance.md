# Performance

Symfony applications can serve thousands of requests per second when configured correctly. This chapter covers caching, opcache, session handling, and common optimizations for production performance.

## What You Will Learn

- How to enable and configure OPcache
- How to use Symfony's HTTP cache and reverse proxy
- How to optimize Doctrine queries and session storage

## Prerequisites

You should understand caching concepts, HTTP headers, and database queries. Familiarity with Symfony's cache and HTTP kernel is helpful.

---

## Concept: Performance Layers

Performance improvements typically target:

1. **PHP execution**: OPcache, preloading
2. **Application cache**: Config, routes, Twig templates
3. **HTTP cache**: Reverse proxy (Varnish, Symfony HTTP Cache)
4. **Database**: Query optimization, connection pooling
5. **Sessions**: Fast storage (Redis, database)

Each layer reduces work for subsequent requests.

---

## Context: Why These Optimizations Matter

A default Symfony installation is already reasonably fast. Under load, small gains compound: saving 10ms per request means 100 more requests per second per worker. Caching and opcache have the highest impact for typical applications.

---

## OPcache

OPcache caches compiled PHP bytecode. Enable it in `php.ini`:

=== "The Code"

    ```ini
    opcache.enable=1
    opcache.memory_consumption=256
    opcache.interned_strings_buffer=32
    opcache.max_accelerated_files=20000
    opcache.validate_timestamps=0
    opcache.save_comments=1
    opcache.preload=/var/www/myapp/config/preload.php
    ```

=== "The Explanation"

    - **memory_consumption**: Megabytes for the opcache. 256 is a good default for medium apps.
    - **validate_timestamps=0**: In production, disable file change checks. Redeploy to clear opcache.
    - **preload**: Preload script loads frequently used classes at startup. Reduces first-request latency.

=== "The Terminal Output"

    ```bash
    php -i | grep opcache
    # opcache.enable => On
    # opcache.memory_consumption => 256
    ```

---

## Preloading Script

Create a preload script that loads your application's core classes:

```php
<?php
// config/preload.php

opcache_compile_file(__DIR__ . '/../vendor/autoload.php');
// Add more files or use a script to scan and compile
```

Generate a list of files to preload:

```bash
php bin/console cache:pool:list
# Or use a custom script to iterate over vendor and src
```

---

## Symfony Cache Warmup

Ensure the production cache is warmed after deployment:

```bash
php bin/console cache:warmup --env=prod
```

This precompiles config, routes, and Twig templates. The cache is stored in `var/cache/prod/`.

---

## HTTP Cache (Reverse Proxy)

Symfony's HttpCache or a reverse proxy (Varnish, Nginx) can cache full responses. Use `Cache-Control` and `Etag` headers to control caching:

```php
$response->setCache([
    'max_age' => 3600,
    's_maxage' => 3600,
    'public' => true,
]);
```

For dynamic pages, use ESI (Edge Side Includes) or fragment caching to cache parts of the page.

---

## Doctrine Query Optimization

- Use indexes on frequently queried columns
- Avoid N+1: use `join` or `select` in DQL, or `EntityManager::getReference()` for associations
- Use result cache for read-heavy, rarely changing data:

```php
$query = $em->createQuery('SELECT p FROM App\Entity\Product p')
    ->useResultCache(true, 3600, 'products_list');
```

---

## Session Storage

File-based sessions work but can become a bottleneck. Use Redis for shared session storage:

```php
// config/packages/framework.php
$framework->session()
    ->handlerId('redis://localhost');
```

---

## Asset Optimization

- Enable compression (gzip) in the web server
- Use long cache times for versioned assets (`app-abc123.js`)
- Consider a CDN for static assets

---

## Messenger Workers

Run workers with `messenger:consume`. Use supervisor or systemd for process management. Tune `--limit` and worker count based on queue depth and processing time.

---

## FrankenPHP and Worker Mode

FrankenPHP is a modern PHP application server built on Go. It supports **worker mode**: the application boots once and stays in memory, handling requests without re-initializing PHP for each one. This dramatically reduces latency for Symfony apps.

!!! symfony8 "Native FrankenPHP Support"
    Symfony 7.4+ includes native FrankenPHP worker support. For Symfony 6.x/7.x, install `runtime/frankenphp-symfony`.

=== "The Code"

    ```bash
    # For Symfony < 7.4: install the runtime
    composer require runtime/frankenphp-symfony
    ```

    ```php
    // public/index.php - standard Symfony entry point
    <?php

    use App\Kernel;

    require_once dirname(__DIR__) . '/vendor/autoload_runtime.php';

    return function (array $context) {
        return new Kernel($context['APP_ENV'], (bool) $context['APP_DEBUG']);
    };
    ```

    ```bash
    # Run with FrankenPHP worker mode (Docker)
    docker run -d \
        -e FRANKENPHP_CONFIG="worker ./public/index.php" \
        -e APP_RUNTIME=Runtime\\FrankenPhpSymfony\\Runtime \
        -e APP_ENV=prod \
        -e APP_DEBUG=0 \
        -v $(pwd):/app \
        -p 80:80 \
        dunglas/frankenphp
    ```

    ```ini
    # Optional: limit requests per worker to prevent memory leaks
    # Set via environment
    FRANKENPHP_LOOP_MAX=500
    ```

=== "The Explanation"

    - **worker mode**: The kernel boots once. Subsequent requests reuse the same PHP process. No `autoload`, no container compilation per request.
    - **APP_RUNTIME**: Tells Symfony to use the FrankenPHP runtime instead of the default.
    - **FRANKENPHP_LOOP_MAX**: After N requests, the worker restarts. Prevents memory leaks from long-running processes. Default 500; use `-1` to disable.
    - Use **Supervisor** or **systemd** to run multiple FrankenPHP workers for concurrency.

=== "When to Use FrankenPHP"

    | Scenario | Recommendation |
    |----------|----------------|
    | High-traffic API | Worker mode reduces latency; fewer cold starts |
    | Traditional PHP-FPM | Works; consider worker mode for CPU-bound endpoints |
    | Shared hosting | FrankenPHP typically requires VPS or container |
    | Memory-constrained | Tune `FRANKENPHP_LOOP_MAX`; monitor RSS |

!!! note "Early Hanging Support"
    FrankenPHP supports HTTP/2 and early hints (`103 Early Hints`). Use for preloading critical assets.

---

## Benchmarking Workflow

Establish a repeatable benchmarking workflow to measure performance changes and validate optimizations.

=== "The Code"

    ```bash
    # Install benchmarking tools (macOS)
    brew install wrk  # or: brew install ab (Apache Bench)

    # Warm the application (first request is slow)
    curl -s -o /dev/null -w "%{time_total}\n" https://myapp.example.com/

    # Baseline: 10 seconds, 4 threads, 100 connections
    wrk -t4 -c100 -d10s https://myapp.example.com/

    # With keep-alive (closer to real usage)
    wrk -t4 -c100 -d10s -H "Connection: keep-alive" https://myapp.example.com/
    ```

    ```bash
    # Example wrk output
    # Running 10s test @ https://myapp.example.com/
    #   4 threads and 100 connections
    #   Thread Stats   Avg      Stdev     Max   +/- Stdev
    #     Latency    45.2ms   12.3ms  120ms   78%
    #     Req/Sec   550      89      720     65%
    #   22000 requests in 10.00s, 4.2MB read
    # Requests/sec:   2199.8
    # Transfer/sec:    430.1KB
    ```

    ```bash
    # k6 for scripted load (install: brew install k6)
    # load-test.js
    import http from 'k6/http';
    import { check, sleep } from 'k6';

    export const options = {
        vus: 50,
        duration: '30s',
    };

    export default function () {
        const res = http.get('https://myapp.example.com/api/products');
        check(res, { 'status is 200': (r) => r.status === 200 });
        sleep(1);
    }
    ```

    ```bash
    k6 run load-test.js
    ```

=== "Benchmarking Checklist"

    | Step | Action |
    |------|--------|
    | 1. Baseline | Run wrk/k6 before changes; record RPS and latency |
    | 2. Isolate | Test one endpoint; avoid mixed workloads |
    | 3. Warmup | Hit the app first; cold caches skew results |
    | 4. Repeat | Run 3–5 times; report median, not single run |
    | 5. Compare | Same tool, same params, same environment |

!!! danger "Benchmark Pitfalls"
    Do not benchmark on your laptop while other apps run. Use a dedicated server or container. Disable debug mode (`APP_DEBUG=0`). Ensure OPcache is enabled. Network latency affects results; benchmark from the same network as production.

---

## Production Checklist

| Layer | Action |
|-------|--------|
| PHP | OPcache enabled, preload, validate_timestamps=0 |
| Symfony | cache:warmup, APP_DEBUG=0 |
| HTTP | Reverse proxy (Varnish/Nginx) for full-page cache |
| FrankenPHP | Consider worker mode for high-traffic APIs |
| DB | Indexes, connection pooling, result cache |
| Sessions | Redis or database handler |
