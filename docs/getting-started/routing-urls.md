# Routing & URLs

Routing is the mechanism that maps URLs to controller actions. This chapter covers how to define routes with attributes, use URL parameters, generate URLs in code and templates, and control route precedence.

## Overview

When a request arrives, Symfony's router examines the URL and matches it against defined routes. Each route specifies a URL pattern, a controller action, and optional constraints. Understanding routing is essential for building clean, maintainable URLs.

## What You Will Learn

- How attribute-based routing works
- How to define URL parameters and requirements
- How to generate URLs with `UrlGeneratorInterface` and Twig's `path()`
- How route precedence and conflicts are resolved
- Advanced patterns: localized routes, conditions, and route groups

## Prerequisites

You should understand [Creating Pages](creating-pages.md) and how controllers respond to requests. Familiarity with PHP attributes (PHP 8+) is helpful.

---

## Route Anatomy

A route has three main parts:

| Part | Purpose |
|------|---------|
| **Path** | URL pattern (e.g. `/blog/{slug}`) |
| **Name** | Unique identifier for URL generation |
| **Controller** | Class and method to invoke |

Additional options: `methods`, `requirements`, `defaults`, `options`, `condition`.

---

## Basic Route Definition

Routes are defined with the `#[Route]` attribute from `Symfony\Component\Routing\Attribute\Route`:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    final class ProductController extends AbstractController
    {
        #[Route('/product/{id}', name: 'app_product_show', requirements: ['id' => '\d+'])]
        public function show(int $id): Response
        {
            return new Response("Product #{$id}");
        }
    }
    ```

=== "The Explanation"

    - **Path**: `/product/{id}` matches `/product/1`, `/product/42`, etc. The `{id}` is a **route parameter**.
    - **requirements**: `['id' => '\d+']` restricts `{id}` to digits only. `/product/abc` would not match.
    - **Method parameter**: `int $id` is automatically populated from the URL by Symfony's argument resolver.

=== "The Terminal Output"

    ```bash
    # php bin/console debug:router
    # app_product_show   GET    /product/{id}
    ```

---

## Route Prefixes

Use a class-level `#[Route]` to prefix all routes in a controller:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller\Admin;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/admin', name: 'app_admin_')]
    final class DashboardController extends AbstractController
    {
        #[Route('', name: 'dashboard', methods: ['GET'])]
        public function index(): Response
        {
            return new Response('Admin Dashboard');
        }

        #[Route('/users', name: 'users', methods: ['GET'])]
        public function users(): Response
        {
            return new Response('User List');
        }
    }
    ```

=== "The Explanation"

    - **Class Route**: `/admin` path prefix, `app_admin_` name prefix.
    - **index()**: Path `''` + prefix = `/admin`. Name = `app_admin_dashboard`.
    - **users()**: Path `/users` + prefix = `/admin/users`. Name = `app_admin_users`.

---

## Default Values and Optional Parameters

Parameters can have default values. Use `?` in the path for optional segments:

=== "The Code"

    ```php
    #[Route('/blog/{page}', name: 'app_blog_list', requirements: ['page' => '\d+'], defaults: ['page' => 1])]
    public function list(int $page): Response
    {
        return new Response("Page {$page}");
    }

    #[Route('/archive/{year}/{month?}', name: 'app_archive', defaults: ['month' => null])]
    public function archive(int $year, ?int $month): Response
    {
        $msg = $month ? "{$year}-{$month}" : (string) $year;
        return new Response("Archive: {$msg}");
    }
    ```

=== "The Explanation"

    - **list()**: `/blog` and `/blog/1` both work; `page` defaults to 1.
    - **archive()**: `{month?}` makes month optional. `/archive/2024` and `/archive/2024/03` both match.

---

## Generating URLs

Generate URLs in PHP or Twig to avoid hardcoding paths.

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Routing\Generator\UrlGeneratorInterface;

    final class LinkController extends AbstractController
    {
        #[Route('/links', name: 'app_links')]
        public function __invoke(UrlGeneratorInterface $urlGenerator): Response
        {
            $url = $urlGenerator->generate('app_product_show', ['id' => 42]);
            $absoluteUrl = $urlGenerator->generate('app_product_show', ['id' => 42], UrlGeneratorInterface::ABSOLUTE_URL);

            return new Response(
                "Relative: {$url}<br>Absolute: {$absoluteUrl}"
            );
        }
    }
    ```

=== "The Explanation"

    - **UrlGeneratorInterface**: Injected by the service container. Use `generate($name, $params, $referenceType)`.
    - **Relative URL**: Default; returns `/product/42`.
    - **Absolute URL**: Use `UrlGeneratorInterface::ABSOLUTE_URL` for full URLs (e.g. emails, redirects).

=== "In Twig"

    ```twig
    <a href="{{ path('app_product_show', { id: 42 }) }}">View Product</a>
    <a href="{{ url('app_product_show', { id: 42 }) }}">Absolute URL</a>
    ```

---

## HTTP Method Constraints

Restrict routes to specific HTTP methods:

=== "The Code"

    ```php
    #[Route('/article/create', name: 'app_article_create', methods: ['GET', 'POST'])]
    public function create(Request $request): Response
    {
        if ($request->isMethod('POST')) {
            // Handle form submission
        }
        return new Response('Show form');
    }

    #[Route('/article/{id}/delete', name: 'app_article_delete', methods: ['POST', 'DELETE'])]
    public function delete(int $id): Response
    {
        return new Response("Deleted {$id}");
    }
    ```

=== "The Explanation"

    - **methods**: Only listed methods match. `GET /article/create` and `POST /article/create` both hit `create()`.
    - **DELETE**: Often sent via JavaScript or a form with `_method=DELETE`.

---

## Route Precedence and Conflicts

When multiple routes could match the same URL, the **first matching route** wins. Order is determined by:

1. **Specificity**: More specific paths (fewer parameters) match first.
2. **Registration order**: Routes from config files, then attributes (by file/class order).
3. **Priority**: Use the `priority` option to force order.

=== "The Code"

    ```php
    // More specific route must come before generic {slug}
    #[Route('/blog/special', name: 'app_blog_special', priority: 10)]
    public function special(): Response { ... }

    #[Route('/blog/{slug}', name: 'app_blog_show', priority: -10)]
    public function show(string $slug): Response { ... }
    ```

=== "The Explanation"

    - **priority**: Higher values match first. Default is 0.
    - Without priority, `/blog/special` might match `{slug}` as "special" and never hit `special()`.

!!! warning "Route Conflict Pitfall"
    A route like `/blog/{id}` with `requirements: ['id' => '\d+']` will not match `/blog/create`. Add a separate route for `/blog/create` with higher priority.

---

## Localized Routes

Use the `_locale` parameter for multi-language sites:

=== "The Code"

    ```php
    #[Route('/{_locale}/about', name: 'app_about', requirements: ['_locale' => 'en|fr|de'], defaults: ['_locale' => 'en'])]
    public function about(string $_locale): Response
    {
        return new Response("About page (locale: {$_locale})");
    }
    ```

=== "The Explanation"

    - **_{locale}**: Special parameter. Symfony uses it for translation and locale switching.
    - **requirements**: Restrict to supported locales.
    - **defaults**: Fallback when no locale in URL.

---

## Route Conditions

Use the `condition` option to add runtime constraints (e.g. host, expression):

=== "The Code"

    ```php
    #[Route('/api/data', name: 'app_api_data', condition: "request.headers.get('X-API-Key') matches '/^[a-z0-9]+$/'")]
    public function apiData(): Response
    {
        return new JsonResponse(['data' => 'ok']);
    }
    ```

=== "The Explanation"

    - **condition**: Expression language. `request` is the Request object.
    - Use for host-based routing, header checks, or custom logic.

---

## Importing Routes from Config

For large applications, import routes from PHP or YAML:

=== "The Code"

    ```php
    // config/routes.php
    <?php

    return [
        'app' => [
            'type' => 'attribute',
            'resource' => '../src/Controller/',
            'prefix' => '',
        ],
        'admin' => [
            'resource' => 'admin_routes.php',
            'prefix' => '/admin',
        ],
    ];
    ```

=== "The Explanation"

    - **type: attribute**: Load routes from `#[Route]` attributes in `src/Controller/`.
    - **resource**: Path to controllers or a route file.
    - **prefix**: Prepended to all paths from that resource.

---

## Listing and Debugging Routes

```bash
# List all routes
php bin/console debug:router

# Match a specific URL
php bin/console router:match /product/42

# Show route details
php bin/console debug:router app_product_show
```

!!! symfony8 "PHP Config for Routes"
    Symfony 8 prefers attributes for routing. Legacy YAML config (`config/routes.yaml`) is still supported; attributes take precedence when both exist.

---

## Best Practices

| Practice | Reason |
|---------|--------|
| Always set `name` | Required for URL generation and debugging |
| Use `requirements` for params | Prevents invalid values (e.g. non-numeric IDs) |
| Prefer `path()` over hardcoded URLs | Survives URL changes |
| Use `methods` | Restrict to intended HTTP verbs |
| Prefix route names | Avoid collisions (`app_`, `admin_`) |

---

## Migration from YAML Routes

If migrating from YAML:

```yaml
# Old: config/routes.yaml
app_product_show:
    path: /product/{id}
    controller: App\Controller\ProductController::show
    requirements:
        id: '\d+'
```

```php
// New: attribute on controller
#[Route('/product/{id}', name: 'app_product_show', requirements: ['id' => '\d+'])]
public function show(int $id): Response
```

Both work; attributes keep routing next to the controller.

---

## Next Steps

Dive deeper into controller patterns and request handling in [Controllers](controllers.md).
