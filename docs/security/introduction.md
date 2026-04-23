# Security Introduction

Security in Symfony 8 is a layered system that handles two distinct concerns: **authentication** (who you are) and **authorization** (what you are allowed to do). This chapter introduces the concepts, architecture, configuration, and hardening practices that underpin Symfony's security component.

## What You Will Learn

- The difference between authentication and authorization
- How Symfony's security component is structured
- How to configure security in a Symfony 8 application
- The role of firewalls, authenticators, and voters
- End-to-end security flow from request to response
- A hardening checklist for production deployments
- Common auth patterns and when to use each

## Prerequisites

You should be comfortable with basic PHP classes, dependency injection, and the Symfony configuration system before reading this section.

---

## Concept: Authentication vs Authorization

Think of a building with a lobby and multiple floors. **Authentication** is the process of proving your identity at the front desk—you show your ID, and the guard verifies you are who you claim to be. **Authorization** is the process of checking whether you are allowed to enter a specific floor or room—even after you are authenticated, you may not have access to every area.

| Concern | Question Answered | Example |
|---------|-------------------|---------|
| Authentication | Who are you? | Login form, API token, OAuth |
| Authorization | What may you do? | Can this user edit this post? |

Symfony separates these concerns cleanly. Authenticators handle identity verification; voters and access control rules handle permission checks.

---

## Context: Why Symfony's Security Model Matters

Traditional PHP applications often mix authentication and authorization logic. A developer might check `if ($user->isAdmin())` scattered throughout controllers, or embed session checks in every page. This leads to:

- Inconsistent security (easy to forget a check)
- Hard-to-audit permission logic
- Tight coupling between business logic and security

Symfony's security component centralizes both concerns. You declare *who* can access *what* in configuration or dedicated voter classes, and the framework enforces it consistently. This makes it easier to reason about security and to audit your application.

---

## End-to-End Security Flow

Understanding how a request flows through the security system helps you debug issues and design correct configurations.

=== "The Flow"

    1. **Request arrives** – The HTTP kernel receives the request.
    2. **Firewall matching** – The request URL is matched against firewall patterns. The first matching firewall handles the request.
    3. **Authentication** – If the user is not yet authenticated, the firewall runs its authenticators (form login, JSON login, API token, etc.).
    4. **User loading** – The user provider loads the user entity from storage (database, LDAP, in-memory).
    5. **Token creation** – A security token is created and stored (in session for stateful firewalls, or discarded for stateless).
    6. **Authorization** – Access control rules and voters determine if the user may access the resource.
    7. **Controller execution** – If authorized, the controller runs; otherwise, an `AccessDeniedException` is thrown.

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
            ->lazy(true)
            ->provider('app_user_provider')
            ->formLogin()
                ->loginPath('app_login')
                ->checkPath('app_login')
                ->enableCsrf(true)
            ->logout()
                ->path('app_logout')
            ->rememberMe()
                ->secret('%kernel.secret%')
                ->lifetime(3600);

        $security->accessControl()
            ->path('^/admin')
            ->roles('ROLE_ADMIN');
        $security->accessControl()
            ->path('^/')
            ->roles('IS_AUTHENTICATED_FULLY');
    };
    ```

=== "The Explanation"

    - **passwordHasher**: Tells Symfony how to hash passwords for the `User` entity. The `auto` algorithm selects the best available (e.g. Argon2id).
    - **firewall('main')**: Defines a named firewall that protects your application. `lazy(true)` defers loading the user until needed.
    - **formLogin()**: Enables a traditional login form with CSRF protection.
    - **logout()** and **rememberMe()**: Standard session-based features.
    - **accessControl()**: Declares URL patterns and required roles. Requests to `/admin` require `ROLE_ADMIN`; all other paths require full authentication.

=== "The Terminal Output"

    ```bash
    php bin/console debug:config security
    # Shows full security configuration including firewalls and access control
    ```

---

## Security Architecture Overview

Symfony's security flow can be summarized as:

1. **Request arrives** – The firewall matches the request URL.
2. **Authentication** – If the user is not authenticated, the authenticator (e.g. form login) attempts to authenticate.
3. **User loaded** – The user provider loads the user entity from your storage (database, LDAP, etc.).
4. **Authorization** – Access control rules and voters determine if the user may access the resource.
5. **Response** – If authorized, the controller runs; otherwise, access is denied.

!!! note "Firewalls and User Providers"
    A **firewall** defines *how* authentication happens for a set of URLs. A **user provider** defines *where* user data comes from (e.g. Doctrine entity, in-memory users, LDAP).

---

## Common Authentication Patterns

| Pattern | Use Case | Firewall Config |
|---------|----------|-----------------|
| Form login | Traditional web app with sessions | `formLogin()`, `stateless(false)` |
| JSON login | SPA or API with username/password | `jsonLogin()`, `stateless(true)` |
| API token | Mobile apps, external integrations | Custom authenticator, `stateless(true)` |
| OAuth/OIDC | Single sign-on, social login | `oauth2()` or custom |
| LDAP | Enterprise directory integration | LDAP user provider, `formLogin()` |
| Remember me | Long-lived sessions | `rememberMe()` |

!!! symfony8 "Stateless vs Stateful"
    **Stateful** firewalls store the user in the session. Each request after login reuses the session. **Stateless** firewalls do not use sessions; each request must include credentials (e.g. Bearer token). Use stateless for APIs; use stateful for traditional web apps.

---

## Hardening Checklist

Use this checklist before deploying to production:

| Item | Action |
|------|--------|
| Password hasher | Use `auto` or `argon2id`; never store plain passwords |
| HTTPS | Enforce HTTPS; set `framework.session.cookie_secure` to `true` |
| Session cookie | Set `cookie_httponly`, `cookie_samesite` to `lazy` or `strict` |
| CSRF | Enable on all state-changing forms; use stateless CSRF for APIs with cookie auth |
| Access control | Deny by default; explicitly allow paths. Prefer `IS_AUTHENTICATED_FULLY` over `IS_AUTHENTICATED_REMEMBERED` for sensitive actions |
| Role hierarchy | Define minimal roles; avoid over-granting |
| Login throttling | Implement rate limiting on login to prevent brute force |
| Secrets | Never commit `APP_SECRET` or credentials; use Symfony secrets or env vars |
| Error messages | Do not leak user existence in login errors (e.g. "Invalid credentials" not "User not found") |
| Logging | Log authentication failures and access denials for audit |

!!! danger "Production Security"
    In production, set `APP_ENV=prod` and `APP_DEBUG=0`. Debug mode exposes sensitive information. Use `framework.session.cookie_secure: true` when serving over HTTPS.

---

## Edge Cases and Pitfalls

| Edge Case | Cause | Solution |
|-----------|-------|----------|
| User loads on every request | Lazy firewall disabled | Set `lazy(true)` on the firewall |
| 403 on AJAX requests | Session not sent with credentials | Use `credentials: 'include'` in fetch, or stateless auth |
| Remember me not working | Cookie domain/path mismatch | Configure `remember_me` cookie domain for subdomains |
| Access denied after login | Role not in hierarchy | Add role to `role_hierarchy` or ensure user has correct roles |
| CSRF fails on cached pages | Session-based token in cached HTML | Use stateless CSRF for cached forms |
| Multiple firewalls conflict | Overlapping patterns | Order firewalls; more specific patterns first |

---

## Testing Security

Symfony provides test utilities for security. Use `WebTestCase` and the security-aware client:

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Controller;

    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    class SecurityTest extends WebTestCase
    {
        public function testAdminPageRequiresAuthentication(): void
        {
            $client = static::createClient();
            $client->request('GET', '/admin');

            $this->assertResponseRedirects('/login');
        }

        public function testAdminPageRequiresAdminRole(): void
        {
            $client = static::createClient();
            $client->loginUser(
                (new \App\Entity\User(
                    id: 1,
                    email: 'user@example.com',
                    password: '',
                    roles: ['ROLE_USER'],
                ))
            );
            $client->request('GET', '/admin');

            $this->assertResponseStatusCodeSame(403);
        }
    }
    ```

=== "The Explanation"

    - **createClient()**: Creates a test client. Unauthenticated by default.
    - **loginUser()**: Authenticates with a user object. Use for role-based tests.
    - **assertResponseRedirects()**: Verifies redirect to login when unauthenticated.
    - **assertResponseStatusCodeSame(403)**: Verifies access denied for insufficient roles.

=== "The Terminal Output"

    ```bash
    php bin/phpunit tests/Controller/SecurityTest.php
    # OK (2 tests, 4 assertions)
    ```

---

## Enabling the Security Bundle

In a standard Symfony 8 application, the security bundle is enabled by default. If you need to verify or install it:

```bash
composer require symfony/security-bundle
```

The bundle registers the security system, authenticators, and integration with the HTTP kernel.

---

## Next Steps

- **Users**: Define your user entity and user provider.
- **Authentication & Firewalls**: Configure login methods and firewall behavior.
- **Authorization & Voters**: Implement fine-grained permission logic.
- **Passwords**: Hash and verify passwords securely.
- **CSRF**: Protect forms and APIs from cross-site request forgery, including stateless patterns.
