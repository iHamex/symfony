# Authentication & Firewalls

A **firewall** in Symfony defines how authentication works for a set of URLs. It ties together an authenticator (e.g. form login, JSON login, API tokens) and a user provider. This chapter covers firewall configuration, common authenticators, auth patterns, edge cases, and testing.

## What You Will Learn

- How firewalls and authenticators work together
- How to configure form login, JSON login, and custom authenticators
- How to use lazy firewalls and stateless authentication
- Login throttling and brute-force protection
- Multi-firewall setups (web + API)
- Testing authentication flows

## Prerequisites

You should have read the Security Introduction and Users chapters. Understanding of HTTP requests, sessions, and dependency injection is assumed.

!!! abstract "Related Authentication Methods"
    For stateless API authentication with JSON Web Tokens, see [JWT Authentication](jwt-authentication.md). For an extra security layer after password login, see [Two-Factor Authentication](two-factor-authentication.md).

---

## Concept: Firewalls

A firewall is a named configuration block that applies to requests matching a URL pattern. When a request matches, the firewall:

1. Checks if the user is already authenticated
2. If not, runs the configured authenticator(s)
3. Loads the user via the user provider
4. Stores the user in the session (or keeps it stateless for APIs)

You can have multiple firewalls for different parts of your application (e.g. one for the main site, one for the API).

---

## Context: Why Firewalls Matter

Without firewalls, you would need to manually check authentication in every controller. Firewalls centralize this logic: you declare *how* authentication works once, and Symfony applies it consistently. This reduces bugs and makes it easy to add new authentication methods (e.g. OAuth, API tokens) without touching controller code.

---

## Form Login Firewall

The most common setup for web applications is form-based login with session storage.

=== "The Code"

    ```php
    <?php

    // config/packages/security.php

    use Symfony\Config\SecurityConfig;

    return static function (SecurityConfig $security): void {
        $security->passwordHasher(\App\Entity\User::class, 'auto');

        $security->provider('app_user_provider')
            ->entity()
                ->class(\App\Entity\User::class)
                ->property('email');

        $security->firewall('main')
            ->pattern('^/(?!api|login)')
            ->lazy(true)
            ->provider('app_user_provider')
            ->formLogin()
                ->loginPath('app_login')
                ->checkPath('app_login')
                ->enableCsrf(true)
                ->usernameParameter('_username')
                ->passwordParameter('_password')
            ->logout()
                ->path('app_logout')
            ->rememberMe()
                ->secret('%kernel.secret%')
                ->lifetime(3600);
    };
    ```

=== "The Explanation"

    - **pattern('^/(?!api|login)')**: Matches all URLs except those starting with `/api` or `/login`. The API uses a separate stateless firewall.
    - **lazy(true)**: Defers loading the user from the session until it is actually needed. Improves performance for public pages.
    - **formLogin()**: Enables the form login authenticator. `loginPath` is where unauthenticated users are redirected; `checkPath` is where the form is submitted.
    - **enableCsrf(true)**: Enables CSRF protection on the login form.
    - **usernameParameter** and **passwordParameter**: Form field names (defaults `_username`, `_password`).
    - **logout()** and **rememberMe()**: Standard session-based features.

=== "The Terminal Output"

    ```bash
    php bin/console debug:config security firewall
    # main:
    #   pattern: ^/(?!api|login)
    #   lazy: true
    #   form_login: ...
    ```

---

## Login Controller and Template

The login form submits to `app_login`. The authenticator handles the POST; you only need to render the form for GET requests.

=== "The Code"

    ```php
    <?php

    namespace App\Controller\Security;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Http\Authentication\AuthenticationUtils;

    class LoginController extends AbstractController
    {
        #[Route('/login', name: 'app_login', methods: ['GET', 'POST'])]
        public function login(AuthenticationUtils $authenticationUtils): Response
        {
            if ($this->getUser()) {
                return $this->redirectToRoute('app_home');
            }

            $error = $authenticationUtils->getLastAuthenticationError();
            $lastUsername = $authenticationUtils->getLastUsername();

            return $this->render('security/login.html.twig', [
                'last_username' => $lastUsername,
                'error' => $error,
            ]);
        }
    }
    ```

=== "Login Template"

    ```twig
    {# templates/security/login.html.twig #}
    {% extends 'base.html.twig' %}

    {% block body %}
    <form method="post" action="{{ path('app_login') }}">
        {% if error %}
            <div class="alert alert-danger">{{ error.messageKey|trans(error.messageData, 'security') }}</div>
        {% endif %}

        <label for="username">Email</label>
        <input type="email" name="_username" id="username" value="{{ last_username }}" required autofocus>

        <label for="password">Password</label>
        <input type="password" name="_password" id="password" required>

        <input type="hidden" name="_csrf_token" value="{{ csrf_token('authenticate') }}">

        <button type="submit">Sign in</button>
    </form>
    {% endblock %}
    ```

=== "The Explanation"

    - **AuthenticationUtils**: Provides the last authentication error and the last username (for pre-filling the form after a failed attempt).
    - **csrf_token('authenticate')**: Required when `enableCsrf(true)`. The token ID must match the firewall's CSRF configuration.
    - The controller renders the form; the form login listener intercepts POST requests and performs authentication.

---

## JSON Login for APIs

For API clients, use the JSON login authenticator. It reads credentials from the request body and returns JSON responses.

=== "The Code"

    ```php
    <?php

    // config/packages/security.php (add API firewall)

    $security->firewall('api')
        ->pattern('^/api')
        ->stateless(true)
        ->provider('app_user_provider')
        ->jsonLogin()
            ->checkPath('/api/login')
            ->usernamePath('username')
            ->passwordPath('password');
    ```

=== "The Explanation"

    - **stateless(true)**: No session; each request must include credentials (e.g. Bearer token) or the client must call `/api/login` to obtain a token.
    - **jsonLogin()**: Expects a JSON body like `{"username": "user@example.com", "password": "secret"}`.
    - **checkPath**: The URL that accepts login requests.
    - **usernamePath** and **passwordPath**: JSON paths for credentials (default `username`, `password`).

=== "The Terminal Output"

    ```bash
    curl -X POST http://localhost:8000/api/login \
      -H "Content-Type: application/json" \
      -d '{"username":"user@example.com","password":"secret"}'
    # 200 OK with token or user data, or 401 on failure
    ```

!!! note "JSON Login and Sessions"
    JSON login typically returns a token (JWT, API key) that the client sends in subsequent requests. Symfony's built-in JSON login stores the user in the session by default unless the firewall is stateless. For stateless APIs, pair with a custom success handler that returns a token.

---

## Custom Authenticators

For custom authentication logic (e.g. API keys, magic links), create an authenticator that implements `AuthenticatorInterface`.

=== "The Code"

    ```php
    <?php

    namespace App\Security;

    use App\Entity\User;
    use App\Repository\UserRepository;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
    use Symfony\Component\Security\Core\Exception\AuthenticationException;
    use Symfony\Component\Security\Http\Authenticator\AbstractAuthenticator;
    use Symfony\Component\Security\Http\Authenticator\Passport\Badge\UserBadge;
    use Symfony\Component\Security\Http\Authenticator\Passport\Passport;
    use Symfony\Component\Security\Http\Authenticator\Passport\SelfValidatingPassport;

    class ApiKeyAuthenticator extends AbstractAuthenticator
    {
        public function __construct(
            private readonly UserRepository $userRepository,
        ) {}

        public function supports(Request $request): ?bool
        {
            return $request->headers->has('X-Api-Key');
        }

        public function authenticate(Request $request): Passport
        {
            $apiKey = $request->headers->get('X-Api-Key');
            if (!\is_string($apiKey) || $apiKey === '') {
                throw new AuthenticationException('Invalid API key.');
            }

            $user = $this->userRepository->findOneBy(['apiKey' => $apiKey]);
            if (!$user instanceof User) {
                throw new AuthenticationException('Invalid API key.');
            }

            return new SelfValidatingPassport(
                new UserBadge($user->getUserIdentifier(), fn () => $user)
            );
        }

        public function onAuthenticationSuccess(Request $request, TokenInterface $token, string $firewallName): ?Response
        {
            return null;
        }

        public function onAuthenticationFailure(Request $request, AuthenticationException $exception): ?Response
        {
            return new Response(json_encode(['error' => 'Unauthorized']), 401, [
                'Content-Type' => 'application/json',
            ]);
        }
    }
    ```

=== "Register in Firewall"

    ```php
    $security->firewall('api')
        ->pattern('^/api')
        ->stateless(true)
        ->customAuthenticators([\App\Security\ApiKeyAuthenticator::class]);
    ```

=== "The Explanation"

    - **supports()**: Return `true` when this authenticator should run (e.g. when `X-Api-Key` header is present).
    - **authenticate()**: Load the user and return a `Passport`. `SelfValidatingPassport` skips password verification.
    - **UserBadge**: Second argument can be a callable that loads the user (avoids loading in `supports`).
    - **onAuthenticationFailure()**: Return a custom response (e.g. JSON) for API clients.

---

## Login Throttling (Brute-Force Protection)

Limit failed login attempts to prevent brute-force attacks. Use the `LoginThrottlingListener` or a custom solution.

=== "The Code"

    ```php
    <?php

    namespace App\EventListener;

    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
    use Symfony\Component\HttpFoundation\RateLimiter\RequestRateLimiterInterface;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpKernel\Event\RequestEvent;
    use Symfony\Component\HttpKernel\Exception\TooManyRequestsHttpException;
    use Symfony\Component\HttpKernel\KernelEvents;
    use Symfony\Component\RateLimiter\RateLimiterFactory;

    #[AsEventListener(event: KernelEvents::REQUEST, priority: 5)]
    class LoginThrottlingListener
    {
        public function __construct(
            private readonly RateLimiterFactory $loginLimiter,
        ) {}

        public function __invoke(RequestEvent $event): void
        {
            $request = $event->getRequest();
            if ($request->getPathInfo() !== '/login' || !$request->isMethod('POST')) {
                return;
            }

            $limiter = $this->loginLimiter->create(
                $request->getClientIp() ?? 'unknown'
            );

            if (!$limiter->consume(1)->isAccepted()) {
                throw new TooManyRequestsHttpException(
                    60,
                    'Too many login attempts. Please try again later.'
                );
            }
        }
    }
    ```

=== "Rate Limiter Config"

    ```php
    // config/packages/rate_limiter.php
    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $config): void {
        $config->rateLimiter('login')
            ->policy('fixed_window')
            ->limit(5)
            ->interval('1 minute');
    };
    ```

=== "The Explanation"

    - **RateLimiterFactory**: Create a limiter per client IP.
    - **consume(1)**: Consume one token. Reject if over limit.
    - **TooManyRequestsHttpException**: Returns 429; client should retry after `Retry-After`.

!!! danger "Login Throttling"
    Always implement throttling on login endpoints. Without it, attackers can try thousands of passwords per minute.

---

## Multi-Firewall Setup: Web + API

Use separate firewalls for web (session) and API (stateless):

=== "The Code"

    ```php
    $security->firewall('main')
        ->pattern('^/(?!api)')
        ->lazy(true)
        ->provider('app_user_provider')
        ->formLogin()
            ->loginPath('app_login')
            ->checkPath('app_login')
        ->logout()
            ->path('app_logout');

    $security->firewall('api')
        ->pattern('^/api')
        ->stateless(true)
        ->provider('app_user_provider')
        ->customAuthenticators([\App\Security\ApiKeyAuthenticator::class]);
    ```

=== "The Explanation"

    - **main**: Session-based; form login. Pattern excludes `/api`.
    - **api**: Stateless; API key or JWT. No session.
    - Firewall order matters: more specific patterns (e.g. `^/api`) should be defined before broader ones if the config format requires it. Symfony evaluates firewalls in order; first match wins.

---

## OAuth2 and OpenID Connect (OIDC) Practical Walkthrough

OAuth 2.0 delegates authentication to an external provider (Google, GitHub, Keycloak). **OpenID Connect (OIDC)** adds an identity layer: the provider returns an ID token with user claims. Symfony supports both via the Security component and optional bundles.

!!! symfony8 "Native OIDC in Symfony 6.3+"
    Symfony 6.3+ includes `OidcUserInfoTokenHandler` and `OidcTokenHandler` for validating OIDC tokens. Use them with the access token authenticator for API and SPA flows.

---

### OAuth2 Authorization Code Flow (Web)

Use **knpu/oauth2-client-bundle** for the Authorization Code flow. The user is redirected to the provider, signs in, and is redirected back with an authorization code. Your app exchanges it for tokens.

=== "The Code"

    ```bash
    composer require knpuniversity/oauth2-client-bundle
    ```

    ```php
    // config/packages/knpu_oauth2_client.php
    <?php

    use KnpU\OAuth2ClientBundle\DependencyInjection\KnpUOAuth2ClientExtension;

    return [
        'knpu_oauth2_client' => [
            'clients' => [
                'google' => [
                    'type' => 'google',
                    'client_id' => '%env(GOOGLE_CLIENT_ID)%',
                    'client_secret' => '%env(GOOGLE_CLIENT_SECRET)%',
                    'redirect_route' => 'oauth2_check_google',
                    'redirect_params' => [],
                ],
            ],
        ],
    ];
    ```

    ```php
    // config/routes.php
    use Symfony\Component\Routing\Loader\Configurator\RoutingConfigurator;

    return static function (RoutingConfigurator $routes): void {
        $routes->import('@KnpUOAuth2ClientBundle/Resources/config/routes.php');
    };
    ```

    ```php
    // src/Controller/Security/OAuthController.php
    <?php

    namespace App\Controller\Security;

    use KnpU\OAuth2ClientBundle\Client\ClientRegistry;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\RedirectResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class OAuthController extends AbstractController
    {
        #[Route('/connect/google', name: 'oauth2_connect_google')]
        public function connectGoogle(ClientRegistry $registry): RedirectResponse
        {
            return $registry->getClient('google')->redirect(
                ['email', 'profile'],
                []
            );
        }

        #[Route('/connect/google/check', name: 'oauth2_check_google')]
        public function checkGoogle(ClientRegistry $registry): Response
        {
            $client = $registry->getClient('google');
            $accessToken = $client->getAccessToken();

            $resourceOwner = $client->fetchUserFromToken($accessToken);
            $email = $resourceOwner->getEmail();

            // Load or create user from $email; then log in
            // $this->getUser() will be set after authenticator runs
            return $this->redirectToRoute('app_home');
        }
    }
    ```

    ```php
    // Authenticator to create/login user from OAuth
    // src/Security/GoogleAuthenticator.php
    <?php

    namespace App\Security;

    use App\Entity\User;
    use App\Repository\UserRepository;
    use KnpU\OAuth2ClientBundle\Client\ClientRegistry;
    use KnpU\OAuth2ClientBundle\Security\Authenticator\OAuth2Authenticator;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Security\Http\Authenticator\Passport\Badge\UserBadge;
    use Symfony\Component\Security\Http\Authenticator\Passport\Passport;
    use Symfony\Component\Security\Http\Authenticator\Passport\SelfValidatingPassport;

    class GoogleAuthenticator extends OAuth2Authenticator
    {
        public function __construct(
            private readonly ClientRegistry $clientRegistry,
            private readonly UserRepository $userRepository,
            private readonly \Symfony\Component\Routing\Generator\UrlGeneratorInterface $urlGenerator,
        ) {}

        public function supports(Request $request): ?bool
        {
            return $request->attributes->get('_route') === 'oauth2_check_google';
        }

        public function authenticate(Request $request): Passport
        {
            $client = $this->clientRegistry->getClient('google');
            $accessToken = $this->fetchAccessToken($client);
            $resourceOwner = $client->fetchUserFromToken($accessToken);

            $user = $this->userRepository->findOneBy(['email' => $resourceOwner->getEmail()])
                ?? $this->createUser($resourceOwner);

            return new SelfValidatingPassport(
                new UserBadge($user->getUserIdentifier(), fn () => $user)
            );
        }

        private function createUser($resourceOwner): User
        {
            $user = new User();
            $user->setEmail($resourceOwner->getEmail());
            $user->setName($resourceOwner->getName());
            // Set random password; user logs in via OAuth
            $user->setPassword('');
            $this->userRepository->save($user, true);
            return $user;
        }

        public function onAuthenticationSuccess(Request $request, $user, string $firewallName): ?Response
        {
            return new RedirectResponse($this->urlGenerator->generate('app_home'));
        }
    }
    ```

    ```php
    // config/packages/security.php - add OAuth2 authenticator to main firewall
    $security->firewall('main')
        ->pattern('^/(?!api)')
        ->lazy(true)
        ->provider('app_user_provider')
        ->customAuthenticators([\App\Security\GoogleAuthenticator::class])
        ->formLogin()
            ->loginPath('app_login')
            ->checkPath('app_login');
    ```

=== "The Explanation"

    - **connectGoogle**: Redirects to Google's authorization URL. User approves and is sent back to `oauth2_check_google`.
    - **checkGoogle**: Receives the callback. The authenticator exchanges the code for a token and loads/creates the user.
    - **GoogleAuthenticator**: Extends `OAuth2Authenticator`; implements `supports`, `authenticate`, and `onAuthenticationSuccess`.
    - Configure `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in `.env` from the Google Cloud Console.

---

### OpenID Connect (OIDC) for APIs

For API clients that send Bearer tokens (e.g. from Keycloak, Auth0), use Symfony's built-in **access token** authenticator with **OidcUserInfoTokenHandler** or **OidcTokenHandler**. No custom authenticator is required.

=== "The Code"

    ```php
    // config/packages/security.php
    <?php

    use Symfony\Config\SecurityConfig;

    return static function (SecurityConfig $security): void {
        $security->provider('oidc_provider')
            ->oidc()
                ->issuer('https://your-oidc-provider.com/realms/myapp');

        $security->firewall('api')
            ->pattern('^/api')
            ->stateless(true)
            ->provider('oidc_provider')
            ->accessToken()
                ->tokenHandler('oidc_userinfo');
    };
    ```

    ```php
    // Alternative: OidcUserInfoTokenHandler with userinfo URL only
    $security->firewall('api')
        ->pattern('^/api')
        ->stateless(true)
        ->provider('oidc_provider')
        ->accessToken()
            ->tokenHandler('oidc_userinfo')
            ->oidcUserInfo('https://your-oidc-provider.com/realms/myapp/protocol/openid-connect/userinfo');
    ```

    ```php
    // OidcTokenHandler: validate JWT locally (no userinfo call per request)
    $security->firewall('api')
        ->pattern('^/api')
        ->stateless(true)
        ->provider('oidc_provider')
        ->accessToken()
            ->tokenHandler('oidc')
            ->oidc()
                ->issuer('https://your-oidc-provider.com/realms/myapp')
                ->clientId('%env(OIDC_CLIENT_ID)%')
                ->clientSecret('%env(OIDC_CLIENT_SECRET)%');
    ```

    ```php
    // Custom user provider: map OIDC claims to your User entity
    $security->provider('oidc_user_provider')
        ->entity()
            ->class(\App\Entity\User::class)
            ->property('email');

    // Use a custom OIDC user loader that finds User by sub/email from token
    // See Symfony docs: security/access_token.html
    ```

=== "The Explanation"

    - **accessToken()**: Enables the access token authenticator. It reads the `Authorization: Bearer <token>` header.
    - **OidcUserInfoTokenHandler**: Calls the provider's `/userinfo` endpoint to validate the token and fetch claims. Returns an `OidcUser` by default.
    - **OidcTokenHandler**: Validates the JWT locally (signature, expiry, issuer). Avoids a network call per request; use when you have the provider's JWKS.
    - **issuer**: Must match the `iss` claim. The handler discovers `.well-known/openid-configuration` from the issuer URL.
    - For custom `User` entities, implement a user provider that loads by the OIDC `sub` or `email` claim.

!!! note "OIDC vs OAuth2"
    OAuth2 grants access; OIDC adds identity. An OIDC token contains claims like `sub`, `email`, `name`. Use OIDC when you need to know *who* the user is, not just that they are authorized.

---

## Edge Cases and Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Redirect loop on login | `checkPath` requires auth; user redirected to login | Exclude login path from access control: `path('^/(?!login)')` |
| 403 after successful login | Default target path requires role user lacks | Set `default_target_path` and `failure_path` in formLogin |
| JSON login returns 401 | Wrong JSON structure or content-type | Ensure `Content-Type: application/json` and `username`/`password` keys |
| Custom authenticator never runs | Another authenticator handles first | Check `supports()`; ensure only one authenticator matches |
| Session lost on redirect | Cookie domain/path wrong | Configure `framework.session` for your domain |
| Lazy firewall loads user on public page | `getUser()` or `isGranted()` called | Lazy only defers until first access; avoid calling on public pages |

---

## Testing Authentication

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Controller;

    use App\Entity\User;
    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    class LoginTest extends WebTestCase
    {
        public function testLoginPageLoads(): void
        {
            $client = static::createClient();
            $client->request('GET', '/login');
            $this->assertResponseIsSuccessful();
            $this->assertSelectorExists('form[action*="login"]');
        }

        public function testLoginWithInvalidCredentials(): void
        {
            $client = static::createClient();
            $crawler = $client->request('GET', '/login');
            $form = $crawler->selectButton('Sign in')->form([
                '_username' => 'wrong@example.com',
                '_password' => 'wrong',
            ]);
            $client->submit($form);
            $this->assertResponseRedirects();
            $client->followRedirect();
            $this->assertSelectorExists('.alert-danger');
        }

        public function testAuthenticatedUserRedirectedFromLogin(): void
        {
            $client = static::createClient();
            $user = new User();
            $user->setEmail('admin@example.com');
            // ... set up user with repository or fixture
            $client->loginUser($user);
            $client->request('GET', '/login');
            $this->assertResponseRedirects('/');
        }
    }
    ```

=== "The Explanation"

    - **loginUser($user)**: Authenticates with a User object. Use for testing protected pages.
    - **submit($form)**: Submits the login form. Ensure CSRF token is included (Symfony adds it automatically when using `selectButton`).
    - Use fixtures or a test database to create users with known credentials.

---

## Next Steps

- **[JWT Authentication](jwt-authentication.md)**: Stateless API auth with Bearer tokens.
- **[Two-Factor Authentication](two-factor-authentication.md)**: Add TOTP or email codes after password login.
