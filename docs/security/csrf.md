# CSRF Protection

**Cross-Site Request Forgery (CSRF)** is an attack where a malicious site tricks a user's browser into submitting a request to your application, using the user's existing session. CSRF protection ensures that forms and state-changing requests include a secret token that only your application can generate and validate. Symfony 8 supports both **session-based** and **stateless** CSRF protection.

## What You Will Learn

- How CSRF attacks work and why protection is needed
- How to enable CSRF on forms and APIs in Symfony 8
- How to use stateless CSRF for APIs and cached pages (Symfony 7.2+)
- End-to-end patterns: forms, AJAX, APIs
- When to use stateless vs session-based
- Testing CSRF protection

## Prerequisites

You should understand HTTP requests, sessions, and forms. Familiarity with the security component is helpful.

---

## Concept: CSRF Attacks

Imagine a user logged into your bank. A malicious site contains a hidden form that submits a transfer request to your bank's URL. When the user visits the malicious site, their browser automatically sends the request with the user's cookies (session). The bank sees a valid session and processes the transfer—without the user's consent.

CSRF protection prevents this by requiring a **token** that only your application can generate. The token is embedded in forms and validated on the server. A malicious site cannot obtain the token because of the same-origin policy.

---

## Context: Why Stateless CSRF Matters

Traditional CSRF protection stores the token in the session. This works for server-rendered forms with sessions, but it fails for:

- **APIs** that use tokens instead of sessions
- **Heavily cached pages** where the session may not be available
- **Long-lived forms** where the session might expire before submission

!!! symfony8 "Stateless CSRF in Symfony 8"
    Stateless CSRF (introduced in Symfony 7.2, improved in Symfony 8) validates tokens without server-side sessions. It uses a double-submit cookie pattern and Origin/Referer header validation. The token is stored in a cookie; JavaScript reads it and sends it in a header or form field. Ideal for cached pages and APIs with cookie-based auth.

---

## Session-Based CSRF (Forms)

For traditional form-based applications, Symfony enables CSRF by default when you use the Form component.

=== "The Code"

    ```php
    <?php

    namespace App\Form;

    use App\Entity\Post;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class PostType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('title')
                ->add('content')
                ->add('submit', SubmitType::class);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => Post::class,
                'csrf_protection' => true,
                'csrf_field_name' => '_token',
                'csrf_token_id' => 'post',
            ]);
        }
    }
    ```

=== "The Explanation"

    - **csrf_protection**: Enabled by default; set to `true` explicitly if needed.
    - **csrf_field_name**: The name of the hidden input in the form (default `_token`).
    - **csrf_token_id**: A unique identifier for this form type. Prevents token reuse across different forms.

=== "The Terminal Output"

    ```bash
    # The rendered form includes a hidden input:
    # <input type="hidden" name="_token" value="abc123...">
    ```

---

## Stateless CSRF Configuration (Symfony 7.2+)

!!! symfony8 "Stateless CSRF Configuration"
    Configure stateless CSRF in `config/packages/framework.php` (or `framework.yaml`). List the token IDs that use stateless validation. The Flex recipe adds this by default for `submit`, `authenticate`, and `logout`.

=== "The Code"

    ```php
    <?php

    // config/packages/framework.php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $config): void {
        $config->form()
            ->csrfProtection()
                ->tokenId('submit');

        $config->csrfProtection()
            ->statelessTokenIds(['submit', 'authenticate', 'logout']);
    };
    ```

=== "YAML Equivalent"

    ```yaml
    # config/packages/framework.yaml
    framework:
        form:
            csrf_protection:
                token_id: 'submit'
        csrf_protection:
            stateless_token_ids: ['submit', 'authenticate', 'logout']
    ```

=== "The Explanation"

    - **stateless_token_ids**: Token IDs that use stateless validation. No session lookup; validation uses cookie + header/form value match and Origin/Referer.
    - **token_id**: Default token ID for forms. Must be in `stateless_token_ids` for cached forms.
    - **check_header**: If `true`, also validates token from `X-CSRF-Token` or `X-XSRF-TOKEN` header (in addition to form field).
    - **cookie_name**: Name of the cookie (default `csrf-token`). The Stimulus controller reads this and sends it with requests.

=== "The Terminal Output"

    ```bash
    php bin/console debug:config framework csrf_protection
    # stateless_token_ids: [submit, authenticate, logout]
    ```

---

## How Stateless CSRF Works

1. **Origin/Referer validation**: The request must come from your domain. Configure `TrustedHosts` and proxy headers (`X-Forwarded-Host`, `Forwarded`) if behind a reverse proxy.
2. **Double-submit cookie**: A cookie contains a random value. The client (JavaScript) reads it and sends the same value in a header or form field. The server compares them.
3. **Stimulus controller**: Symfony's Flex recipe adds a `csrf_protection_controller` Stimulus controller that automatically attaches the token to fetch/XHR requests and forms. Ensure Stimulus is enabled.

!!! danger "Proxy Configuration"
    When behind a reverse proxy, configure `framework.trusted_proxies` and `framework.trusted_headers` so Symfony can determine the correct request URI and origin. Otherwise, Origin/Referer validation may fail.

---

## Generating and Validating Tokens Manually

=== "The Code"

    ```php
    <?php

    namespace App\Controller\Api;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Csrf\CsrfToken;
    use Symfony\Component\Security\Csrf\CsrfTokenManagerInterface;

    class ApiController extends AbstractController
    {
        #[Route('/api/csrf-token', name: 'api_csrf_token', methods: ['GET'])]
        public function getCsrfToken(CsrfTokenManagerInterface $csrfTokenManager): JsonResponse
        {
            $token = $csrfTokenManager->getToken('api_action')->getValue();
            return new JsonResponse(['csrf_token' => $token]);
        }

        #[Route('/api/action', name: 'api_action', methods: ['POST'])]
        public function performAction(Request $request, CsrfTokenManagerInterface $csrfTokenManager): JsonResponse
        {
            $tokenValue = $request->headers->get('X-CSRF-Token')
                ?? $request->headers->get('X-XSRF-TOKEN')
                ?? $request->request->get('_token');

            if (!$tokenValue || !$csrfTokenManager->isTokenValid(new CsrfToken('api_action', $tokenValue))) {
                return new JsonResponse(['error' => 'Invalid CSRF token'], 419);
            }

            return new JsonResponse(['status' => 'ok']);
        }
    }
    ```

=== "The Explanation"

    - **getToken('api_action')**: Generates a token for the given token ID. For stateless IDs, the token is stored in a cookie; validation checks cookie + submitted value.
    - **X-CSRF-Token** or **X-XSRF-TOKEN**: Common header names for API clients.
    - **isTokenValid()**: Validates the token. For stateless, checks signature/cookie match; for session-based, checks against stored value.
    - **419**: HTTP status for "Page Expired" / CSRF failure (not in standard but commonly used).

=== "The Terminal Output"

    ```bash
    curl -X GET http://localhost:8000/api/csrf-token
    # {"csrf_token":"abc123..."}

    curl -X POST http://localhost:8000/api/action -H "X-CSRF-Token: abc123..." -H "Cookie: csrf-token=abc123..."
    # {"status":"ok"}

    curl -X POST http://localhost:8000/api/action
    # {"error":"Invalid CSRF token"} (419 status)
    ```

---

## AJAX and Fetch with CSRF

For AJAX requests, send the token in a header. With stateless CSRF, the cookie is set automatically; you need to read it and send it:

=== "The Code"

    ```javascript
    // With stateless CSRF, the cookie is named csrf-token by default.
    // Read it and send in X-CSRF-Token header.
    function getCsrfToken() {
        const match = document.cookie.match(/csrf-token=([^;]+)/);
        return match ? decodeURIComponent(match[1]) : null;
    }

    fetch('/api/action', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'X-CSRF-Token': getCsrfToken(),
        },
        body: JSON.stringify({ data: 'value' }),
        credentials: 'same-origin',  // Include cookies
    });
    ```

=== "With Stimulus csrf_protection Controller"

    If you have `symfony/ux-turbo` or the csrf_protection Stimulus controller, it automatically adds the token to fetch requests. Ensure your HTML has:

    ```html
    <div data-controller="symfony--csrf-protection">
    ```

    Or the controller is loaded globally. Check the Flex recipe for your Symfony version.

---

## When to Use Stateless vs Session-Based CSRF

| Scenario | Approach |
|----------|----------|
| Server-rendered forms with sessions | Session-based CSRF (default) |
| APIs with Bearer tokens | Often no CSRF needed (token not sent automatically) |
| APIs with cookie-based auth | Stateless CSRF |
| Cached pages with forms | Stateless CSRF; embed token via cookie + JS |
| Forms that may outlive session | Stateless CSRF |

!!! danger "When to Skip CSRF"
    CSRF protects against requests that automatically include cookies. If your API uses Bearer tokens in the `Authorization` header (not cookies), CSRF is typically unnecessary—the malicious site cannot read the token. For cookie-based API auth, always use CSRF.

---

## Manual CSRF Validation (No Form Component)

When not using the Form component, validate the token manually:

=== "The Code"

    ```php
    <?php

    use Symfony\Component\Security\Csrf\CsrfToken;
    use Symfony\Component\Security\Csrf\CsrfTokenManagerInterface;

    public function __invoke(Request $request, CsrfTokenManagerInterface $csrfTokenManager): Response
    {
        $token = new CsrfToken('my_action', $request->request->getString('_token'));
        if (!$csrfTokenManager->isTokenValid($token)) {
            throw new AccessDeniedHttpException('Invalid CSRF token.');
        }
        // Proceed with the action
    }
    ```

=== "In Twig: Generate Token"

    ```twig
    <input type="hidden" name="_token" value="{{ csrf_token('my_action') }}">
    ```

---

## End-to-End Checklist

| Step | Action |
|------|--------|
| 1. Enable CSRF | `framework.csrf_protection.enabled: true` (default) |
| 2. Form token ID | Set `csrf_token_id` in form options; add to `stateless_token_ids` if cached |
| 3. Login form | Use `csrf_token('authenticate')` in login template |
| 4. API with cookie auth | Add `api_action` (or similar) to `stateless_token_ids`; provide token endpoint |
| 5. Proxy config | Set `trusted_proxies` and `trusted_headers` if behind proxy |
| 6. Stimulus | Enable csrf_protection controller for automatic header injection |

---

## Testing CSRF Protection

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Controller;

    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    class CsrfTest extends WebTestCase
    {
        public function testFormRequiresCsrfToken(): void
        {
            $client = static::createClient();
            $crawler = $client->request('GET', '/post/new');
            $form = $crawler->selectButton('Submit')->form();
            $form->remove('post[_token]');  // Remove CSRF token
            $client->submit($form);

            $this->assertResponseStatusCodeSame(422);
        }

        public function testValidCsrfTokenSucceeds(): void
        {
            $client = static::createClient();
            $crawler = $client->request('GET', '/post/new');
            $form = $crawler->selectButton('Submit')->form([
                'post[title]' => 'Test',
                'post[content]' => 'Content',
            ]);
            $client->submit($form);

            $this->assertResponseRedirects();
        }
    }
    ```

=== "The Explanation"

    - **remove('post[_token]')**: Simulates a request without the CSRF token. Should fail.
    - **submit($form)**: With token included (from crawler), submission should succeed.
    - For API tests, omit the `X-CSRF-Token` header to verify 419 response.
