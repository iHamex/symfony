# MySQL CRUD with Doctrine

This chapter provides a complete, runnable CRUD (Create, Read, Update, Delete) application using Symfony 8, Doctrine ORM, and MySQL. You will build a product catalog from entity definition through migrations, indexing, and production deployment.

## Overview

MySQL is the most common relational database for Symfony applications. Doctrine ORM maps PHP entities to MySQL tables and provides a fluent API for queries. A full CRUD flow involves: defining entities, generating migrations, creating repositories, wiring controllers, and applying indexes for performance.

**Context:** Without an ORM, you write raw SQL for every operation, manage connection pooling yourself, and handle schema changes manually. Doctrine abstracts these concerns and keeps your code focused on domain logic.

## What You Will Learn

- How to define a Doctrine entity with PHP 8.4 attributes and property hooks
- How to generate and run migrations for MySQL
- How to implement Create, Read, Update, and Delete in a controller
- How to add indexes for frequently queried columns
- How to test and deploy a MySQL-backed CRUD application

**Prerequisites:** You should understand basic PHP classes, attributes, and object-oriented concepts. Familiarity with [Databases & Doctrine](databases-doctrine.md) and [Controllers](../getting-started/controllers.md) is helpful.

---

## Concept: Entity, Repository, and Controller Flow

An **entity** represents a row in a MySQL table. A **repository** encapsulates query logic. A **controller** receives HTTP requests, delegates to the repository and entity manager, and returns responses. The flow is: Request -> Controller -> Repository/EntityManager -> MySQL -> Response.

---

## Configuration: MySQL and Doctrine

=== "The Code"

    ```php
    // config/packages/doctrine.php
    <?php

    use Symfony\Config\DoctrineConfig;

    return static function (DoctrineConfig $doctrine): void {
        $doctrine->dbal()
            ->defaultConnection('default')
            ->connection('default', [
                'url' => '%env(resolve:DATABASE_URL)%',
                'driver' => 'pdo_mysql',
                'server_version' => '8.0',
                'charset' => 'utf8mb4',
            ]);

        $doctrine->orm()
            ->defaultEntityManager('default')
            ->entityManager('default', [
                'auto_mapping' => true,
                'naming_strategy' => 'doctrine.orm.naming_strategy.underscore_number_aware',
                'mappings' => [
                    'App' => [
                        'type' => 'attribute',
                        'dir' => '%kernel.project_dir%/src/Entity',
                        'prefix' => 'App\Entity',
                        'alias' => 'App',
                    ],
                ],
            ]);
    };
    ```

    ```bash
    # .env
    DATABASE_URL="mysql://app:!ChangeMe!@127.0.0.1:3306/app?serverVersion=8.0&charset=utf8mb4"
    ```

=== "The Explanation"

    - **`pdo_mysql`** is the Doctrine driver for MySQL. **`server_version`** helps Doctrine generate compatible SQL.
    - **`utf8mb4`** supports full Unicode including emoji. **`naming_strategy`** converts camelCase to snake_case for column names.
    - **`%env(resolve:DATABASE_URL)%** reads the connection URL from `.env` or `.env.local`.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:database:create
    # Created database `app` for connection named default
    ```

---

## Entity: Product with Indexes

!!! symfony8 "PHP 8.4 in Entities"
    Use `public private(set)` for properties that should be readable but only writable through controlled setters. Use property hooks when you need validation or side effects on get/set.

=== "The Code"

    ```php
    // src/Entity/Product.php
    <?php

    declare(strict_types=1);

    namespace App\Entity;

    use App\Repository\ProductRepository;
    use Doctrine\DBAL\Types\Types;
    use Doctrine\ORM\Mapping as ORM;

    #[ORM\Entity(repositoryClass: ProductRepository::class)]
    #[ORM\Table(name: 'product')]
    #[ORM\Index(name: 'idx_product_sku', columns: ['sku'])]
    #[ORM\Index(name: 'idx_product_created_at', columns: ['created_at'])]
    #[ORM\UniqueConstraint(name: 'uq_product_sku', columns: ['sku'])]
    class Product
    {
        #[ORM\Id]
        #[ORM\GeneratedValue]
        #[ORM\Column]
        private ?int $id = null;

        #[ORM\Column(length: 64, unique: true)]
        private string $sku = '';

        #[ORM\Column(length: 255)]
        private string $name = '';

        #[ORM\Column(type: Types::TEXT, nullable: true)]
        private ?string $description = null;

        #[ORM\Column(type: Types::DECIMAL, precision: 10, scale: 2)]
        private string $price = '0.00';

        #[ORM\Column]
        private \DateTimeImmutable $createdAt;

        #[ORM\Column]
        private \DateTimeImmutable $updatedAt;

        public function __construct()
        {
            $this->createdAt = new \DateTimeImmutable();
            $this->updatedAt = new \DateTimeImmutable();
        }

        public function getId(): ?int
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

        public function getPrice(): string
        {
            return $this->price;
        }

        public function setPrice(string $price): static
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

    - **`#[ORM\Index]`** creates indexes on `sku` and `created_at` for faster lookups and ordering.
    - **`#[ORM\UniqueConstraint]`** enforces uniqueness on `sku`. Alternatively, `unique: true` on the column achieves the same.
    - **`Types::DECIMAL`** stores prices without floating-point rounding errors. **`touch()`** updates `updatedAt` before flush.
    - **`declare(strict_types=1)`** enforces strict typing for PHP 8.4 compatibility.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:migrations:diff
    # Generated new migration class Version20250220000001.php
    ```

---

## Repository: Query Methods

=== "The Code"

    ```php
    // src/Repository/ProductRepository.php
    <?php

    declare(strict_types=1);

    namespace App\Repository;

    use App\Entity\Product;
    use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
    use Doctrine\Persistence\ManagerRegistry;

    /**
     * @extends ServiceEntityRepository<Product>
     */
    class ProductRepository extends ServiceEntityRepository
    {
        public function __construct(ManagerRegistry $registry)
        {
            parent::__construct($registry, Product::class);
        }

        /** @return Product[] */
        public function findAllOrderedByCreatedAt(int $limit = 50, int $offset = 0): array
        {
            return $this->createQueryBuilder('p')
                ->orderBy('p.createdAt', 'DESC')
                ->setMaxResults($limit)
                ->setFirstResult($offset)
                ->getQuery()
                ->getResult();
        }

        public function findBySku(string $sku): ?Product
        {
            return $this->findOneBy(['sku' => $sku], ['id' => 'ASC']);
        }

        public function countAll(): int
        {
            return (int) $this->createQueryBuilder('p')
                ->select('COUNT(p.id)')
                ->getQuery()
                ->getSingleScalarResult();
        }
    }
    ```

=== "The Explanation"

    - **`findAllOrderedByCreatedAt`** supports pagination via `setMaxResults` and `setFirstResult`.
    - **`findBySku`** uses the unique index for fast lookups. **`findOneBy`** is a built-in method.
    - **`countAll`** returns the total number of products for pagination metadata.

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

    use App\Entity\Product;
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

    - **`MoneyType`** with `divisor: 100` stores cents (e.g. 19.99 as 1999). The entity uses a string for precision.
    - **`Assert\NotBlank`** and **`Assert\Length`** validate input before persistence.
    - **`data_class => Product::class`** binds the form to the Product entity.

=== "The Terminal Output"

    ```bash
    # Controller creates form with new Product() or existing entity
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

    use App\Entity\Product;
    use App\Form\ProductType;
    use App\Repository\ProductRepository;
    use Doctrine\ORM\EntityManagerInterface;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/products')]
    final class ProductController extends AbstractController
    {
        public function __construct(
            private readonly ProductRepository $productRepository,
            private readonly EntityManagerInterface $entityManager,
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

        #[Route('/{id}', name: 'app_product_show', requirements: ['id' => '\d+'], methods: ['GET'])]
        public function show(int $id): Response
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
                $this->entityManager->persist($product);
                $this->entityManager->flush();
                $this->addFlash('success', 'Product created.');
                return $this->redirectToRoute('app_product_show', ['id' => $product->getId()]);
            }

            return $this->render('product/form.html.twig', ['form' => $form, 'product' => $product]);
        }

        #[Route('/{id}/edit', name: 'app_product_edit', requirements: ['id' => '\d+'], methods: ['GET', 'POST'])]
        public function edit(Request $request, int $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException('Product not found');
            }
            $form = $this->createForm(ProductType::class, $product);
            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                $product->touch();
                $this->entityManager->flush();
                $this->addFlash('success', 'Product updated.');
                return $this->redirectToRoute('app_product_show', ['id' => $product->getId()]);
            }

            return $this->render('product/form.html.twig', ['form' => $form, 'product' => $product]);
        }

        #[Route('/{id}', name: 'app_product_delete', requirements: ['id' => '\d+'], methods: ['POST'])]
        public function delete(Request $request, int $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException('Product not found');
            }
            $token = $request->request->getString('_token');
            if (!$this->isCsrfTokenValid('delete-product-' . $id, $token)) {
                throw $this->createAccessDeniedException('Invalid CSRF token');
            }
            $this->entityManager->remove($product);
            $this->entityManager->flush();
            $this->addFlash('success', 'Product deleted.');
            return $this->redirectToRoute('app_product_list');
        }
    }
    ```

=== "The Explanation"

    - **Create**: `new` instantiates a Product, binds the form, validates, checks SKU uniqueness, persists, and flushes.
    - **Read**: `list` paginates; `show` fetches by ID and returns 404 if not found.
    - **Update**: `edit` loads the product, binds the form, calls `touch()` to update `updatedAt`, and flushes.
    - **Delete**: `delete` validates CSRF token, removes the entity, and flushes. Use POST to avoid accidental deletion via GET.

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

## Migrations and Indexing Notes

=== "The Code"

    ```php
    // migrations/Version20250220000001.php (generated by doctrine:migrations:diff)
    <?php

    declare(strict_types=1);

    namespace DoctrineMigrations;

    use Doctrine\DBAL\Schema\Schema;
    use Doctrine\Migrations\AbstractMigration;

    final class Version20250220000001 extends AbstractMigration
    {
        public function getDescription(): string
        {
            return 'Create product table with indexes';
        }

        public function up(Schema $schema): void
        {
            $this->addSql('CREATE TABLE product (
                id INT AUTO_INCREMENT NOT NULL,
                sku VARCHAR(64) NOT NULL,
                name VARCHAR(255) NOT NULL,
                description LONGTEXT DEFAULT NULL,
                price NUMERIC(10, 2) NOT NULL,
                created_at DATETIME NOT NULL COMMENT \'(DC2Type:datetime_immutable)\',
                updated_at DATETIME NOT NULL COMMENT \'(DC2Type:datetime_immutable)\',
                UNIQUE INDEX uq_product_sku (sku),
                INDEX idx_product_sku (sku),
                INDEX idx_product_created_at (created_at),
                PRIMARY KEY(id)
            ) DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci ENGINE = InnoDB');
        }

        public function down(Schema $schema): void
        {
            $this->addSql('DROP TABLE product');
        }
    }
    ```

=== "The Explanation"

    - **`doctrine:migrations:diff`** generates migrations by comparing entities to the current schema.
    - **Indexes** on `sku` and `created_at` speed up lookups and `ORDER BY created_at DESC`.
    - **`utf8mb4_unicode_ci`** provides correct Unicode collation. **InnoDB** supports transactions and foreign keys.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:migrations:migrate --no-interaction
    # Executed Version20250220000001
    ```

---

## Testing and Production Concerns

### Testing Strategy

=== "The Code"

    ```php
    // config/packages/test/doctrine.php
    <?php

    use Symfony\Config\DoctrineConfig;

    return static function (DoctrineConfig $doctrine): void {
        $doctrine->dbal()
            ->connection('default', [
                'url' => 'mysql://root@127.0.0.1:3306/app_test?serverVersion=8.0&charset=utf8mb4',
            ]);
    };
    ```

    ```php
    // tests/Controller/ProductControllerTest.php
    <?php

    declare(strict_types=1);

    namespace App\Tests\Controller;

    use App\Entity\Product;
    use App\Repository\ProductRepository;
    use Doctrine\ORM\EntityManagerInterface;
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
            $client->request('GET', '/products/99999');
            $this->assertResponseStatusCodeSame(404);
        }
    }
    ```

=== "The Explanation"

    - Use a separate database (`app_test`) for tests. Run migrations before tests or use `DatabasePrimer`.
    - **WebTestCase** boots the kernel and simulates HTTP requests. **submitForm** submits the form by button name.
    - **assertResponseRedirects** and **followRedirect** verify the create flow.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:database:create --env=test
    php bin/console doctrine:migrations:migrate --no-interaction --env=test
    php bin/phpunit tests/Controller/ProductControllerTest.php
    # OK (3 tests, 5 assertions)
    ```

---

### Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Migrations** | Run `doctrine:migrations:migrate --no-interaction` in deploy; never use `schema:update` in prod |
| **Indexes** | Add indexes on columns used in `WHERE`, `ORDER BY`, and `JOIN`. Monitor slow query log |
| **Connection pooling** | Use ProxySQL or PgBouncer for MySQL when scaling; configure `doctrine.dbal` connections |
| **Read replicas** | Configure separate read/write connections for high-traffic apps |
| **Backups** | Schedule regular MySQL backups; test restore procedures |
| **Charset** | Always use `utf8mb4` for full Unicode support |

!!! danger "Never schema:update in Production"
    `doctrine:schema:update` can drop columns or data. Use migrations exclusively for production schema changes.

---

## Summary

- **Entity** with `#[ORM\Entity]`, `#[ORM\Index]`, and `#[ORM\UniqueConstraint]` defines the MySQL schema.
- **Repository** encapsulates query logic; use `createQueryBuilder` for pagination and ordering.
- **Controller** implements Create (persist + flush), Read (find/list), Update (touch + flush), Delete (remove + flush).
- **Migrations** keep schema versioned; run `doctrine:migrations:diff` and `doctrine:migrations:migrate`.
- **Indexes** on `sku` and `created_at` improve query performance.
- **Testing** uses a separate test database; **Production** uses migrations only and connection pooling when needed.
