# Messaging & Queues

Symfony Messenger provides a message bus for dispatching and handling messages asynchronously. Messages are serialized, sent to a transport (Doctrine, Redis, AMQP), and processed by workers. This enables background jobs, email sending, and event-driven architecture.

## What You Will Learn

- How to create and dispatch messages
- How to configure transports and handlers
- How to run workers to process the queue
- How to use middleware and message stamps

**Prerequisites:** You should understand services, dependency injection, and basic queue concepts. Database or Redis access is needed for transports.

---

## Concept: Message Bus and Transports

A **message** is a plain PHP object (often a DTO) representing a task or event. The **bus** dispatches the message to its **handler**. By default, handling is synchronous. A **transport** queues messages so they are handled asynchronously by a worker process.

**Context:** Long-running tasks (emails, PDF generation, API calls) block HTTP responses. Messenger moves them to a queue so the response returns immediately and a worker processes them in the background.

---

## Creating a Message and Handler

=== "The Code"

    ```php
    // src/Message/OrderShippedMessage.php
    <?php

    namespace App\Message;

    class OrderShippedMessage
    {
        public function __construct(
            public readonly int $orderId,
            public readonly string $trackingNumber,
        ) {}
    }
    ```

    ```php
    // src/MessageHandler/OrderShippedMessageHandler.php
    <?php

    namespace App\MessageHandler;

    use App\Message\OrderShippedMessage;
    use Psr\Log\LoggerInterface;
    use Symfony\Component\Messenger\Attribute\AsMessageHandler;

    #[AsMessageHandler]
    class OrderShippedMessageHandler
    {
        public function __construct(
            private LoggerInterface $logger,
        ) {}

        public function __invoke(OrderShippedMessage $message): void
        {
            $this->logger->info('Order shipped', [
                'order_id' => $message->orderId,
                'tracking' => $message->trackingNumber,
            ]);
            // Send notification email, update external system, etc.
        }
    }
    ```

=== "The Explanation"

    - **`OrderShippedMessage`** is a plain DTO. Use **`readonly`** and typed properties for immutability.
    - **`#[AsMessageHandler]`** registers the handler. The `__invoke` parameter type-hint binds it to the message.
    - One message can have multiple handlers. Handlers are called in order when the message is dispatched.

=== "The Terminal Output"

    ```bash
    # Dispatch from a controller or service:
    $this->messageBus->dispatch(new OrderShippedMessage(123, '1Z999AA10123456784'));
    ```

---

## Configuring Transports

=== "The Code"

    ```php
    // config/packages/messenger.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->messenger()
            ->failureTransport('failed')
            ->transport('async')
            ->dsn('%env(MESSENGER_TRANSPORT_DSN)%')
            ->options(['queue_name' => 'async'])
            ->retryStrategy()
                ->maxRetries(3)
                ->delay(1000)
                ->multiplier(2);

        $framework->messenger()
            ->transport('failed')
            ->dsn('doctrine://default?queue_name=failed');

        $framework->messenger()
            ->routing(OrderShippedMessage::class)
            ->senders(['async']);
    };
    ```

    ```
    # .env
    MESSENGER_TRANSPORT_DSN=doctrine://default
    # Or: redis://localhost
    # Or: amqp://guest:guest@localhost:5672/%2f/messages
    ```

=== "The Explanation"

    - **`transport('async')`** defines a queue. **`dsn`** selects the backend (Doctrine, Redis, AMQP).
    - **`routing`** sends `OrderShippedMessage` to the `async` transport. Messages without routing are handled synchronously.
    - **`retryStrategy`** retries failed messages. **`failureTransport`** stores permanently failed messages for inspection.

=== "The Terminal Output"

    ```bash
    php bin/console messenger:consume async
    # Consumes messages from the async queue
    ```

---

## Dispatching Messages

=== "The Code"

    ```php
    // src/Controller/OrderController.php
    <?php

    namespace App\Controller;

    use App\Message\OrderShippedMessage;
    use App\Repository\OrderRepository;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Messenger\MessageBusInterface;
    use Symfony\Component\Messenger\Stamp\DelayStamp;
    use Symfony\Component\Routing\Attribute\Route;

    class OrderController extends AbstractController
    {
        public function __construct(
            private OrderRepository $orderRepository,
            private MessageBusInterface $messageBus,
        ) {}

        #[Route('/order/{id}/ship', name: 'order_ship', methods: ['POST'])]
        public function ship(int $id): Response
        {
            $order = $this->orderRepository->find($id);
            if (!$order) {
                throw $this->createNotFoundException();
            }

            $this->messageBus->dispatch(
                new OrderShippedMessage($order->getId(), $order->getTrackingNumber()),
                [new DelayStamp(5000)] // Delay 5 seconds
            );

            $this->addFlash('success', 'Shipping notification queued.');
            return $this->redirectToRoute('order_list');
        }
    }
    ```

=== "The Explanation"

    - **`MessageBusInterface::dispatch($message, $stamps)`** sends the message. Stamps add metadata (delay, transport, etc.).
    - **`DelayStamp`** delays processing. Requires a transport that supports it (e.g. AMQP, Redis with delay).
    - The handler runs asynchronously when a worker consumes the message.

=== "The Terminal Output"

    ```bash
    # Response returns immediately; handler runs when worker processes the queue
    ```

---

## Synchronous vs Asynchronous

| Routing | Behavior |
|---------|-----------|
| No routing | Handled immediately in the same process |
| Routed to transport | Queued; handled by worker |

!!! note "Doctrine Transport"
    Run `php bin/console messenger:setup-transports` to create the necessary tables for the Doctrine transport.

---

---

## Middleware and Message Stamps

Middleware wraps the bus and can modify messages or add stamps. Stamps carry metadata (delay, transport, etc.).

=== "The Code"

    ```php
    use Symfony\Component\Messenger\Stamp\TransportNamesStamp;

    // Route to specific transport
    $this->messageBus->dispatch($message, [
        new TransportNamesStamp('high_priority'),
        new DelayStamp(5000),
    ]);
    ```

=== "The Explanation"

    - **`TransportNamesStamp`** overrides routing for this dispatch. **`DelayStamp`** delays processing (AMQP, Redis).
    - **Middleware** can log, add stamps, or modify the envelope. Use `StackInterface` to configure the middleware stack.
    - **`HandledStamp`** and **`SentStamp`** are added by the bus; inspect them in middleware or handlers.

---

## Message Signing per Handler

Symfony 7.4+ supports **message signing**: messages are cryptographically signed before being sent to transports. If an attacker gains write access to the queue, they cannot inject or modify messages without detection. Signing is configured per handler.

!!! symfony8 "Message Signing in Symfony 7.4+"
    Signing uses HMAC with your application secret. The signature is attached to message headers. Verification happens automatically when the worker receives the message.

=== "The Code"

    ```php
    // src/MessageHandler/PaymentProcessedHandler.php
    <?php

    namespace App\MessageHandler;

    use App\Message\PaymentProcessedMessage;
    use Symfony\Component\Messenger\Attribute\AsMessageHandler;

    #[AsMessageHandler(sign: true)]
    class PaymentProcessedHandler
    {
        public function __invoke(PaymentProcessedMessage $message): void
        {
            // Message was verified; safe to process
        }
    }
    ```

    ```php
    // config/services.php - alternative: tag with sign option
    App\MessageHandler\PaymentProcessedHandler::class => [
        'tags' => [
            ['name' => 'messenger.message_handler', 'sign' => true],
        ],
    ],
    ```

=== "The Explanation"

    - **`sign: true`** on `#[AsMessageHandler]` enables signing for messages handled by this handler.
    - Only messages routed to transports are signed. Synchronous handling skips signing.
    - If the signature is missing or invalid, `InvalidMessageSignatureException` is thrown; the message is not processed.
    - Use signing for handlers that process sensitive data (payments, user data, credentials).

---

## MessageSentToTransportsEvent

Subscribe to **MessageSentToTransportsEvent** when a message has been successfully sent to at least one transport. Use it for auditing, metrics, or post-dispatch logic.

=== "The Code"

    ```php
    // src/EventListener/MessageSentListener.php
    <?php

    namespace App\EventListener;

    use Psr\Log\LoggerInterface;
    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
    use Symfony\Component\Messenger\Event\MessageSentToTransportsEvent;

    #[AsEventListener(event: MessageSentToTransportsEvent::class)]
    class MessageSentListener
    {
        public function __construct(
            private readonly LoggerInterface $logger,
        ) {}

        public function __invoke(MessageSentToTransportsEvent $event): void
        {
            $envelope = $event->getEnvelope();
            $message = $envelope->getMessage();

            $this->logger->info('Message sent to transport', [
                'message_class' => $message::class,
                'transports' => $event->getTransports(),
            ]);
        }
    }
    ```

    ```php
    // SendMessageToTransportsEvent - before send (can modify envelope)
    use Symfony\Component\Messenger\Event\SendMessageToTransportsEvent;

    #[AsEventListener(event: SendMessageToTransportsEvent::class)]
    class SendMessageListener
    {
        public function __invoke(SendMessageToTransportsEvent $event): void
        {
            $envelope = $event->getEnvelope();
            // Add stamps, modify envelope before it is sent
            $event->setEnvelope($envelope);
        }
    }
    ```

=== "The Explanation"

    - **MessageSentToTransportsEvent**: Dispatched after a message was sent to at least one transport. Fired once even if sent to multiple transports.
    - **SendMessageToTransportsEvent**: Dispatched before sending. Use to add stamps or modify the envelope.
    - Both events provide `getEnvelope()` and `getTransports()`. `SendMessageToTransportsEvent` allows `setEnvelope()`.

---

## Advanced Retry Strategy

Configure per-transport retry with exponential backoff, custom retry logic, and service-based strategies.

=== "The Code"

    ```php
    // config/packages/messenger.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->messenger()
            ->transport('async')
            ->dsn('%env(MESSENGER_TRANSPORT_DSN)%')
            ->retryStrategy()
                ->service('app.messenger.retry_strategy')
                // Or inline:
                // ->maxRetries(5)
                // ->delay(1000)
                // ->multiplier(2)
                // ->maxDelay(60000)

            ->failureTransport('failed');

        $framework->messenger()
            ->transport('failed')
            ->dsn('doctrine://default?queue_name=failed');
    };
    ```

    ```php
    // src/Service/MessengerRetryStrategy.php
    <?php

    namespace App\Service;

    use Symfony\Component\Messenger\Envelope;
    use Symfony\Component\Messenger\Stamp\RedeliveryStamp;
    use Symfony\Component\Messenger\Transport\Retry\RetryStrategyInterface;

    class MessengerRetryStrategy implements RetryStrategyInterface
    {
        public function __construct(
            private int $maxRetries = 5,
            private int $delayMs = 1000,
            private float $multiplier = 2.0,
            private int $maxDelayMs = 60000,
        ) {}

        public function isRetryable(Envelope $envelope, \Throwable $throwable): bool
        {
            $retryCount = RedeliveryStamp::getRetryCountFromEnvelope($envelope);
            return $retryCount < $this->maxRetries;
        }

        public function getWaitingTime(Envelope $envelope, \Throwable $throwable): int
        {
            $retryCount = RedeliveryStamp::getRetryCountFromEnvelope($envelope);
            $delay = (int) ($this->delayMs * $this->multiplier ** $retryCount);
            return min($delay, $this->maxDelayMs);
        }
    }
    ```

    ```php
    // Simpler: use built-in retry with config
    // config/packages/messenger.php
    $framework->messenger()
        ->transport('async')
        ->dsn('%env(MESSENGER_TRANSPORT_DSN)%')
        ->retryStrategy()
            ->maxRetries(5)
            ->delay(1000)
            ->multiplier(2)
            ->maxDelay(60000);
    ```

=== "The Explanation"

    - **maxRetries**: Number of attempts before moving to failure transport.
    - **delay**: Initial delay in milliseconds. **multiplier**: Delay doubles (or triples) each retry.
    - **maxDelay**: Caps the delay to avoid excessively long waits.
    - **service**: Use a custom `RetryStrategyInterface` for per-message or per-exception logic (e.g. retry only on `ConnectionException`, not on `ValidationException`).

!!! note "Retry Count Stamp"
    The retry count is stored in `RedeliveryStamp`. Use `RedeliveryStamp::getRetryCountFromEnvelope($envelope)` to get the current attempt. Custom strategies receive the envelope in `isRetryable` and `getWaitingTime`.

---

## Failed Messages and Retry

Failed messages go to the failure transport. Inspect and retry them with `messenger:failed:show` and `messenger:failed:retry`.

=== "The Code"

    ```bash
    php bin/console messenger:failed:show
    # Lists failed messages with IDs

    php bin/console messenger:failed:retry 10
    # Retries message with ID 10
    ```

=== "The Explanation"

    - **`failure_transport`** in config stores failed messages. Default is `failed` (Doctrine).
    - **`messenger:failed:retry`** re-dispatches the message. **`messenger:failed:remove`** deletes it.
    - Configure **retry_strategy** (max_retries, delay, multiplier) per transport.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Workers** | Run multiple `messenger:consume` processes (Supervisor); use `--limit` for graceful restarts |
| **Memory** | Use `--memory-limit=128M`; worker exits after limit to prevent leaks |
| **Failed messages** | Monitor failure transport; set up alerts; retry or dead-letter as needed |
| **Idempotency** | Design handlers to be idempotent; messages may be processed more than once |

---

## Testing Strategy

- **Unit tests**: Mock `MessageBusInterface`; assert `dispatch()` was called with expected message.
- **Integration tests**: Use `InMemoryTransport` or sync transport; no worker needed.
- **Functional tests**: Configure test transport; dispatch and consume in same process if needed.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Messages not consumed | Ensure worker is running; check transport DSN; run `messenger:setup-transports` for Doctrine |
| "Received 0 messages" | Check routing; ensure message is routed to the transport you are consuming |
| Handler not called | Verify handler is in container; check message type-hint matches dispatched message |
| Memory leak in worker | Use `--memory-limit`; ensure handlers do not hold references; restart workers periodically |

!!! abstract "Messenger Debugging"
    Use `messenger:stats` to see queue sizes. The profiler shows dispatched messages per request in dev.

---

## Summary

- **Messages** are DTOs. **Handlers** are classes with `#[AsMessageHandler]` and an `__invoke` method.
- **Transports** queue messages. **Routing** determines which messages go to which transport.
- **`messenger:consume`** runs the worker. Use **`DelayStamp`** and **retryStrategy** for resilience.
- **Stamps** add metadata; **failure transport** stores failed messages; design handlers for **idempotency**.
