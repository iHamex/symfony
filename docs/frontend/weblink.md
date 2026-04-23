# WebLink

The **WebLink** component manages HTTP `Link` headers and related HTML elements. It helps you add preload, prefetch, and other resource hints to improve performance. Browsers use these hints to fetch critical resources earlier, reducing latency.

## What You Will Learn

- What Link headers and resource hints are
- How to use the WebLink component in Symfony
- How to preload critical assets and prefetch likely navigation targets
- Production tuning and best practices
- Troubleshooting and common pitfalls

## Prerequisites

You should understand HTTP headers and how browsers load resources. Basic knowledge of performance optimization is helpful.

---

## Concept: Resource Hints

Resource hints tell the browser about resources it might need:

| Hint | Purpose |
|------|---------|
| `preload` | Fetch this resource with high priority; we will use it soon |
| `prefetch` | Fetch this resource with low priority; we might use it |
| `preconnect` | Establish a connection to this origin |
| `dns-prefetch` | Resolve this domain's DNS early |

For example, `preload` for your main CSS and JavaScript can reduce the time to first render. `prefetch` for a likely next page can make navigation feel instant.

---

## Context: Why WebLink

You could manually add `<link rel="preload">` tags to your templates, but that duplicates URLs and can get out of sync. The WebLink component lets you register links in PHP (e.g. in a controller or listener), and Symfony adds them to the response. The same component can emit HTTP `Link` headers for APIs or non-HTML responses.

---

## Installing WebLink

```bash
composer require symfony/web-link
```

The component is a dependency of other bundles (e.g. AssetMapper) and may already be installed.

---

## Preloading Critical Assets

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\WebLink\Link;

    class PageController extends AbstractController
    {
        #[Route('/', name: 'app_home', methods: ['GET'])]
        public function home(): Response
        {
            $response = $this->render('page/home.html.twig');

            $response->headers->set('Link', implode(', ', [
                (new Link('preload', '/assets/app.css'))->withAttribute('as', 'style')->toHeader(),
                (new Link('preload', '/assets/app.js'))->withAttribute('as', 'script')->toHeader(),
            ]));

            return $response;
        }
    }
    ```

=== "Using WebLink Component Properly"

    For relative URLs, use the request's base URL:

    ```php
    use Symfony\Component\WebLink\GenericLinkProvider;

    $link = new Link('preload', '/assets/app.css');
    $link = $link->withAttribute('as', 'style');

    $response->headers->set('Link', $link->toHeader());
    ```

=== "The Explanation"

    - **Link('preload', $url)**: Creates a preload hint. The browser fetches the resource with high priority.
    - **withAttribute('as', 'style')**: The `as` attribute tells the browser the resource type. Required for preload.
    - **toHeader()**: Returns the header value. For multiple links, join with comma.

=== "The Terminal Output"

    ```bash
    # Response headers include:
    # Link: </assets/app.css>; rel="preload"; as="style", </assets/app.js>; rel="preload"; as="script"
    ```

---

## Using the WebLink Component in a Listener

A more maintainable approach is to add links in a response listener, so every HTML response gets the right hints:

=== "The Code"

    ```php
    <?php

    namespace App\EventListener;

    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
    use Symfony\Component\HttpKernel\Event\ResponseEvent;
    use Symfony\Component\HttpKernel\KernelEvents;
    use Symfony\Component\WebLink\Link;

    #[AsEventListener(event: KernelEvents::RESPONSE)]
    class PreloadAssetsListener
    {
        public function __invoke(ResponseEvent $event): void
        {
            $response = $event->getResponse();
            $request = $event->getRequest();

            if ($request->getRequestFormat() !== 'html') {
                return;
            }

            $link = new Link('preload', '/assets/app.css');
            $link = $link->withAttribute('as', 'style');
            $response->headers->set('Link', $link->toHeader());
        }
    }
    ```

=== "The Explanation"

    - **KernelEvents::RESPONSE**: Fired before the response is sent. Modify headers here.
    - **getRequestFormat()**: Skip non-HTML (API, JSON) to avoid invalid Link headers.
    - Use `asset()` or the request base URL for correct paths in production (CDN, etc.).

---

## Prefetching Navigation Targets

For pages the user is likely to visit next (e.g. a "View details" link), use `prefetch`:

=== "The Code"

    ```php
    $link = new Link('prefetch', $this->generateUrl('app_product_show', ['id' => $product->getId()]));
    $response->headers->add([
        'Link' => $link->toHeader(),
    ]);
    ```

=== "The Explanation"

    - **prefetch**: Browser fetches the page in the background with low priority.
    - When the user clicks the link, the response may already be in the cache.
    - Use sparingly; prefetching too many URLs wastes bandwidth.

---

## Integration with AssetMapper

AssetMapper's `importmap()` with `preload: true` already adds `modulepreload` for JavaScript modules. For additional control, use WebLink in a listener to add preloads for specific assets based on the page.

!!! note "Avoid Duplicate Preloads"
    If AssetMapper already adds `modulepreload` for your entry point, avoid adding a duplicate preload for the same URL. Browsers handle duplicates, but it adds header bloat.

---

## Link Header Format

The HTTP `Link` header format:

```
Link: </assets/app.css>; rel="preload"; as="style"
```

For multiple links:

```
Link: </assets/app.css>; rel="preload"; as="style", </assets/app.js>; rel="preload"; as="script"
```

The WebLink component's `Link` class generates this format. Use `$link->toHeader()` or cast to string for the header value.

---

## Production Tuning

| Practice | Purpose |
|----------|---------|
| Preload critical CSS | Reduces render-blocking; first paint faster |
| Preload critical JS | Reduces main-thread wait; interactive sooner |
| Prefetch likely next page | Makes navigation feel instant |
| Preconnect to third parties | Saves DNS + TCP + TLS time for CDNs, APIs |
| Limit preloads | Too many preloads compete for bandwidth; prioritize above-the-fold |
| Use versioned URLs | Ensure preload URLs match actual asset URLs (with hash in prod) |

!!! danger "Versioned Assets"
    In production, AssetMapper uses hashed filenames (e.g. `app-abc123.js`). Ensure your preload URLs use the versioned path. Use the `asset()` function to get the correct URL: `$this->generateUrl('app_asset', ['path' => 'app.js'])` or the equivalent that resolves to the versioned URL.

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Preload not working | Wrong URL or `as` attribute | Use absolute URLs; set `as` to `style`, `script`, `font`, etc. |
| Duplicate preloads | AssetMapper + WebLink both add | Remove one; or use WebLink only for page-specific assets |
| 404 on preloaded URL | Path wrong in prod | Use `asset()` or router to generate versioned URLs |
| Prefetch ignored | Browser policy | Prefetch is a hint; browsers may ignore. Ensure URL is same-origin or CORS-enabled |
| Link header overwritten | Multiple listeners set Link | Use `$response->headers->add()` or append to existing Link header |

---

## GenericLinkProvider (Advanced)

For more complex scenarios, use `GenericLinkProvider` to collect links and merge them:

```php
use Symfony\Component\WebLink\GenericLinkProvider;

$linkProvider = new GenericLinkProvider([
    new Link('preload', '/assets/app.css')->withAttribute('as', 'style'),
]);
$request->attributes->set('_links', $linkProvider);
```

The HttpKernel can merge these into the response. Check Symfony's WebLink documentation for the full flow.

---

## Summary

- **Preload**: Critical CSS/JS; use `as` attribute; high priority.
- **Prefetch**: Likely next page; low priority.
- **Listener**: Add Link headers in a response listener for consistency.
- **AssetMapper**: Already adds modulepreload; avoid duplicates.
- **Production**: Use versioned asset URLs; limit preloads to critical resources.
