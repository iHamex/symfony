# Serialization

Symfony Serializer converts objects to and from formats (JSON, XML, CSV, YAML). It handles nested objects, type conversion, and custom normalization. It is used by the API platform, form component, and Messenger.

## What You Will Learn

- How to serialize and deserialize objects to JSON
- How to use attributes for normalization and denormalization
- How to create custom normalizers
- How to integrate with API responses

**Prerequisites:** You should understand PHP classes, attributes, and JSON. API or form experience helps.

---

## Concept: Normalization and Denormalization

**Serialization** has two directions: **normalization** (object to array) and **denormalization** (array to object). The **Serializer** uses **normalizers** and **denormalizers** for each supported type. The result is then encoded (e.g. to JSON) or decoded (e.g. from JSON).

**Context:** Manually building JSON from objects is tedious and error-prone. The Serializer handles nested structures, type hints, and custom rules so you can focus on your domain model.

---

## Basic Serialization

=== "The Code"

    ```php
    // src/Controller/ApiController.php
    <?php

    namespace App\Controller;

    use App\Entity\Product;
    use App\Repository\ProductRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Serializer\SerializerInterface;

    class ApiController extends AbstractController
    {
        public function __construct(
            private ProductRepository $productRepository,
            private SerializerInterface $serializer,
        ) {}

        #[Route('/api/products/{id}', name: 'api_product_show', methods: ['GET'])]
        public function show(int $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException();
            }

            $json = $this->serializer->serialize($product, 'json', [
                'groups' => ['product:read'],
            ]);

            return new JsonResponse($json, 200, [], true);
        }
    }
    ```

=== "The Explanation"

    - **`SerializerInterface::serialize($data, $format, $context)`** converts the object to a string. Format is typically `json` or `xml`.
    - **`groups`** in context limit which properties are included (requires `#[Groups]` on the entity).
    - **`JsonResponse($json, 200, [], true)`** with `true` as the fourth argument uses the string as raw JSON.

=== "The Terminal Output"

    ```bash
    GET /api/products/1
    # {"id":1,"name":"Widget","price":19.99}
    ```

---

## Using Serialization Groups

=== "The Code"

    ```php
    // src/Entity/Product.php
    <?php

    namespace App\Entity;

    use Doctrine\ORM\Mapping as ORM;
    use Symfony\Component\Serializer\Attribute\Groups;

    #[ORM\Entity]
    #[ORM\Table(name: 'product')]
    class Product
    {
        #[ORM\Id]
        #[ORM\GeneratedValue]
        #[ORM\Column]
        #[Groups(['product:read', 'product:write'])]
        private ?int $id = null;

        #[ORM\Column(length: 255)]
        #[Groups(['product:read', 'product:write'])]
        private string $name = '';

        #[ORM\Column]
        #[Groups(['product:read'])]
        private float $price = 0.0;

        #[ORM\Column]
        #[Groups(['product:write'])]
        private string $internalSku = '';

        // getters and setters...
    }
    ```

=== "The Explanation"

    - **`#[Groups(['product:read'])]`** includes the property when serializing with `groups: ['product:read']`.
    - **`product:read`** might exclude `internalSku` for public API. **`product:write`** includes it for admin.
    - Use different groups for different contexts (public API, admin, internal).

=== "The Terminal Output"

    ```bash
    # product:read: id, name, price
    # product:write: id, name, internalSku (e.g. for PATCH)
    ```

---

## Deserialization

=== "The Code"

    ```php
    // src/Controller/ApiController.php
    <?php

    namespace App\Controller;

    use App\Dto\CreateProductDto;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Serializer\SerializerInterface;

    class ApiController extends AbstractController
    {
        #[Route('/api/products', name: 'api_product_create', methods: ['POST'])]
        public function create(Request $request, SerializerInterface $serializer): Response
        {
            $dto = $serializer->deserialize(
                $request->getContent(),
                CreateProductDto::class,
                'json',
                ['groups' => ['product:write']]
            );

            // Use $dto to create the entity...
            return new Response('', 201);
        }
    }
    ```

    ```php
    // src/Dto/CreateProductDto.php
    <?php

    namespace App\Dto;

    use Symfony\Component\Serializer\Attribute\Groups;

    class CreateProductDto
    {
        #[Groups(['product:write'])]
        public string $name = '';

        #[Groups(['product:write'])]
        public float $price = 0.0;
    }
    ```

=== "The Explanation"

    - **`deserialize($data, $type, $format, $context)`** converts JSON to an object.
    - **`Groups`** on the DTO control which properties are populated from the input.
    - Use DTOs for input to avoid exposing entity internals and to validate before persistence.

=== "The Terminal Output"

    ```bash
    POST /api/products
    Content-Type: application/json
    {"name":"Gadget","price":29.99}
    # Creates product from DTO
    ```

---

## Ignoring Properties

=== "The Code"

    ```php
    use Symfony\Component\Serializer\Attribute\Ignore;

    #[Ignore]
    private string $secretToken = '';
    ```

=== "The Explanation"

    - **`#[Ignore]`** excludes the property from serialization and denormalization.
    - Use for passwords, internal state, or circular references.

=== "The Terminal Output"

    ```bash
    # Property never appears in JSON output
    ```

---

---

## Custom Normalizers

Create custom normalizers for types the default serializer does not handle.

=== "The Code"

    ```php
    // src/Serializer/MoneyNormalizer.php
    <?php

    namespace App\Serializer;

    use Symfony\Component\Serializer\Normalizer\DenormalizerInterface;
    use Symfony\Component\Serializer\Normalizer\NormalizerInterface;

    class MoneyNormalizer implements NormalizerInterface, DenormalizerInterface
    {
        public function normalize(mixed $object, ?string $format = null, array $context = []): array
        {
            return [
                'amount' => $object->getAmount(),
                'currency' => $object->getCurrency(),
            ];
        }

        public function denormalize(mixed $data, string $type, ?string $format = null, array $context = []): object
        {
            return new Money($data['amount'], $data['currency']);
        }

        public function supportsDenormalization(mixed $data, string $type, ?string $format = null, array $context = []): bool
        {
            return $type === Money::class;
        }

        public function supportsNormalization(mixed $data, ?string $format = null, array $context = []): bool
        {
            return $data instanceof Money;
        }
    }
    ```

=== "The Explanation"

    - **NormalizerInterface** converts object to array. **DenormalizerInterface** converts array to object.
    - **supportsNormalization** / **supportsDenormalization** indicate when this normalizer applies.
    - Register as a service; the serializer discovers it automatically.

---

## Serialization in API Responses

Combine Serializer with JsonResponse for consistent API output.

=== "The Code"

    ```php
    #[Route('/api/products/{id}', methods: ['GET'])]
    public function show(int $id, SerializerInterface $serializer): JsonResponse
    {
        $product = $this->productRepository->find($id);
        if (!$product) {
            throw $this->createNotFoundException();
        }

        $json = $serializer->serialize($product, 'json', [
            'groups' => ['product:read'],
            'json_encode_options' => JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR,
        ]);

        return new JsonResponse($json, 200, [], true);
    }
    ```

=== "The Explanation"

    - **`json_encode_options`** in context controls JSON encoding. **`true`** as fourth arg to JsonResponse uses raw JSON string.
    - Use **AbstractNormalizer::CIRCULAR_REFERENCE_HANDLER** to handle circular references (e.g. return ID only).
    - **ApiPlatform** uses the serializer by default; customize with normalizers and groups.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Performance** | Serialization is fast; cache normalizer metadata in prod |
| **Exposure** | Use groups to exclude internal fields; never serialize passwords or secrets |
| **Versioning** | Use different groups for API versions (e.g. `product:read:v2`) |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Circular reference | Use `CIRCULAR_REFERENCE_HANDLER` or `#[Ignore]` on the back-reference |
| Property not in output | Check `#[Groups]`; ensure group is in context; check `supportsNormalization` |
| Deserialization fails | Verify JSON structure matches DTO; check `supportsDenormalization` |

!!! abstract "Serializer Debugging"
    Use `debug:container serializer` to see registered normalizers. The profiler shows serialization in API requests.

---

## Summary

- **`serialize($data, $format, $context)`** converts objects to JSON/XML. **`deserialize($data, $type, $format, $context)`** converts back.
- **`#[Groups]`** controls which properties are included. Use different groups for read vs write.
- **`#[Ignore]`** excludes properties. Use DTOs for API input to separate persistence from serialization.
- **Custom normalizers** handle custom types; **CIRCULAR_REFERENCE_HANDLER** for cycles.
