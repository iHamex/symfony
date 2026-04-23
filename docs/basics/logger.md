# Logger

Symfony's Monolog integration provides a flexible logging system. Logs can be written to files, sent to external services, or filtered by level and context.

## What You Will Learn

- How to use the logger in services and controllers
- How to configure channels, handlers, and formatters
- How to set log levels and add context
- How to integrate with Symfony's profiler and debugging tools

**Prerequisites:** You should understand services and dependency injection. Basic familiarity with log levels (debug, info, warning, error) is helpful.

---

## Concept: Channels and Handlers

A **channel** is a named logger (e.g. `app`, `security`, `doctrine`). A **handler** determines where logs go (file, stream, syslog, etc.). **Formatters** control the log format. Symfony configures Monolog with channels and handlers in PHP or YAML.

**Context:** Without structured logging, you rely on `error_log` or `echo`. Monolog provides levels, context, and multiple outputs so you can debug in development and audit in production.

---

## Using the Logger

=== "The Code"

    ```php
    // src/Service/OrderService.php
    <?php

    namespace App\Service;

    use Psr\Log\LoggerInterface;
    use Symfony\Component\DependencyInjection\Attribute\Autowire;

    class OrderService
    {
        public function __construct(
            #[Autowire(service: 'monolog.logger')] private LoggerInterface $logger,
        ) {}

        public function placeOrder(string $orderId, float $total): void
        {
            $this->logger->info('Order placed', [
                'order_id' => $orderId,
                'total' => $total,
            ]);
        }

        public function handlePaymentFailure(string $orderId, string $reason): void
        {
            $this->logger->error('Payment failed', [
                'order_id' => $orderId,
                'reason' => $reason,
            ]);
        }

        public function debugInventory(string $productId, int $quantity): void
        {
            $this->logger->debug('Inventory check', [
                'product_id' => $productId,
                'quantity' => $quantity,
            ]);
        }
    }
    ```

=== "The Explanation"

    - **`LoggerInterface`** (PSR-3) is injected. The default channel is `app` (service `monolog.logger`).
    - **`info`**, **`error`**, **`debug`** are log levels. The second argument is **context** (key-value data).
    - Context is included in the log output and can be used for filtering or external services.

=== "The Terminal Output"

    ```bash
    # In var/log/dev.log:
    # [2025-02-20 10:15:00] app.INFO: Order placed {"order_id":"ORD-123","total":99.99}
    # [2025-02-20 10:15:01] app.ERROR: Payment failed {"order_id":"ORD-123","reason":"card_declined"}
    ```

---

## Configuring Monolog

=== "The Code"

    ```php
    // config/packages/monolog.php
    <?php

    use Symfony\Config\MonologConfig;

    return static function (MonologConfig $monolog): void {
        $monolog->handler('main')
            ->type('stream')
            ->path('%kernel.logs_dir%/%kernel.environment%.log')
            ->level('debug')
            ->channels()->elements(['!event']);

        $monolog->handler('console')
            ->type('console')
            ->level('debug')
            ->channels()->elements(['!event', '!doctrine']);

        $monolog->handler('file_dedicated')
            ->type('stream')
            ->path('%kernel.logs_dir%/order.log')
            ->level('info')
            ->channels()->elements(['order']);
    };
    ```

=== "The Explanation"

    - **`handler('main')`** writes to a file. **`channels()->elements(['!event'])`** excludes the `event` channel.
    - **`handler('console')`** outputs to stdout/stderr when running CLI commands.
    - **`handler('file_dedicated')`** uses a custom `order` channel. Create it with `monolog.logger.order`.

=== "The Terminal Output"

    ```bash
    # Logs go to var/log/dev.log (main) and var/log/order.log (order channel)
    ```

---

## Custom Channel Logger

=== "The Code"

    ```php
    // src/Service/OrderService.php
    <?php

    namespace App\Service;

    use Psr\Log\LoggerInterface;
    use Symfony\Component\DependencyInjection\Attribute\Autowire;

    class OrderService
    {
        public function __construct(
            #[Autowire(service: 'monolog.logger.order')] private LoggerInterface $logger,
        ) {}

        public function placeOrder(string $orderId): void
        {
            $this->logger->info('Order placed', ['order_id' => $orderId]);
        }
    }
    ```

    ```yaml
    # config/services.yaml
    services:
        monolog.logger.order:
            parent: monolog.logger
            arguments: [order]
    ```

=== "The Explanation"

    - **`monolog.logger.order`** extends the base logger with the `order` channel.
    - Logs from this service go to handlers that include the `order` channel (e.g. `file_dedicated`).

=== "The Terminal Output"

    ```bash
    # Order logs appear in var/log/order.log
    ```

---

## Log Levels

| Level   | Use case                          |
|---------|-----------------------------------|
| `debug` | Detailed debugging information    |
| `info`  | General informational messages    |
| `notice`| Normal but significant events     |
| `warning` | Something unexpected, not an error |
| `error` | Runtime errors                    |
| `critical` | Critical conditions             |
| `alert` | Immediate action required        |
| `emergency` | System unusable                |

!!! tip "Production Log Level"
    Set the handler level to `warning` or `error` in production to reduce log volume and avoid logging sensitive data.

---

---

## Structured Logging and Context

Always include context for debugging and log aggregation. Use consistent keys (e.g. `user_id`, `order_id`) for filtering in log aggregation tools.

=== "The Code"

    ```php
    $this->logger->info('Order completed', [
        'order_id' => $order->getId(),
        'user_id' => $user->getId(),
        'total' => $order->getTotal(),
    ]);

    $this->logger->error('Payment failed', [
        'order_id' => $order->getId(),
        'provider' => 'stripe',
        'error_code' => $exception->getCode(),
    ]);
    ```

=== "The Explanation"

    - **Context** is the second argument. Structured logs are easier to query in ELK, Datadog, or similar.
    - Avoid logging sensitive data (passwords, tokens, full card numbers). Use placeholders or redact.
    - Use **`log` level** for audit trails; **`error`** for failures.

---

## Logging Exceptions

Use `$logger->error()` with the exception in context. Some handlers automatically include stack traces.

=== "The Code"

    ```php
    try {
        $this->externalApi->fetch();
    } catch (\Throwable $e) {
        $this->logger->error('External API failed', [
            'exception' => $e,
            'url' => $this->apiUrl,
        ]);
        throw $e;
    }
    ```

=== "The Explanation"

    - **`exception`** in context lets Monolog format the stack trace. Use `['exception' => $e]`.
    - **FingersCrossedHandler** in production buffers logs until an error occurs, then flushes all (including context).

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Log level** | Set handler level to `warning` or `error` in prod to reduce volume |
| **Sensitive data** | Never log passwords, tokens, or PII; use processors to redact |
| **Log aggregation** | Use JSON formatter for ELK/Datadog; send to external service |
| **Rotation** | Configure log rotation (logrotate, Monolog RotatingFileHandler) to prevent disk fill |

---

## Testing Strategy

- Mock `LoggerInterface` in unit tests when the logger is not under test.
- Use a test handler that collects logs for assertions: `$handler = new TestHandler(); $logger = new Logger('test', [$handler]);`
- In functional tests, the real logger is used; check log files or use a test handler if needed.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Logs not appearing | Check handler level; ensure channel is not excluded by `channels.elements` |
| Log file too large | Use RotatingFileHandler; set `maxFiles`; rotate logs externally |
| Missing context | Use second argument; ensure processors are not stripping context |
| Performance impact | Reduce `debug` logs in prod; use async handlers if available |

!!! abstract "Log Debugging"
    Use `monolog:log` command to test log output. The profiler shows logged messages per request in dev.

---

## Summary

- **`LoggerInterface`** provides `debug`, `info`, `warning`, `error`, etc. with optional context.
- **Channels** separate logs by domain. **Handlers** define where logs go.
- Configure Monolog in `config/packages/monolog.php` or `monolog.yaml`.
- **Structured context** improves log aggregation and debugging.
- **Production**: Set appropriate log level; avoid sensitive data; use log rotation.
