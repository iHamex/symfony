# Requests & Responses

Every HTTP interaction in Symfony is built around the `Request` and `Response` objects from the HttpFoundation component. Understanding these objects is essential for reading input, setting headers, and returning proper HTTP responses.

## Overview

Symfony uses the HttpFoundation component to abstract HTTP. A `Request` object encapsulates the incoming HTTP request (headers, query params, body, cookies). A `Response` object represents the outgoing HTTP response (status, headers, body). The entire application flow is: Request in, Response out.

## What You Will Learn

- The structure of `Request` and `Response` objects
- How to read request data (query, body, headers, files)
- How to build responses with proper status codes and headers
- How requests and responses flow through the kernel
- Best practices, edge cases, and testing

## Prerequisites

You should understand basic HTTP concepts (methods, headers, status codes). Familiarity with [Controllers](../getting-started/controllers.md) is helpful.

---

## The Request Object

The `Request` class provides access to all incoming data:

| Property/Method | Purpose |
|-----------------|---------|
| `$request->query` | GET parameters (ParameterBag) |
| `$request->request` | POST parameters (ParameterBag) |
| `$request->headers` | Request headers |
| `$request->cookies` | Cookies |
| `$request->files` | Uploaded files |
| `$request->server` | Server vars ($_SERVER) |
| `$request->getContent()` | Raw request body |
| `$request->getMethod()` | HTTP method (GET, POST, etc.) |

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    final class RequestDemoController extends AbstractController
    {
        #[Route('/demo/request', name: 'app_demo_request', methods: ['GET', 'POST'])]
        public function __invoke(Request $request): Response
        {
            $query = $request->query->getString('q', '');
            $page = (int) $request->query->get('page', 1);

            $body = $request->request->all();
            $contentType = $request->headers->get('Content-Type');
            $isJson = $request->headers->get('Content-Type') === 'application/json';

            $rawBody = $request->getContent();
            $method = $request->getMethod();

            $output = sprintf(
                "Query q=%s, page=%d | Method=%s | Content-Type=%s",
                $query,
                $page,
                $method,
                $contentType ?? 'none'
            );

            return new Response($output);
        }
    }
    ```

=== "The Explanation"

    - **query**: GET params. `getString('q', '')` returns string with default. `get('page', 1)` returns mixed.
    - **request**: POST form data. `all()` returns the full array.
    - **headers**: Use `get()` for a single header. `has()` to check existence.
    - **getContent()**: Raw body as string. Use for JSON or XML parsing.
    - **getMethod()**: Returns `GET`, `POST`, `PUT`, `DELETE`, etc.

---

## ParameterBag Methods

`query` and `request` are `ParameterBag` instances. Use typed getters for safety:

| Method | Return Type | Default |
|--------|-------------|---------|
| `get($key, $default)` | mixed | second arg |
| `getString($key, $default)` | string | second arg |
| `getInt($key, $default)` | int | second arg |
| `getBoolean($key, $default)` | bool | second arg |
| `all()` | array | - |
| `has($key)` | bool | - |

!!! note "Prefer Typed Getters"
    Use `getString()`, `getInt()`, `getBoolean()` instead of `get()` to avoid type coercion issues.

---

## JSON Request Body

For API endpoints, parse JSON from the request body:

=== "The Code"

    ```php
    #[Route('/api/data', name: 'app_api_data', methods: ['POST'])]
    public function postData(Request $request): JsonResponse
    {
        $data = json_decode($request->getContent(), true, 512, JSON_THROW_ON_ERROR);
        $name = $data['name'] ?? 'unknown';
        return new JsonResponse(['received' => $name]);
    }
    ```

=== "The Explanation"

    - **getContent()**: Raw body. For JSON, decode with `json_decode(..., true)` for array.
    - **JSON_THROW_ON_ERROR**: PHP 7.3+ throws on invalid JSON instead of returning null.

!!! symfony8 "MapRequestPayload"
    Symfony 7.2+ offers `#[MapRequestPayload]` to map JSON/form data to DTOs with validation. See the API and Forms chapters for details.

---

## File Uploads

Access uploaded files via `$request->files`:

=== "The Code"

    ```php
    #[Route('/upload', name: 'app_upload', methods: ['POST'])]
    public function upload(Request $request): Response
    {
        $file = $request->files->get('document');
        if (!$file || !$file->isValid()) {
            return new Response('Invalid file', 400);
        }
        $path = $file->move('/tmp/uploads', $file->getClientOriginalName());
        return new Response('Saved: ' . $path->getPathname());
    }
    ```

=== "The Explanation"

    - **files->get()**: Returns `UploadedFile` or null.
    - **isValid()**: Check for upload errors (size, partial upload, etc.).
    - **move()**: Move to destination directory with optional new name.

---

## The Response Object

`Response` has three main parts: status code, headers, and body:

=== "The Code"

    ```php
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\RedirectResponse;
    use Symfony\Component\HttpFoundation\StreamedResponse;

    // Simple HTML
    $response = new Response('Hello', 200, ['Content-Type' => 'text/html']);

    // JSON
    $response = new JsonResponse(['key' => 'value']);

    // Redirect
    $response = new RedirectResponse('/other-url', 302);

    // Custom status and headers
    $response = new Response('Not Found', 404);
    $response->headers->set('X-Custom', 'value');
    $response->setStatusCode(200);
    ```

=== "The Explanation"

    - **Constructor**: `(content, status, headers)`. Status defaults to 200.
    - **JsonResponse**: Sets `Content-Type: application/json` and encodes data.
    - **RedirectResponse**: Sets `Location` header and 302 (or 301) status.
    - **headers**: ParameterBag; use `set()`, `get()`, `has()`.

---

## Response Helpers

| Method | Purpose |
|--------|---------|
| `$response->setContent($body)` | Set response body |
| `$response->setStatusCode(404)` | Set status code |
| `$response->headers->set('Name', 'Value')` | Set header |
| `$response->setPrivate()` | Prevent caching (default) |
| `$response->setPublic()` | Allow caching |
| `$response->setMaxAge(3600)` | Cache for 1 hour |

=== "The Code"

    ```php
    $response = new Response($content);
    $response->setStatusCode(Response::HTTP_OK);
    $response->headers->set('Cache-Control', 'public, max-age=3600');
    $response->headers->set('X-Request-ID', $requestId);
    return $response;
    ```

---

## Request Flow Through the Kernel

Symfony's HTTP kernel transforms a `Request` into a `Response`:

1. **Request** enters the kernel
2. **Event dispatcher** fires `KernelEvents::REQUEST`
3. **Router** matches URL to controller
4. **Controller** is executed; returns `Response`
5. **Event dispatcher** fires `KernelEvents::RESPONSE`
6. **Response** is sent to the client

!!! note "Kernel as Central Hub"
    The kernel does not contain business logic. It orchestrates routing, controllers, and events. See [Kernel](kernel.md) for details.

---

## Common Status Codes

| Code | Constant | Use |
|------|----------|-----|
| 200 | `Response::HTTP_OK` | Success |
| 201 | `Response::HTTP_CREATED` | Resource created |
| 204 | `Response::HTTP_NO_CONTENT` | Success, no body |
| 301 | `Response::HTTP_MOVED_PERMANENTLY` | Permanent redirect |
| 302 | `Response::HTTP_FOUND` | Temporary redirect |
| 400 | `Response::HTTP_BAD_REQUEST` | Client error |
| 401 | `Response::HTTP_UNAUTHORIZED` | Not authenticated |
| 403 | `Response::HTTP_FORBIDDEN` | Not authorized |
| 404 | `Response::HTTP_NOT_FOUND` | Not found |
| 500 | `Response::HTTP_INTERNAL_SERVER_ERROR` | Server error |

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use typed getters | Avoid type coercion bugs |
| Validate input | Never trust client data |
| Set Content-Type | Browsers and clients need it |
| Use status constants | Readable, avoids magic numbers |
| Prefer MapRequestPayload | Type-safe, validated DTOs |

---

## Edge Cases and Pitfalls

| Pitfall | Solution |
|---------|----------|
| Empty JSON body | Check `getContent()` before decode; handle empty string |
| Method override | Symfony supports `_method` in POST for PUT/DELETE |
| Content-Type for JSON | Set `Content-Type: application/json` when returning JSON |
| Large request body | Use `StreamedResponse` or chunked output for large responses |

---

## Testing Requests and Responses

=== "The Code"

    ```php
    $client = static::createClient();
    $client->request('POST', '/api/data', [], [], [
        'CONTENT_TYPE' => 'application/json',
    ], json_encode(['name' => 'Test']));

    $this->assertResponseIsSuccessful();
    $this->assertResponseHeaderSame('Content-Type', 'application/json');
    $data = json_decode($client->getResponse()->getContent(), true);
    $this->assertSame('Test', $data['received']);
    ```

=== "The Explanation"

    - **request()**: Simulates HTTP request with optional body and headers.
    - **getResponse()**: Access the Response object for assertions.

---

## Next Steps

Learn how the kernel orchestrates the request-response cycle in [Kernel](kernel.md).
