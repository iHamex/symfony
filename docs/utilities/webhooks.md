# Webhooks

**Webhooks** are HTTP callbacks: your application sends a POST request to an external URL when an event occurs (e.g. order created, payment completed). Symfony does not include a dedicated webhook component, but you can implement webhooks using the HTTP Client, events, and a small service layer. This chapter covers patterns for dispatching and retrying webhooks.

## What You Will Learn

- How to design a webhook dispatch system
- How to use the HTTP Client to send webhook payloads
- How to implement retries and failure handling

## Prerequisites

You should understand HTTP requests, events, and the HTTP Client component. Basic knowledge of queues is helpful for async dispatch.

---

## Concept: Webhooks

A **webhook** is a user-configured URL that receives HTTP requests when something happens. For example, a customer configures `https://their-app.com/order-callback`. When an order is placed, your application POSTs the order data to that URL. The customer's server processes it and returns 2xx for success. This is the opposite of polling: you push data instead of the client pulling it.

---

## Context: Why Webhooks

APIs often use webhooks for real-time notifications. Polling is inefficient and adds latency. Webhooks deliver events immediately. The challenges: the recipient may be down, slow, or return errors. You need retries, timeouts, and possibly a queue for reliability.

---

## Basic Webhook Dispatcher

=== "The Code"

    ```php
    <?php

    namespace App\Service\Webhook;

    use Symfony\Contracts\HttpClient\HttpClientInterface;

    class WebhookDispatcher
    {
        public function __construct(
            private readonly HttpClientInterface $httpClient,
        ) {}

        public function dispatch(string $url, array $payload, array $headers = []): void
        {
            $response = $this->httpClient->request('POST', $url, [
                'json' => $payload,
                'headers' => array_merge([
                    'Content-Type' => 'application/json',
                    'User-Agent' => 'MyApp-Webhook/1.0',
                ], $headers),
                'timeout' => 10,
            ]);

            $statusCode = $response->getStatusCode();
            if ($statusCode >= 400) {
                throw new \RuntimeException(sprintf('Webhook failed: %s returned %d', $url, $statusCode));
            }
        }
    }
    ```

=== "The Explanation"

    - **dispatch($url, $payload, $headers)**: Sends a JSON POST to the webhook URL.
    - **json**: Encodes the payload and sets Content-Type.
    - **User-Agent**: Identifies your application. Recipients may filter or log by User-Agent.
    - **timeout**: Prevents hanging on slow or unresponsive endpoints.

=== "The Terminal Output"

    ```bash
    # No output. Call from an event subscriber or service.
    ```

---

## Triggering Webhooks from Events

Use an event subscriber to dispatch webhooks when domain events occur:

```php
<?php

namespace App\EventListener;

use App\Event\OrderCreatedEvent;
use App\Service\Webhook\WebhookDispatcher;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

#[AsEventListener(event: OrderCreatedEvent::class)]
class OrderWebhookListener
{
        public function __construct(
            private readonly WebhookDispatcher $dispatcher,
            private readonly WebhookUrlResolver $urlResolver,
        ) {}

        public function __invoke(OrderCreatedEvent $event): void
        {
            $urls = $this->urlResolver->getUrlsForEvent('order.created');
            $payload = [
                'event' => 'order.created',
                'timestamp' => time(),
                'data' => [
                    'order_id' => $event->getOrder()->getId(),
                    'total' => $event->getOrder()->getTotal(),
                ],
            ];

            foreach ($urls as $url) {
                try {
                    $this->dispatcher->dispatch($url, $payload);
                } catch (\Throwable $e) {
                    // Log and optionally queue for retry
                }
            }
        }
}
```

---

## Retry Logic

For transient failures, retry with backoff:

```php
public function dispatchWithRetry(string $url, array $payload, int $maxAttempts = 3): void
{
    $attempt = 0;
    while (true) {
        try {
            $this->dispatch($url, $payload);
            return;
        } catch (\Throwable $e) {
            $attempt++;
            if ($attempt >= $maxAttempts) {
                throw $e;
            }
            usleep(100000 * $attempt); // 100ms, 200ms, 300ms
        }
    }
}
```

For production, use the Messenger component to queue webhook jobs and let a worker retry with exponential backoff.

---

## Signing Webhooks

To let recipients verify that the request came from you, sign the payload:

```php
$payload = json_encode($payload);
$signature = hash_hmac('sha256', $payload, $secret);

$headers['X-Webhook-Signature'] = 'sha256=' . $signature;
$this->httpClient->request('POST', $url, [
    'body' => $payload,
    'headers' => $headers,
]);
```

The recipient recomputes the signature with the shared secret and compares it to the header.

---

## Async Dispatch with Messenger

For reliability, dispatch webhooks asynchronously:

```php
$this->messageBus->dispatch(new WebhookMessage($url, $payload));
```

The handler uses the HTTP Client to send the request. If it fails, Messenger retries according to your transport configuration.

---

## Webhook Message and Handler

=== "The Code"

    ```php
    <?php

    namespace App\Message;

    final readonly class WebhookMessage
    {
        public function __construct(
            public string $url,
            public array $payload,
            public array $headers = [],
        ) {}
    }
    ```

    ```php
    <?php

    namespace App\MessageHandler;

    use App\Message\WebhookMessage;
    use Symfony\Component\Messenger\Attribute\AsMessageHandler;
    use Symfony\Contracts\HttpClient\HttpClientInterface;

    #[AsMessageHandler]
    final class WebhookMessageHandler
    {
        public function __construct(
            private readonly HttpClientInterface $httpClient,
        ) {}

        public function __invoke(WebhookMessage $message): void
        {
            $this->httpClient->request('POST', $message->url, [
                'json' => $message->payload,
                'headers' => array_merge([
                    'Content-Type' => 'application/json',
                    'User-Agent' => 'MyApp-Webhook/1.0',
                ], $message->headers),
                'timeout' => 10,
            ]);
        }
    }
    ```

=== "The Explanation"

    - **WebhookMessage**: Carries URL, payload, and optional headers.
    - **Handler**: Sends the request. Messenger retries on failure per transport config.

---

## Verifying Signatures (Recipient Side)

When your app receives webhooks from external services, verify the signature:

```php
$payload = $request->getContent();
$signature = $request->headers->get('X-Webhook-Signature');
$expected = 'sha256=' . hash_hmac('sha256', $payload, $secret);

if (!hash_equals($expected, $signature)) {
    throw new AccessDeniedHttpException('Invalid webhook signature');
}
```

---

## Idempotency

Webhook recipients may retry. Use idempotency keys or store processed event IDs to avoid duplicate processing:

```php
$eventId = $payload['id'] ?? null;
if ($eventId && $this->processedEvents->contains($eventId)) {
    return new Response('OK', 200);
}
$this->processedEvents->add($eventId);
```

---

## Production Checklist

| Item | Reason |
|------|--------|
| Use Messenger for dispatch | Decouples and retries |
| Sign payloads with HMAC | Recipients can verify authenticity |
| Set timeout (e.g. 10s) | Avoid hanging on slow endpoints |
| Log failures | Debug delivery issues |
| Return 2xx quickly | Acknowledge receipt; process async |
