# Redis CRUD with Symfony

This chapter provides a complete, runnable CRUD-like application using Symfony 8 and Redis. Redis is an in-memory key-value store: it does not have tables or documents. Instead, you use keys (strings) and values (strings, hashes, lists, sets). This chapter shows how to implement Create, Read, Update, and Delete patterns using both simple key/value storage and hash-based document-style storage.

## Overview

Redis stores data as key-value pairs. A **key** is a string; a **value** can be a string, hash, list, set, or sorted set. For CRUD-like behavior, we use:

- **Key/value**: Store JSON-serialized objects under keys like `product:1`
- **Hash**: Store object fields as hash fields under keys like `product:1` (field-value pairs)

Symfony integrates Redis via the Cache component and optional bundles. For direct Redis operations, we use a Redis connection and wrap it in a service that provides CRUD semantics.

**Context:** Redis is ideal for session storage, caching, rate limiting, and real-time data. Using it as a primary data store is possible for simple use cases but lacks transactions, relations, and durability guarantees of a database. This chapter demonstrates patterns, not a replacement for MySQL/MongoDB.

## What You Will Learn

- How to configure Redis in Symfony 8
- How to implement key/value CRUD (Create, Read, Update, Delete) with a Redis service
- How to use Redis hashes for document-style storage
- How to list and paginate keys
- How to test and deploy Redis-backed operations

**Prerequisites:** You should understand services and dependency injection. Basic knowledge of key-value stores helps. Redis must be installed and running.

---

## Concept: Keys, Values, and Hashes

A **key** identifies stored data. **String values** store serialized data (e.g. JSON). **Hashes** store field-value pairs under one key, similar to a document. Operations: `SET`/`GET`/`DEL` for strings; `HSET`/`HGETALL`/`HDEL` for hashes.

---

## Installation and Configuration

=== "The Code"

    ```bash
    composer require symfony/cache
    # ext-redis or predis/predis required for Redis backend
    composer require predis/predis
    ```

    ```php
    // config/packages/framework.php (or cache.php)
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->cache()
            ->pool('app.redis')
            ->adapter('cache.adapter.redis')
            ->provider('%env(REDIS_URL)%');
    };
    ```

    ```php
    // config/services.php - register Redis connection for custom use
    <?php

    use Predis\Client;
    use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;

    return static function (ContainerConfigurator $configurator): void {
        $services = $configurator->services();

        $services->set(\Predis\ClientInterface::class)
            ->class(Client::class)
            ->args(['%env(REDIS_URL)%']);
    };
    ```

    ```bash
    # .env
    REDIS_URL="redis://localhost:6379"
    ```

=== "The Explanation"

    - **`cache.adapter.redis`** uses Redis for the cache pool. **`provider`** is the Redis DSN.
    - **Predis\Client** implements Redis protocol. Use `ext-redis` (PhpRedis) if preferred; both support SET, GET, HSET, etc.
    - **`REDIS_URL`** format: `redis://[user:pass@]host:port[/db]`. Use `redis://localhost` for default.

=== "The Terminal Output"

    ```bash
    redis-cli ping
    # PONG
    ```

---

## Redis Service: Key/Value CRUD

=== "The Code"

    ```php
    // src/Service/RedisProductService.php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use Symfony\Component\Serializer\SerializerInterface;

    final class RedisProductService
    {
        private const KEY_PREFIX = 'product:';
        private const ID_COUNTER = 'product:id_counter';
        private const IDS_SET = 'product:ids';

        public function __construct(
            private readonly \Predis\ClientInterface $redis,
            private readonly SerializerInterface $serializer,
        ) {}

        public function create(string $sku, string $name, ?string $description, float $price): string
        {
            $id = (string) $this->redis->incr(self::ID_COUNTER);
            $product = [
                'id' => $id,
                'sku' => $sku,
                'name' => $name,
                'description' => $description,
                'price' => $price,
                'createdAt' => (new \DateTimeImmutable())->format(\DateTimeInterface::ATOM),
                'updatedAt' => (new \DateTimeImmutable())->format(\DateTimeInterface::ATOM),
            ];
            $key = self::KEY_PREFIX . $id;
            $this->redis->set($key, $this->serializer->serialize($product, 'json'));
            $this->redis->sadd(self::IDS_SET, $id);
            return $id;
        }

        /** @return array<string, mixed>|null */
        public function find(string $id): ?array
        {
            $key = self::KEY_PREFIX . $id;
            $data = $this->redis->get($key);
            if ($data === null || $data === false) {
                return null;
            }
            $decoded = $this->serializer->deserialize($data, 'array', 'json');
            return is_array($decoded) ? $decoded : null;
        }

        public function update(string $id, array $data): bool
        {
            $existing = $this->find($id);
            if ($existing === null) {
                return false;
            }
            $merged = array_merge($existing, $data);
            $merged['updatedAt'] = (new \DateTimeImmutable())->format(\DateTimeInterface::ATOM);
            $key = self::KEY_PREFIX . $id;
            $this->redis->set($key, $this->serializer->serialize($merged, 'json'));
            return true;
        }

        public function delete(string $id): bool
        {
            $key = self::KEY_PREFIX . $id;
            $deleted = $this->redis->del([$key]);
            if ($deleted > 0) {
                $this->redis->srem(self::IDS_SET, $id);
            }
            return $deleted > 0;
        }

        /** @return array<array<string, mixed>> */
        public function list(int $limit = 50, int $offset = 0): array
        {
            $ids = $this->redis->smembers(self::IDS_SET);
            $ids = array_slice(array_reverse($ids), $offset, $limit);
            $results = [];
            foreach ($ids as $id) {
                $product = $this->find($id);
                if ($product !== null) {
                    $results[] = $product;
                }
            }
            return $results;
        }

        public function count(): int
        {
            return (int) $this->redis->scard(self::IDS_SET);
        }
    }
    ```

=== "The Explanation"

    - **`INCR`** atomically increments the ID counter. **`SET`** stores the JSON-serialized product.
    - **`SADD`** adds the ID to a set for listing. **`SMEMBERS`** returns all IDs (unordered; reverse for recent-first).
    - **`DEL`** removes the key. **`SREM`** removes the ID from the set.
    - **SerializerInterface** handles JSON encode/decode. Use `symfony/serializer` for consistency.

=== "The Terminal Output"

    ```bash
    # Create returns new ID; find returns array or null
    $id = $this->redisProductService->create('SKU-001', 'Widget', null, 19.99);
    $product = $this->redisProductService->find($id);
    ```

---

## Redis Service: Hash-Based CRUD

Redis hashes store field-value pairs under one key. No serialization needed for simple fields:

=== "The Code"

    ```php
    // src/Service/RedisProductHashService.php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    final class RedisProductHashService
    {
        private const KEY_PREFIX = 'product:h:';
        private const ID_COUNTER = 'product:h:id_counter';
        private const IDS_LIST = 'product:h:ids';

        public function __construct(
            private readonly \Predis\ClientInterface $redis,
        ) {}

        public function create(string $sku, string $name, ?string $description, float $price): string
        {
            $id = (string) $this->redis->incr(self::ID_COUNTER);
            $key = self::KEY_PREFIX . $id;
            $now = (new \DateTimeImmutable())->format(\DateTimeInterface::ATOM);
            $this->redis->hset($key, [
                'id' => $id,
                'sku' => $sku,
                'name' => $name,
                'description' => $description ?? '',
                'price' => (string) $price,
                'createdAt' => $now,
                'updatedAt' => $now,
            ]);
            $this->redis->rpush(self::IDS_LIST, $id);
            return $id;
        }

        /** @return array<string, string>|null */
        public function find(string $id): ?array
        {
            $key = self::KEY_PREFIX . $id;
            $data = $this->redis->hgetall($key);
            return $data === [] ? null : $data;
        }

        public function update(string $id, array $fields): bool
        {
            $key = self::KEY_PREFIX . $id;
            if (!$this->redis->exists($key)) {
                return false;
            }
            $fields['updatedAt'] = (new \DateTimeImmutable())->format(\DateTimeInterface::ATOM);
            $this->redis->hset($key, $fields);
            return true;
        }

        public function delete(string $id): bool
        {
            $key = self::KEY_PREFIX . $id;
            $deleted = $this->redis->del([$key]);
            if ($deleted > 0) {
                $this->redis->lrem(self::IDS_LIST, 0, $id);
            }
            return $deleted > 0;
        }

        /** @return array<array<string, string>> */
        public function list(int $limit = 50, int $offset = 0): array
        {
            $ids = $this->redis->lrange(self::IDS_LIST, -$offset - $limit, -$offset - 1);
            $ids = array_reverse($ids);
            $results = [];
            foreach ($ids as $id) {
                $product = $this->find($id);
                if ($product !== null) {
                    $results[] = $product;
                }
            }
            return $results;
        }

        public function count(): int
        {
            return (int) $this->redis->llen(self::IDS_LIST);
        }
    }
    ```

=== "The Explanation"

    - **`HSET`** with an array sets multiple hash fields. **`HGETALL`** returns all fields as an associative array.
    - **`RPUSH`** appends to a list (order preserved). **`LRANGE`** retrieves a range; negative indices from the end.
    - **`LREM`** removes list elements. Hash values are strings; cast numeric fields when reading.
    - **Hash** avoids JSON serialization; useful when you need to update individual fields with `HSET` without reading the whole object.

=== "The Terminal Output"

    ```bash
    redis-cli HGETALL product:h:1
    # 1) "id"
    # 2) "1"
    # 3) "sku"
    # 4) "SKU-001"
    # ...
    ```

---

## Service Configuration

=== "The Code"

    ```php
    // config/services.php
    <?php

    use Predis\Client;
    use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;

    return static function (ContainerConfigurator $configurator): void {
        $services = $configurator->services();

        $services->set(\Predis\ClientInterface::class)
            ->class(Client::class)
            ->args(['%env(REDIS_URL)%']);

        $services->set(\App\Service\RedisProductService::class);
        $services->set(\App\Service\RedisProductHashService::class);
    };
    ```

=== "The Explanation"

    - **Predis\Client** implements **Predis\ClientInterface**. Pass the DSN; Predis parses it.
    - **RedisProductService** and **RedisProductHashService** are auto-wired; Redis client is injected by type.
    - For **ext-redis**, use `\Redis` and configure similarly; method names may differ slightly.

=== "The Terminal Output"

    ```bash
    # Services are auto-configured; Redis client injected by type
    ```

---

## Controller: Full CRUD with Redis Service

=== "The Code"

    ```php
    // src/Controller/ProductController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use App\Form\ProductType;
    use App\Service\RedisProductService;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/products')]
    final class ProductController extends AbstractController
    {
        public function __construct(
            private readonly RedisProductService $productService,
        ) {}

        #[Route('', name: 'app_product_list', methods: ['GET'])]
        public function list(Request $request): Response
        {
            $page = max(1, (int) $request->query->get('page', 1));
            $perPage = 20;
            $offset = ($page - 1) * $perPage;

            $products = $this->productService->list($perPage, $offset);
            $total = $this->productService->count();

            return $this->render('product/list.html.twig', [
                'products' => $products,
                'page' => $page,
                'perPage' => $perPage,
                'total' => $total,
            ]);
        }

        #[Route('/{id}', name: 'app_product_show', methods: ['GET'])]
        public function show(string $id): Response
        {
            $product = $this->productService->find($id);
            if ($product === null) {
                throw $this->createNotFoundException('Product not found');
            }
            return $this->render('product/show.html.twig', ['product' => $product]);
        }

        #[Route('/new', name: 'app_product_new', methods: ['GET', 'POST'])]
        public function new(Request $request): Response
        {
            $product = ['sku' => '', 'name' => '', 'description' => null, 'price' => 0.0];
            $form = $this->createForm(ProductType::class, $product);
            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                $data = $form->getData();
                $id = $this->productService->create(
                    $data['sku'],
                    $data['name'],
                    $data['description'] ?? null,
                    (float) $data['price']
                );
                $this->addFlash('success', 'Product created.');
                return $this->redirectToRoute('app_product_show', ['id' => $id]);
            }

            return $this->render('product/form.html.twig', ['form' => $form, 'product' => $product]);
        }

        #[Route('/{id}/edit', name: 'app_product_edit', methods: ['GET', 'POST'])]
        public function edit(Request $request, string $id): Response
        {
            $product = $this->productService->find($id);
            if ($product === null) {
                throw $this->createNotFoundException('Product not found');
            }
            $form = $this->createForm(ProductType::class, $product);
            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                $data = $form->getData();
                $this->productService->update($id, [
                    'sku' => $data['sku'],
                    'name' => $data['name'],
                    'description' => $data['description'] ?? null,
                    'price' => (float) $data['price'],
                ]);
                $this->addFlash('success', 'Product updated.');
                return $this->redirectToRoute('app_product_show', ['id' => $id]);
            }

            return $this->render('product/form.html.twig', ['form' => $form, 'product' => $product]);
        }

        #[Route('/{id}', name: 'app_product_delete', methods: ['POST'])]
        public function delete(Request $request, string $id): Response
        {
            $product = $this->productService->find($id);
            if ($product === null) {
                throw $this->createNotFoundException('Product not found');
            }
            $token = $request->request->getString('_token');
            if (!$this->isCsrfTokenValid('delete-product-' . $id, $token)) {
                throw $this->createAccessDeniedException('Invalid CSRF token');
            }
            $this->productService->delete($id);
            $this->addFlash('success', 'Product deleted.');
            return $this->redirectToRoute('app_product_list');
        }
    }
    ```

=== "The Explanation"

    - **ProductType** must accept array data. Use `'data_class' => null` and map form fields to array keys.
    - **Create** calls `$productService->create()` and redirects to show. **Update** calls `$productService->update()`.
    - **Delete** validates CSRF and calls `$productService->delete()`. **List** and **show** delegate to the service.

=== "The Terminal Output"

    ```bash
    symfony serve
    # GET  /products       -> list
    # GET  /products/new   -> create form
    # POST /products/new   -> create
    # GET  /products/1     -> show
    # GET  /products/1/edit -> edit form
    # POST /products/1/edit -> update
    # POST /products/1     -> delete (with _token)
    ```

---

## Form Type for Array Data

=== "The Code"

    ```php
    // src/Form/ProductType.php
    <?php

    declare(strict_types=1);

    namespace App\Form;

    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\MoneyType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\Extension\Core\Type\TextareaType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;
    use Symfony\Component\Validator\Constraints as Assert;

    class ProductType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('sku', TextType::class, [
                    'label' => 'SKU',
                    'constraints' => [
                        new Assert\NotBlank(),
                        new Assert\Length(min: 1, max: 64),
                    ],
                ])
                ->add('name', TextType::class, [
                    'label' => 'Name',
                    'constraints' => [
                        new Assert\NotBlank(),
                        new Assert\Length(min: 1, max: 255),
                    ],
                ])
                ->add('description', TextareaType::class, [
                    'label' => 'Description',
                    'required' => false,
                ])
                ->add('price', MoneyType::class, [
                    'label' => 'Price',
                    'currency' => 'USD',
                    'divisor' => 100,
                    'constraints' => [
                        new Assert\NotBlank(),
                        new Assert\PositiveOrZero(),
                    ],
                ])
                ->add('save', SubmitType::class);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => null,
                'empty_data' => [],
            ]);
        }
    }
    ```

=== "The Explanation"

    - **`data_class => null`** allows the form to work with arrays. Form returns `['sku' => ..., 'name' => ..., ...]`.
    - **`empty_data => []`** provides default for new forms. Map form names to Redis service fields.

=== "The Terminal Output"

    ```bash
    # Form getData() returns associative array
    $data = $form->getData();
    # ['sku' => '...', 'name' => '...', 'description' => '...', 'price' => ...]
    ```

---

## Key/Value vs Hash Comparison

| Aspect | Key/Value (JSON) | Hash |
|--------|------------------|------|
| **Storage** | `SET key json` | `HSET key field value` |
| **Read** | `GET key` + decode | `HGETALL key` |
| **Partial update** | Read, merge, write | `HSET key field value` |
| **List order** | Use SORTED SET or LIST | Same |
| **Use case** | Complex nested objects | Flat field-value documents |

!!! note "When to Use Redis for CRUD"
    Redis suits session data, cache, rate limits, and ephemeral state. For persistent application data with queries and relations, prefer MySQL or MongoDB. Redis CRUD is useful for simple key-value workloads or when Redis is already the primary store.

---

## Testing and Production Concerns

### Testing Strategy

Use a separate Redis database (Redis supports 0-15) or a test Redis instance. Flush the test DB between runs.

=== "The Code"

    ```php
    // .env.test
    REDIS_URL="redis://localhost:6379/1"
    ```

    ```php
    // tests/Service/RedisProductServiceTest.php
    <?php

    declare(strict_types=1);

    namespace App\Tests\Service;

    use App\Service\RedisProductService;
    use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;

    final class RedisProductServiceTest extends KernelTestCase
    {
        private RedisProductService $service;

        protected function setUp(): void
        {
            $kernel = self::bootKernel();
            $this->service = $kernel->getContainer()->get(RedisProductService::class);
        }

        protected function tearDown(): void
        {
            $this->service->delete('1');
            parent::tearDown();
        }

        public function testCreateAndFind(): void
        {
            $id = $this->service->create('TEST-001', 'Test', null, 9.99);
            $this->assertNotEmpty($id);
            $product = $this->service->find($id);
            $this->assertNotNull($product);
            $this->assertSame('TEST-001', $product['sku']);
        }

        public function testUpdate(): void
        {
            $id = $this->service->create('UPD', 'Original', null, 1.0);
            $this->service->update($id, ['name' => 'Updated']);
            $product = $this->service->find($id);
            $this->assertSame('Updated', $product['name']);
        }

        public function testDelete(): void
        {
            $id = $this->service->create('DEL', 'ToDelete', null, 0.0);
            $this->assertTrue($this->service->delete($id));
            $this->assertNull($this->service->find($id));
        }
    }
    ```

=== "The Explanation"

    - **Database 1** (`/1` in DSN) isolates test data. Flush with `redis-cli -n 1 FLUSHDB` if needed.
    - **tearDown** cleans up. For full isolation, use a fresh Redis instance per test run.
    - **KernelTestCase** boots the container; the service is auto-wired.

=== "The Terminal Output"

    ```bash
    php bin/phpunit tests/Service/RedisProductServiceTest.php
    # OK (3 tests, 6 assertions)
    ```

---

### Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Persistence** | Enable RDB or AOF; Redis is in-memory and can lose data on crash |
| **Memory** | Set `maxmemory` and `maxmemory-policy` (e.g. `volatile-lru`) |
| **Connection** | Use connection pooling; avoid creating new connections per request |
| **Key naming** | Use prefixes (`product:`) to avoid collisions; use consistent patterns |
| **TTL** | Consider `EXPIRE` for ephemeral data; reduces memory usage |
| **Replication** | Use Redis Sentinel or Cluster for high availability |

!!! danger "Redis Data Loss"
    By default, Redis may lose data on restart. Configure `save` (RDB) or `appendonly yes` (AOF) for durability. For critical data, use a database as the source of truth and Redis as cache.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Connection refused` | Ensure Redis is running; check host/port in `REDIS_URL` |
| `Predis\Connection\ConnectionException` | Install `predis/predis` or use ext-redis; verify DSN |
| `WRONGTYPE Operation against a key` | Key exists as different type (e.g. string vs hash); use different key prefix |
| Memory growth | Set `maxmemory`; use `EXPIRE` for temporary keys; monitor with `INFO memory` |
| Slow operations | Avoid `KEYS *`; use `SCAN` for iteration; index with sorted sets if needed |

!!! abstract "Redis Debugging"
    Use `redis-cli` to inspect keys: `KEYS product:*`, `GET product:1`, `HGETALL product:h:1`. Monitor commands with `MONITOR`.

---

## Summary

- **Key/value**: Store JSON under `product:{id}`; use `INCR` for IDs; use a set or list for listing.
- **Hash**: Use `HSET`/`HGETALL` for field-value storage; use `RPUSH`/`LRANGE` for ordered IDs.
- **Service**: Wrap Redis in a service for CRUD semantics; inject Redis client and serializer.
- **Controller**: Same pattern as database CRUD; delegate to the Redis service.
- **Testing**: Use a separate Redis database; flush or use unique keys for isolation.
- **Production**: Enable persistence, set memory limits, use connection pooling, and consider Redis as cache rather than primary store for critical data.
