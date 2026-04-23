# Tests

Symfony applications are tested with PHPUnit. The FrameworkBundle provides base test classes, a test kernel, and helpers for HTTP, database, and service testing.

## What You Will Learn

- How to set up and run PHPUnit tests in Symfony
- How to write unit tests for services
- How to write functional tests for controllers and HTTP responses
- How to use the test client and database fixtures

**Prerequisites:** You should understand PHPUnit basics (assertions, test methods). Familiarity with controllers and services is helpful.

---

## Concept: Unit vs Functional Tests

**Unit tests** isolate a single class or method and mock dependencies. **Functional tests** boot the full Symfony kernel, make HTTP requests, and assert on responses. Both use PHPUnit.

**Context:** Unit tests are fast and pinpoint logic bugs. Functional tests verify that routes, controllers, and integrations work end-to-end.

---

## PHPUnit Configuration

Symfony's default `phpunit.xml.dist` configures the test environment:

=== "The Code"

    ```xml
    <!-- phpunit.xml.dist -->
    <?xml version="1.0" encoding="UTF-8"?>
    <phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
             bootstrap="tests/bootstrap.php"
             colors="true"
    >
        <source>
            <include>
                <directory suffix=".php">src</directory>
            </include>
            <exclude>
                <directory>src/Kernel.php</directory>
            </exclude>
            <coverage>
                <report>
                    <html outputDirectory="var/coverage/html"/>
                </report>
            </coverage>
        </source>
        <testsuites>
            <testsuite name="Project Test Suite">
                <directory>tests</directory>
            </testsuite>
        </testsuites>
    </phpunit>
    ```

    ```php
    // tests/bootstrap.php
    <?php

    use Symfony\Component\Dotenv\Dotenv;

    require dirname(__DIR__) . '/vendor/autoload.php';

    if (file_exists(dirname(__DIR__) . '/config/bootstrap.php')) {
        require dirname(__DIR__) . '/config/bootstrap.php';
    } elseif (method_exists(Dotenv::class, 'bootEnv')) {
        (new Dotenv())->bootEnv(dirname(__DIR__) . '/.env');
    }

    if ($_SERVER['APP_DEBUG'] ?? false) {
        umask(0000);
    }
    ```

=== "The Explanation"

    - **`bootstrap`** loads the autoloader and environment. Symfony's `config/bootstrap.php` sets up the test environment.
    - **`testsuites`** points to the `tests` directory. All `*Test.php` files are discovered.
    - **`source`** and **`coverage`** enable code coverage when run with `--coverage-html`.

=== "The Terminal Output"

    ```bash
    php bin/phpunit
    # PHPUnit 10.x by Sebastian Bergmann
    # ... OK (5 tests, 12 assertions)
    ```

---

## Unit Test for a Service

=== "The Code"

    ```php
    // src/Service/PriceCalculator.php
    <?php

    namespace App\Service;

    class PriceCalculator
    {
        public function __construct(
            private float $taxRate = 0.19,
        ) {}

        public function withTax(float $netPrice): float
        {
            return round($netPrice * (1 + $this->taxRate), 2);
        }

        public function netFromGross(float $grossPrice): float
        {
            return round($grossPrice / (1 + $this->taxRate), 2);
        }
    }
    ```

    ```php
    // tests/Service/PriceCalculatorTest.php
    <?php

    namespace App\Tests\Service;

    use App\Service\PriceCalculator;
    use PHPUnit\Framework\TestCase;

    class PriceCalculatorTest extends TestCase
    {
        public function testWithTaxCalculatesCorrectly(): void
        {
            $calculator = new PriceCalculator(taxRate: 0.19);
            $this->assertSame(119.0, $calculator->withTax(100.0));
        }

        public function testNetFromGrossCalculatesCorrectly(): void
        {
            $calculator = new PriceCalculator(taxRate: 0.19);
            $this->assertSame(100.0, $calculator->netFromGross(119.0));
        }

        public function testWithTaxRoundsToTwoDecimals(): void
        {
            $calculator = new PriceCalculator(taxRate: 0.19);
            $this->assertSame(11.91, $calculator->withTax(10.01));
        }
    }
    ```

=== "The Explanation"

    - **`TestCase`** is PHPUnit's base class. No Symfony kernel is booted.
    - **`assertSame`** checks value and type. Use `assertEquals` when comparing floats with a delta.
    - The service is instantiated directly with constructor arguments. No container needed.

=== "The Terminal Output"

    ```bash
    php bin/phpunit tests/Service/PriceCalculatorTest.php
    # OK (3 tests, 3 assertions)
    ```

---

## Functional Test for a Controller

Functional tests use `KernelTestCase` and the HTTP client to simulate requests:

=== "The Code"

    ```php
    // src/Controller/HomeController.php
    <?php

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class HomeController extends AbstractController
    {
        #[Route('/', name: 'home', methods: ['GET'])]
        public function index(): Response
        {
            return $this->render('home/index.html.twig', [
                'message' => 'Hello Symfony 8',
            ]);
        }
    }
    ```

    ```php
    // tests/Controller/HomeControllerTest.php
    <?php

    namespace App\Tests\Controller;

    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
    use Symfony\Component\HttpFoundation\Response;

    class HomeControllerTest extends WebTestCase
    {
        public function testHomePageReturns200(): void
        {
            $client = static::createClient();
            $client->request('GET', '/');

            $this->assertResponseIsSuccessful();
            $this->assertSelectorTextContains('h1', 'Hello Symfony 8');
        }

        public function testHomePageContainsMessage(): void
        {
            $client = static::createClient();
            $crawler = $client->request('GET', '/');

            $this->assertResponseStatusCodeSame(Response::HTTP_OK);
            $this->assertCount(1, $crawler->filter('h1'));
        }
    }
    ```

=== "The Explanation"

    - **`WebTestCase`** extends `KernelTestCase` and provides `createClient()` for an HTTP client.
    - **`$client->request('GET', '/')`** performs a request. The response is stored for assertions.
    - **`assertResponseIsSuccessful`** checks for 2xx status. **`assertSelectorTextContains`** uses a CSS selector and checks text.
    - **`$crawler`** is a DomCrawler instance for DOM-based assertions.

=== "The Terminal Output"

    ```bash
    php bin/phpunit tests/Controller/HomeControllerTest.php
    # OK (2 tests, 4 assertions)
    ```

---

## Testing with a Database

For tests that need the database, use `KernelTestCase` and the doctrine schema or fixtures:

!!! note "Test Database"
    Configure a separate `DATABASE_URL` for tests in `.env.test` or `.env.test.local` to avoid touching production data.

=== "The Code"

    ```php
    // tests/Controller/PostControllerTest.php
    <?php

    namespace App\Tests\Controller;

    use App\Entity\Post;
    use Doctrine\ORM\EntityManagerInterface;
    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    class PostControllerTest extends WebTestCase
    {
        public function testPostListShowsPosts(): void
        {
            $client = static::createClient();
            $entityManager = static::getContainer()->get(EntityManagerInterface::class);

            $post = new Post();
            $post->setTitle('Test Post');
            $post->setBody('Test body content');
            $entityManager->persist($post);
            $entityManager->flush();

            $client->request('GET', '/posts');

            $this->assertResponseIsSuccessful();
            $this->assertSelectorTextContains('body', 'Test Post');
        }
    }
    ```

=== "The Explanation"

    - **`static::getContainer()`** returns the service container from the booted kernel.
    - Create entities, persist, and flush to set up test data. Each test should ideally use a fresh database or transactions to avoid side effects.

=== "The Terminal Output"

    ```bash
    # Ensure .env.test has DATABASE_URL for a test database
    php bin/phpunit tests/Controller/PostControllerTest.php
    ```

---

## Testing Strategy

| Layer | Tool | Purpose |
|-------|------|---------|
| **Unit** | PHPUnit `TestCase` | Isolate logic; mock dependencies |
| **Integration** | `KernelTestCase` | Test services with real container |
| **Functional** | `WebTestCase` | Full HTTP request/response cycle |
| **Database** | Doctrine + fixtures or transactions | Isolated, reproducible data |

!!! note "Test Pyramid"
    Prefer many unit tests, fewer integration tests, and a focused set of functional tests for critical paths.

---

## Mocking Services

When testing a service that depends on others, mock the dependencies to isolate behavior.

=== "The Code"

    ```php
    // tests/Service/OrderServiceTest.php
    <?php

    namespace App\Tests\Service;

    use App\Repository\OrderRepository;
    use App\Service\OrderService;
    use PHPUnit\Framework\TestCase;

    class OrderServiceTest extends TestCase
    {
        public function testCalculateTotalSumsOrderAmounts(): void
        {
            $order1 = $this->createMock(\App\Entity\Order::class);
            $order1->method('getTotal')->willReturn(100.0);

            $order2 = $this->createMock(\App\Entity\Order::class);
            $order2->method('getTotal')->willReturn(50.0);

            $repository = $this->createMock(OrderRepository::class);
            $repository->method('findSinceDays')->willReturn([$order1, $order2]);

            $service = new OrderService($repository);
            $total = $service->calculateTotalSinceDays(7);

            $this->assertSame(150.0, $total);
        }
    }
    ```

=== "The Explanation"

    - **`createMock`** creates a test double. **`method()->willReturn()`** defines behavior.
    - Mock only what the test needs. Avoid over-mocking; prefer real objects when fast enough.
    - Use **`createStub`** when you only need return values and do not care about call verification.

---

## Database Reset and Fixtures

For tests that modify the database, reset state between tests. Use transactions or schema reset.

=== "The Code"

    ```php
    // tests/Controller/PostControllerTest.php
    <?php

    namespace App\Tests\Controller;

    use Doctrine\ORM\EntityManagerInterface;
    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
    use Symfony\Component\BrowserKit\AbstractBrowser;

    class PostControllerTest extends WebTestCase
    {
        private ?EntityManagerInterface $entityManager = null;
        private ?AbstractBrowser $client = null;

        protected function setUp(): void
        {
            $this->client = static::createClient();
            $this->entityManager = static::getContainer()->get(EntityManagerInterface::class);
            $this->entityManager->beginTransaction();
        }

        protected function tearDown(): void
        {
            if ($this->entityManager->getConnection()->isTransactionActive()) {
                $this->entityManager->rollBack();
            }
            parent::tearDown();
        }

        public function testCreatePost(): void
        {
            $this->client->request('GET', '/posts/new');
            $this->client->submitForm('Save', [
                'post[title]' => 'Test Post',
                'post[body]' => 'Test body content',
            ]);

            $this->assertResponseRedirects();
            $this->entityManager->clear();
        }
    }
    ```

=== "The Explanation"

    - **`beginTransaction`** in setUp; **`rollBack`** in tearDown. Each test sees a clean database.
    - Alternatively, use `doctrine:database:create --env=test` and `doctrine:schema:create` or fixtures before the suite.
    - **`doctrine/doctrine-fixtures-bundle`** provides `LoadFixtureData` for reproducible data.

---

## HTTP Client Mocking

When your code calls external APIs, mock the HTTP client to avoid real network requests.

=== "The Code"

    ```php
    // tests/Service/WeatherServiceTest.php
    <?php

    namespace App\Tests\Service;

    use App\Service\WeatherService;
    use PHPUnit\Framework\TestCase;
    use Symfony\Component\HttpClient\MockHttpClient;
    use Symfony\Component\HttpClient\Response\MockResponse;

    class WeatherServiceTest extends TestCase
    {
        public function testGetTemperatureReturnsCachedValue(): void
        {
            $mockResponse = new MockResponse(
                json_encode(['temperature' => 22.5]),
                ['response_headers' => ['content-type' => 'application/json']]
            );
            $httpClient = new MockHttpClient($mockResponse);

            $cache = new \Symfony\Component\Cache\Adapter\ArrayAdapter();
            $service = new WeatherService($cache, $httpClient);

            $temp1 = $service->getTemperature('Paris');
            $temp2 = $service->getTemperature('Paris');

            $this->assertSame(22.5, $temp1);
            $this->assertSame(22.5, $temp2);
        }
    }
    ```

=== "The Explanation"

    - **`MockHttpClient`** and **`MockResponse`** simulate HTTP. No real requests are made.
    - Configure the service container in `config/packages/test/framework.php` to use a mock factory if needed.
    - Use **`JsonMockResponse`** for JSON payloads: `new JsonMockResponse(['temperature' => 22.5])`.

---

## Performance and Parallel Execution

- Run tests in parallel with `php bin/phpunit --parallel` (PHPUnit 10+) or `paratest` for faster feedback.
- Use in-memory SQLite for unit/integration tests: `DATABASE_URL="sqlite:///:memory:"` in `.env.test`.
- Exclude slow tests with `@group` and run them separately: `php bin/phpunit --exclude-group slow`.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Kernel not found` | Ensure `tests/bootstrap.php` loads the kernel; check `phpunit.xml.dist` bootstrap path |
| `Service not found` | Service may be private; use `public: true` in test config or `getContainer()->get()` |
| Database state leaks between tests | Use transactions (begin/rollBack) or reset schema; ensure `.env.test` uses a separate DB |
| `createClient()` fails | Check `APP_ENV=test` and `APP_DEBUG`; ensure no fatal errors in kernel boot |
| Slow functional tests | Reduce database setup; use in-memory SQLite; mock external services |

!!! abstract "Debugging Tests"
    Run a single test with `php bin/phpunit --filter testMethodName path/to/Test.php`. Use `--debug` for verbose output.

---

## Summary

- **Unit tests** extend `TestCase` and test classes in isolation.
- **Functional tests** extend `WebTestCase`, use `createClient()`, and assert on HTTP responses.
- Use **`assertResponseIsSuccessful`**, **`assertSelectorTextContains`**, and **`assertResponseStatusCodeSame`** for HTTP assertions.
- Use **`getContainer()`** to access services when you need the database or other dependencies.
- **Mock** dependencies with `createMock`; use **transactions** or fixtures for database isolation.
- **MockHttpClient** avoids real HTTP requests in tests.
