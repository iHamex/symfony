# NoSQL CRUD with MongoDB

This chapter provides a complete, runnable CRUD application using Symfony 8 and MongoDB via Doctrine MongoDB ODM. MongoDB is a document database: data is stored as JSON-like documents in collections, not as rows in tables. The ODM maps PHP objects to documents and provides a fluent query API.

## Overview

MongoDB stores documents in BSON (Binary JSON) format. There are no fixed schemas: each document can have different fields. Doctrine MongoDB ODM brings ORM-like patterns to MongoDB: you define **documents** (PHP classes), use a **document manager** for persistence, and **repositories** for queries.

**Context:** Relational databases require migrations for schema changes. MongoDB's schema-less nature suits rapidly evolving data models. The ODM gives you type safety and a familiar Symfony/Doctrine workflow while leveraging MongoDB's flexibility.

## What You Will Learn

- How to configure Doctrine MongoDB ODM in Symfony 8
- How to define documents with PHP 8.4 attributes
- How to implement Create, Read, Update, and Delete with the document manager
- How to query with the ODM query builder and repositories
- How to test and deploy a MongoDB-backed CRUD application

**Prerequisites:** You should understand basic PHP classes, attributes, and [Databases & Doctrine](databases-doctrine.md). Familiarity with JSON and document structures helps.

---

## Concept: Documents and Collections

A **document** is a PHP class mapped to a MongoDB **collection**. Each instance represents one document. The **document manager** handles `persist`, `flush`, `remove`, and `find`. Repositories encapsulate query logic, similar to Doctrine ORM.

---

## Installation and Configuration

=== "The Code"

    ```bash
    composer require doctrine/mongodb-odm-bundle mongodb/mongodb
    ```

    ```php
    // config/packages/doctrine_mongodb.php
    <?php

    use Symfony\Config\DoctrineMongoDbConfig;

    return static function (DoctrineMongoDbConfig $config): void {
        $config->connections()
            ->default([
                'server' => '%env(MONGODB_URL)%',
            ]);

        $config->defaultDocumentManager('default');

        $config->documentManagers()
            ->default([
                'auto_mapping' => true,
                'mappings' => [
                    'App' => [
                        'type' => 'attribute',
                        'dir' => '%kernel.project_dir%/src/Document',
                        'prefix' => 'App\Document',
                        'alias' => 'App',
                    ],
                ],
            ]);
    };
    ```

    ```bash
    # .env
    MONGODB_URL="mongodb://localhost:27017"
    ```

=== "The Explanation"

    - **`doctrine/mongodb-odm-bundle`** integrates Doctrine MongoDB ODM with Symfony. **`mongodb/mongodb`** is the PHP driver.
    - **`server`** is the MongoDB connection string. Use `mongodb://user:pass@host:27017/dbname` for authenticated connections.
    - **`auto_mapping`** discovers documents in `src/Document`. **`type => 'attribute'`** uses PHP 8 attributes for mapping.

=== "The Terminal Output"

    ```bash
    # Ensure MongoDB is running
    mongosh --eval "db.runCommand({ ping: 1 })"
    # { ok: 1 }
    ```

---

## Document: Product

!!! symfony8 "PHP 8.4 in Documents"
    Use `public private(set)` for properties that should be readable but only writable through controlled setters. Documents support embedded documents and references.

=== "The Code"

    ```php
    // src/Document/Product.php
    <?php

    declare(strict_types=1);

    namespace App\Document;

    use App\Repository\ProductRepository;
    use Doctrine\ODM\MongoDB\Mapping\Annotations as MongoDB;

    #[MongoDB\Document(collection: 'product', repositoryClass: ProductRepository::class)]
    #[MongoDB\Index(keys: ['sku' => 1], options: ['unique' => true])]
    #[MongoDB\Index(keys: ['createdAt' => -1])]
    class Product
    {
        #[MongoDB\Id]
        private ?string $id = null;

        #[MongoDB\Field(type: 'string')]
        private string $sku = '';

        #[MongoDB\Field(type: 'string')]
        private string $name = '';

        #[MongoDB\Field(type: 'string')]
        private ?string $description = null;

        #[MongoDB\Field(type: 'float')]
        private float $price = 0.0;

        #[MongoDB\Field(type: 'date')]
        private \DateTimeImmutable $createdAt;

        #[MongoDB\Field(type: 'date')]
        private \DateTimeImmutable $updatedAt;

        public function __construct()
        {
            $this->createdAt = new \DateTimeImmutable();
            $this->updatedAt = new \DateTimeImmutable();
        }

        public function getId(): ?string
        {
            return $this->id;
        }

        public function getSku(): string
        {
            return $this->sku;
        }

        public function setSku(string $sku): static
        {
            $this->sku = $sku;
            return $this;
        }

        public function getName(): string
        {
            return $this->name;
        }

        public function setName(string $name): static
        {
            $this->name = $name;
            return $this;
        }

        public function getDescription(): ?string
        {
            return $this->description;
        }

        public function setDescription(?string $description): static
        {
            $this->description = $description;
            return $this;
        }

        public function getPrice(): float
        {
            return $this->price;
        }

        public function setPrice(float $price): static
        {
            $this->price = $price;
            return $this;
        }

        public function getCreatedAt(): \DateTimeImmutable
        {
            return $this->createdAt;
        }

        public function getUpdatedAt(): \DateTimeImmutable
        {
            return $this->updatedAt;
        }

        public function touch(): static
        {
            $this->updatedAt = new \DateTimeImmutable();
            return $this;
        }
    }
    ```

=== "The Explanation"

    - **`#[MongoDB\Document]`** marks the class as a document. **`collection`** is the MongoDB collection name.
    - **`#[MongoDB\Id]`** uses MongoDB's ObjectId; the ID is a string (hex representation).
    - **`#[MongoDB\Field]`** maps properties to document fields. Types: `string`, `int`, `float`, `date`, `collection`, etc.
    - **`#[MongoDB\Index]`** creates indexes. `['sku' => 1]` ascending; `['createdAt' => -1]` descending. **`unique: true`** enforces uniqueness.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:mongodb:schema:create --index
    # Creates indexes on product collection
    ```

---

## Repository: Query Methods

=== "The Code"

    ```php
    // src/Repository/ProductRepository.php
    <?php

    declare(strict_types=1);

    namespace App\Repository;

    use App\Document\Product;
    use Doctrine\ODM\MongoDB\Repository\DocumentRepository;

    /**
     * @extends DocumentRepository<Product>
     */
    class ProductRepository extends DocumentRepository
    {
        /** @return Product[] */
        public function findAllOrderedByCreatedAt(int $limit = 50, int $offset = 0): array
        {
            return $this->createQueryBuilder()
                ->sort('createdAt', 'DESC')
                ->limit($limit)
                ->skip($offset)
                ->getQuery()
                ->execute()
                ->toArray();
        }

        public function findBySku(string $sku): ?Product
        {
            return $this->findOneBy(['sku' => $sku]);
        }

        public function countAll(): int
        {
            return $this->createQueryBuilder()
                ->count()
                ->getQuery()
                ->execute();
        }
    }
    ```

=== "The Explanation"

    - **`DocumentRepository`** provides `find`, `findOneBy`, `findBy`, and `createQueryBuilder`.
    - **`createQueryBuilder()`** returns a query builder. **`sort`**, **`limit`**, **`skip`** mirror MongoDB operations.
    - **`count()`** returns the number of matching documents. **`execute()->toArray()`** returns an array of documents.

=== "The Terminal Output"

    ```bash
    # In a controller:
    $products = $this->productRepository->findAllOrderedByCreatedAt(20, 0);
    $total = $this->productRepository->countAll();
    ```

---

## Form Type for Product

=== "The Code"

    ```php
    // src/Form/ProductType.php
    <?php

    declare(strict_types=1);

    namespace App\Form;

    use App\Document\Product;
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
                'data_class' => Product::class,
            ]);
        }
    }
    ```

=== "The Explanation"

    - Same form structure as MySQL/Oracle. **`data_class => Product::class`** binds to the document.
    - **MoneyType** with `divisor: 100` stores cents. The document uses `float` for price.

=== "The Terminal Output"

    ```bash
    # Controller creates form with new Product() or existing document
    $form = $this->createForm(ProductType::class, $product);
    ```

---

## Controller: Full CRUD

=== "The Code"

    ```php
    // src/Controller/ProductController.php
    <?php

    declare(strict_types=1);

    namespace App\Controller;

    use App\Document\Product;
    use App\Form\ProductType;
    use App\Repository\ProductRepository;
    use Doctrine\ODM\MongoDB\DocumentManager;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/products')]
    final class ProductController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
            private readonly DocumentManager $documentManager,
        ) {}

        #[Route('', name: 'app_product_list', methods: ['GET'])]
        public function list(Request $request): Response
        {
            $page = max(1, (int) $request->query->get('page', 1));
            $perPage = 20;
            $offset = ($page - 1) * $perPage;

            $products = $this->productRepository->findAllOrderedByCreatedAt($perPage, $offset);
            $total = $this->productRepository->countAll();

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
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException('Product not found');
            }
            return $this->render('product/show.html.twig', ['product' => $product]);
        }

        #[Route('/new', name: 'app_product_new', methods: ['GET', 'POST'])]
        public function new(Request $request): Response
        {
            $product = new Product();
            $form = $this->createForm(ProductType::class, $product);
            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                $existing = $this->productRepository->findBySku($product->getSku());
                if ($existing) {
                    $form->get('sku')->addError(new \Symfony\Component\Form\FormError('SKU already exists'));
                    return $this->render('product/form.html.twig', ['form' => $form, 'product' => $product]);
                }
                $this->documentManager->persist($product);
                $this->documentManager->flush();
                $this->addFlash('success', 'Product created.');
                return $this->redirectToRoute('app_product_show', ['id' => $product->getId()]);
            }

            return $this->render('product/form.html.twig', ['form' => $form, 'product' => $product]);
        }

        #[Route('/{id}/edit', name: 'app_product_edit', methods: ['GET', 'POST'])]
        public function edit(Request $request, string $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException('Product not found');
            }
            $form = $this->createForm(ProductType::class, $product);
            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                $product->touch();
                $this->documentManager->flush();
                $this->addFlash('success', 'Product updated.');
                return $this->redirectToRoute('app_product_show', ['id' => $product->getId()]);
            }

            return $this->render('product/form.html.twig', ['form' => $form, 'product' => $product]);
        }

        #[Route('/{id}', name: 'app_product_delete', methods: ['POST'])]
        public function delete(Request $request, string $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException('Product not found');
            }
            $token = $request->request->getString('_token');
            if (!$this->isCsrfTokenValid('delete-product-' . $id, $token)) {
                throw $this->createAccessDeniedException('Invalid CSRF token');
            }
            $this->documentManager->remove($product);
            $this->documentManager->flush();
            $this->addFlash('success', 'Product deleted.');
            return $this->redirectToRoute('app_product_list');
        }
    }
    ```

=== "The Explanation"

    - **DocumentManager** replaces EntityManager. **`persist`**, **`flush`**, **`remove`** work identically.
    - **`$id`** is a string (MongoDB ObjectId hex). Route parameter matches document ID format.
    - No migrations: MongoDB creates collections on first write. Indexes are created via `doctrine:mongodb:schema:create`.

=== "The Terminal Output"

    ```bash
    symfony serve
    # GET  /products       -> list
    # GET  /products/new   -> create form
    # POST /products/new   -> create
    # GET  /products/507f1f77bcf86cd799439011 -> show (ObjectId hex)
    # GET  /products/507f.../edit -> edit form
    # POST /products/507f.../edit -> update
    # POST /products/507f... -> delete (with _token)
    ```

---

## Embedded Documents and References

MongoDB supports embedded documents (denormalized) and references (normalized). Use **EmbedOne** or **EmbedMany** for embedding; **ReferenceOne** or **ReferenceMany** for references.

=== "The Code"

    ```php
    // src/Document/Address.php
    <?php

    declare(strict_types=1);

    namespace App\Document;

    use Doctrine\ODM\MongoDB\Mapping\Annotations as MongoDB;

    #[MongoDB\EmbeddedDocument]
    class Address
    {
        #[MongoDB\Field(type: 'string')]
        private string $street = '';

        #[MongoDB\Field(type: 'string')]
        private string $city = '';

        #[MongoDB\Field(type: 'string')]
        private string $zip = '';

        public function getStreet(): string { return $this->street; }
        public function setStreet(string $v): static { $this->street = $v; return $this; }
        public function getCity(): string { return $this->city; }
        public function setCity(string $v): static { $this->city = $v; return $this; }
        public function getZip(): string { return $this->zip; }
        public function setZip(string $v): static { $this->zip = $v; return $this; }
    }
    ```

    ```php
    // In Product document - add embedded address
    #[MongoDB\EmbedOne(targetDocument: Address::class)]
    private ?Address $address = null;
    ```

=== "The Explanation"

    - **`EmbeddedDocument`** stores the object inline in the parent document. No separate collection.
    - **`ReferenceOne`** stores a DBRef; the referenced document lives in its own collection.
    - Use embedding when data is always accessed with the parent. Use references when shared or large.

=== "The Terminal Output"

    ```bash
    # Document structure in MongoDB:
    # { "_id": ObjectId("..."), "sku": "WIDGET-1", "name": "Widget",
    #   "address": { "street": "123 Main", "city": "NYC", "zip": "10001" } }
    ```

---

## Testing and Production Concerns

### Testing Strategy

Use a separate MongoDB database for tests. Configure `MONGODB_URL` with a different database name in `.env.test`.

=== "The Code"

    ```php
    // config/packages/test/doctrine_mongodb.php
    <?php

    use Symfony\Config\DoctrineMongoDbConfig;

    return static function (DoctrineMongoDbConfig $config): void {
        $config->connections()
            ->default([
                'server' => '%env(MONGODB_URL)%',
                'options' => ['db' => 'app_test'],
            ]);
    };
    ```

    ```php
    // tests/Controller/ProductControllerTest.php
    <?php

    declare(strict_types=1);

    namespace App\Tests\Controller;

    use App\Document\Product;
    use Doctrine\ODM\MongoDB\DocumentManager;
    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    final class ProductControllerTest extends WebTestCase
    {
        public function testListReturns200(): void
        {
            $client = static::createClient();
            $client->request('GET', '/products');
            $this->assertResponseIsSuccessful();
        }

        public function testCreateAndShow(): void
        {
            $client = static::createClient();
            $client->request('GET', '/products/new');
            $this->assertResponseIsSuccessful();

            $client->submitForm('save', [
                'product[sku]' => 'TEST-001',
                'product[name]' => 'Test Product',
                'product[price]' => '19.99',
            ]);
            $this->assertResponseRedirects();
            $client->followRedirect();
            $this->assertSelectorTextContains('body', 'Test Product');
        }

        public function testShowReturns404ForInvalidId(): void
        {
            $client = static::createClient();
            $client->request('GET', '/products/000000000000000000000000');
            $this->assertResponseStatusCodeSame(404);
        }
    }
    ```

=== "The Explanation"

    - Use `app_test` database to avoid polluting development data.
    - **Invalid ObjectId** `000000000000000000000000` triggers 404 when document is not found.
    - Clear the test database between test runs or use unique SKUs to avoid conflicts.

=== "The Terminal Output"

    ```bash
    # .env.test
    MONGODB_URL="mongodb://localhost:27017"

    php bin/phpunit tests/Controller/ProductControllerTest.php
    # OK (3 tests, 5 assertions)
    ```

---

### Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Indexes** | Create indexes on queried fields; run `doctrine:mongodb:schema:create --index` in deploy |
| **Replica set** | Use a replica set for production; single-node is for development only |
| **Connection string** | Use `mongodb+srv://` for Atlas; include auth and TLS options |
| **Schema evolution** | Add new fields without migrations; handle missing fields in code with defaults |
| **Sharding** | Plan shard key for large collections; typically `_id` or a high-cardinality field |
| **Backups** | Use `mongodump` or Atlas backups; test restore procedures |

!!! note "MongoDB vs Relational"
    MongoDB excels at flexible schemas and horizontal scaling. Use it when schema changes frequently or when you need document-oriented storage. For strict relational integrity, prefer MySQL/PostgreSQL.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `MongoDB\Driver\Exception\ConnectionTimeoutException` | Check MongoDB is running; verify host/port in `MONGODB_URL` |
| `Doctrine\ODM\MongoDB\MongoDBException: ...` | Ensure document has `#[MongoDB\Document]` and repository is configured |
| Duplicate key error on insert | Check unique index on `sku`; ensure no duplicate SKU |
| Repository not found | Verify `repositoryClass` in Document attribute; clear cache |
| Invalid ObjectId | Use 24-character hex string for IDs; validate before querying |

!!! abstract "MongoDB Debugging"
    Use `mongosh` to inspect collections: `db.product.find()`. The Symfony profiler shows ODM queries in dev.

---

## Summary

- **Document** with `#[MongoDB\Document]`, `#[MongoDB\Field]`, `#[MongoDB\Index]` defines the MongoDB structure.
- **DocumentManager** handles `persist`, `flush`, `remove`; **DocumentRepository** provides query methods.
- **Controller** implements CRUD with string IDs (ObjectId hex); no migrations, schema created on first write.
- **Embedded documents** store nested data; **references** link to separate collections.
- **Testing** uses a separate database; **Production** requires indexes, replica set, and connection string configuration.
