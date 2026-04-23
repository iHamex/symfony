# Attributes Reference

Attributes are Symfony's modern metadata system. Instead of spreading behavior across YAML/XML files, you place metadata close to the class, method, property, or argument where it is used. This chapter is a practical catalog of Symfony attributes, organized by component, including newer attributes commonly used in Symfony 8 projects.

## What You Will Learn

- Which attributes Symfony provides by component
- Which newer attributes are especially important in Symfony 8-era applications
- How to combine attributes safely in real projects
- Which attributes come from Symfony vs related packages (Doctrine, Twig, UX)

## Prerequisites

You should be comfortable with PHP 8 attributes syntax and the basics of routing, controllers, services, forms, and validation.

!!! symfony8 "Symfony 8 and attributes"
    Symfony 8 is PHP 8.4+ only and is designed around attribute-first development. In practice, attributes are now the default style for routing, validation, security, messenger handlers, event listeners, and service wiring.

---

## Attribute Syntax Refresher

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Http\Attribute\IsGranted;

    #[Route('/admin/reports', name: 'app_admin_reports', methods: ['GET'])]
    final class ReportController
    {
        #[Route('/{id}', name: 'app_admin_report_show', requirements: ['id' => '\d+'])]
        #[IsGranted('ROLE_ADMIN')]
        public function show(int $id): void
        {
        }
    }
    ```

=== "The Explanation"

    - `#[...]` defines metadata consumed by Symfony.
    - You can stack multiple attributes on the same target.
    - Targets depend on the attribute definition: class, method, property, parameter, or function.

---

## Newer Attributes Used in Symfony 8 Projects

These are the ones most teams adopt immediately when upgrading modern apps:

| Attribute | Namespace | Typical Use |
|---|---|---|
| `MapRequestPayload` | `Symfony\Component\HttpKernel\Attribute` | Map request body to validated DTO |
| `MapQueryString` | `Symfony\Component\HttpKernel\Attribute` | Map query params to DTO |
| `MapQueryParameter` | `Symfony\Component\HttpKernel\Attribute` | Map a single query parameter |
| `MapUploadedFile` | `Symfony\Component\HttpKernel\Attribute` | Map uploaded file argument |
| `ValueResolver` | `Symfony\Component\HttpKernel\Attribute` | Force a specific argument resolver |
| `CurrentUser` | `Symfony\Component\Security\Http\Attribute` | Inject authenticated user argument |
| `AsEventListener` | `Symfony\Component\EventDispatcher\Attribute` | Register listener without tags |
| `AsMessageHandler` | `Symfony\Component\Messenger\Attribute` | Register message handler via attribute |
| `AsCommand` | `Symfony\Component\Console\Attribute` | Declare CLI command metadata |
| `Autowire*` family | `Symfony\Component\DependencyInjection\Attribute` | Fine-grained DI wiring in code |

---

## Routing Attributes

| Attribute | Namespace | Target | Notes |
|---|---|---|---|
| `Route` | `Symfony\Component\Routing\Attribute` | class, method | Path, name, methods, host, defaults, requirements, priority |

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/blog', name: 'app_blog_')]
    final class BlogController
    {
        #[Route('', name: 'index', methods: ['GET'])]
        public function index(): Response
        {
            return new Response('Blog index');
        }

        #[Route('/{slug}', name: 'show', requirements: ['slug' => '[a-z0-9\-]+'], methods: ['GET'])]
        public function show(string $slug): Response
        {
            return new Response('Post '.$slug);
        }
    }
    ```

---

## Controller and HttpKernel Attributes

| Attribute | Namespace | Target | Purpose |
|---|---|---|---|
| `AsController` | `Symfony\Component\HttpKernel\Attribute` | class | Marks class as controller service |
| `Cache` | `Symfony\Component\HttpKernel\Attribute` | class, method | HTTP cache headers (`maxage`, `smaxage`, etc.) |
| `MapRequestPayload` | `Symfony\Component\HttpKernel\Attribute` | parameter | Body -> DTO mapping + validation |
| `MapQueryString` | `Symfony\Component\HttpKernel\Attribute` | parameter | Query string -> DTO mapping |
| `MapQueryParameter` | `Symfony\Component\HttpKernel\Attribute` | parameter | Single query value mapping |
| `MapUploadedFile` | `Symfony\Component\HttpKernel\Attribute` | parameter | Uploaded file mapping |
| `ValueResolver` | `Symfony\Component\HttpKernel\Attribute` | parameter | Select specific argument resolver |

!!! note
    `MapRequestPayload`, `MapQueryString`, and related mapper attributes are some of the most impactful recent additions for API/controller ergonomics.

---

## Security Attributes

| Attribute | Namespace | Target | Purpose |
|---|---|---|---|
| `IsGranted` | `Symfony\Component\Security\Http\Attribute` | class, method | Authorization gate for role/attribute checks |
| `CurrentUser` | `Symfony\Component\Security\Http\Attribute` | parameter | Inject current authenticated user |

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use App\Entity\User;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Http\Attribute\CurrentUser;
    use Symfony\Component\Security\Http\Attribute\IsGranted;

    final class ProfileController
    {
        #[Route('/api/me', methods: ['GET'])]
        #[IsGranted('ROLE_USER')]
        public function me(#[CurrentUser] ?User $user): JsonResponse
        {
            return new JsonResponse([
                'id' => $user?->getId(),
                'email' => $user?->getEmail(),
            ]);
        }
    }
    ```

---

## Dependency Injection Attributes

### Service Registration and Wiring

| Attribute | Namespace | Purpose |
|---|---|---|
| `Autoconfigure` | `Symfony\Component\DependencyInjection\Attribute` | Configure tags/lazy/public behavior on class |
| `AsAlias` | `Symfony\Component\DependencyInjection\Attribute` | Declare service alias |
| `AsDecorator` | `Symfony\Component\DependencyInjection\Attribute` | Decorate another service |
| `AsTaggedItem` | `Symfony\Component\DependencyInjection\Attribute` | Add tag metadata (index/priority) |
| `Exclude` | `Symfony\Component\DependencyInjection\Attribute` | Exclude class/path from service discovery |
| `When` | `Symfony\Component\DependencyInjection\Attribute` | Register service only for an environment |

### Injection Control

| Attribute | Namespace | Purpose |
|---|---|---|
| `Autowire` | `Symfony\Component\DependencyInjection\Attribute` | Explicit service/value/env expression injection |
| `AutowireServiceClosure` | `Symfony\Component\DependencyInjection\Attribute` | Inject lazy callable for service |
| `AutowireCallable` | `Symfony\Component\DependencyInjection\Attribute` | Inject callable method reference |
| `AutowireIterator` | `Symfony\Component\DependencyInjection\Attribute` | Inject iterable of tagged services |
| `AutowireLocator` | `Symfony\Component\DependencyInjection\Attribute` | Inject service locator of tagged/named services |
| `AutowireDecorated` | `Symfony\Component\DependencyInjection\Attribute` | Inject decorated inner service |
| `AutowireMethodOf` | `Symfony\Component\DependencyInjection\Attribute` | Inject callable for a method of a service |
| `Target` | `Symfony\Component\DependencyInjection\Attribute` | Resolve named autowiring alias |
| `Required` | `Symfony\Contracts\Service\Attribute` | Required setter/property injection |

---

## EventDispatcher, Console, Messenger

| Attribute | Namespace | Target | Purpose |
|---|---|---|---|
| `AsEventListener` | `Symfony\Component\EventDispatcher\Attribute` | class, method | Register event listener |
| `AsCommand` | `Symfony\Component\Console\Attribute` | class | Command name/description/help |
| `AsMessageHandler` | `Symfony\Component\Messenger\Attribute` | class, method | Register message handler |

=== "The Code"

    ```php
    <?php

    namespace App\MessageHandler;

    use App\Message\SendWelcomeEmail;
    use Symfony\Component\Messenger\Attribute\AsMessageHandler;

    #[AsMessageHandler]
    final class SendWelcomeEmailHandler
    {
        public function __invoke(SendWelcomeEmail $message): void
        {
            // handle async message
        }
    }
    ```

---

## Validator Constraint Attributes (Comprehensive Set)

Symfony validator constraints are classes used as attributes on properties, parameters, and sometimes class level.

### Core Type and Presence

`NotBlank`, `Blank`, `NotNull`, `Null`, `Type`, `IsTrue`, `IsFalse`.

### Length and Numeric

`Length`, `Range`, `Positive`, `PositiveOrZero`, `Negative`, `NegativeOrZero`, `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`, `DivisibleBy`.

### String and Format

`Regex`, `Email`, `Url`, `Hostname`, `Ip`, `Cidr`, `Json`, `CssColor`, `Uuid`, `Ulid`, `NoSuspiciousCharacters`.

### Date and Time

`Date`, `DateTime`, `Time`, `Timezone`.

### Choice and Collections

`Choice`, `Count`, `Unique`, `Collection`, `All`.

### Composition and Conditional

`Sequentially`, `AtLeastOneOf`, `When`, `Expression`, `Callback`.

### Files and Media

`File`, `Image`.

### Locale and Identity Data

`Country`, `Language`, `Locale`, `Currency`, `Bic`, `CardScheme`, `Luhn`, `Iban`, `Isbn`, `Issn`.

### Password-focused

`PasswordStrength`, `NotCompromisedPassword`.

### Doctrine Bridge

`UniqueEntity` (from Doctrine Bridge, class-level uniqueness checks).

!!! note
    Constraint classes continue to evolve across Symfony versions. In Symfony 8 projects, this full attribute-based style is the default and replaces legacy annotation-style usage.

---

## Serializer Attributes

| Attribute | Namespace | Purpose |
|---|---|---|
| `Groups` | `Symfony\Component\Serializer\Attribute` | Group-based normalization/denormalization |
| `Ignore` | `Symfony\Component\Serializer\Attribute` | Exclude field |
| `SerializedName` | `Symfony\Component\Serializer\Attribute` | External field name mapping |
| `SerializedPath` | `Symfony\Component\Serializer\Attribute` | Nested source/target path mapping |
| `MaxDepth` | `Symfony\Component\Serializer\Attribute` | Max traversal depth |
| `Context` | `Symfony\Component\Serializer\Attribute` | Per-field serialization context |
| `DiscriminatorMap` | `Symfony\Component\Serializer\Attribute` | Polymorphic type mapping |

---

## Workflow Attributes

| Attribute | Namespace | Purpose |
|---|---|---|
| `AsGuardListener` | `Symfony\Component\Workflow\Attribute` | Guard listener registration |
| `AsLeaveListener` | `Symfony\Component\Workflow\Attribute` | Leave transition listener |
| `AsTransitionListener` | `Symfony\Component\Workflow\Attribute` | Transition listener |
| `AsEnterListener` | `Symfony\Component\Workflow\Attribute` | Enter place listener |
| `AsEnteredListener` | `Symfony\Component\Workflow\Attribute` | Entered place listener |
| `AsCompletedListener` | `Symfony\Component\Workflow\Attribute` | Completed transition listener |
| `AsAnnounceListener` | `Symfony\Component\Workflow\Attribute` | Announce listener |

---

## UX and Twig Ecosystem Attributes

These are common in Symfony 8 projects when using UX components:

| Attribute | Namespace | Package |
|---|---|---|
| `AsLiveComponent` | `Symfony\UX\LiveComponent\Attribute` | `symfony/ux-live-component` |
| `LiveProp` | `Symfony\UX\LiveComponent\Attribute` | `symfony/ux-live-component` |
| `LiveAction` | `Symfony\UX\LiveComponent\Attribute` | `symfony/ux-live-component` |
| `LiveArg` | `Symfony\UX\LiveComponent\Attribute` | `symfony/ux-live-component` |
| `AsTwigComponent` | `Symfony\UX\TwigComponent\Attribute` | `symfony/ux-twig-component` |

---

## Doctrine Mapping Attributes (Frequently Used Alongside Symfony)

Doctrine attributes are not Symfony attributes, but they are central in Symfony projects:

| Category | Examples |
|---|---|
| Entity mapping | `Entity`, `Table`, `Column`, `Id`, `GeneratedValue`, `SequenceGenerator` |
| Relations | `ManyToOne`, `OneToMany`, `OneToOne`, `ManyToMany`, `JoinColumn` |
| Performance | `Index`, `UniqueConstraint` |
| Inheritance | `InheritanceType`, `DiscriminatorColumn`, `DiscriminatorMap` |

---

## Recommended Attribute Conventions

- Keep attributes close to the code they affect.
- Prefer DTO mapping attributes (`MapRequestPayload`, `MapQueryString`) over manual request parsing.
- Use `IsGranted` for simple access checks and voters for domain authorization logic.
- Keep heavy service wiring readable; if many DI attributes accumulate, move some wiring to PHP config files.
- Prefer attribute-first style, but keep YAML/XML examples only for migration explanations.

---

## Terminal Checklist

=== "The Terminal Output"

    ```bash
    # List routes from Route attributes
    php bin/console debug:router

    # Inspect registered services (attribute-driven DI included)
    php bin/console debug:container --show-private

    # List event listeners registered via AsEventListener
    php bin/console debug:event-dispatcher

    # List messenger handlers registered via AsMessageHandler
    php bin/console debug:messenger
    ```

---

## Summary

This chapter gives you an attribute-first reference across Symfony components and adjacent packages used in Symfony 8 projects. Use it as your index when deciding where metadata should live and which attribute is appropriate for each layer.
