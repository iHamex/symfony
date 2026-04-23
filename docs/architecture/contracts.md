# Contracts

Symfony Contracts are a set of interfaces that define expected behavior for common abstractions. They live in the `symfony/contracts` package and allow Symfony components to depend on interfaces rather than concrete implementations. This enables flexibility and easier testing.

## Overview

A **contract** is an interface (or abstract class) that defines a clear API. Symfony components depend on contracts like `HttpClientInterface`, `CacheInterface`, and `TranslatorInterface`. Your application can provide custom implementations or use the default ones. Contracts also document the "promise" a component makes.

## What You Will Learn

- What Symfony Contracts are and why they matter
- Key contracts used across Symfony components
- How to implement or extend contracts
- How contracts enable testing and swapping implementations

## Prerequisites

You should understand PHP interfaces and [Services & Dependency Injection](services-di.md). Familiarity with dependency inversion is helpful.

---

## Why Contracts?

| Benefit | Description |
|---------|-------------|
| **Decoupling** | Components depend on interfaces, not concrete classes |
| **Testability** | Mock or stub interfaces in tests |
| **Flexibility** | Swap implementations (e.g. different cache backends) |
| **Documentation** | Interface defines the public API |

---

## Key Symfony Contracts

| Contract | Package | Purpose |
|----------|---------|---------|
| `HttpClientInterface` | `symfony/http-client-contract` | HTTP client abstraction |
| `CacheInterface` | `symfony/cache-contract` | Cache read/write |
| `TranslatorInterface` | `symfony/translation-contract` | Message translation |
| `EventDispatcherInterface` | `symfony/event-dispatcher-contract` | Event dispatch/listen |
| `HttpKernelInterface` | `symfony/http-kernel` | Request to Response |
| `LoggerInterface` | `psr/log` | Logging (PSR-3) |

---

## Using Contracts in Your Code

Type-hint the contract (interface) in your services. The container injects the concrete implementation:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use Psr\Log\LoggerInterface;
    use Symfony\Contracts\HttpClient\HttpClientInterface;

    final class ExternalApiClient
    {
        public function __construct(
            private readonly HttpClientInterface $httpClient,
            private readonly LoggerInterface $logger,
        ) {}

        public function fetch(string $url): array
        {
            $this->logger->info('Fetching', ['url' => $url]);
            $response = $this->httpClient->request('GET', $url);
            return $response->toArray();
        }
    }
    ```

=== "The Explanation"

    - **HttpClientInterface**: Any HTTP client implementing the contract can be injected. Symfony provides `HttpClient` by default.
    - **LoggerInterface**: PSR-3 logger. Monolog implements it. Easy to replace with a test double.
    - **Decoupling**: `ExternalApiClient` does not know or care which HTTP client or logger is used.

---

## Implementing a Contract

Create a custom implementation when you need different behavior:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use Psr\Cache\CacheItemInterface;
    use Psr\Cache\CacheItemPoolInterface;
    use Symfony\Contracts\Cache\CacheInterface;
    use Symfony\Contracts\Cache\ItemInterface;

    final class CustomCacheAdapter implements CacheInterface
    {
        public function __construct(
            private readonly CacheItemPoolInterface $pool,
        ) {}

        public function get(string $key, callable $callback): mixed
        {
            $item = $this->pool->getItem($key);
            if ($item->isHit()) {
                return $item->get();
            }
            $value = $callback($item);
            $item->set($value);
            $this->pool->save($item);
            return $value;
        }
    }
    ```

=== "The Explanation"

    - **CacheInterface**: Symfony's cache contract. `get($key, $callback)` computes and caches if missing.
    - **Custom implementation**: Wraps a PSR-6 pool. Register in container and use as the default cache.

---

## PSR Standards

Symfony contracts align with PSR standards where applicable:

| PSR | Purpose |
|-----|---------|
| PSR-3 | Logger interface |
| PSR-6 | Cache interface |
| PSR-7 | HTTP messages (via Nyholm/psr7) |
| PSR-20 | Clock (time) |

Using PSR interfaces makes your code portable across frameworks.

!!! note "PSR vs Symfony Contracts"
    Symfony sometimes extends PSR interfaces (e.g. `CacheInterface` extends PSR-6 concepts with a simpler API). Check the package for the exact contract.

---

## Service Configuration for Contracts

When multiple implementations exist, bind the interface to the desired implementation:

=== "The Code"

    ```php
    // config/services.php
    'services' => [
        'defaults' => [
            'bind' => [
                Psr\Log\LoggerInterface::class => '@monolog.logger',
                Symfony\Contracts\Cache\CacheInterface::class => '@cache.app',
            ],
        ],
    ],
    ```

=== "The Explanation"

    - **bind**: When a service type-hints `LoggerInterface`, inject `@monolog.logger`.
    - Use when the container cannot infer which implementation to use (e.g. multiple cache pools).

---

## Testing with Contracts

Contracts make testing straightforward. Inject a mock or stub:

=== "The Code"

    ```php
    $mockLogger = $this->createMock(LoggerInterface::class);
    $mockLogger->expects($this->once())
        ->method('info')
        ->with('Fetching', $this->anything());

    $client = new ExternalApiClient($mockHttpClient, $mockLogger);
    $client->fetch('https://api.example.com');
    ```

=== "The Explanation"

    - **createMock**: PHPUnit creates a mock implementing the interface.
    - **expects/with**: Assert the logger was called as expected.
    - No need for the real Monolog or HTTP client.

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Type-hint interfaces | Enables swapping and testing |
| Use PSR interfaces when available | Portability |
| Document contract expectations | Clear API for implementers |
| Avoid depending on concrete classes | Loose coupling |

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Ambiguous binding | Use `bind` or `#[Autowire(service: 'id')]` |
| Contract not in container | Ensure the implementing service is registered |
| Wrong interface | Check package; Symfony has multiple cache/HTTP interfaces |

!!! symfony8 "Contracts in Symfony 8"
    Symfony 8 continues to rely on contracts for all major abstractions. For new components such as **JsonStreamer** and **TypeInfo**, see the dedicated chapters: [JsonStreamer](../advanced/json-streamer.md) and [TypeInfo](../advanced/typeinfo.md).

---

## Next Steps

Learn how bundles package components and configuration in [Bundles](bundles.md).
