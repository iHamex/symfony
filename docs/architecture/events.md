# Events

Symfony's event system allows components to communicate without tight coupling. When something happens (a request arrives, a response is ready, an entity is persisted), the dispatcher notifies all registered listeners. This chapter covers the event dispatcher, kernel events, and custom events.

## Overview

The event dispatcher implements the observer pattern. **Dispatchers** emit events; **listeners** and **subscribers** react to them. Symfony uses events extensively: for the HTTP kernel lifecycle, Doctrine entity persistence, console commands, and more. You can define your own events for application-specific hooks.

## What You Will Learn

- How the event dispatcher works
- How to listen to kernel and Doctrine events
- How to create and dispatch custom events
- The difference between listeners and subscribers
- Best practices, testing, and pitfalls

## Prerequisites

You should understand [Services & Dependency Injection](services-di.md) and [Kernel](kernel.md). Basic knowledge of the observer pattern is helpful.

---

## Event Dispatcher Basics

An event has a name and an event object. Listeners are callables or objects registered for that name. When the event is dispatched, all listeners are called in order of priority.

| Concept | Role |
|---------|------|
| **Event** | A named occurrence (e.g. `kernel.request`) |
| **Event object** | Carries data; listeners can modify it |
| **Listener** | Callable invoked when event is dispatched |
| **Subscriber** | Class that subscribes to multiple events |

---

## Listening to Kernel Events

Use the `AsEventListener` attribute to register a listener:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\EventListener;

    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
    use Symfony\Component\HttpKernel\Event\ResponseEvent;
    use Symfony\Component\HttpKernel\KernelEvents;

    #[AsEventListener(event: KernelEvents::RESPONSE, priority: -10)]
    final class CorsListener
    {
        public function __invoke(ResponseEvent $event): void
        {
            $response = $event->getResponse();
            $response->headers->set('Access-Control-Allow-Origin', '*');
        }
    }
    ```

=== "The Explanation"

    - **AsEventListener**: Registers the class for `KernelEvents::RESPONSE`.
    - **priority**: -10 runs after default (0). Use positive for earlier execution.
    - **ResponseEvent**: Provides `getResponse()` and `getRequest()`.
    - **__invoke**: The method called when the event fires.

---

## Event Subscribers

Subscribers implement `EventSubscriberInterface` and return a map of events to methods:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\EventSubscriber;

    use Symfony\Component\DependencyInjection\Attribute\Autowire;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;
    use Symfony\Component\HttpKernel\Event\RequestEvent;
    use Symfony\Component\HttpKernel\KernelEvents;

    final class LocaleSubscriber implements EventSubscriberInterface
    {
        public function __construct(
            #[Autowire('%kernel.default_locale%')] private readonly string $defaultLocale,
        ) {}

        public static function getSubscribedEvents(): array
        {
            return [
                KernelEvents::REQUEST => [['onKernelRequest', 100]],
            ];
        }

        public function onKernelRequest(RequestEvent $event): void
        {
            $request = $event->getRequest();
            $locale = $request->query->get('_locale') ?? $request->getLocale() ?? $this->defaultLocale;
            $request->setLocale($locale);
        }
    }
    ```

=== "The Explanation"

    - **getSubscribedEvents()**: Returns `[eventName => [[method, priority], ...]]`.
    - **onKernelRequest**: Sets the request locale from query param or default.
    - Subscribers are auto-configured when implementing the interface.

---

## Listeners vs Subscribers

| Aspect | Listener | Subscriber |
|--------|----------|------------|
| Registration | One event per class (or attribute) | Multiple events in one class |
| Config | Attribute or YAML | `getSubscribedEvents()` |
| Use case | Single-purpose | Related logic for multiple events |

!!! note "Prefer Subscribers for Multiple Events"
    When one class handles several events, use a subscriber. For a single event, a listener is simpler.

---

## Custom Events

Define your own events for application logic:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\Event;

    use App\Entity\Order;
    use Symfony\Contracts\EventDispatcher\Event;

    final class OrderPlacedEvent extends Event
    {
        public function __construct(
            public readonly Order $order,
        ) {}
    }
    ```

    ```php
    // In a service
    $this->eventDispatcher->dispatch(new OrderPlacedEvent($order));
    ```

    ```php
    // Listener
    #[AsEventListener(event: OrderPlacedEvent::class)]
    public function __invoke(OrderPlacedEvent $event): void
    {
        $this->emailService->sendOrderConfirmation($event->order);
    }
    ```

=== "The Explanation"

    - **Event class**: Extends `Event` (or use the interface). Holds data (e.g. `Order`).
    - **dispatch()**: Pass the event instance. The event name can be the class name.
    - **Listener**: Type-hint the event class to receive it.

---

## Doctrine Events

Doctrine dispatches events during the entity lifecycle:

| Event | When |
|-------|------|
| `prePersist` | Before INSERT |
| `postPersist` | After INSERT |
| `preUpdate` | Before UPDATE |
| `postUpdate` | After UPDATE |
| `preRemove` | Before DELETE |
| `postRemove` | After DELETE |
| `postLoad` | After entity loaded from DB |

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\EventListener;

    use Doctrine\Bundle\DoctrineBundle\Attribute\AsDoctrineListener;
    use Doctrine\ORM\Event\PrePersistEventArgs;
    use Doctrine\ORM\Events;

    #[AsDoctrineListener(event: Events::prePersist)]
    final class TimestampListener
    {
        public function prePersist(PrePersistEventArgs $args): void
        {
            $entity = $args->getObject();
            if (method_exists($entity, 'setCreatedAt')) {
                $entity->setCreatedAt(new \DateTimeImmutable());
            }
        }
    }
    ```

=== "The Explanation"

    - **AsDoctrineListener**: Registers for Doctrine ORM events.
    - **PrePersistEventArgs**: Provides `getObject()` for the entity being persisted.
    - Use to set timestamps, generate slugs, or validate before save.

---

## Stopping Event Propagation

Some events allow stopping propagation so later listeners are not called:

```php
$event->stopPropagation();
```

Not all event classes support this. Check the event class documentation.

!!! note "Kernel Events"
    For `RequestEvent`, setting a response effectively short-circuits the controller. The kernel checks for a response and skips controller resolution if one is set.

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use attributes for registration | No manual config; keeps code close |
| Keep listeners thin | Delegate to services |
| Avoid heavy logic in listeners | Request performance |
| Use typed event classes | Type safety |

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Listener not called | Check event name; verify service is registered |
| Wrong priority | Higher runs first; adjust for order |
| Modifying immutable event | Some events are immutable; check docs |
| Circular dispatch | Avoid dispatching from within a listener for same event |

---

## Testing Event Listeners

=== "The Code"

    ```php
    $listener = new CorsListener();
    $event = new ResponseEvent(
        $this->createMock(HttpKernelInterface::class),
        new Request(),
        HttpKernelInterface::MAIN_REQUEST,
        new Response()
    );
    $listener($event);
    $this->assertTrue($event->getResponse()->headers->has('Access-Control-Allow-Origin'));
    ```

=== "The Explanation"

    - Create the listener and event manually.
    - Invoke the listener and assert the event was modified.

---

## CLI Workflows

```bash
# List listeners for an event
php bin/console debug:event-dispatcher kernel.request

# List all events
php bin/console debug:event-dispatcher
```

!!! symfony8 "Event Attributes in Symfony 8"
    `#[AsEventListener]` and `#[AsDoctrineListener]` replace manual configuration in `services.yaml`. They keep listener registration next to the listener class.

---

## Next Steps

Learn about Symfony's contracts and interfaces in [Contracts](contracts.md).
