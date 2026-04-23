# Sessions

Sessions store user-specific data across HTTP requests. Symfony's session component handles session creation, storage, and access through a simple interface.

## What You Will Learn

- How sessions work in Symfony
- How to store and retrieve session data
- How to configure session storage and options
- How to use flash messages for one-time feedback

**Prerequisites:** You should understand HTTP's stateless nature and why sessions are needed. Basic controller knowledge is required.

---

## Concept: Session Storage

A **session** is a server-side store keyed by a session ID. The ID is sent to the client in a cookie. On each request, the client sends the cookie back, and the server loads the session data. Symfony abstracts this behind the `SessionInterface`.

**Context:** Without sessions, you cannot remember that a user is logged in or store shopping cart data between requests. Sessions provide server-side state for each user.

---

## Enabling Sessions

Sessions are enabled by default when the `FrameworkBundle` is installed. The session is started automatically when you access it.

=== "The Code"

    ```php
    // config/packages/framework.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework
            ->session()
            ->enabled(true)
            ->handlerId('session.handler.native_file')
            ->cookieLifetime(3600)
            ->cookiePath('/')
            ->cookieSecure('auto')
            ->cookieSameSite('lax');
    };
    ```

=== "The Explanation"

    - **`enabled`** turns sessions on. **`handlerId`** selects the storage backend (file, Redis, database, etc.).
    - **`cookieLifetime`** is the session cookie lifetime in seconds. **`cookieSameSite`** helps prevent CSRF.

=== "The Terminal Output"

    ```bash
    # Sessions work out of the box; this config customizes behavior
    ```

---

## Storing and Retrieving Session Data

=== "The Code"

    ```php
    // src/Controller/CartController.php
    <?php

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\HttpFoundation\Session\SessionInterface;
    use Symfony\Component\Routing\Attribute\Route;

    class CartController extends AbstractController
    {
        #[Route('/cart/add/{id}', name: 'cart_add', methods: ['POST'])]
        public function add(int $id, SessionInterface $session): Response
        {
            $cart = $session->get('cart', []);
            $cart[$id] = ($cart[$id] ?? 0) + 1;
            $session->set('cart', $cart);

            return $this->redirectToRoute('cart_show');
        }

        #[Route('/cart', name: 'cart_show', methods: ['GET'])]
        public function show(SessionInterface $session): Response
        {
            $cart = $session->get('cart', []);

            return $this->render('cart/show.html.twig', [
                'cart' => $cart,
            ]);
        }

        #[Route('/cart/clear', name: 'cart_clear', methods: ['POST'])]
        public function clear(SessionInterface $session): Response
        {
            $session->remove('cart');

            return $this->redirectToRoute('cart_show');
        }
    }
    ```

=== "The Explanation"

    - **`SessionInterface`** is injected by the container. **`get('cart', [])`** returns the value or the default.
    - **`set`** stores data. **`remove`** deletes a key. Data is serialized and persisted when the response is sent.
    - Session keys can be any string. Values must be serializable (arrays, objects implementing `Serializable`, etc.).

=== "The Terminal Output"

    ```bash
    # POST /cart/add/1 adds item 1 to cart
    # GET /cart shows current cart
    # POST /cart/clear clears the cart
    ```

---

## Flash Messages

**Flash messages** are stored in the session and removed after the next request. They are ideal for "Item added" or "Profile updated" feedback.

=== "The Code"

    ```php
    // src/Controller/ProductController.php
    <?php

    namespace App\Controller;

    use App\Repository\ProductRepository;
    use Doctrine\ORM\EntityManagerInterface;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class ProductController extends AbstractController
    {
        public function __construct(
            private ProductRepository $productRepository,
            private EntityManagerInterface $entityManager,
        ) {}

        #[Route('/product/{id}/delete', name: 'product_delete', methods: ['POST'])]
        public function delete(int $id): Response
        {
            $product = $this->productRepository->find($id);
            if (!$product) {
                throw $this->createNotFoundException();
            }

            $this->entityManager->remove($product);
            $this->entityManager->flush();

            $this->addFlash('success', 'Product deleted successfully.');

            return $this->redirectToRoute('product_list');
        }
    }
    ```

    ```twig
    {# templates/base.html.twig #}
    {% for message in app.flashes('success') %}
        <div class="alert alert-success">{{ message }}</div>
    {% endfor %}
    {% for message in app.flashes('error') %}
        <div class="alert alert-danger">{{ message }}</div>
    {% endfor %}
    ```

=== "The Explanation"

    - **`addFlash('success', '...')`** stores a message under the `success` key. It is available on the next request only.
    - **`app.flashes('success')`** in Twig returns all flash messages for that key and clears them.
    - Use different keys (`success`, `error`, `warning`) for different message types.

=== "The Terminal Output"

    ```bash
    # After delete, redirect shows the flash message once, then it disappears
    ```

---

## Session Configuration Options

| Option | Purpose |
|--------|---------|
| `cookieLifetime` | How long the session cookie lives (seconds) |
| `cookiePath` | Path scope for the cookie |
| `cookieSecure` | Only send over HTTPS (`true`, `false`, or `auto`) |
| `cookieSameSite` | `lax`, `strict`, or `none` for CSRF protection |
| `gcMaxLifetime` | How long session data is kept on the server |

!!! note "Session Handler"
    For production with multiple servers, use a shared backend like Redis (`session.handler.redis`) instead of the default file handler.

---

## Redis Session Handler (Production)

For production with multiple app servers, use Redis so sessions are shared across instances.

=== "The Code"

    ```php
    // config/packages/framework.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->session()
            ->enabled(true)
            ->handlerId('session.handler.redis')
            ->cookieSecure('auto')
            ->cookieSameSite('lax');
    };
    ```

    Install `symfony/redis` via Composer. The bundle registers `session.handler.redis` when Redis DSN is configured. Set `REDIS_URL` in `.env` (e.g. `redis://localhost:6379`).

=== "The Explanation"

    - **`RedisSessionHandler`** stores session data in Redis. All app servers share the same session store.
    - **`cookieSecure: auto`** sends the cookie only over HTTPS when the request is secure.
    - Install `symfony/redis` or configure Redis connection manually.

---

## Session Attributes and Best Practices

Session data is serialized. Store only serializable values: scalars, arrays, objects implementing `Serializable` or `__serialize`/`__unserialize`.

| Do | Do not |
|----|--------|
| Store user IDs, cart IDs, locale | Store large objects or entities |
| Use short keys and small values | Store sensitive data (passwords, tokens) |
| Use namespaced keys (`app.cart`) | Rely on session for critical state |

---

## Session Fixation and Security

Symfony regenerates the session ID on login by default when using `AbstractAuthenticator`. For custom login flows, call `$session->migrate(true)` to invalidate the old session and prevent fixation attacks.

=== "The Code"

    ```php
    // After successful login
    $session->migrate(true);
    $session->set('_security_main', serialize($token));
    ```

=== "The Explanation"

    - **`migrate(true)`** destroys the old session and creates a new one with a new ID.
    - **`cookieSameSite: lax`** or `strict` helps prevent CSRF. Use `none` only when cookies must be sent cross-site (e.g. embedded iframes).

---

## Testing Session Data

In functional tests, the session is available after the first request. Use `$client->getRequest()->getSession()` or access session through the container.

=== "The Code"

    ```php
    public function testCartPersistsAcrossRequests(): void
    {
        $client = static::createClient();
        $client->request('POST', '/cart/add/1');

        $session = $client->getRequest()->getSession();
        $cart = $session->get('cart', []);
        $this->assertArrayHasKey(1, $cart);
        $this->assertSame(1, $cart[1]);
    }
    ```

=== "The Explanation"

    - The test client simulates a browser. Session cookies are preserved between requests.
    - For login tests, use `$client->loginUser($user)` (when using Symfony's security test helpers).

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Storage** | Use Redis or database handler for multi-server deployments |
| **Cookie lifetime** | Match `cookieLifetime` to your security requirements; shorter for sensitive apps |
| **Cookie flags** | `cookieSecure: auto`, `cookieSameSite: lax` (or `strict`) |
| **Session size** | Keep session data small; avoid storing large objects |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Session lost on redirect | Ensure cookies are sent; check `cookiePath` and `cookieDomain` |
| "Session has been destroyed" | Session was regenerated or expired; user must log in again |
| Session not persisting across requests | Verify handler is configured; check Redis/DB connectivity |
| Flash messages not showing | Ensure `app.flashes()` is called in template; flash is cleared after first read |

!!! abstract "Session Debugging"
    Use `dump($session->all())` in a controller or the profiler's Session panel to inspect session contents.

---

## Summary

- **`SessionInterface`** provides `get`, `set`, and `remove` for key-value storage.
- **`addFlash`** stores one-time messages; **`app.flashes`** in Twig displays and clears them.
- Configure session handler and cookie options in `config/packages/framework.php`.
- Use **Redis** or database handler for production with multiple servers.
- Call **`session->migrate(true)`** after login to prevent session fixation.
