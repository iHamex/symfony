# Oracle CRUD with Doctrine

This chapter provides a complete, runnable CRUD application using Symfony 8, Doctrine, and Oracle Database. Oracle has distinct schema, sequence, and identifier conventions that differ from MySQL. You will learn how to configure Doctrine for Oracle, handle sequences, and work around common caveats.

## Overview

Oracle Database uses a different SQL dialect, identifier casing (uppercase by default), and sequences instead of auto-increment. Doctrine supports Oracle via the `oci8` or `pdo_oci` driver. Schema names, sequence names, and quoted identifiers require careful configuration.

**Context:** Migrating from MySQL to Oracle or building Oracle-first applications requires understanding sequences, schema prefixes, and Oracle-specific SQL limitations. Doctrine abstracts most differences but some configuration is essential.

## What You Will Learn

- How to configure Doctrine for Oracle (OCI8/PDO_OCI)
- How to define entities with Oracle-compatible sequences
- How to handle schema and user/schema separation
- How to implement CRUD with Oracle-specific considerations
- How to work around Oracle caveats (identifier length, reserved words, CLOB handling)

**Prerequisites:** You should understand [Databases & Doctrine](databases-doctrine.md) and basic Oracle concepts (users, schemas, sequences). PHP must have the OCI8 or PDO_OCI extension installed.

---

## Concept: Oracle Schemas and Sequences

In Oracle, a **schema** is tied to a user. Tables live in a schema (e.g. `MYAPP.PRODUCT`). **Sequences** generate unique IDs; Oracle does not have auto-increment. Doctrine maps `#[ORM\GeneratedValue(strategy: 'SEQUENCE')]` to an Oracle sequence.

---

## Configuration: Oracle and Doctrine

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
                'driver' => 'oci8',
                'server_version' => '19',
                'charset' => 'AL32UTF8',
                'defaultTableOptions' => [
                    'tablespace' => null,
                ],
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
    # Format: oci8://user:password@host:port/service_name
    # Or: oci8://user:password@//host:port/sid
    DATABASE_URL="oci8://myapp:secret@localhost:1521/XEPDB1"
    ```

=== "The Explanation"

    - **`oci8`** uses the PHP OCI8 extension. Use **`pdo_oci`** if you have PDO_OCI instead.
    - **`server_version`** helps Doctrine generate compatible SQL (e.g. 19 for Oracle 19c).
    - **`AL32UTF8`** is Oracle's Unicode charset. **`XEPDB1`** is the pluggable database name in Oracle XE.
    - Oracle connection URLs use `//host:port/service` for service names.

=== "The Terminal Output"

    ```bash
    # Verify OCI8 extension
    php -m | grep oci8
    # oci8
    ```

---

## Entity: Product with Oracle Sequence

!!! symfony8 "Oracle Sequence Strategy"
    Oracle does not support `AUTO` or `IDENTITY`. Use `strategy: 'SEQUENCE'` and specify the sequence name. Doctrine creates the sequence if it does not exist (when using schema tool).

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
    #[ORM\SequenceGenerator(sequenceName: 'product_id_seq', allocationSize: 1, initialValue: 1)]
    class Product
    {
        #[ORM\Id]
        #[ORM\GeneratedValue(strategy: 'SEQUENCE')]
        #[ORM\Column]
        private ?int $id = null;

        #[ORM\Column(length: 64)]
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

    - **`#[ORM\SequenceGenerator]`** defines the sequence name. Oracle creates `PRODUCT_ID_SEQ` (uppercase) by default.
    - **`strategy: 'SEQUENCE'`** tells Doctrine to use `NEXTVAL` for ID generation instead of auto-increment.
    - **`allocationSize: 1`** fetches one ID at a time. Increase for batch inserts if needed.
    - **`Types::TEXT`** maps to `CLOB` in Oracle. For very large text, ensure proper CLOB handling in long-running transactions.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:schema:create
    # Creates PRODUCT table and PRODUCT_ID_SEQ sequence
    ```

---

## Schema and Sequence Considerations

| Topic | Oracle Behavior | Doctrine Handling |
|-------|-----------------|-------------------|
| **Identifiers** | Uppercase by default | Naming strategy converts to uppercase |
| **Sequence** | Must exist before insert | Doctrine creates via schema tool; migrations must include sequence |
| **Schema prefix** | Tables in user schema | Use `#[ORM\Table(schema: 'OTHER_SCHEMA')]` if needed |
| **Identifier length** | 30 chars (pre-12c) | Keep table/column names under 30 chars |
| **CLOB** | Large object type | `Types::TEXT` maps to CLOB; avoid long CLOBs in same transaction as many rows |

!!! note "Oracle Identifier Length"
    Oracle 11g and earlier limit identifiers to 30 characters. Oracle 12c+ allows 128. Use short names if targeting older versions.

---

## Migration: Oracle-Specific SQL

=== "The Code"

    ```php
    // migrations/Version20250220000002.php
    <?php

    declare(strict_types=1);

    namespace DoctrineMigrations;

    use Doctrine\DBAL\Schema\Schema;
    use Doctrine\Migrations\AbstractMigration;

    final class Version20250220000002 extends AbstractMigration
    {
        public function getDescription(): string
        {
            return 'Create product table and sequence for Oracle';
        }

        public function up(Schema $schema): void
        {
            $this->addSql('CREATE SEQUENCE product_id_seq START WITH 1 INCREMENT BY 1');
            $this->addSql('CREATE TABLE product (
                id NUMBER(10) NOT NULL,
                sku VARCHAR2(64) NOT NULL,
                name VARCHAR2(255) NOT NULL,
                description CLOB DEFAULT NULL,
                price NUMBER(10, 2) NOT NULL,
                created_at TIMESTAMP(0) NOT NULL,
                updated_at TIMESTAMP(0) NOT NULL,
                PRIMARY KEY(id)
            )');
            $this->addSql('CREATE UNIQUE INDEX uq_product_sku ON product (sku)');
            $this->addSql('CREATE INDEX idx_product_created_at ON product (created_at)');
        }

        public function down(Schema $schema): void
        {
            $this->addSql('DROP TABLE product');
            $this->addSql('DROP SEQUENCE product_id_seq');
        }
    }
    ```

=== "The Explanation"

    - **`CREATE SEQUENCE`** must run before the table. Doctrine's `diff` may not always generate Oracle-specific DDL; hand-craft migrations when needed.
    - **`NUMBER(10)`** for ID; **`VARCHAR2`** for strings; **`CLOB`** for long text; **`TIMESTAMP(0)`** for datetime.
    - **`DROP TABLE`** before **`DROP SEQUENCE`** in `down` to avoid dependency errors.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:migrations:migrate --no-interaction
    # Executed Version20250220000002
    ```

---

## Repository and Controller: Same as MySQL

The repository and controller logic are identical to the MySQL CRUD example. Inject `ProductRepository` and `EntityManagerInterface`; use `persist`, `flush`, `remove`. The only difference is the database backend.

=== "The Code"

    ```php
    // src/Repository/ProductRepository.php - same structure as MySQL
    // src/Controller/ProductController.php - same structure as MySQL
    ```

=== "The Explanation"

    - Doctrine ORM abstracts the database. **Create, Read, Update, Delete** work the same; only configuration and migrations differ.
    - Ensure the Oracle user has `CREATE SEQUENCE`, `CREATE TABLE`, and appropriate privileges.

=== "The Terminal Output"

    ```bash
    symfony serve
    # CRUD operations work identically; Oracle handles sequences internally
    ```

---

## DBAL-Only CRUD (Without ORM)

When you cannot use the ORM (e.g. legacy schema, stored procedures, or performance-critical bulk operations), use **Doctrine DBAL** directly:

=== "The Code"

    ```php
    // src/Service/ProductDbService.php
    <?php

    declare(strict_types=1);

    namespace App\Service;

    use Doctrine\DBAL\Connection;
    use Doctrine\DBAL\Result;

    final class ProductDbService
    {
        public function __construct(
            private readonly Connection $connection,
        ) {}

        public function create(string $sku, string $name, ?string $description, string $price): int
        {
            $id = (int) $this->connection->fetchOne(
                'SELECT product_id_seq.NEXTVAL FROM DUAL'
            );
            $this->connection->insert('product', [
                'id' => $id,
                'sku' => $sku,
                'name' => $name,
                'description' => $description,
                'price' => $price,
                'created_at' => (new \DateTimeImmutable())->format('Y-m-d H:i:s'),
                'updated_at' => (new \DateTimeImmutable())->format('Y-m-d H:i:s'),
            ]);
            return $id;
        }

        /** @return array<string, mixed> */
        public function find(int $id): ?array
        {
            $row = $this->connection->fetchAssociative(
                'SELECT * FROM product WHERE id = :id',
                ['id' => $id]
            );
            return $row ?: null;
        }

        public function update(int $id, array $data): void
        {
            $data['updated_at'] = (new \DateTimeImmutable())->format('Y-m-d H:i:s');
            $this->connection->update('product', $data, ['id' => $id]);
        }

        public function delete(int $id): void
        {
            $this->connection->delete('product', ['id' => $id]);
        }
    }
    ```

=== "The Explanation"

    - **`NEXTVAL`** fetches the next sequence value. **`FROM DUAL`** is Oracle's dummy table for scalar queries.
    - **`Connection::insert`**, **`update`**, **`delete`** use parameter binding to prevent SQL injection.
    - **DBAL** does not track entities; you manage IDs and timestamps manually.

=== "The Terminal Output"

    ```bash
    # In a controller:
    $id = $this->productDbService->create('SKU-001', 'Widget', null, '29.99');
    $product = $this->productDbService->find($id);
    ```

---

## Oracle Caveats and Troubleshooting

| Caveat | Solution |
|--------|----------|
| **OCI8 not installed** | Install `php-oci8` or use `pdo_oci`; Oracle Instant Client required |
| **ORA-00904: invalid identifier** | Check identifier casing; Oracle uppercases unquoted identifiers |
| **ORA-02289: sequence does not exist** | Create sequence in migration before first insert |
| **ORA-00001: unique constraint violated** | Check unique constraints; ensure sequence is not reused incorrectly |
| **CLOB in same transaction** | Avoid mixing many CLOB writes with other DML; commit periodically for large batches |
| **Reserved words** | Avoid Oracle reserved words (e.g. `ORDER`, `LEVEL`) as column names; quote if necessary |
| **Schema/user mismatch** | Ensure `DATABASE_URL` user has access to the schema where tables are created |

!!! danger "Reserved Words"
    Oracle reserves words like `ORDER`, `LEVEL`, `GROUP`, `USER`. Use different column names or quote them in migrations.

---

## Testing and Production Concerns

### Testing Strategy

Use a separate Oracle schema or database for tests. If Oracle is unavailable in CI, consider:

- **Docker** with Oracle XE image for integration tests
- **SQLite** for unit tests that do not depend on Oracle-specific features
- **Mock** the Connection or Repository in unit tests

=== "The Code"

    ```php
    // config/packages/test/doctrine.php
    <?php

    use Symfony\Config\DoctrineConfig;

    return static function (DoctrineConfig $doctrine): void {
        $doctrine->dbal()
            ->connection('default', [
                'url' => '%env(resolve:DATABASE_URL)%',
                'driver' => 'oci8',
                'server_version' => '19',
            ]);
    };
    ```

    ```bash
    # .env.test
    DATABASE_URL="oci8://testuser:testpass@localhost:1521/XEPDB1"
    ```

=== "The Explanation"

    - Use a dedicated test user/schema to avoid polluting development data.
    - Run migrations in test environment before tests.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:migrations:migrate --no-interaction --env=test
    php bin/phpunit
    ```

---

### Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Connection string** | Use TNS or EZConnect; avoid hardcoding host/port in code |
| **Connection pooling** | Oracle supports connection pooling; configure in `DATABASE_URL` or use Oracle Connection Manager |
| **Migrations** | Run migrations in deploy; ensure sequence creation order is correct |
| **Schema** | Use a dedicated application user; grant only required privileges |
| **Backups** | Oracle RMAN or logical backups; test restore procedures |
| **Performance** | Use bind variables (Doctrine does this); avoid dynamic SQL concatenation |

!!! abstract "Oracle and Symfony"
    For most applications, Doctrine ORM with Oracle works well. Use DBAL directly only when ORM is not suitable (e.g. bulk loads, legacy schema).

---

## Summary

- **Configuration**: Use `oci8` or `pdo_oci` driver; set `server_version` and `AL32UTF8` charset.
- **Entity**: Use `strategy: 'SEQUENCE'` and `#[ORM\SequenceGenerator]` for ID generation.
- **Migrations**: Create sequence before table; use `NUMBER`, `VARCHAR2`, `CLOB`, `TIMESTAMP` types.
- **DBAL**: Use `Connection` and `NEXTVAL` for raw CRUD when ORM is not appropriate.
- **Caveats**: Identifier length, reserved words, CLOB handling, schema/user privileges.
- **Production**: Connection pooling, migrations, dedicated schema, backups.
