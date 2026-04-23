# Creating Pages

A "page" in Symfony is the result of a **route** that maps a URL to a **controller** action. This chapter shows how to create your first page from scratch: define a route, write a controller, and return a response.

## Overview

In Symfony, every URL is handled by a controller—a PHP class with methods that receive the HTTP request and return an HTTP response. Creating a page means defining a route (URL pattern) and a controller action that produces the content.

## What You Will Learn

- How routes and controllers work together
- How to create a controller class with attribute-based routing
- How to return different response types (HTML, JSON)
- Where controller files live in the project
- Best practices and common pitfalls when creating pages

## Prerequisites

You should have completed [Setup & Installation](setup-installation.md) and have a running Symfony 8 project. Basic PHP class syntax is assumed.

---

## The Request-Response Flow

When a user visits a URL, Symfony:

1. Matches the URL to a **route** (defined by attributes or config)
2. Instantiates the **controller** and calls the matching **action** (method)
3. The action returns a **Response** object
4. Symfony sends that response to the client

```
Browser → Request → Kernel → Router → Controller → Response → Browser
```

---

## Your First Controller

Create a controller that responds with "Hello Symfony 8" at the `/hello` URL.

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    final class HelloController extends AbstractController
    {
        #[Route('/hello', name: 'app_hello', methods: ['GET'])]
        public function __invoke(): Response
        {
            return new Response(
                '<html><body><h1>Hello Symfony 8</h1></body></html>',
                200,
                ['Content-Type' => 'text/html']
            );
        }
    }
    ```

=== "The Explanation"

    - **Namespace**: Controllers live under `App\Controller`.
    - **AbstractController**: Base class providing helper methods (we use it for consistency; you can also use a plain class).
    - **#[Route(...)]**: Attribute defines the URL `/hello`, route name `app_hello`, and allowed HTTP method `GET`.
    - **__invoke()**: Invokable controller—Symfony calls this method when the route matches. No need for a separate action name.
    - **Response**: Returns an HTTP 200 response with HTML content and `Content-Type: text/html`.

=== "File Location"

    Save this file as `src/Controller/HelloController.php`. Symfony auto-discovers controllers in `src/Controller/`.

---

## Verifying the Page

1. Ensure the dev server is running: `symfony serve` or `php -S localhost:8000 -t public/`
2. Open `http://localhost:8000/hello` in your browser
3. You should see "Hello Symfony 8"

!!! note "Route Names"
    The route name `app_hello` is used when generating URLs (e.g. in Twig: `{{ path('app_hello') }}`). Use descriptive, unique names prefixed with `app_`.

### Debugging Routes

```bash
# List all routes
php bin/console debug:router

# Match a specific URL
php bin/console router:match /hello
```

---

## Controller with Multiple Actions

A controller can have multiple methods, each with its own route:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/blog')]
    final class BlogController extends AbstractController
    {
        #[Route('', name: 'app_blog_index', methods: ['GET'])]
        public function index(): Response
        {
            return new Response('<h1>Blog Home</h1>');
        }

        #[Route('/{id}', name: 'app_blog_show', requirements: ['id' => '\d+'], methods: ['GET'])]
        public function show(int $id): JsonResponse
        {
            return new JsonResponse([
                'id' => $id,
                'title' => 'Post ' . $id,
            ]);
        }
    }
    ```

=== "The Explanation"

    - **Class-level #[Route('/blog')]**: Prefix for all routes in this controller. Combined with method routes: `/blog` and `/blog/{id}`.
    - **index()**: Serves `/blog` with HTML.
    - **show(int $id)**: Serves `/blog/123` (any integer). Symfony injects `$id` from the URL. Returns JSON via `JsonResponse`.
    - **requirements**: `\d+` ensures `{id}` is numeric; non-numeric URLs match other routes or 404.

=== "The Terminal Output"

    ```bash
    # Visit http://localhost:8000/blog
    # Visit http://localhost:8000/blog/42
    # Response: {"id":42,"title":"Post 42"}
    ```

---

## Response Types

| Type | Use Case |
|------|----------|
| `Response` | Generic HTML or custom content |
| `JsonResponse` | JSON API responses |
| `RedirectResponse` | 302/301 redirects |
| `StreamedResponse` | Large or streaming output |
| `BinaryFileResponse` | File downloads |

=== "The Code"

    ```php
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\RedirectResponse;
    use Symfony\Component\HttpFoundation\StreamedResponse;

    // JSON with custom status
    return new JsonResponse(['error' => 'Not found'], 404);

    // Redirect
    return $this->redirectToRoute('app_hello');
    return new RedirectResponse('/external-url', 301);

    // Streamed (e.g. large CSV)
    return new StreamedResponse(function () {
        $handle = fopen('php://output', 'w');
        fputcsv($handle, ['col1', 'col2']);
        fclose($handle);
    }, 200, ['Content-Type' => 'text/csv']);
    ```

=== "The Explanation"

    - **JsonResponse**: Automatically sets `Content-Type: application/json` and encodes data.
    - **redirectToRoute()**: Helper from `AbstractController`; generates URL from route name.
    - **StreamedResponse**: Callback is invoked when the response is sent; useful for large payloads.

---

## Best Practices

!!! note "Controller Design"
    - **Thin controllers**: Delegate business logic to services. Controllers should only coordinate.
    - **Single responsibility**: One controller per resource or feature area.
    - **Explicit methods**: Use `methods: ['GET']` or `['POST']` to restrict HTTP methods.
    - **Route names**: Always set a unique `name` for URL generation and debugging.

!!! danger "Avoid Business Logic in Controllers"
    Do not put database queries, calculations, or complex logic directly in controllers. Extract to services and inject them.

---

## PHP 8.4 Conventions

!!! symfony8 "Modern PHP in Controllers"
    Use PHP 8.4 features where appropriate: `readonly` for injected services, `final` for controllers to prevent inheritance issues, and `declare(strict_types=1)` for type safety.

=== "The Code"

    ```php
    final class ProductController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
        ) {}

        #[Route('/product/{id}', name: 'app_product_show')]
        public function show(int $id): Response
        {
            $product = $this->productRepository->find($id);
            return new Response($product?->getName() ?? 'Not found');
        }
    }
    ```

=== "The Explanation"

    - **readonly**: Injected dependencies cannot be reassigned.
    - **final**: Prevents extending the controller; avoids accidental overrides.
    - **Nullsafe operator**: `$product?->getName()` safely handles null.

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Route not found | Run `php bin/console cache:clear`; check `debug:router` |
| 404 on new controller | Ensure class is in `App\Controller` and has `#[Route]` |
| Duplicate route names | Each route must have a unique `name` |
| Method not allowed | Add the correct `methods` to the route |
| Controller not autowired | Check `config/services.php` includes `App\Controller` |

---

## Testing Your Page

Create a simple functional test:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Tests\Controller;

    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    final class HelloControllerTest extends WebTestCase
    {
        public function testHelloPage(): void
        {
            $client = static::createClient();
            $client->request('GET', '/hello');

            $this->assertResponseIsSuccessful();
            $this->assertSelectorTextContains('h1', 'Hello Symfony 8');
        }
    }
    ```

=== "The Explanation"

    - **WebTestCase**: Base class for HTTP tests. `createClient()` returns a test client.
    - **request()**: Simulates an HTTP request.
    - **assertResponseIsSuccessful()**: Asserts 2xx status.
    - **assertSelectorTextContains()**: Asserts DOM content.

Run with: `php bin/console phpunit tests/Controller/HelloControllerTest.php`

---

## Next Steps

Learn how routes are matched and how to use parameters in [Routing & URLs](routing-urls.md).
