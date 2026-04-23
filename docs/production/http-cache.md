# HTTP Cache

HTTP caching lets browsers and reverse proxies store responses and reuse them for subsequent requests. Symfony provides the **HttpCache** kernel and utilities for setting cache headers. This chapter covers response caching, validation (ETag, Last-Modified), and the Symfony HttpCache reverse proxy.

## What You Will Learn

- How to set cache headers on responses
- How to use ETag and Last-Modified for validation
- How to enable Symfony's HttpCache for reverse proxy caching

## Prerequisites

You should understand HTTP caching concepts (Cache-Control, ETag, Vary). Familiarity with Symfony's Response object is assumed.

---

## Concept: HTTP Caching

When a response is cached, the browser or a reverse proxy stores it. For a subsequent request, the cache can:

1. **Serve stale**: Return the cached response without contacting the origin (if still fresh)
2. **Validate**: Ask the origin "has this changed?" using ETag or Last-Modified. If not, the origin returns 304 Not Modified

Symfony helps you set the right headers so caches know when to store, when to validate, and when to bypass.

---

## Context: Why HTTP Caching

Dynamic pages that change infrequently (e.g. product listing, blog index) can be cached for seconds or minutes. This reduces load on the application server and improves response times for users. For APIs, caching can dramatically reduce database queries.

---

## Setting Cache Headers

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class ProductController extends AbstractController
    {
        #[Route('/products', name: 'app_products', methods: ['GET'])]
        public function list(): Response
        {
            $response = $this->render('product/list.html.twig', [
                'products' => $this->getProducts(),
            ]);

            $response->setCache([
                'max_age' => 60,
                's_maxage' => 60,
                'public' => true,
            ]);

            return $response;
        }
    }
    ```

=== "The Explanation"

    - **max_age**: Browser may cache for 60 seconds without revalidating.
    - **s_maxage**: Shared caches (reverse proxy, CDN) may cache for 60 seconds.
    - **public**: Response can be cached by shared caches. Use `private` for user-specific content.

=== "The Terminal Output"

    ```bash
    curl -I http://localhost:8000/products
    # Cache-Control: max-age=60, public, s-maxage=60
    ```

---

## ETag for Validation

When the content might change, use ETag so the cache can validate:

```php
$response = $this->render('product/list.html.twig', ['products' => $products]);
$response->setEtag(md5(serialize($products)));
$response->setPublic();
$response->isNotModified($this->request);
```

If the request has `If-None-Match: <etag>` and the ETag matches, Symfony sets 304 and an empty body. The browser uses its cached copy.

---

## Last-Modified

For resources with a known modification time:

```php
$response->setLastModified(new \DateTime('2024-01-15 12:00:00'));
$response->isNotModified($request);
```

The cache sends `If-Modified-Since`. If the resource hasn't changed, return 304.

---

## Symfony HttpCache (Reverse Proxy)

Symfony can act as a reverse proxy that caches responses. Use `AppCache` as the front controller:

```php
// public/index.php

use App\Kernel;

require_once dirname(__DIR__) . '/vendor/autoload_runtime.php';

return function (array $context) {
    $kernel = new Kernel($context['APP_ENV'], (bool) $context['APP_DEBUG']);
    $kernel = new \Symfony\Bundle\FrameworkBundle\HttpCache\HttpCache($kernel);
    return $kernel;
};
```

Configure cache options in `config/packages/framework.yaml`:

```yaml
framework:
    http_cache: true
```

The HttpCache stores responses in `var/cache/prod/http_cache/`. For high traffic, consider Varnish or a CDN in front of the application.

---

## Vary Header

When the response depends on a header (e.g. `Accept-Language`), set `Vary`:

```php
$response->setVary('Accept-Language');
```

Caches will store separate copies for different `Accept-Language` values.

---

## Cache Invalidation

For dynamic content, use short `max_age` or rely on validation (ETag, Last-Modified). To force revalidation:

```php
$response->headers->set('Cache-Control', 'no-cache, must-revalidate');
```

---

## Fragment Caching (ESI)

Cache parts of a page with ESI:

```twig
{{ render_esi(controller('App\\Controller\\FragmentController::sidebar')) }}
```

The fragment is cached separately; the main page can have a different TTL.

---

## Symfony HttpCache Configuration

```php
// public/index.php
$kernel = new Kernel($context['APP_ENV'], (bool) $context['APP_DEBUG']);
$kernel = new \Symfony\Bundle\FrameworkBundle\HttpCache\HttpCache($kernel, null, null, [
    'debug' => $context['APP_DEBUG'],
]);
```

Cache is stored in `var/cache/prod/http_cache/`. For high traffic, use Varnish or a CDN in front.

---

## Cache-Control Reference

| Directive | Meaning |
|-----------|---------|
| `public` | Can be cached by shared caches (CDN, proxy) |
| `private` | Only browser; not shared caches |
| `max-age=N` | Fresh for N seconds |
| `s-maxage=N` | Shared cache TTL |
| `must-revalidate` | Revalidate when stale |
| `no-cache` | Revalidate before use |
