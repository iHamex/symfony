# Observability

Observability is the ability to understand a system's internal state from its external outputs. For Symfony 8 applications, this means structured logging, metrics, distributed tracing, and health checks that let you debug issues and monitor production without direct access to the server.

## What You Will Learn

- How to implement structured logging for production log aggregation
- How to expose metrics for Prometheus or similar systems
- How to add health checks for liveness and readiness probes
- How to integrate distributed tracing with OpenTelemetry

## Prerequisites

You should understand Symfony's service container, Monolog, and HTTP responses. Familiarity with log aggregation (ELK, Datadog) or metrics (Prometheus) is helpful but not required.

---

## Concept: The Three Pillars of Observability

Observability rests on three pillars:

1. **Logs**: Discrete events with context. Use structured JSON for aggregation.
2. **Metrics**: Numeric measurements over time (request count, latency, error rate).
3. **Traces**: Request flow across services. Essential for distributed systems.

**Context:** Without observability, production incidents are opaque. You cannot correlate a spike in errors with a deployment, nor trace a slow request across multiple services. Structured logs, metrics, and traces enable fast diagnosis and proactive alerting.

---

## Structured Logging for Production

Use JSON-formatted logs with consistent context keys so log aggregators can index and query them.

=== "The Code"

    ```php
    // config/packages/prod/monolog.php
    <?php

    use Monolog\Processor\PsrLogMessageProcessor;
    use Symfony\Config\MonologConfig;

    return static function (MonologConfig $monolog): void {
        $monolog->handler('main')
            ->type('fingers_crossed')
            ->actionLevel('error')
            ->handler('nested')
            ->channels()->elements(['!event']);

        $monolog->handler('nested')
            ->type('stream')
            ->path('%kernel.logs_dir%/%kernel.environment%.log')
            ->level('warning')
            ->formatter('monolog.formatter.json_console');

        $monolog->handler('stdout')
            ->type('stream')
            ->path('php://stdout')
            ->level('warning')
            ->formatter('monolog.formatter.json_console')
            ->channels()->elements(['!event']);
    };
    ```

    ```php
    // config/services.php (or services.yaml)
    <?php

    use Symfony\Component\DependencyInjection\Loader\Configurator\ContainerConfigurator;

    return static function (ContainerConfigurator $configurator): void {
        $services = $configurator->services();

        $services->set('monolog.formatter.json_console', \Monolog\Formatter\JsonFormatter::class)
            ->call('includeStacktraces', [true]);
    };
    ```

    ```php
    // src/Controller/OrderController.php (example usage)
    <?php

    namespace App\Controller;

    use Psr\Log\LoggerInterface;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/api/orders')]
    class OrderController extends AbstractController
    {
        public function __construct(
            private LoggerInterface $logger,
        ) {}

        #[Route('', name: 'api_orders_create', methods: ['POST'])]
        public function create(Request $request): Response
        {
            $data = json_decode($request->getContent(), true) ?? [];
            $this->logger->info('Order created', [
                'event' => 'order.created',
                'user_id' => $this->getUser()?->getUserIdentifier(),
                'total' => $data['total'] ?? null,
            ]);

            return new JsonResponse(['id' => 1, 'status' => 'created'], 201);
        }
    }
    ```

=== "The Explanation"

    - **JsonFormatter** outputs one JSON object per line. Log aggregators (ELK, Datadog, Loki) parse this natively.
    - **fingers_crossed** buffers logs until an error; then flushes. Reduces volume while preserving context around failures.
    - **stdout** handler is useful for containerized deployments where logs are captured by the orchestrator.
    - **Context keys** (`event`, `user_id`, `total`) enable filtering and dashboards. Avoid logging PII or secrets.

=== "The Terminal Output"

    ```bash
    # Example JSON log line
    {"message":"Order created","context":{"event":"order.created","user_id":"alice","total":99.99},"level":200,"level_name":"INFO","channel":"app","datetime":"2025-02-20T10:00:00.000000+00:00"}
    ```

---

## Metrics Endpoint for Prometheus

Expose a `/metrics` endpoint that returns Prometheus exposition format. Use a dedicated route and controller.

=== "The Code"

    ```php
    // src/Controller/MetricsController.php
    <?php

    namespace App\Controller;

    use Psr\Cache\CacheItemPoolInterface;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/metrics', name: 'metrics_')]
    class MetricsController extends AbstractController
    {
        public function __construct(
            private CacheItemPoolInterface $cache,
        ) {}

        #[Route('', name: 'prometheus', methods: ['GET'])]
        public function prometheus(): Response
        {
            $metrics = $this->gatherMetrics();
            return new Response($metrics, 200, [
                'Content-Type' => 'text/plain; version=0.0.4; charset=utf-8',
            ]);
        }

        private function gatherMetrics(): string
        {
            $lines = [];

            $lines[] = '# HELP symfony_http_requests_total Total HTTP requests';
            $lines[] = '# TYPE symfony_http_requests_total counter';
            $lines[] = 'symfony_http_requests_total{env="prod"} ' . $this->getRequestCount();

            $lines[] = '# HELP symfony_cache_hits_total Cache hits';
            $lines[] = '# TYPE symfony_cache_hits_total counter';
            $lines[] = 'symfony_cache_hits_total ' . $this->getCacheStats()['hits'];

            $lines[] = '# HELP symfony_cache_misses_total Cache misses';
            $lines[] = '# TYPE symfony_cache_misses_total counter';
            $lines[] = 'symfony_cache_misses_total ' . $this->getCacheStats()['misses'];

            return implode("\n", $lines) . "\n";
        }

        private function getRequestCount(): int
        {
            $item = $this->cache->getItem('metrics.request_count');
            return $item->isHit() ? (int) $item->get() : 0;
        }

        private function getCacheStats(): array
        {
            $item = $this->cache->getItem('metrics.cache_stats');
            return $item->isHit() ? $item->get() : ['hits' => 0, 'misses' => 0];
        }
    }
    ```

    ```php
    // src/EventListener/MetricsListener.php
    <?php

    namespace App\EventListener;

    use Psr\Cache\CacheItemPoolInterface;
    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
    use Symfony\Component\HttpKernel\Event\TerminateEvent;

    #[AsEventListener(event: \Symfony\Component\HttpKernel\KernelEvents::TERMINATE)]
    class MetricsListener
    {
        public function __construct(
            private CacheItemPoolInterface $cache,
        ) {}

        public function onTerminate(TerminateEvent $event): void
        {
            if ($event->getRequest()->getPathInfo() === '/metrics') {
                return;
            }

            $item = $this->cache->getItem('metrics.request_count');
            $count = $item->isHit() ? (int) $item->get() + 1 : 1;
            $item->set($count);
            $item->expiresAfter(3600);
            $this->cache->save($item);
        }
    }
    ```

=== "The Explanation"

    - **Prometheus exposition format** uses `# HELP` and `# TYPE` comments, then `metric_name{label="value"} value`.
    - **StreamedResponse** is optional for large metric sets; a simple Response suffices for small outputs.
    - **MetricsListener** increments a request counter on each response. Use Redis or APCu for multi-instance aggregation.
    - Protect `/metrics` with firewall or IP allowlist; it should not be publicly accessible.

=== "The Terminal Output"

    ```bash
    curl -s http://localhost:8000/metrics
    # HELP symfony_http_requests_total Total HTTP requests
    # TYPE symfony_http_requests_total counter
    symfony_http_requests_total{env="prod"} 42
    # HELP symfony_cache_hits_total Cache hits
    # TYPE symfony_cache_hits_total counter
    symfony_cache_hits_total 120
    ```

!!! abstract "Metrics in Production"
    For production, use `symfony/monolog-bridge` with a metrics handler, or integrate `promphp/prometheus_client_php` for a full Prometheus client with histograms and gauges.

---

## Health Checks: Liveness and Readiness

Kubernetes and other orchestrators use **liveness** and **readiness** probes to decide when to restart or route traffic to a pod.

| Probe | Purpose | Failure action |
|-------|---------|----------------|
| **Liveness** | Is the process alive? | Restart container |
| **Readiness** | Can the app accept traffic? | Remove from load balancer |

=== "The Code"

    ```php
    // src/Controller/HealthController.php
    <?php

    namespace App\Controller;

    use Doctrine\DBAL\Connection;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Contracts\Cache\CacheInterface;

    #[Route('/health', name: 'health_')]
    class HealthController extends AbstractController
    {
        public function __construct(
            private ?Connection $connection = null,
            private ?CacheInterface $cache = null,
        ) {}

        #[Route('/live', name: 'liveness', methods: ['GET'])]
        public function liveness(): Response
        {
            return new Response('OK', 200, ['Content-Type' => 'text/plain']);
        }

        #[Route('/ready', name: 'readiness', methods: ['GET'])]
        public function readiness(): Response
        {
            $checks = [
                'database' => $this->checkDatabase(),
                'cache' => $this->checkCache(),
            ];

            $healthy = !in_array(false, $checks, true);
            $status = $healthy ? 200 : 503;

            return new JsonResponse([
                'status' => $healthy ? 'ready' : 'not_ready',
                'checks' => $checks,
            ], $status, ['Content-Type' => 'application/json']);
        }

        private function checkDatabase(): bool
        {
            if ($this->connection === null) {
                return true;
            }
            try {
                $this->connection->executeQuery('SELECT 1');
                return true;
            } catch (\Throwable) {
                return false;
            }
        }

        private function checkCache(): bool
        {
            if ($this->cache === null) {
                return true;
            }
            try {
                $this->cache->get('health_check', fn () => true);
                return true;
            } catch (\Throwable) {
                return false;
            }
        }
    }
    ```

=== "The Explanation"

    - **Liveness** is minimal: return 200 if the process is running. No DB or cache calls. Fast and cheap.
    - **Readiness** verifies dependencies. If the database is down, return 503 so the orchestrator stops sending traffic.
    - **Kubernetes** config: `livenessProbe: { httpGet: { path: /health/live } }`, `readinessProbe: { httpGet: { path: /health/ready } }`.
    - Do not log failed health checks at `error` level; they can flood logs during outages.

=== "The Terminal Output"

    ```bash
    curl -s http://localhost:8000/health/live
    OK

    curl -s http://localhost:8000/health/ready
    {"status":"ready","checks":{"database":true,"cache":true}}
    ```

!!! danger "Health Check Performance"
    Keep readiness checks fast (under 1 second). Avoid heavy queries or external API calls. Use a simple `SELECT 1` for the database.

---

## Distributed Tracing with OpenTelemetry

OpenTelemetry provides a vendor-neutral API for traces. Symfony integrates via the `open-telemetry/opentelemetry-php` ecosystem.

=== "The Code"

    ```php
    // config/packages/prod/opentelemetry.php (conceptual; package may vary)
    <?php

    use Symfony\Config\OpenTelemetryConfig;

    return static function (OpenTelemetryConfig $config): void {
        $config->tracer('default')
            ->serviceName('my-symfony-app')
            ->exporter('otlp')
            ->endpoint('%env(OTEL_EXPORTER_OTLP_ENDPOINT)%');
    };
    ```

    ```php
    // src/Service/OrderService.php (manual span creation)
    <?php

    namespace App\Service;

    use OpenTelemetry\API\Trace\SpanKind;
    use OpenTelemetry\API\Trace\TracerInterface;

    class OrderService
    {
        public function __construct(
            private TracerInterface $tracer,
        ) {}

        public function placeOrder(string $orderId): void
        {
            $span = $this->tracer->spanBuilder('OrderService::placeOrder')
                ->setSpanKind(SpanKind::KIND_INTERNAL)
                ->startSpan();

            $scope = $span->activate();
            try {
                $span->setAttribute('order.id', $orderId);
                // ... business logic
            } finally {
                $span->end();
                $scope->detach();
            }
        }
    }
    ```

=== "The Explanation"

    - **OTLP** (OpenTelemetry Protocol) sends traces to Jaeger, Zipkin, or cloud providers (Datadog, Honeycomb).
    - **TracerInterface** creates spans. Set attributes for filtering. Always end spans in `finally`.
    - **Symfony HTTP** instrumentation can auto-create spans for requests; manual spans add detail for critical paths.
    - Set `OTEL_EXPORTER_OTLP_ENDPOINT` in production (e.g. `http://jaeger:4318/v1/traces`).

=== "The Terminal Output"

    ```bash
    # Traces appear in your tracing backend; no CLI output
    ```

!!! note "Tracing Packages"
    Install `open-telemetry/opentelemetry-php` and the Symfony bridge if available. Configuration varies by package version; consult the package documentation.

---

## Log Redaction for Sensitive Data

Never log passwords, tokens, or full credit card numbers. Use a Monolog processor to redact sensitive keys.

=== "The Code"

    ```php
    // src/Logger/SensitiveDataProcessor.php
    <?php

    namespace App\Logger;

    use Monolog\LogRecord;
    use Monolog\Processor\ProcessorInterface;

    class SensitiveDataProcessor implements ProcessorInterface
    {
        private const REDACTED_KEYS = ['password', 'token', 'secret', 'api_key', 'credit_card'];

        public function __invoke(LogRecord $record): LogRecord
        {
            $context = $record->context;
            foreach (self::REDACTED_KEYS as $key) {
                if (isset($context[$key])) {
                    $context[$key] = '[REDACTED]';
                }
            }
            return $record->with(context: $context);
        }
    }
    ```

    ```php
    // config/packages/monolog.php
    $monolog->handler('main')
        ->processors(['app.logger.sensitive_data_processor']);
    ```

=== "The Explanation"

    - **ProcessorInterface** receives each log record and can modify context before it is written.
    - **REDACTED_KEYS** covers common sensitive field names. Extend as needed.
    - Consider redacting nested arrays and query string parameters in request logs.

---

## Observability Checklist

| Area | Action |
|------|--------|
| Logs | JSON format, structured context, redact secrets |
| Metrics | Expose `/metrics` in Prometheus format; protect endpoint |
| Health | Liveness (minimal), readiness (DB, cache) |
| Tracing | OpenTelemetry for distributed requests |
| Alerts | Configure alerts on error rate, latency, and health failures |

---

## Summary

- **Structured JSON logs** enable log aggregation and querying. Use **JsonFormatter** and consistent context keys.
- **Metrics** expose counters and gauges for Prometheus. Protect the endpoint; use Redis for multi-instance aggregation.
- **Liveness** probes confirm the process runs; **readiness** probes verify dependencies before accepting traffic.
- **Distributed tracing** correlates requests across services. Use OpenTelemetry for vendor-neutral instrumentation.
- **Redact** sensitive data in logs via Monolog processors.
