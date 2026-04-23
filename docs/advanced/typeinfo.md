# TypeInfo

The TypeInfo component provides a type-safe API for describing and introspecting PHP types. It powers JsonStreamer, the Serializer, and validation layers by representing types as first-class objects: unions, intersections, generics, and array shapes. In Symfony 8, TypeInfo is the foundation for type-safe API schemas, mapping, and validation.

## What You Will Learn

- How to create and resolve types manually and via reflection
- Type-safe API schemas with array shapes and generics
- Mapping between types and runtime values
- Validation using TypeInfo's `accepts()` and custom checks
- Integration with JsonStreamer and MapRequestPayload

**Prerequisites:** You should understand PHP type hints, reflection basics, and DTOs. Familiarity with PHPDoc (e.g. `@var`, `@param`) is helpful.

---

## Concept: Types as Objects

In PHP, types are usually expressed in signatures: `int`, `string`, `array`, `ProductDto`. The TypeInfo component turns these into **Type objects** that you can inspect, compare, and use to validate values. A `Type` can represent primitives, objects, unions (`int|string`), generics (`list<ProductDto>`), and array shapes (`array{id: int, name: string}`).

**Context:** Libraries that need to describe data structures (serializers, validators, API clients) benefit from a unified type model. TypeInfo provides that model and integrates with PHP's reflection and PHPDoc.

---

## Installation

```bash
composer require symfony/type-info
```

For PHPDoc parsing (array shapes, generics, type aliases):

```bash
composer require phpstan/phpdoc-parser
```

---

## Manual Type Creation

Create types using the `Type` static factory methods.

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    use Symfony\Component\TypeInfo\Type;

    // Primitives
    $intType = Type::int();
    $stringType = Type::string();
    $boolType = Type::bool();
    $floatType = Type::float();

    // Nullable (union with null)
    $nullableString = Type::nullable(Type::string());

    // Union
    $intOrString = Type::union(Type::int(), Type::string());

    // List (array with int keys)
    $listOfStrings = Type::list(Type::string());

    // Object
    $productType = Type::object(\App\Dto\ProductDto::class);

    // Array shape (sealed by default)
    $shapeType = Type::arrayShape([
        'id' => Type::int(),
        'name' => Type::string(),
        'email' => ['type' => Type::string(), 'optional' => true],
    ]);

    // Generic (e.g. Collection<int>)
    $collectionType = Type::generic(
        Type::object(\App\Collection\IntCollection::class),
        Type::int(),
    );
    ```

=== "The Explanation"

    - **`Type::nullable($t)`**: Equivalent to `$t|null`. Union of the type with null.
    - **`Type::list($valueType)`**: Array with sequential integer keys. Equivalent to `list<T>`.
    - **`Type::arrayShape([...])`**: Describes an array with specific keys and value types. Use `'optional' => true` for optional keys.
    - **`Type::generic($base, $param)`**: For generic classes like `Collection<T>`. The second argument is the type parameter.
    - **`Type::iterable($keyType, $valueType)`**: For `iterable`. Omit key/value for untyped iterable.

=== "The Terminal Output"

    ```bash
    # Types are objects; use them with JsonStreamer, validators, etc.
    ```

---

## Resolving Types from Reflection

Use `TypeResolver` to obtain types from properties, parameters, and return types.

=== "The Code"

    ```php
    // src/Dto/OrderDto.php
    <?php

    declare(strict_types=1);

    namespace App\Dto;

    final readonly class OrderDto
    {
        public function __construct(
            public int $id,
            public string $customerName,
            /** @var list<OrderItemDto> */
            public array $items,
        ) {}
    }
    ```

    ```php
    // src/Service/TypeIntrospectionService.php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use App\Dto\OrderDto;
    use Symfony\Component\TypeInfo\Type;
    use Symfony\Component\TypeInfo\TypeResolver\TypeResolver;

    final class TypeIntrospectionService
    {
        public function __construct(
            private readonly TypeResolver $typeResolver = TypeResolver::create(),
        ) {}

        public function getOrderIdType(): Type
        {
            $refl = new \ReflectionProperty(OrderDto::class, 'id');
            return $this->typeResolver->resolve($refl);
        }

        public function getOrderItemsType(): Type
        {
            $refl = new \ReflectionProperty(OrderDto::class, 'items');
            return $this->typeResolver->resolve($refl);
        }
    }
    ```

=== "The Explanation"

    - **`TypeResolver::create()`**: Creates a resolver. In Symfony, you can inject the configured resolver if available.
    - **`resolve(ReflectionProperty)`**: Returns the `Type` for that property. Uses the PHP type hint; with phpstan/phpdoc-parser, also uses `@var` for generics.
    - **`resolve(ReflectionParameter)`** and **`resolve(ReflectionMethod)`** (return type) work similarly.
    - **`resolve(string)`**: Resolve from a string like `'bool'` or `'array{id: int, name: string}'`.

=== "The Terminal Output"

    ```bash
    # getOrderIdType() returns Type::int()
    # getOrderItemsType() returns a list/collection type with OrderItemDto as value
    ```

---

## Array Shapes for API Schemas

Array shapes describe the structure of associative arrays. Use them for request/response contracts and validation.

=== "The Code"

    ```php
    // src/Contract/CreateProductRequest.php
    <?php

    declare(strict_types=1);

    namespace App\Contract;

    use Symfony\Component\TypeInfo\Type;

    final class CreateProductRequest
    {
        public static function shape(): Type
        {
            return Type::arrayShape([
                'name' => Type::string(),
                'price' => Type::float(),
                'description' => ['type' => Type::string(), 'optional' => true],
            ]);
        }
    }
    ```

    ```php
    // src/Service/ProductCreationService.php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use App\Contract\CreateProductRequest;
    use Symfony\Component\TypeInfo\Type;

    final class ProductCreationService
    {
        public function validateAndCreate(array $data): array
        {
            $shape = CreateProductRequest::shape();

            if (!$shape->accepts($data)) {
                throw new \InvalidArgumentException('Invalid request shape');
            }

            return [
                'name' => $data['name'],
                'price' => (float) $data['price'],
                'description' => $data['description'] ?? null,
            ];
        }
    }
    ```

=== "The Explanation"

    - **`Type::arrayShape([...])`**: Defines required and optional keys. Keys with `['type' => ..., 'optional' => true]` can be omitted.
    - **`$shape->accepts($data)`**: Returns true if the value matches the type. For array shapes, it checks keys and value types.
    - **Sealed vs unsealed**: By default, shapes are sealed (no extra keys). Pass `false` as second argument to allow extra keys: `Type::arrayShape([...], false)`.

=== "The Terminal Output"

    ```bash
    # validateAndCreate(['name' => 'Widget', 'price' => 19.99]) -> ok
    # validateAndCreate(['name' => 'Widget']) -> throws (price missing)
    ```

---

## Type Aliases and PHPDoc

Define reusable type aliases in PHPDoc. The TypeResolver can resolve them when phpstan/phpdoc-parser is installed.

=== "The Code"

    ```php
    /**
     * @phpstan-type ProductData = array{id: int, name: string, price: float}
     */
    final class ProductApi
    {
        /**
         * @param ProductData $data
         */
        public function normalize(array $data): array
        {
            return $data;
        }
    }
    ```

    ```php
    $resolver = TypeResolver::create();
    $refl = new \ReflectionMethod(ProductApi::class, 'normalize');
    $param = $refl->getParameters()[0];
    $type = $resolver->resolve($param);
    // $type describes array{id: int, name: string, price: float}
    ```

=== "The Explanation"

    - **`@phpstan-type Alias = Type`**: Defines an alias. Use `@param Alias $param` to apply it.
    - **`@psalm-type`** is also supported.
    - **`@phpstan-import-type Alias from OtherClass`**: Import aliases from other classes.
    - Framework config can define global aliases in `framework.type_info.aliases`.

=== "The Terminal Output"

    ```bash
    # Resolver returns the array shape type for the parameter
    ```

---

## TypeInfo with JsonStreamer

JsonStreamer requires a `Type` to encode and decode. Use TypeInfo to build that type.

=== "The Code"

    ```php
    use App\Dto\ProductDto;
    use Symfony\Component\TypeInfo\Type;

    // Single object
    $type = Type::object(ProductDto::class);

    // List of objects
    $type = Type::list(Type::object(ProductDto::class));

    // Iterable (for streaming)
    $type = Type::iterable(Type::object(ProductDto::class));

    // Nested: list of orders, each with list of items
    $type = Type::list(Type::object(OrderDto::class));
    // OrderDto has items: list<OrderItemDto>; TypeResolver can infer from reflection
    ```

=== "The Explanation"

    - **`Type::object(ProductDto::class)`**: Tells JsonStreamer the structure of each object.
    - **`Type::list(...)`**: For JSON arrays. Use when you have all items in memory.
    - **`Type::iterable(...)`**: For streaming; JsonStreamer yields one item at a time.
    - **`Type::generic(Type::object(Shelter::class), Type::object(Cat::class))`**: For generic DTOs with template parameters.

=== "The Terminal Output"

    ```bash
    # Pass $type to StreamWriter::write() or StreamReader::read()
    ```

---

## Validation with accepts() and isSatisfiedBy()

Check if a value matches a type, or if a type satisfies a custom predicate.

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    use Symfony\Component\TypeInfo\Type;
    use Symfony\Component\TypeInfo\TypeIdentifier;

    $intType = Type::int();
    $intType->accepts(42);   // true
    $intType->accepts('42'); // false

    $unionType = Type::union(Type::int(), Type::string());
    $unionType->accepts(42);   // true
    $unionType->accepts('hi'); // true

    $objectType = Type::object(\App\Dto\ProductDto::class);
    $dto = new \App\Dto\ProductDto(1, 'Widget', 19.99);
    $objectType->accepts($dto); // true
    $objectType->accepts(new \stdClass()); // false

    // Custom predicate
    $isNumeric = fn (Type $t): bool =>
        $t->isIdentifiedBy(TypeIdentifier::INT) || $t->isIdentifiedBy(TypeIdentifier::FLOAT);
    $floatType = Type::float();
    $floatType->isSatisfiedBy($isNumeric); // true
    ```

=== "The Explanation"

    - **`accepts($value)`**: Returns true if the value is valid for the type. Handles unions, nullability, and object inheritance.
    - **`isIdentifiedBy(TypeIdentifier::INT)`**: Checks if the type is (or contains) a specific identifier.
    - **`isSatisfiedBy(callable)`**: Pass a callable `(Type $t): bool` for custom logic. Useful for validation rules.
    - **`isNullable()`**: Returns true for nullable types.

=== "The Terminal Output"

    ```bash
    # Use accepts() to validate API input before processing
    ```

---

## TypeInfo with MapRequestPayload

Symfony's `#[MapRequestPayload]` uses the Serializer and Validator to map JSON to DTOs. TypeInfo is used internally by components like JsonStreamer. For MapRequestPayload, you define DTOs with typed properties; validation constraints provide the schema.

=== "The Code"

    ```php
    // src/Dto/CreateProductDto.php
    <?php

    declare(strict_types=1);

    namespace App\Dto;

    use Symfony\Component\Validator\Constraints as Assert;

    final readonly class CreateProductDto
    {
        public function __construct(
            #[Assert\NotBlank]
            #[Assert\Length(min: 2, max: 100)]
            public string $name,

            #[Assert\Positive]
            public float $price,

            #[Assert\Optional]
            #[Assert\Length(max: 500)]
            public ?string $description = null,
        ) {}
    }
    ```

    ```php
    #[Route('/api/products', methods: ['POST'])]
    public function create(#[MapRequestPayload] CreateProductDto $dto): JsonResponse
    {
        // $dto is validated; invalid payload returns 422
        return new JsonResponse(['id' => $this->productService->create($dto)], 201);
    }
    ```

=== "The Explanation"

    - **`MapRequestPayload`**: Maps JSON body to the DTO using the Serializer. Validator runs automatically.
    - **Typed properties**: The DTO's types define the expected structure. TypeInfo can resolve these for introspection.
    - **Validation constraints**: Provide the runtime schema (required, length, etc.). TypeInfo describes the PHP type; constraints describe the business rules.

=== "The Terminal Output"

    ```bash
    POST /api/products
    {"name":"Widget","price":19.99}
    # 201, {"id":1}
    ```

---

## FromValue and String Resolution

Create types from runtime values or from type strings.

=== "The Code"

    ```php
    use Symfony\Component\TypeInfo\Type;

    Type::fromValue(1);      // Type::int()
    Type::fromValue('hi');   // Type::string()
    Type::fromValue(1.5);    // Type::float()
    Type::fromValue(false);  // Type::false()
    Type::fromValue([]);     // Type::array()

    $resolver = TypeResolver::create();
    $resolver->resolve('bool');                          // Type::bool()
    $resolver->resolve('array{id: int, name?: string}'); // Array shape type
    ```

=== "The Explanation"

    - **`Type::fromValue($v)`**: Infers the type from a value. Useful for dynamic type creation.
    - **`$resolver->resolve(string)`**: Parses a type string. Supports PHP types and PHPDoc-style array shapes.
    - **`array{key: type, key?: type}`**: Optional keys use `?` suffix.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Could not resolve type" | Install phpstan/phpdoc-parser for PHPDoc; check syntax of array shapes |
| `accepts()` returns false for valid data | Ensure value types match; check nullable and union handling |
| Generic type not resolved | Use `Type::generic()` explicitly; PHPDoc `@template` may need parser |
| Array shape rejects valid array | Check sealed vs unsealed; optional keys need `'optional' => true` |

!!! abstract "TypeInfo in the Stack"
    TypeInfo is used by JsonStreamer, Serializer, and other components. You typically create or resolve types when integrating with these tools, not as a standalone validation layer. For request validation, prefer the Validator component with MapRequestPayload.

---

## Summary

- **`Type::int()`, `Type::string()`, `Type::list()`, `Type::object()`, `Type::arrayShape()`** create types manually.
- **`TypeResolver::resolve()`** extracts types from reflection or strings. Install **phpstan/phpdoc-parser** for PHPDoc.
- **Array shapes** describe API request/response structures. Use **`accepts()`** to validate values.
- **JsonStreamer** requires a `Type` for encoding/decoding. Use **`Type::list(Type::object(Dto::class))`** for collections.
- **`isSatisfiedBy()`** and **`isIdentifiedBy()`** support custom type checks and validation logic.
