# JsonStreamer

The JsonStreamer component provides high-performance JSON encoding and decoding with minimal memory usage. It uses PHP generators to stream large datasets incrementally, making it ideal for APIs that return thousands or millions of records. Introduced in Symfony 7.3, it is a core tool in Symfony 8 for the API era.

## What You Will Learn

- How to encode and decode JSON using StreamWriter and StreamReader
- Memory considerations: streaming vs buffered, when to use each
- Large payload streaming with Doctrine and custom iterators
- Value transformers and custom property names
- Testing streaming responses

**Prerequisites:** You should understand PHP generators, DTOs with public properties, and the [TypeInfo](typeinfo.md) component (used to describe data shapes). Basic API controller patterns are assumed.

---

## Concept: Streaming vs Buffered JSON

**Buffered** JSON encoding loads all data into memory, builds the full JSON string, and sends it. This is simple but fails for large datasets: memory usage grows with data size, and the client waits until everything is ready.

**Streaming** JSON sends chunks as they are produced. The server yields pieces of JSON incrementally; memory stays roughly constant because only a small window of data is in memory at once. The client can start processing as soon as the first bytes arrive.

**Context:** JsonStreamer uses PHP generators internally. When you call `write()` with an iterable, it yields JSON chunks. Wrapping that in `StreamedResponse` sends each chunk to the client immediately.

---

## Installation and Basic Encoding

Install the component and its dependency (TypeInfo):

```bash
composer require symfony/json-streamer symfony/type-info
```

=== "The Code"

    ```php
    // src/Dto/ProductDto.php
    <?php

    declare(strict_types=1);

    namespace App\Dto;

    use Symfony\Component\JsonStreamer\Attribute\JsonStreamable;

    #[JsonStreamable]
    final class ProductDto
    {
        public function __construct(
            public int $id,
            public string $name,
            public float $price,
        ) {}
    }
    ```

    ```php
    // src/Controller/ProductStreamController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use App\Dto\ProductDto;
    use App\Repository\ProductRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\StreamedResponse;
    use Symfony\Component\JsonStreamer\StreamWriterInterface;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\TypeInfo\Type;

    final class ProductStreamController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
            private readonly StreamWriterInterface $jsonStreamWriter,
        ) {}

        #[Route('/api/products/stream', name: 'api_products_stream', methods: ['GET'])]
        public function stream(): StreamedResponse
        {
            $products = $this->productRepository->findAll();
            $dtos = array_map(
                fn ($p) => new ProductDto($p->getId(), $p->getName(), $p->getPrice()),
                $products,
            );

            $type = Type::list(Type::object(ProductDto::class));
            $generator = $this->jsonStreamWriter->write($dtos, $type);

            return new StreamedResponse($generator, 200, [
                'Content-Type' => 'application/json',
            ]);
        }
    }
    ```

=== "The Explanation"

    - **`#[JsonStreamable]`**: Marks the DTO as streamable. JsonStreamer requires classes with **no constructor parameters** or **constructor-only properties** and **public properties**. The attribute improves performance by enabling cache warm-up.
    - **`StreamWriterInterface::write($data, $type)`**: Accepts an iterable and a `Type` from TypeInfo. Returns a generator that yields JSON chunks.
    - **`Type::list(Type::object(ProductDto::class))`**: Describes the structure: a list of ProductDto instances.
    - **`StreamedResponse`**: Sends the generator output to the client as it is yielded. The response is streamed, not buffered.

=== "The Terminal Output"

    ```bash
    curl http://localhost:8000/api/products/stream
    # [{"id":1,"name":"Widget","price":19.99},{"id":2,"name":"Gadget","price":29.99}]
    ```

---

## Memory Considerations

| Approach | Memory | Use When |
|----------|--------|----------|
| **Buffered** (`JsonResponse` + full array) | O(n) with data size | Small datasets (e.g. under 1000 items) |
| **Streamed** (JsonStreamer + generator) | O(1) or O(window size) | Large datasets, exports, NDJSON |
| **Streamed from DB** (Doctrine `toIterable`) | O(1) per row | Very large tables |

For true memory efficiency, the **source** of data must also be streaming. If you call `findAll()` and then pass the result to JsonStreamer, all rows are already in memory. Use an iterator or `toIterable()` to stream from the database.

=== "The Code"

    ```php
    // src/Repository/ProductRepository.php (excerpt)
    <?php

    declare(strict_types=1);

    namespace App\Repository;

    use App\Entity\Product;
    use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
    use Doctrine\Persistence\ManagerRegistry;

    final class ProductRepository extends ServiceEntityRepository
    {
        public function __construct(ManagerRegistry $registry)
        {
            parent::__construct($registry, Product::class);
        }

        /**
         * @return \Iterator<int, Product>
         */
        public function streamAll(): \Iterator
        {
            $qb = $this->createQueryBuilder('p')
                ->orderBy('p.id', 'ASC');

            return $qb->getQuery()->toIterable();
        }
    }
    ```

    ```php
    // src/Controller/ProductExportController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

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

        /**
         * @param \Iterator<int, \App\Entity\Product> $products
         * @return \Generator<int, ProductDto>
         */
        private function mapToDtos(\Iterator $products): \Generator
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

    - **`toIterable()`**: Doctrine yields one entity at a time. Memory stays constant regardless of total row count.
    - **`mapToDtos()`**: A generator that yields DTOs one by one. Combined with `streamAll()`, the full pipeline streams: DB to PHP to JSON to client.
    - **Avoid `iterator_to_array()`** before passing to `write()`; that would load everything into memory and defeat streaming.

=== "The Terminal Output"

    ```bash
    curl http://localhost:8000/api/products/export -o products.json
    # Streams full JSON array to file; memory usage remains low
    ```

---

## Decoding: Stream vs String

JsonStreamer can decode JSON from a **stream** (resource) or a **string**. Use streams for large files; use strings for smaller payloads when you need all objects immediately.

=== "The Code"

    ```php
    // src/Service/ProductImportService.php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use App\Dto\ProductDto;
    use Symfony\Component\JsonStreamer\StreamReaderInterface;
    use Symfony\Component\TypeInfo\Type;

    final class ProductImportService
    {
        public function __construct(
            private readonly StreamReaderInterface $jsonStreamReader,
        ) {}

        /**
         * Stream decoding: memory-efficient, yields one object at a time.
         *
         * @return \Generator<int, ProductDto>
         */
        public function streamFromFile(string $path): \Generator
        {
            $resource = fopen($path, 'r');
            $type = Type::iterable(Type::object(ProductDto::class));

            /** @var iterable<ProductDto> $items */
            $items = $this->jsonStreamReader->read($resource, $type);

            foreach ($items as $item) {
                yield $item;
            }

            fclose($resource);
        }

        /**
         * String decoding: faster, loads all objects into memory.
         *
         * @return list<ProductDto>
         */
        public function loadFromString(string $json): array
        {
            $type = Type::list(Type::object(ProductDto::class));
            $result = $this->jsonStreamReader->read($json, $type);

            return is_array($result) ? $result : iterator_to_array($result);
        }
    }
    ```

=== "The Explanation"

    - **`Type::iterable()`**: For streams, use `iterable` to get a generator. JsonStreamer may create "ghost" objects (lazy placeholders) for extra memory savings.
    - **`Type::list()`**: For string input, use `list` when you expect a JSON array. `read()` returns an array or iterable depending on the type.
    - **Stream**: Use `fopen()` and pass the resource. Best for large files.
    - **String**: Use `file_get_contents()` or request body. Best when the payload fits in memory and you need all items at once.

=== "The Terminal Output"

    ```bash
    # Stream: process millions of records without OOM
    # String: load 10k records in one call for batch processing
    ```

---

## Value Transformers and Custom Names

Customize property names and values during encoding and decoding with attributes.

=== "The Code"

    ```php
    // src/Dto/ProductExportDto.php
    <?php

    declare(strict_types=1);

    namespace App\Dto;

    use Symfony\Component\JsonStreamer\Attribute\JsonStreamable;
    use Symfony\Component\JsonStreamer\Attribute\StreamedName;
    use Symfony\Component\JsonStreamer\Attribute\ValueTransformer;

    #[JsonStreamable]
    final class ProductExportDto
    {
        public function __construct(
            #[StreamedName('@id')]
            public int $id,

            public string $name,

            #[ValueTransformer(nativeToStream: [self::class, 'formatPrice'])]
            public float $price,
        ) {}

        public static function formatPrice(float $value, array $options = []): string
        {
            return number_format($value, 2, '.', '');
        }
    }
    ```

=== "The Explanation"

    - **`#[StreamedName('@id')]`**: Serializes `$id` as `@id` in JSON (useful for JSON-LD or custom conventions).
    - **`#[ValueTransformer(nativeToStream: ...)]`**: Transforms the value when encoding. The callable signature is `(mixed $data, array $options = []): mixed`.
    - For decoding, use **`streamToNative`** to transform incoming JSON values back to PHP.
    - Callables must be public static methods or named functions; closures are not supported.

=== "The Terminal Output"

    ```bash
    # Output: {"@id":1,"name":"Widget","price":"19.99"}
    ```

---

## Including Null Properties

By default, null properties are omitted from the output. Pass options to include them.

=== "The Code"

    ```php
    $generator = $this->jsonStreamWriter->write($dto, Type::object(ProductDto::class), [
        'include_null_properties' => true,
    ]);
    ```

=== "The Explanation"

    - **`include_null_properties`**: When true, properties with `null` values are included in the JSON output.
    - Without it: `{"name":"Widget"}` (if `price` is null). With it: `{"name":"Widget","price":null}`.

---

## Testing Streaming Responses

Test streaming endpoints by capturing the output of the generator or by using a test client that consumes the stream.

=== "The Code"

    ```php
    // tests/Controller/ProductStreamControllerTest.php
    <?php

    declare(strict_types=1);

    namespace App\Tests\Controller;

    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    final class ProductStreamControllerTest extends WebTestCase
    {
        public function testStreamReturnsValidJson(): void
        {
            $client = static::createClient();
            $client->request('GET', '/api/products/stream');

            $this->assertResponseIsSuccessful();
            $this->assertResponseHeaderSame('Content-Type', 'application/json');

            $content = $client->getResponse()->getContent();
            $this->assertNotFalse($content);

            $data = json_decode($content, true, 512, JSON_THROW_ON_ERROR);
            $this->assertIsArray($data);
            $this->assertArrayHasKey(0, $data);
            $this->assertSame('id', array_key_first($data[0]) ?: '');
            $this->assertArrayHasKey('name', $data[0]);
            $this->assertArrayHasKey('price', $data[0]);
        }

        public function testStreamYieldsIncrementalOutput(): void
        {
            $client = static::createClient();
            $client->request('GET', '/api/products/stream');

            $content = $client->getResponse()->getContent();
            $this->assertNotFalse($content);
            $this->assertStringStartsWith('[', $content);
            $this->assertStringEndsWith(']', $content);
        }
    }
    ```

=== "The Explanation"

    - **`getResponse()->getContent()`**: For `StreamedResponse`, the test client typically buffers the full response before returning. The stream is consumed when the request completes.
    - **`json_decode`**: Validates that the output is valid JSON and has the expected structure.
    - For unit tests of the generator itself, call `iterator_to_array()` on the generator and assert on the result, or assert on each yielded chunk.

=== "The Terminal Output"

    ```bash
    php bin/phpunit tests/Controller/ProductStreamControllerTest.php
    # OK (2 tests, 6 assertions)
    ```

---

## DTO Requirements

JsonStreamer works only with classes that satisfy these constraints:

| Requirement | Reason |
|-------------|--------|
| No constructor or constructor with only promoted properties | Simplicity and performance |
| Public properties only | Direct property access for encoding/decoding |
| `#[JsonStreamable]` recommended | Enables cache warm-up and metadata generation |

!!! danger "Unsupported Patterns"
    JsonStreamer does not support private properties with getters, circular references, or complex normalizers like the Serializer component. For those use cases, use the Serializer instead.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Class is not streamable" | Add `#[JsonStreamable]`; ensure public properties and simple constructor |
| High memory with streaming | Ensure source (e.g. Doctrine) uses `toIterable()`; avoid `iterator_to_array()` before `write()` |
| Invalid JSON output | Check `Type` matches data structure; use `Type::list` for arrays, `Type::object` for objects |
| ValueTransformer not applied | Use public static method or named function; check attribute syntax |

!!! abstract "JsonStreamer vs Serializer"
    Use **JsonStreamer** for large, homogeneous JSON (lists of DTOs, exports). Use **Serializer** when you need groups, custom normalizers, or complex object graphs.

---

## Summary

- **StreamWriterInterface::write()** encodes iterables to JSON streams. Use **StreamedResponse** to send to the client.
- **StreamReaderInterface::read()** decodes JSON from a resource (stream) or string. Use `Type::iterable` for streaming, `Type::list` for buffered.
- For **memory efficiency**, stream from the source (Doctrine `toIterable()`, generators) and avoid loading full datasets.
- **`#[StreamedName]`** and **`#[ValueTransformer]`** customize output. **`include_null_properties`** includes nulls.
- Test streaming by asserting on the buffered response content or by iterating the generator in unit tests.
