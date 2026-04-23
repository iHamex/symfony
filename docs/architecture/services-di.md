# Services & Dependency Injection

Symfony's service container manages object creation and dependency injection. Instead of manually instantiating classes, you define services and let the container inject their dependencies. This chapter covers service definition, autowiring, and best practices.

## Overview

A **service** is an object managed by the container. The container creates services on demand (or once, if shared) and injects their dependencies. **Dependency injection (DI)** means the container "injects" required objects into a class rather than the class creating them itself. This promotes loose coupling and testability.

## What You Will Learn

- What a service is and how the container works
- How to use autowiring and autoconfiguration
- How to define services in PHP config
- How to inject services into controllers and other services
- Advanced patterns: tags, lazy services, and testing

## Prerequisites

You should understand PHP classes, constructors, and interfaces. Familiarity with [Controllers](../getting-started/controllers.md) is helpful.

---

## The Service Container

The container holds definitions for all services. When you request a service (e.g. by type-hinting it in a constructor), the container:

1. Looks up the service definition
2. Resolves its dependencies (recursively)
3. Instantiates the service
4. Returns it (and caches it if shared)

---

## Autowiring

Autowiring lets the container infer dependencies from type hints. No manual configuration needed for most services.

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use App\Repository\ProductRepository;

    final class ProductCatalog
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
        ) {}

        public function getFeaturedProducts(int $limit = 10): array
        {
            return $this->productRepository->findBy(
                ['featured' => true],
                ['createdAt' => 'DESC'],
                $limit
            );
        }
    }
    ```

=== "The Explanation"

    - **ProductRepository**: Type-hinted in constructor. Container finds the service implementing this type and injects it.
    - **readonly**: PHP 8.2+; prevents modification after construction.
    - No `services.yaml` entry needed: autoconfiguration registers `App\` classes as services.

---

## Service Configuration

Default config in `config/services.php` (or `.yaml`):

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    // config/services.php
    return [
        'parameters' => [
            'app.supported_locales' => ['en', 'fr', 'de'],
        ],
        'services' => [
            'defaults' => [
                'autowire' => true,
                'autoconfigure' => true,
            ],
            'App\\' => [
                'resource' => '../src/',
                'exclude' => [
                    '../src/DependencyInjection/',
                    '../src/Entity/',
                    '../src/Kernel.php',
                ],
            ],
            App\Service\EmailSender::class => [
                'arguments' => [
                    '$from' => '%env(MAILER_FROM)%',
                ],
            ],
        ],
    ];
    ```

=== "The Explanation"

    - **defaults**: All services get autowiring and autoconfiguration.
    - **App\\**: Registers all classes under `src/` as services, excluding entities and Kernel.
    - **EmailSender**: Explicit config to inject `$from` from env. Overrides autowiring for that argument.

---

## Manual Service Definition

When autowiring is not enough, define the service explicitly:

=== "The Code"

    ```php
    App\Service\ReportGenerator::class => [
        'arguments' => [
            '$outputDir' => '%kernel.project_dir%/var/reports',
            '$format' => 'pdf',
        ],
        'calls' => [
            ['setLogger', ['@logger']],
        ],
    ],
    ```

=== "The Explanation"

    - **arguments**: Injected by name (`$outputDir`, `$format`). Use `%param%` for parameters.
    - **calls**: Method calls after construction. `@logger` references the logger service.

---

## Service Tags

Tags group services for a common purpose. The container uses them to inject arrays of services:

=== "The Code"

    ```php
    App\Handler\OrderHandler::class => [
        'tags' => ['app.order_handler'],
    ],
    ```

    ```php
    // In a collector service
    use Symfony\Component\DependencyInjection\Attribute\TaggedIterator;

    public function __construct(
        #[TaggedIterator('app.order_handler')] iterable $handlers,
    ) {
        $this->handlers = iterator_to_array($handlers);
    }
    ```

=== "The Explanation"

    - **tags**: Mark the service. Other services can collect all tagged services.
    - **TaggedIterator**: Injects an iterator over all services with that tag.

---

## Service Attributes (PHP 8)

Use attributes to configure services without YAML/PHP config:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use Symfony\Component\DependencyInjection\Attribute\AsTaggedItem;
    use Symfony\Component\DependencyInjection\Attribute\Autowire;

    #[AsTaggedItem('app.handler', priority: -10)]
    final class HighPriorityHandler
    {
        public function __construct(
            #[Autowire('%kernel.project_dir%')]
            private readonly string $projectDir,
        ) {}
    }
    ```

=== "The Explanation"

    - **AsTaggedItem**: Registers the service with a tag and optional priority.
    - **Autowire**: Injects a parameter. Useful for `%param%` or service references.

!!! symfony8 "PHP 8 Attributes for DI"
    Symfony 8 encourages `#[Autowire]`, `#[AsTaggedItem]`, and similar attributes for service configuration. They keep config close to the code.

---

## Public vs Private Services

By default, services are **private**: only the container can inject them. Controllers and other public services are **public** so the controller resolver can access them.

You typically do not need to make services public manually. Autowiring handles it.

---

## Lazy Services

For expensive services, use lazy loading to defer instantiation until first use:

```php
App\Service\HeavyReportGenerator::class => [
    'lazy' => true,
],
```

The container injects a proxy; the real object is created on first method call.

---

## Lazy Objects and Lazy Services in Symfony 8

Symfony 8 uses **Lazy Objects** (ghost objects) for lazy services. Instead of traditional proxy classes, the container injects a lightweight object that initializes the real service only on first property or method access. This reduces memory and speeds up container compilation.

!!! symfony8 "Lazy Objects in Symfony 8"
    Lazy services implement `Symfony\Component\VarExporter\LazyObjectInterface`. The real object is created on first access, not at construction time. This is built-in since Symfony 6.2; no extra packages are required.

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use Symfony\Component\DependencyInjection\Attribute\Lazy;

    #[Lazy]
    final class HeavyReportGenerator
    {
        public function __construct(
            private readonly \App\Repository\OrderRepository $orderRepository,
            private readonly \App\Service\PdfRenderer $pdfRenderer,
        ) {}

        public function generate(int $orderId): string
        {
            // Expensive: DB queries + PDF generation
            $order = $this->orderRepository->find($orderId);
            return $this->pdfRenderer->render($order);
        }
    }
    ```

    ```php
    // config/services.php - alternative to attribute
    return [
        'services' => [
            App\Service\HeavyReportGenerator::class => [
                'lazy' => true,
            ],
        ],
    ];
    ```

    ```php
    // Lazy injection on a single parameter
    use Symfony\Component\DependencyInjection\Attribute\Autowire;

    final class NewsletterManager
    {
        public function __construct(
            #[Autowire(service: 'app.mailer', lazy: true)]
            private \Symfony\Contracts\Mailer\MailerInterface $mailer,
        ) {}
    }
    ```

=== "The Explanation"

    - **`#[Lazy]`** on the class marks the service as lazy. The container injects a ghost object.
    - **`lazy: true`** in config achieves the same. Use the attribute when the config lives with the class.
    - **`#[Autowire(service: '...', lazy: true)]`** makes only that dependency lazy. Useful when one service is heavy and others are light.
    - The real object is instantiated on first method call. If `NewsletterManager` never sends email, the mailer is never created.

=== "Constraints and Alternatives"

    | Constraint | Workaround |
    |------------|------------|
    | `final` or `readonly` class | Use an interface; configure lazy on the interface binding |
    | Need closure-based lazy load | Use `ServiceClosureArgument` or `ServiceLocator` |
    | Multiple heavy deps in one service | Inject `#[Autowire(lazy: true)]` per parameter |

!!! note "When to Use Lazy Services"
    Use lazy services when: (1) the service is expensive to construct (DB, HTTP, file I/O); (2) it is injected into many places but used rarely; (3) you want faster container compilation. Avoid for services used on every request.

---

## Container Optimization

Production containers benefit from removing unused services and tuning parameters. Symfony compiles the container once; optimizations reduce memory and startup time.

=== "The Code"

    ```php
    // config/services.php - exclude dev-only services in prod
    return [
        'services' => [
            'defaults' => [
                'autowire' => true,
                'autoconfigure' => true,
            ],
            'App\\' => [
                'resource' => '../src/',
                'exclude' => [
                    '../src/DependencyInjection/',
                    '../src/Entity/',
                    '../src/Kernel.php',
                    '../src/Command/DevOnlyCommand.php', // exclude from prod
                ],
            ],
        ],
    ];
    ```

    ```php
    // config/packages/framework.php - container optimization
    $framework->httpMethodOverride(false);
    $framework->handleAllThrowables(true);
    // In prod: APP_DEBUG=0 reduces container size
    ```

=== "Optimization Checklist"

    | Action | Effect |
    |--------|--------|
    | `APP_DEBUG=0` in prod | Smaller container; no debug tools |
    | Exclude unused classes from `resource` | Fewer service definitions |
    | Use `lazy: true` for heavy services | Defer instantiation |
    | Avoid `public: true` unless required | Enables more optimizations |
    | Run `cache:clear --env=prod` after deploy | Ensures compiled container is fresh |

!!! abstract "Container Lint"
    Run `php bin/console lint:container` to detect unused services, circular dependencies, and deprecated definitions. Fix issues before deploying.

---

## Checking Services

```bash
# List all services
php bin/console debug:container

# Show a specific service
php bin/console debug:container ProductCatalog

# Show autowiring for a type
php bin/console debug:autowiring ProductRepository

# Lint the container
php bin/console lint:container
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Prefer constructor injection | Dependencies are explicit; class is immutable |
| Use `readonly` for injected deps | Prevents accidental mutation |
| Keep services stateless where possible | Easier to test and reason about |
| Use interfaces for type hints | Enables swapping implementations |
| Avoid circular dependencies | Container will throw; refactor to break cycles |

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Circular dependency | Extract shared logic to a third service |
| Ambiguous autowiring | Use `bind` or explicit `arguments` |
| Service not found | Check `exclude` in config; ensure class exists |
| Wrong service injected | Use `#[Autowire(service: 'specific_service')]` |

---

## Testing with the Container

=== "The Code"

    ```php
    $kernel = self::bootKernel();
    $container = $kernel->getContainer();
    $catalog = $container->get(ProductCatalog::class);
    $this->assertInstanceOf(ProductCatalog::class, $catalog);
    ```

=== "The Explanation"

    - **bootKernel()**: Boots the kernel and returns it.
    - **getContainer()**: Access the compiled container.
    - **get()**: Retrieve a service by class or id.

---

## Migration from YAML Services

```yaml
# Old: config/services.yaml
services:
    App\Service\ProductCatalog:
        arguments:
            $repository: '@App\Repository\ProductRepository'
```

```php
// New: config/services.php or autowiring
// No config needed; autowiring injects ProductRepository
```

---

## Next Steps

Learn how the event system allows decoupled communication in [Events](events.md).
