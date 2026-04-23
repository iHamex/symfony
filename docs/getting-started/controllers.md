# Controllers

Controllers are the entry points for your application's HTTP logic. They receive requests, coordinate with services, and return responses. This chapter covers controller best practices, request handling, and response types in Symfony 8.

## Overview

A controller is a PHP class whose methods are mapped to routes. When a route matches, Symfony instantiates the controller (or reuses it), resolves method arguments from the request, and invokes the action. The return value is converted into an HTTP response.

## What You Will Learn

- How Symfony resolves controller arguments (request, route params, services)
- How to use `AbstractController` helpers
- How to return different response types (Response, JsonResponse, RedirectResponse)
- Best practices for controller design
- Advanced patterns: MapRequestPayload, argument resolvers, and testing

## Prerequisites

You should understand [Creating Pages](creating-pages.md) and [Routing & URLs](routing-urls.md). Knowledge of PHP type hints and dependency injection is helpful.

---

## Controller Argument Resolution

Symfony automatically injects arguments into controller methods based on type hints and names:

| Type | Source |
|------|--------|
| `Request` | The current HTTP request |
| `int`, `string`, etc. (matching route param) | Route parameters |
| Service type-hints | Dependency injection from the container |
| `#[MapRequestPayload]` DTO | Request body (JSON, form) |
| `#[MapQueryString]` DTO | Query string parameters |

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use App\Repository\ProductRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    final class ProductController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
        ) {}

        #[Route('/product/{id}', name: 'app_product_show')]
        public function show(int $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException('Product not found');
            }
            return new Response($product->getName());
        }

        #[Route('/products', name: 'app_product_search')]
        public function search(Request $request): Response
        {
            $query = $request->query->getString('q', '');
            $page = (int) $request->query->get('page', 1);
            return new Response("Search: {$query}, Page: {$page}");
        }
    }
    ```

=== "The Explanation"

    - **Constructor injection**: `ProductRepository` is injected once when the controller is created.
    - **Route param**: `$id` comes from the URL `/product/{id}`.
    - **Request**: Use `$request->query` for GET params, `$request->request` for POST body.
    - **createNotFoundException()**: Throws a 404 exception; Symfony converts it to an error response.

---

## MapRequestPayload for DTOs

!!! symfony8 "MapRequestPayload in Symfony 8"
    Use `#[MapRequestPayload]` to map JSON or form data to a DTO with validation. Replaces manual `json_decode` and form handling.

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\DTO;

    use Symfony\Component\Validator\Constraints as Assert;

    final readonly class CreateProductDTO
    {
        public function __construct(
            #[Assert\NotBlank]
            #[Assert\Length(min: 2, max: 100)]
            public string $name,

            #[Assert\Positive]
            public float $price,
        ) {}
    }
    ```

    ```php
    use App\DTO\CreateProductDTO;
    use Symfony\Component\HttpKernel\Attribute\MapRequestPayload;

    #[Route('/api/products', name: 'app_product_create', methods: ['POST'])]
    public function create(#[MapRequestPayload] CreateProductDTO $dto): JsonResponse
    {
        $product = $this->productService->create($dto->name, $dto->price);
        return new JsonResponse(['id' => $product->getId()], 201);
    }
    ```

=== "The Explanation"

    - **MapRequestPayload**: Resolves `CreateProductDTO` from the request body (JSON or form).
    - **Validation**: Symfony validates the DTO; invalid data returns 422 with validation errors.
    - **readonly**: DTO is immutable; matches Symfony's expectation for mapped payloads.

---

## Response Types

Symfony provides several response classes for common use cases:

| Class | Use Case |
|-------|----------|
| `Response` | Generic HTML or custom content |
| `JsonResponse` | JSON API responses |
| `RedirectResponse` | 302/301 redirects |
| `StreamedResponse` | Large or streaming output |
| `BinaryFileResponse` | File downloads |

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\RedirectResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    final class ApiController extends AbstractController
    {
        #[Route('/api/status', name: 'app_api_status')]
        public function status(): JsonResponse
        {
            return new JsonResponse([
                'status' => 'ok',
                'version' => '1.0',
            ]);
        }

        #[Route('/old-page', name: 'app_old')]
        public function old(): RedirectResponse
        {
            return $this->redirectToRoute('app_hello');
        }

        #[Route('/download', name: 'app_download')]
        public function download(): Response
        {
            return new Response(
                'File content here',
                200,
                [
                    'Content-Type' => 'text/plain',
                    'Content-Disposition' => 'attachment; filename="data.txt"',
                ]
            );
        }
    }
    ```

=== "The Explanation"

    - **JsonResponse**: Sets `Content-Type: application/json` and encodes arrays/objects to JSON.
    - **redirectToRoute()**: Generates a URL from the route name and returns a `RedirectResponse`.
    - **Custom headers**: Pass a third argument to `Response` constructor for headers.

---

## AbstractController Helpers

`AbstractController` provides shortcuts for common tasks:

| Method | Purpose |
|--------|---------|
| `render()` | Render a Twig template and return Response |
| `renderForm()` | Render a form with a template |
| `redirectToRoute()` | Redirect to a named route |
| `createNotFoundException()` | Throw 404 |
| `createAccessDeniedException()` | Throw 403 |
| `addFlash()` | Add a flash message |
| `isGranted()` | Check security authorization |
| `getUser()` | Get current authenticated user |

=== "The Code"

    ```php
    #[Route('/dashboard', name: 'app_dashboard')]
    public function dashboard(): Response
    {
        $this->addFlash('success', 'Welcome back!');
        return $this->render('dashboard/index.html.twig', [
            'user' => $this->getUser(),
        ]);
    }
    ```

=== "The Explanation"

    - **render()**: Renders `templates/dashboard/index.html.twig` with variables. Returns a `Response`.
    - **addFlash()**: Stores a message in the session for the next request (e.g. "Saved successfully").
    - **getUser()**: Returns the current authenticated user (or null).

---

## Invokable Controllers

For controllers with a single action, use `__invoke()` so the class itself is the action:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/about', name: 'app_about')]
    final class AboutController extends AbstractController
    {
        public function __invoke(): Response
        {
            return $this->render('about.html.twig');
        }
    }
    ```

=== "The Explanation"

    - **Route on class**: No method name in the route; Symfony calls `__invoke()`.
    - **Single responsibility**: One URL, one controller, one action. Keeps routing simple.

---

## Best Practices

!!! note "Controller Design"
    - Keep controllers thin: delegate business logic to services.
    - Use `readonly` for injected dependencies (PHP 8.2+).
    - Mark controllers `final` to prevent unintended inheritance.
    - Prefer `#[Route]` attributes over configuration files.

!!! symfony8 "PHP 8.4 in Controllers"
    Use `readonly` constructor properties and `declare(strict_types=1)` for type safety. Asymmetric visibility (`public private(set)`) can be used for response DTOs returned from controllers.

### Pitfalls to Avoid

| Pitfall | Solution |
|---------|----------|
| Fat controllers | Extract logic to services |
| Direct DB access | Use repositories |
| No validation | Use MapRequestPayload or form validation |
| Hardcoded URLs | Use `path()` or `redirectToRoute()` |
| Missing error handling | Use `createNotFoundException()` for 404 |

---

## Testing Controllers

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Tests\Controller;

    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    final class ProductControllerTest extends WebTestCase
    {
        public function testShowReturns200(): void
        {
            $client = static::createClient();
            $client->request('GET', '/product/1');

            $this->assertResponseIsSuccessful();
        }

        public function testShowReturns404ForInvalidId(): void
        {
            $client = static::createClient();
            $client->request('GET', '/product/99999');

            $this->assertResponseStatusCodeSame(404);
        }
    }
    ```

=== "The Explanation"

    - **WebTestCase**: Provides `createClient()` for HTTP requests.
    - **assertResponseIsSuccessful()**: Asserts 2xx status.
    - **assertResponseStatusCodeSame()**: Asserts exact status code.

---

## CLI Workflows

```bash
# List controllers (via routes)
php bin/console debug:router

# Check argument resolution for a route
php bin/console debug:router app_product_show
```

---

## Next Steps

Learn how to render HTML with Twig templates in [Templates & Twig](templates-twig.md).
