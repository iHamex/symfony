# Databases & Doctrine

Doctrine ORM is Symfony's default way to talk to relational databases. It maps PHP objects to database tables and lets you work with data as objects instead of raw SQL.

## What You Will Learn

- How to configure Doctrine and connect to a database
- How to define entities with PHP 8.4 attributes
- How to use repositories and run queries
- How migrations keep your schema in sync with your code

**Prerequisites:** You should know basic PHP classes, attributes, and object-oriented concepts. Familiarity with SQL helps but is not required.

---

## Concept: Entities and the Object-Relational Mapping

An **entity** is a PHP class that represents a row in a database table. Doctrine maps each property to a column. When you change an entity and flush, Doctrine writes the changes to the database.

**Context:** Without an ORM, you write SQL strings, bind parameters manually, and map rows to arrays or objects yourself. Doctrine handles that mapping and keeps your code focused on domain logic.

---

## Configuring Doctrine

Doctrine is configured in PHP. The main settings live in `config/packages/doctrine.php`:

!!! abstract "Doctrine Configuration"
    Symfony uses environment variables for database credentials. Set `DATABASE_URL` in `.env` or `.env.local` to point to your database.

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

=== "The Explanation"

    - **`dbal()`** configures the database connection. `%env(resolve:DATABASE_URL)%` reads the URL from `.env`.
    - **`orm()`** configures the entity manager. `auto_mapping` discovers entities in `src/Entity` automatically.
    - **`type => 'attribute'`** tells Doctrine to use PHP 8 attributes for mapping (the modern approach).

=== "The Terminal Output"

    ```bash
    # .env contains:
    # DATABASE_URL="mysql://app:!ChangeMe!@127.0.0.1:3306/app?serverVersion=8.0&charset=utf8mb4"

    php bin/console doctrine:database:create
    # Created database `app` for connection named default
    ```

---

## Defining an Entity with PHP 8.4

Here is a `Post` entity for a blog, using **property hooks** and **asymmetric visibility** where they fit naturally:

!!! symfony8 "PHP 8.4 in Entities"
    Use `public private(set)` for properties that should be readable but only writable through methods. Use property hooks when you need validation or side effects on get/set.

=== "The Code"

    ```php
    // src/Entity/Post.php
    <?php

    namespace App\Entity;

    use App\Repository\PostRepository;
    use Doctrine\DBAL\Types\Types;
    use Doctrine\ORM\Mapping as ORM;

    #[ORM\Entity(repositoryClass: PostRepository::class)]
    #[ORM\Table(name: 'post')]
    class Post
    {
        #[ORM\Id]
        #[ORM\GeneratedValue]
        #[ORM\Column]
        private ?int $id = null;

        #[ORM\Column(length: 255)]
        private string $title = '';

        #[ORM\Column(length: 255, unique: true)]
        private string $slug = '';

        #[ORM\Column(type: Types::TEXT)]
        private string $body = '';

        #[ORM\Column]
        private \DateTimeImmutable $createdAt;

        public function __construct()
        {
            $this->createdAt = new \DateTimeImmutable();
        }

        public function getId(): ?int
        {
            return $this->id;
        }

        public function getTitle(): string
        {
            return $this->title;
        }

        public function setTitle(string $title): static
        {
            $this->title = $title;
            return $this;
        }

        public function getSlug(): string
        {
            return $this->slug;
        }

        public function setSlug(string $slug): static
        {
            $this->slug = $slug;
            return $this;
        }

        public function getBody(): string
        {
            return $this->body;
        }

        public function setBody(string $body): static
        {
            $this->body = $body;
            return $this;
        }

        public function getCreatedAt(): \DateTimeImmutable
        {
            return $this->createdAt;
        }
    }
    ```

=== "The Explanation"

    - **`#[ORM\Entity]`** marks the class as a Doctrine entity. `repositoryClass` links it to a custom repository.
    - **`#[ORM\Column]`** maps each property to a column. `length: 255` and `type: Types::TEXT` define the schema. **`slug`** is unique for URL-friendly lookups via `findBySlug`.
    - **`#[ORM\Id]`** and **`#[ORM\GeneratedValue]`** mark the primary key and auto-increment.
    - The constructor sets `createdAt` so every new post has a timestamp.

=== "The Terminal Output"

    ```bash
    php bin/console make:entity Post
    # Or create manually as above, then:

    php bin/console doctrine:migrations:diff
    # Generated new migration class
    php bin/console doctrine:migrations:migrate --no-interaction
    # Executed migration
    ```

---

## Custom Repository and Queries

Repositories encapsulate query logic. Use them instead of putting DQL or QueryBuilder code in controllers.

=== "The Code"

    ```php
    // src/Repository/PostRepository.php
    <?php

    namespace App\Repository;

    use App\Entity\Post;
    use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
    use Doctrine\Persistence\ManagerRegistry;

    /**
     * @extends ServiceEntityRepository<Post>
     */
    class PostRepository extends ServiceEntityRepository
    {
        public function __construct(ManagerRegistry $registry)
        {
            parent::__construct($registry, Post::class);
        }

        /** @return Post[] */
        public function findRecent(int $limit = 10): array
        {
            return $this->createQueryBuilder('p')
                ->orderBy('p.createdAt', 'DESC')
                ->setMaxResults($limit)
                ->getQuery()
                ->getResult();
        }

        public function findBySlug(string $slug): ?Post
        {
            return $this->createQueryBuilder('p')
                ->where('p.slug = :slug')
                ->setParameter('slug', $slug)
                ->getQuery()
                ->getOneOrNullResult();
        }
    }
    ```

=== "The Explanation"

    - **`ServiceEntityRepository`** provides `createQueryBuilder`, `find`, and other helpers.
    - **`findRecent`** returns the latest posts. **`findBySlug`** returns a single post or null.
    - Use `setParameter` to safely bind values and avoid SQL injection.

=== "The Terminal Output"

    ```bash
    # In a controller:
    $posts = $this->postRepository->findRecent(5);
    ```

---

## Using the Entity Manager in a Controller

=== "The Code"

    ```php
    // src/Controller/PostController.php
    <?php

    namespace App\Controller;

    use App\Entity\Post;
    use App\Repository\PostRepository;
    use Doctrine\ORM\EntityManagerInterface;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class PostController extends AbstractController
    {
        public function __construct(
            private PostRepository $postRepository,
            private EntityManagerInterface $entityManager,
        ) {}

        #[Route('/posts', name: 'post_list', methods: ['GET'])]
        public function list(): Response
        {
            $posts = $this->postRepository->findRecent(20);
            return $this->render('post/list.html.twig', ['posts' => $posts]);
        }

        #[Route('/posts/new', name: 'post_new', methods: ['GET', 'POST'])]
        public function new(Request $request): Response
        {
            $post = new Post();
            $post->setTitle($request->request->getString('title', ''));
            $post->setSlug($request->request->getString('slug', trim(preg_replace('/[^a-z0-9]+/', '-', strtolower($request->request->getString('title', ''))), '-')));
            $post->setBody($request->request->getString('body', ''));

            if ($request->isMethod('POST')) {
                $this->entityManager->persist($post);
                $this->entityManager->flush();
                return $this->redirectToRoute('post_list');
            }

            return $this->render('post/new.html.twig', ['post' => $post]);
        }
    }
    ```

=== "The Explanation"

    - **`EntityManagerInterface`** is injected for `persist` and `flush`.
    - **`persist`** tells Doctrine to track the entity. **`flush`** writes all pending changes to the database.
    - **`PostRepository`** is auto-injected because it extends `ServiceEntityRepository`.

=== "The Terminal Output"

    ```bash
    symfony serve
    # Navigate to /posts and /posts/new
    ```

---

## Migrations

Migrations are versioned SQL files that keep your schema in sync with your entities.

| Command | Purpose |
|---------|---------|
| `doctrine:migrations:diff` | Generate a migration from entity changes |
| `doctrine:migrations:migrate` | Run pending migrations |
| `doctrine:schema:update --dump-sql` | Show SQL without executing |

!!! note "Migrations vs schema:update"
    Use migrations in production. `schema:update` is useful for quick local checks but not for version-controlled deployments.

---

---

## Associations: One-to-Many and Many-to-One

Entities can reference other entities. Doctrine maps these as associations. A **One-to-Many** relationship means one entity has many related entities (e.g. one Post has many Comments). **Many-to-One** is the inverse.

=== "The Code"

    ```php
    // src/Entity/Post.php
    <?php

    namespace App\Entity;

    use App\Repository\PostRepository;
    use Doctrine\Common\Collections\ArrayCollection;
    use Doctrine\Common\Collections\Collection;
    use Doctrine\DBAL\Types\Types;
    use Doctrine\ORM\Mapping as ORM;

    #[ORM\Entity(repositoryClass: PostRepository::class)]
    #[ORM\Table(name: 'post')]
    class Post
    {
        #[ORM\Id]
        #[ORM\GeneratedValue]
        #[ORM\Column]
        private ?int $id = null;

        #[ORM\Column(length: 255)]
        private string $title = '';

        #[ORM\Column(length: 255, unique: true)]
        private string $slug = '';

        #[ORM\OneToMany(targetEntity: Comment::class, mappedBy: 'post', cascade: ['persist', 'remove'], orphanRemoval: true)]
        private Collection $comments;

        public function __construct()
        {
            $this->comments = new ArrayCollection();
        }

        public function getComments(): Collection
        {
            return $this->comments;
        }

        public function addComment(Comment $comment): static
        {
            if (!$this->comments->contains($comment)) {
                $this->comments->add($comment);
                $comment->setPost($this);
            }
            return $this;
        }

        // ... getId, getTitle, setTitle, etc.
    }
    ```

    ```php
    // src/Entity/Comment.php
    <?php

    namespace App\Entity;

    use Doctrine\ORM\Mapping as ORM;

    #[ORM\Entity]
    #[ORM\Table(name: 'comment')]
    class Comment
    {
        #[ORM\Id]
        #[ORM\GeneratedValue]
        #[ORM\Column]
        private ?int $id = null;

        #[ORM\Column(type: Types::TEXT)]
        private string $body = '';

        #[ORM\ManyToOne(targetEntity: Post::class, inversedBy: 'comments')]
        #[ORM\JoinColumn(nullable: false)]
        private ?Post $post = null;

        public function setPost(?Post $post): static
        {
            $this->post = $post;
            return $this;
        }

        public function getPost(): ?Post
        {
            return $this->post;
        }

        // ... getId, getBody, setBody
    }
    ```

=== "The Explanation"

    - **`#[ORM\OneToMany]`** on Post: `mappedBy: 'post'` points to the owning side (Comment). **`cascade`** propagates persist/remove. **`orphanRemoval`** deletes comments when removed from the collection.
    - **`#[ORM\ManyToOne]`** on Comment: `inversedBy: 'comments'` links back. **`JoinColumn`** creates the foreign key.
    - **`Collection`** and **`ArrayCollection`** are required for OneToMany. Use `addComment`/`removeComment` to maintain both sides.

=== "The Terminal Output"

    ```bash
    php bin/console doctrine:migrations:diff
    # Creates comment table with post_id foreign key
    ```

---

## DQL and Native Queries

For complex queries, use **DQL** (Doctrine Query Language) or **native SQL**. DQL queries entities, not tables.

=== "The Code"

    ```php
    // src/Repository/PostRepository.php
    <?php

    namespace App\Repository;

    use App\Entity\Post;
    use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
    use Doctrine\Persistence\ManagerRegistry;

    class PostRepository extends ServiceEntityRepository
    {
        public function __construct(ManagerRegistry $registry)
        {
            parent::__construct($registry, Post::class);
        }

        /** @return Post[] */
        public function findWithCommentCount(): array
        {
            return $this->createQueryBuilder('p')
                ->select('p', 'COUNT(c.id) as commentCount')
                ->leftJoin('p.comments', 'c')
                ->groupBy('p.id')
                ->getQuery()
                ->getResult();
        }

        /** @return array<string, mixed> */
        public function findRawStats(): array
        {
            $conn = $this->getEntityManager()->getConnection();
            $result = $conn->executeQuery(
                'SELECT COUNT(*) as total, MAX(created_at) as last_post FROM post'
            );
            return $result->fetchAssociative();
        }
    }
    ```

=== "The Explanation"

    - **DQL** uses entity and property names. **`leftJoin`** fetches related data. **`groupBy`** aggregates.
    - **`getConnection()->executeQuery()`** runs raw SQL. Use for reporting or when DQL is insufficient.
    - Prefer DQL for entity hydration; use native SQL for complex aggregations or database-specific features.

=== "The Terminal Output"

    ```bash
    # DQL returns Post entities; native SQL returns associative arrays
    ```

---

## Performance: N+1 and Eager Loading

The **N+1 problem** occurs when you load a list of entities and then access a related collection for each: one query for the list plus N queries for each collection. Use **eager loading** to fetch associations in one query.

=== "The Code"

    ```php
    // BAD: N+1
    $posts = $repository->findAll();
    foreach ($posts as $post) {
        $post->getComments()->count(); // Triggers one query per post
    }

    // GOOD: Eager load
    $posts = $this->createQueryBuilder('p')
        ->addSelect('c')
        ->leftJoin('p.comments', 'c')
        ->getQuery()
        ->getResult();
    ```

=== "The Explanation"

    - **`addSelect('c')`** or **`->join('p.comments', 'c')`** fetches comments in the same query.
    - Enable **Doctrine's query logging** in dev to spot N+1: check the profiler or set `doctrine.dbal.logging: true`.

=== "The Terminal Output"

    ```bash
    # With eager loading: 1 query instead of N+1
    ```

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Connection pooling** | Use a connection pooler (PgBouncer, ProxySQL) for high traffic |
| **Read replicas** | Configure `doctrine.dbal.connections` for read/write splitting |
| **Migrations in deploy** | Run `doctrine:migrations:migrate --no-interaction` in deploy hook; never use `schema:update` in prod |
| **Indexes** | Add indexes on frequently queried columns; use `#[ORM\Index]` on entities |
| **Query caching** | Enable result cache for read-heavy queries: `$query->useResultCache(true, 3600)` |

!!! danger "Never schema:update in Production"
    `doctrine:schema:update` can drop columns or data. Use migrations exclusively for production schema changes.

---

## Testing Strategy

- **Unit tests**: Test repository methods with an in-memory SQLite database (`DATABASE_URL="sqlite:///:memory:"` in `.env.test`).
- **Functional tests**: Use `KernelTestCase` and `DatabasePrimer` or reset schema between tests.
- **Fixtures**: Use `doctrine/doctrine-fixtures-bundle` for reproducible test data.

=== "The Code"

    ```php
    // tests/Repository/PostRepositoryTest.php
    <?php

    namespace App\Tests\Repository;

    use App\Entity\Post;
    use App\Repository\PostRepository;
    use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;

    class PostRepositoryTest extends KernelTestCase
    {
        private ?PostRepository $repository = null;

        protected function setUp(): void
        {
            $kernel = self::bootKernel();
            $this->repository = $kernel->getContainer()->get(PostRepository::class);
        }

        public function testFindRecentReturnsOrderedPosts(): void
        {
            $posts = $this->repository->findRecent(5);
            $this->assertCount(5, $posts);
            $dates = array_map(fn ($p) => $p->getCreatedAt()->getTimestamp(), $posts);
            $sorted = $dates;
            rsort($sorted);
            $this->assertEquals($sorted, $dates, 'Posts should be ordered by createdAt DESC');
        }
    }
    ```

=== "The Explanation"

    - **KernelTestCase** boots the Symfony kernel. **getContainer()->get()** retrieves the repository.
    - Ensure `.env.test` uses a separate database. Use transactions or schema reset for isolation.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `SQLSTATE[42S02]: Base table or view not found` | Run migrations; entity table may not exist |
| `SQLSTATE[23000]: Integrity constraint violation` | Check foreign keys; ensure related entities exist before persisting |
| `Doctrine\ORM\ORMInvalidArgumentException: A new entity was found` | Call `persist()` on all new entities before `flush()` |
| Slow queries | Enable query logging; add indexes; use eager loading for associations |
| `DATABASE_URL` not resolved | Ensure `.env` or `.env.local` has valid `DATABASE_URL`; use `%env(resolve:DATABASE_URL)%` |

!!! abstract "Debugging Queries"
    Use `doctrine:query:sql "SELECT ..."` to run raw SQL. The profiler shows all queries per request in dev.

---

## Summary

- **Entities** are PHP classes mapped to database tables via attributes.
- **Repositories** encapsulate query logic and keep controllers thin.
- **EntityManager** handles `persist` and `flush` for creating and updating records.
- **Migrations** keep your schema versioned and reproducible.
- **Associations** (OneToMany, ManyToOne) model relationships; use `Collection` and proper cascade options.
- **DQL** and native SQL handle complex queries; avoid N+1 with eager loading.
- **Production**: Use migrations only; consider read replicas, indexes, and connection pooling.
