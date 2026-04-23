# JWT Authentication

**JSON Web Tokens (JWT)** provide stateless authentication for APIs. Instead of storing the user in a session, the server issues a signed token containing claims (e.g. user identifier, roles, expiry). The client sends the token on each request; the server validates the signature and loads the user. This chapter covers production-ready JWT setup with LexikJWTAuthenticationBundle, token lifecycle, refresh tokens, and hardening.

## What You Will Learn

- How to install and configure LexikJWTAuthenticationBundle for Symfony 8
- How to set up login and API firewalls with JWT
- Token customization, expiry, and refresh strategies
- Production concerns: key storage, HTTPS, token invalidation
- Testing JWT-protected endpoints

## Prerequisites

You should understand [Authentication & Firewalls](authentication-firewalls.md), [Users](users.md), and stateless authentication. Basic knowledge of JWT structure (header, payload, signature) is helpful.

---

## Concept: JWT Authentication

A JWT has three parts: **header** (algorithm, type), **payload** (claims such as `sub`, `exp`, `iat`), and **signature**. The server signs the token with a private key; anyone with the public key can verify it. Because the token is self-contained, the server does not need to look up sessions. This makes JWT ideal for APIs, mobile apps, and microservices.

**Context:** Session-based auth requires server-side storage and does not scale well across multiple servers without sticky sessions. JWT is stateless: any server with the public key can validate the token. The trade-off is that tokens cannot be revoked easily until they expire (unless you use a blocklist or refresh tokens).

---

## Installation

=== "The Code"

    ```bash
    composer require lexik/jwt-authentication-bundle
    php bin/console lexik:jwt:generate-keypair
    ```

=== "The Explanation"

    - **lexik/jwt-authentication-bundle**: Provides JWT creation and validation for Symfony.
    - **lexik:jwt:generate-keypair**: Creates `config/jwt/private.pem` and `config/jwt/public.pem`. Use `--overwrite` to replace existing keys; `--skip-if-exists` to avoid errors when keys exist.
    - Requires `ext-openssl` and Symfony 6.4+.

=== "The Terminal Output"

    ```bash
    # Keys created in config/jwt/
    # Add config/jwt/ to .gitignore in production; store keys in secrets or env
    ```

---

## Environment and Bundle Configuration

=== "The Code"

    ```env
    # .env
    JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
    JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
    JWT_PASSPHRASE=
    ```

    ```php
    <?php

    // config/packages/lexik_jwt_authentication.php

    use Symfony\Config\LexikJwtAuthenticationConfig;

    return static function (LexikJwtAuthenticationConfig $config): void {
        $config->secretKey('%env(resolve:JWT_SECRET_KEY)%');
        $config->publicKey('%env(resolve:JWT_PUBLIC_KEY)%');
        $config->passPhrase('%env(JWT_PASSPHRASE)%');
        $config->tokenTtl(3600); // 1 hour
    };
    ```

=== "The Explanation"

    - **secretKey**: Used to sign tokens. Must be kept private.
    - **publicKey**: Used to verify tokens. Can be shared with API gateways.
    - **passPhrase**: Optional passphrase for the private key.
    - **tokenTtl**: Token lifetime in seconds. Shorter is more secure; longer reduces login frequency.

=== "The Terminal Output"

    ```bash
    php bin/console debug:config lexik_jwt_authentication
    # Shows key paths and token_ttl
    ```

---

## Security Configuration: Login and API Firewalls

!!! danger "Firewall Order"
    The `login` firewall must be defined **before** the `api` firewall. Otherwise `/api/login_check` will not be found.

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

        $security->firewall('login')
            ->pattern('^/api/login')
            ->stateless(true)
            ->jsonLogin()
                ->checkPath('/api/login_check')
                ->successHandler('lexik_jwt_authentication.handler.authentication_success')
                ->failureHandler('lexik_jwt_authentication.handler.authentication_failure');

        $security->firewall('api')
            ->pattern('^/api')
            ->stateless(true)
            ->jwt([]);

        $security->accessControl()
            ->path('^/api/login')
            ->roles('PUBLIC_ACCESS');
        $security->accessControl()
            ->path('^/api')
            ->roles('IS_AUTHENTICATED_FULLY');
    };
    ```

=== "The Explanation"

    - **login firewall**: Matches `/api/login`. Uses `jsonLogin` with Lexik's success/failure handlers to return a JWT on success or 401 on failure.
    - **api firewall**: Matches `/api`. Uses `jwt` authenticator to validate `Authorization: Bearer <token>`.
    - **PUBLIC_ACCESS**: Allows unauthenticated access to the login endpoint.
    - **IS_AUTHENTICATED_FULLY**: Requires a valid JWT for all other `/api` routes.

=== "The Terminal Output"

    ```bash
    php bin/console debug:router | grep login
    # api_login_check  POST  /api/login_check
    ```

---

## Routing for Login Check

The bundle does not auto-register the login check route. Add it explicitly:

=== "The Code"

    ```php
    <?php

    // config/routes.php

    use Symfony\Component\Routing\Loader\Configurator\RoutingConfigurator;

    return static function (RoutingConfigurator $routes): void {
        $routes->add('api_login_check', '/api/login_check')
            ->methods(['POST']);
    };
    ```

=== "The Explanation"

    - **api_login_check**: The path must match `checkPath` in the `jsonLogin` configuration.
    - POST only: The login form (JSON body) is submitted via POST.

---

## Obtaining and Using the Token

=== "The Code"

    ```bash
    curl -X POST -H "Content-Type: application/json" \
        https://localhost/api/login_check \
        -d '{"username":"admin@example.com","password":"secret"}'
    ```

=== "The Response"

    ```json
    {
        "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```

=== "Using the Token"

    ```bash
    curl -H "Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..." \
        https://localhost/api/products
    ```

=== "The Explanation"

    - **username** and **password**: Default JSON keys. Override with `username_path` and `password_path` in `jsonLogin` if your client sends different keys (e.g. `email`, `credentials.password`).
    - **Authorization: Bearer**: Standard header. The JWT authenticator extracts the token and validates it.
    - Store the token client-side (memory, secure storage). Send it on every API request until expiry.

---

## Customizing the JWT Payload

Add custom claims (e.g. roles, tenant ID) for use in your application:

=== "The Code"

    ```php
    <?php

    namespace App\Security;

    use Lexik\Bundle\JWTAuthenticationBundle\Services\JWTTokenManagerInterface;
    use Symfony\Component\Security\Core\User\UserInterface;

    class JwtPayloadEnhancer
    {
        public function __construct(
            private JWTTokenManagerInterface $jwtManager,
        ) {}

        public function createFromUser(UserInterface $user): string
        {
            $payload = [
                'roles' => $user->getRoles(),
                'email' => $user->getUserIdentifier(),
            ];
            if ($user instanceof \App\Entity\User) {
                $payload['tenant_id'] = $user->getTenantId();
            }

            return $this->jwtManager->createFromPayload($user, $payload);
        }
    }
    ```

    ```php
    // config/packages/lexik_jwt_authentication.php
    $config->encoder()
        ->service('App\Security\JwtPayloadEnhancer');
    ```

=== "The Explanation"

    - **createFromPayload**: Build a custom payload. Include only non-sensitive data; the token is base64-encoded, not encrypted.
    - **encoder service**: Override the default encoder to use your custom token creation logic.
    - Avoid storing secrets or large data in the payload; tokens are sent on every request.

---

## Production Hardening

!!! symfony8 "Production JWT Checklist"
    Use this checklist before deploying JWT authentication to production.

| Concern | Recommendation |
|---------|----------------|
| **Key storage** | Do not commit `config/jwt/` to version control. Use Symfony secrets, env vars, or a vault. Rotate keys periodically. |
| **HTTPS** | Always use HTTPS. Tokens in `Authorization` header are not exposed in URLs, but HTTPS prevents man-in-the-middle attacks. |
| **Token TTL** | Use short TTL (e.g. 15–60 minutes). Implement refresh tokens for long-lived sessions. |
| **Token invalidation** | Enable token blocklisting for logout. Use `lexik_jwt_authentication.events.authentication_success` to store tokens; check blocklist in a custom authenticator. |
| **CORS** | Configure CORS for your API domain. Do not use `*` for credentials. |
| **Apache** | Add `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1` to allow the `Authorization` header. |
| **Error messages** | Return generic "Invalid credentials" on login failure. Do not leak user existence. |

---

## Token Invalidation on Logout

By default, JWTs remain valid until expiry. To invalidate on logout, use the bundle's blocklist:

=== "The Code"

    ```php
    // config/packages/lexik_jwt_authentication.php
    $config->tokenExtractors()
        ->authorizationHeader()
            ->enabled(true);
    // Blocklist requires a storage (e.g. Redis, Doctrine)
    ```

    ```php
    // config/packages/security.php - logout for API
    $security->firewall('api')
        ->logout()
            ->path('/api/logout')
            ->handler('lexik_jwt_authentication.handler.logout');
    ```

=== "The Explanation"

    - **logout handler**: Invalidates the token (adds to blocklist) when the client calls `POST /api/logout` with the token.
    - Blocklist storage must be configured (Redis, database). See the bundle docs for `invalidate_token` configuration.
    - For stateless APIs without blocklist, short TTL is the primary revocation mechanism.

---

## Refresh Tokens (Optional)

For long-lived sessions without forcing re-login, use a refresh token flow:

=== "The Code"

    ```bash
    composer require gesdinet/jwt-refresh-token-bundle
    ```

    ```php
    // Refresh token: long-lived, stored server-side. Exchanged for new JWT.
    // See gesdinet/jwt-refresh-token-bundle documentation for setup.
    ```

=== "The Explanation"

    - **Access token**: Short-lived JWT (e.g. 15 min). Used for API requests.
    - **Refresh token**: Long-lived, stored in DB or Redis. Exchanged for a new access token when it expires.
    - The client sends the refresh token to `/api/token/refresh`; the server returns a new JWT. Revoke refresh tokens on logout or suspicious activity.

---

## Custom User Provider (Database-less)

For high-throughput APIs, avoid loading the user from the database on every request. Use a JWT user provider that builds the user from token claims:

=== "The Code"

    ```php
    <?php

    namespace App\Security;

    use App\Entity\User;
    use Symfony\Component\Security\Core\Exception\UserNotFoundException;
    use Symfony\Component\Security\Core\User\UserInterface;
    use Symfony\Component\Security\Core\User\UserProviderInterface;

    class JwtUserProvider implements UserProviderInterface
    {
        public function loadUserByIdentifier(string $identifier): UserInterface
        {
            // Called with 'sub' from JWT. Load from DB or create from claims.
            $user = $this->userRepository->findOneBy(['email' => $identifier]);
            if (!$user instanceof User) {
                throw new UserNotFoundException();
            }
            return $user;
        }

        public function refreshUser(UserInterface $user): UserInterface
        {
            return $this->loadUserByIdentifier($user->getUserIdentifier());
        }

        public function supportsClass(string $class): bool
        {
            return User::class === $class;
        }
    }
    ```

=== "The Explanation"

    - For a fully database-less provider, create a `User` object from JWT claims (e.g. `sub`, `email`, `roles`). No DB query per request.
    - Trade-off: user changes (role revocation, disable) are not reflected until token expiry. Use short TTL or a cache layer.

---

## Testing JWT Authentication

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Controller\Api;

    use App\Entity\User;
    use Lexik\Bundle\JWTAuthenticationBundle\Services\JWTTokenManagerInterface;
    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    class ProductApiTest extends WebTestCase
    {
        public function testApiRequiresAuthentication(): void
        {
            $client = static::createClient();
            $client->request('GET', '/api/products');
            $this->assertResponseStatusCodeSame(401);
        }

        public function testApiAcceptsValidToken(): void
        {
            $client = static::createClient();
            $user = $this->getContainer()->get('doctrine')->getRepository(User::class)->findOneBy(['email' => 'admin@example.com']);
            $jwtManager = $this->getContainer()->get(JWTTokenManagerInterface::class);
            $token = $jwtManager->create($user);

            $client->request('GET', '/api/products', [], [], [
                'HTTP_AUTHORIZATION' => 'Bearer ' . $token,
            ]);
            $this->assertResponseIsSuccessful();
        }
    }
    ```

=== "The Explanation"

    - **401**: Unauthenticated requests receive 401 Unauthorized.
    - **JWTTokenManagerInterface::create()**: Generates a token for the user. Use in tests to simulate authenticated requests.
    - Use fixtures to create a test user with known credentials.

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| 404 on `/api/login_check` | Login firewall after API firewall | Define `login` firewall before `api` in security config |
| 401 on valid token | Wrong key, expired token, or malformed header | Verify `JWT_PUBLIC_KEY`; check token expiry; ensure `Authorization: Bearer <token>` |
| Apache strips Authorization | Apache does not pass `Authorization` by default | Add `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1` |
| CORS preflight fails | Browser blocks cross-origin requests | Configure CORS in NelmioCorsBundle or framework config |
| Token too large | Too many claims | Minimize payload; use short role names |

!!! abstract "Related Chapters"
    - [Authentication & Firewalls](authentication-firewalls.md): Form login, JSON login, multi-firewall setup
    - [Two-Factor Authentication](two-factor-authentication.md): Add 2FA to JWT or form login flows

---

## Summary

- **LexikJWTAuthenticationBundle**: Install, generate keypair, configure `login` and `api` firewalls.
- **Login**: POST JSON with `username`/`password` to `/api/login_check`; receive JWT.
- **API**: Send `Authorization: Bearer <token>` on each request.
- **Production**: Short TTL, HTTPS, secure key storage, token blocklisting for logout.
- **Testing**: Use `JWTTokenManagerInterface::create()` to obtain tokens for tests.
