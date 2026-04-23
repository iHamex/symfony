# Errors & Debugging

Symfony provides a robust error handling system and a debug toolbar with profiler. Exceptions are converted to HTTP responses, and in development you get detailed error pages and performance insights.

## What You Will Learn

- How Symfony handles exceptions and converts them to HTTP responses
- How to use the debug toolbar and profiler
- How to customize error pages
- How to log and handle errors in production

**Prerequisites:** You should understand HTTP status codes and basic exception handling in PHP. Controller knowledge is required.

---

## Concept: Exception Handling

When an exception is thrown, Symfony's `HttpKernel` catches it and delegates to an **exception listener**. The listener converts the exception to an `HTTPException` or a custom response. In development, you see a detailed error page; in production, you see a generic error page.

**Context:** Without structured error handling, uncaught exceptions cause white screens or raw stack traces. Symfony's system gives you control over what users see and what gets logged.

---

## The Debug Toolbar and Profiler

In the `dev` environment, Symfony shows a **debug toolbar** at the bottom of the page with request timing, database queries, and more. Clicking it opens the **profiler**, a detailed view of the request.

=== "The Code"

    ```php
    // config/packages/dev/web_profiler.php
    <?php

    use Symfony\Config\WebProfilerConfig;

    return static function (WebProfilerConfig $webProfiler): void {
        $webProfiler->toolbar(true)
            ->interceptRedirects(false);

        $webProfiler->excludedAjaxPaths('^/admin');
    };
    ```

=== "The Explanation"

    - **`toolbar(true)`** enables the debug toolbar. **`interceptRedirects`** lets you see the response before redirect.
    - **`excludedAjaxPaths`** hides the toolbar for certain AJAX requests.
    - The profiler stores the last 20 requests by default. Access it via the toolbar or by appending `?_profiler` to a URL.

=== "The Terminal Output"

    ```bash
    symfony serve
    # Visit any page; toolbar appears at bottom
    # Click to open profiler; inspect request, response, events, DB queries
    ```

---

## Custom Error Pages

Symfony looks for error templates in `templates/bundles/TwigBundle/Exception/`:

=== "The Code"

    ```
    templates/
    bundles/
        TwigBundle/
            Exception/
                error404.html.twig
                error500.html.twig
                error.html.twig
    ```

    ```twig
    {# templates/bundles/TwigBundle/Exception/error404.html.twig #}
    {% extends 'base.html.twig' %}

    {% block title %}Page Not Found{% endblock %}

    {% block body %}
        <h1>Page Not Found</h1>
        <p>The requested page could not be found.</p>
        <a href="{{ path('home') }}">Return to homepage</a>
    {% endblock %}
    ```

    ```twig
    {# templates/bundles/TwigBundle/Exception/error500.html.twig #}
    {% extends 'base.html.twig' %}

    {% block title %}Server Error{% endblock %}

    {% block body %}
        <h1>Something went wrong</h1>
        <p>We're sorry. Please try again later.</p>
    {% endblock %}
    ```

=== "The Explanation"

    - **`error404.html.twig`** is used for 404 responses. **`error500.html.twig`** for 500 errors.
    - **`error.html.twig`** is the fallback for other HTTP errors.
    - These templates are used in production. In `dev`, the default exception page is shown instead.

=== "The Terminal Output"

    ```bash
    # In prod: 404 and 500 show your custom pages
    # In dev: detailed exception page is shown
    ```

---

## Throwing HTTP Exceptions

Use Symfony's HTTP exception classes for clean, status-aware errors:

=== "The Code"

    ```php
    // src/Controller/ProductController.php
    <?php

    namespace App\Controller;

    use App\Repository\ProductRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\HttpKernel\Attribute\MapRequestPayload;
    use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
    use Symfony\Component\Routing\Attribute\Route;

    class ProductController extends AbstractController
    {
        public function __construct(
            private ProductRepository $productRepository,
        ) {}

        #[Route('/product/{id}', name: 'product_show', methods: ['GET'])]
        public function show(int $id): Response
        {
            $product = $this->productRepository->find($id);

            if (!$product) {
                throw new NotFoundHttpException('Product not found');
            }

            return $this->render('product/show.html.twig', ['product' => $product]);
        }
    }
    ```

=== "The Explanation"

    - **`NotFoundHttpException`** produces a 404 response. Symfony also provides `AccessDeniedHttpException` (403), `BadRequestHttpException` (400), etc.
    - **`$this->createNotFoundException()`** is a shortcut for `new NotFoundHttpException()`.
    - The exception message is used in logs and in the dev error page; in production it may be hidden for security.

=== "The Terminal Output"

    ```bash
    # GET /product/999 (no product) returns 404 with your error template
    ```

---

## Error Logging and Production

Symfony logs exceptions in the `kernel.exception` event. Configure Monolog to capture errors:

=== "The Code"

    ```php
    // config/packages/prod/monolog.php
    <?php

    use Symfony\Config\MonologConfig;

    return static function (MonologConfig $monolog): void {
        $monolog->handler('main')
            ->type('fingers_crossed')
            ->actionLevel('error')
            ->handler('nested')
            ->channels()->elements(['!event']);

        $monolog->handler('nested')
            ->type('stream')
            ->path('%kernel.logs_dir%/%kernel.environment%.log')
            ->level('debug');
    };
    ```

=== "The Explanation"

    - **`fingers_crossed`** buffers all logs until an `error` level log appears, then flushes everything. Useful to capture context when an error occurs.
    - In production, avoid logging `debug` level to reduce volume and avoid leaking sensitive data.

=== "The Terminal Output"

    ```bash
    # Errors are logged to var/log/prod.log
    ```

---

## Common HTTP Exceptions

| Exception | HTTP Status |
|-----------|-------------|
| `NotFoundHttpException` | 404 |
| `AccessDeniedHttpException` | 403 |
| `BadRequestHttpException` | 400 |
| `UnauthorizedHttpException` | 401 |
| `ConflictHttpException` | 409 |
| `GoneHttpException` | 410 |

!!! abstract "Use Symfony Exceptions"
    Prefer Symfony's HTTP exceptions over generic `\Exception` so the framework can map them to correct status codes and error pages.

---

---

## Exception Listeners and Custom Handling

You can customize how exceptions are converted to responses by registering an event subscriber for `kernel.exception`.

=== "The Code"

    ```php
    // src/EventListener/ExceptionListener.php
    <?php

    namespace App\EventListener;

    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
    use Symfony\Component\HttpKernel\Event\ExceptionEvent;
    use Symfony\Component\HttpKernel\Exception\HttpExceptionInterface;
    use Symfony\Component\HttpFoundation\JsonResponse;

    #[AsEventListener(event: 'kernel.exception', priority: -10)]
    class ExceptionListener
    {
        public function onKernelException(ExceptionEvent $event): void
        {
            $exception = $event->getThrowable();

            if ($event->getRequest()->headers->get('Accept') === 'application/json') {
                $status = $exception instanceof HttpExceptionInterface
                    ? $exception->getStatusCode()
                    : 500;
                $event->setResponse(new JsonResponse([
                    'error' => $exception->getMessage(),
                    'code' => $status,
                ], $status));
            }
        }
    }
    ```

=== "The Explanation"

    - **`ExceptionEvent`** provides the exception and request. **`setResponse()`** overrides the default handling.
    - Check `Accept` header to return JSON for API requests. Do not expose internal error details in production.
    - Use **priority** to run before or after the default exception listener.

---

## Backtrace and Source Context

In development, the exception page shows a backtrace with source context. In production, stack traces are hidden; only the message may be shown (configurable).

!!! danger "Never Expose Stack Traces in Production"
    Set `APP_DEBUG=0` and `APP_ENV=prod` in production. Custom error pages should not reveal file paths or internal details.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **APP_DEBUG** | Always `0` in production |
| **Error pages** | Custom 404/500 templates; generic messages; no stack traces |
| **Logging** | Log all exceptions with context; use FingersCrossedHandler to capture preceding logs |
| **Monitoring** | Integrate with Sentry, Bugsnag, or similar for error tracking |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Blank page on error | Check `display_errors`; ensure error handler is not suppressed; check logs |
| Profiler not showing | Ensure `APP_ENV=dev`; check `web_profiler` is enabled |
| Custom 404 not used | Clear cache; ensure template path is correct; check Twig namespace |
| Exception not logged | Verify `monolog` handlers include `error` level; check `kernel.exception` listener |

!!! abstract "Debugging Exceptions"
    Use `bin/console debug:event-dispatcher kernel.exception` to list exception listeners. Add `?profiler=1` to a URL to force profiler storage.

---

## Summary

- **Debug toolbar** and **profiler** provide request insights in development.
- **Custom error templates** in `templates/bundles/TwigBundle/Exception/` control the look of 404/500 pages.
- **`NotFoundHttpException`** and similar classes produce HTTP responses with correct status codes.
- Configure Monolog in production to log errors and avoid logging sensitive data.
- **Exception listeners** customize error handling (e.g. JSON for APIs).
- **Production**: `APP_DEBUG=0`; custom error pages; integrate with error monitoring.
