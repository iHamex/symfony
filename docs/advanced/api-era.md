# The API Era

Modern APIs demand efficiency, clarity, and security. Symfony 8 supports building APIs that scale: from minimal single-file endpoints to high-performance streaming responses, with consistent error contracts, versioning strategies, and stateless security. This chapter ties together the patterns and tools you need for production-ready APIs.

## What You Will Learn

- When and how to use single-file app style for lightweight API endpoints
- API versioning strategies (URL, header, and content negotiation)
- Standardized error response contracts and exception handling
- Stateless security guidance for APIs (tokens, CSRF, rate limiting)
- How JsonStreamer and TypeInfo fit into the API architecture

**Prerequisites:** You should understand controllers, routing, and the Serializer. Familiarity with [JsonStreamer](json-streamer.md) and [TypeInfo](typeinfo.md) is helpful but not required to start.

---

## Concept: The API Era Mindset

An **API** exposes your application's capabilities over HTTP. The "API Era" mindset means designing for clients (browsers, mobile apps, third-party integrations) that consume JSON, expect predictable contracts, and often handle large or streaming payloads. Symfony 8 provides components that make this efficient: single-file apps for simple endpoints, JsonStreamer for large payloads, and TypeInfo for type-safe schemas.

**Context:** Traditional web apps return HTML. APIs return structured data. The requirements differ: versioning matters, error formats must be consistent, and memory-efficient streaming becomes critical when datasets grow large.

---

## Single-File App Style

For small, self-contained API endpoints, you can keep routing and logic in a minimal structure. Symfony does not require a full controller class for every route; you can use invokable controllers or even single-file patterns where the entire endpoint lives in one place.

=== "The Code"

    ```php
    // src/Controller/HealthController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    final class HealthController extends AbstractController
    {
        #[Route('/api/health', name: 'api_health', methods: ['GET'])]
        public function __invoke(): Response
        {
            return new JsonResponse([
                'status' => 'ok',
                'timestamp' => time(),
            ]);
        }
    }
    ```

=== "The Explanation"

    - **Invokable controller**: A single `__invoke` method keeps the class focused on one responsibility.
    - **`final class`**: Prevents inheritance; encourages composition over extension.
    - **`declare(strict_types=1)`**: Enforces strict typing for API boundaries.
    - For truly minimal endpoints, you can use a single route file or a dedicated "micro" controller with no injected services.

=== "The Terminal Output"

    ```bash
    curl http://localhost:8000/api/health
    # {"status":"ok","timestamp":1737456000}
    ```

---

## When Single-File Style Fits

Use single-file or minimal controller style when:

| Scenario | Approach |
|----------|----------|
| Health check, ping, status | Single invokable controller |
| Webhook receiver with simple logic | One controller, one method |
| Proxy to external API | Thin controller + HTTP client service |
| Large dataset export | Controller + JsonStreamer (see [JsonStreamer](json-streamer.md)) |

Avoid it when you need shared middleware, complex validation, or multiple related endpoints; use a full controller class with injected services instead.

---

## API Versioning Strategy

Versioning lets clients request a specific API contract. Three common strategies are URL-based, header-based, and content negotiation.

=== "The Code"

    ```php
    // config/routes/api.php
    <?php

    declare(strict_types=1);

    use App\Controller\Api\ProductController;
    use Symfony\Component\Routing\Loader\Configurator\RoutingConfigurator;

    return static function (RoutingConfigurator $routes): void {
        $routes->import(ProductController::class, 'attribute')
            ->prefix('/api/v1')
            ->namePrefix('api_v1_');

        $routes->import(ProductController::class, 'attribute')
            ->prefix('/api/v2')
            ->namePrefix('api_v2_');
    };
    ```

    ```php
    // src/Controller/Api/ProductController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller\Api;

    use App\Repository\ProductRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    final class ProductController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
        ) {}

        #[Route('/products/{id}', name: 'product_show', methods: ['GET'])]
        public function show(int $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException('Product not found');
            }

            $data = [
                'id' => $product->getId(),
                'name' => $product->getName(),
                'price' => $product->getPrice(),
            ];

            return new JsonResponse($data);
        }
    }
    ```

=== "The Explanation"

    - **URL versioning**: `/api/v1/products/1` and `/api/v2/products/1` share the same controller but can be split later.
    - **`namePrefix`**: Avoids route name collisions (`api_v1_product_show` vs `api_v2_product_show`).
    - For header-based versioning, use a custom `Request` attribute or event subscriber to set the version from `X-API-Version` or `Accept: application/vnd.api+json;version=2`.

=== "The Terminal Output"

    ```bash
    curl http://localhost:8000/api/v1/products/1
    # {"id":1,"name":"Widget","price":19.99}
    ```

---

## Error Response Contracts

APIs should return consistent error shapes. Define a contract and use it everywhere.

=== "The Code"

    ```php
    // src/Contract/ApiErrorContract.php
    <?php

    declare(strict_types=1);

    namespace App\Contract;

    final readonly class ApiErrorContract
    {
        public function __construct(
            public string $code,
            public string $message,
            public ?string $detail = null,
            public ?array $errors = null,
        ) {}

        public function toArray(): array
        {
            return array_filter([
                'error' => [
                    'code' => $this->code,
                    'message' => $this->message,
                    'detail' => $this->detail,
                    'errors' => $this->errors,
                ],
            ], fn (mixed $v) => $v !== null);
        }
    }
    ```

    ```php
    // src/EventSubscriber/ApiExceptionSubscriber.php
    <?php

    declare(strict_types=1);

    namespace App\EventSubscriber;

    use App\Contract\ApiErrorContract;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\HttpKernel\Event\ExceptionEvent;
    use Symfony\Component\HttpKernel\Exception\HttpExceptionInterface;
    use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
    use Symfony\Component\HttpKernel\KernelEvents;
    use Symfony\Component\Validator\Exception\ValidationFailedException;

    final class ApiExceptionSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [
                KernelEvents::EXCEPTION => ['onKernelException', -128],
            ];
        }

        public function onKernelException(ExceptionEvent $event): void
        {
            $request = $event->getRequest();
            if (!str_starts_with($request->getPathInfo(), '/api/')) {
                return;
            }

            $exception = $event->getThrowable();
            $contract = $this->buildContract($exception);
            $status = $exception instanceof HttpExceptionInterface
                ? $exception->getStatusCode()
                : Response::HTTP_INTERNAL_SERVER_ERROR;

            $event->setResponse(new JsonResponse($contract->toArray(), $status));
        }

        private function buildContract(\Throwable $exception): ApiErrorContract
        {
            if ($exception instanceof NotFoundHttpException) {
                return new ApiErrorContract('NOT_FOUND', $exception->getMessage());
            }

            if ($exception instanceof ValidationFailedException) {
                $violations = $exception->getViolations();
                $errors = [];
                foreach ($violations as $v) {
                    $errors[] = ['field' => $v->getPropertyPath(), 'message' => $v->getMessage()];
                }
                return new ApiErrorContract('VALIDATION_FAILED', 'Validation failed', errors: $errors);
            }

            if ($exception instanceof HttpExceptionInterface) {
                return new ApiErrorContract(
                    'HTTP_ERROR',
                    $exception->getMessage(),
                    detail: $exception->getMessage(),
                );
            }

            return new ApiErrorContract('INTERNAL_ERROR', 'An unexpected error occurred');
        }
    }
    ```

=== "The Explanation"

    - **`ApiErrorContract`**: Immutable DTO defining the error shape. **`toArray()`** produces the JSON structure.
    - **`ApiExceptionSubscriber`**: Listens to `KernelEvents::EXCEPTION` and converts exceptions to JSON for `/api/*` routes.
    - **`ValidationFailedException`**: Thrown when `#[MapRequestPayload]` validation fails; subscriber maps violations to `errors`.
    - **`-128`** priority ensures this runs late so other subscribers can handle non-API routes first.

=== "The Terminal Output"

    ```bash
    curl -s http://localhost:8000/api/products/999
    # {"error":{"code":"NOT_FOUND","message":"Product not found"}}
    # HTTP 404
    ```

---

## Stateless Security Guidance

APIs often use token-based authentication (JWT, API keys) instead of sessions. Stateless design means the server does not store session data; each request carries enough information to authenticate and authorize.

!!! symfony8 "Stateless CSRF for APIs"
    For APIs that use cookie-based auth (e.g. SameSite cookies for SPA), use [Stateless CSRF](../security/csrf.md). For token-based APIs (Bearer, API key), CSRF is typically not needed because the token is not sent automatically by the browser.

=== "The Code"

    ```php
    // config/packages/security.php (excerpt)
    <?php

    declare(strict_types=1);

    use Symfony\Config\SecurityConfig;

    return static function (SecurityConfig $security): void {
        $security->firewall('api')
            ->pattern('^/api')
            ->stateless(true)
            ->jwt([]);

        $security->firewall('main')
            ->lazy(true);
    };
    ```

    ```php
    // src/Controller/Api/SecureProductController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller\Api;

    use App\Repository\ProductRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Http\Attribute\IsGranted;

    final class SecureProductController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
        ) {}

        #[Route('/api/products/{id}', name: 'api_product_show', methods: ['GET'])]
        #[IsGranted('PUBLIC_ACCESS')]
        public function show(int $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException();
            }
            return new JsonResponse(['id' => $product->getId(), 'name' => $product->getName()]);
        }

        #[Route('/api/admin/products', name: 'api_admin_products', methods: ['GET'])]
        #[IsGranted('ROLE_ADMIN')]
        public function list(): Response
        {
            $products = $this->productRepository->findAll();
            return new JsonResponse(array_map(fn ($p) => ['id' => $p->getId(), 'name' => $p->getName()], $products));
        }
    }
    ```

=== "The Explanation"

    - **`stateless(true)`**: No session is created for the API firewall. Each request must include credentials (JWT, API key).
    - **`#[IsGranted]`**: Restricts access by role or custom attribute. Unauthorized requests return 403.
    - **Rate limiting**: Use `symfony/rate-limiter` to throttle API requests. Apply the limiter in a listener or middleware.

=== "The Terminal Output"

    ```bash
    curl -H "Authorization: Bearer <token>" http://localhost:8000/api/admin/products
    # [{"id":1,"name":"Widget"},{"id":2,"name":"Gadget"}]
    ```

---

## JsonStreamer and TypeInfo in the API Stack

For large payloads, use [JsonStreamer](json-streamer.md) to stream JSON responses without loading everything into memory. For type-safe request/response schemas, use [TypeInfo](typeinfo.md) to describe and validate structures.

| Component | Use Case |
|-----------|----------|
| **JsonStreamer** | Streaming large collections (e.g. 10,000+ products), export endpoints, NDJSON-style responses |
| **TypeInfo** | Describing DTO shapes for JsonStreamer, validating API schemas, mapping request payloads |

=== "The Code"

    ```php
    // src/Controller/Api/ProductExportController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller\Api;

    use App\Dto\ProductDto;
    use App\Repository\ProductRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\StreamedResponse;
    use Symfony\Component\JsonStreamer\StreamWriterInterface;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\TypeInfo\Type;

    final class ProductExportController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
            private readonly StreamWriterInterface $jsonStreamWriter,
        ) {}

        #[Route('/api/products/export', name: 'api_products_export', methods: ['GET'])]
        public function export(): StreamedResponse
        {
            $products = $this->productRepository->streamAll();
            $dtos = $this->mapToDtos($products);
            $type = Type::list(Type::object(ProductDto::class));

            $generator = $this->jsonStreamWriter->write($dtos, $type);

            return new StreamedResponse($generator, 200, [
                'Content-Type' => 'application/json',
                'Content-Disposition' => 'attachment; filename="products.json"',
            ]);
        }

        private function mapToDtos(iterable $products): \Generator
        {
            foreach ($products as $product) {
                yield new ProductDto(
                    $product->getId(),
                    $product->getName(),
                    $product->getPrice(),
                );
            }
        }
    }
    ```

=== "The Explanation"

    - **`StreamWriterInterface::write()`** returns a generator; **`StreamedResponse`** sends chunks as they are yielded.
    - **`Type::list(Type::object(ProductExportDto::class))`** tells JsonStreamer the structure. See [TypeInfo](typeinfo.md) for building complex types.
    - **`streamAll()`** on the repository should yield entities (e.g. via Doctrine's `toIterable()`) to avoid loading all rows into memory.
    - For full details on streaming, memory, and testing, see [JsonStreamer](json-streamer.md).

=== "The Terminal Output"

    ```bash
    curl http://localhost:8000/api/products/export -o products.json
    # Streams JSON array of products to file
    ```

---

## Summary

- Use **single-file or invokable controller** style for minimal endpoints (health, webhooks).
- **Version APIs** via URL prefix (`/api/v1`), headers, or content negotiation.
- Define an **error contract** and use an **exception subscriber** to return consistent JSON errors for `/api/*`.
- Keep API firewalls **stateless**; use JWT or API keys. Apply **rate limiting** for production.
- Use **JsonStreamer** for large payloads and **TypeInfo** for type-safe schemas; see the dedicated chapters for details.
