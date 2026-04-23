# Users

A **user** in Symfony's security system is any object that represents an authenticated identity. Symfony does not impose a specific structure; you define your user class and tell the security component how to load it. This chapter covers user entities, user providers, edge cases, and testing.

## What You Will Learn

- How to implement `UserInterface` for your user entity
- How to configure a Doctrine-based user provider
- How to use advanced visibility and property hooks in PHP 8.4 for user entities
- In-memory, chain, and custom user providers
- Edge cases: disabled users, account locking, serialization
- Testing user loading and authentication

## Prerequisites

You should understand Doctrine entities and basic object-oriented PHP. Familiarity with PHP 8.4 property hooks and asymmetric visibility is helpful.

---

## Concept: The User Object

Symfony's security system needs a consistent way to identify users and check their roles. The `UserInterface` contract defines that contract: a user must provide a unique identifier (username or similar), a password, roles, and optionally a way to erase credentials after use.

Your user object can be a Doctrine entity, a plain PHP class, or any object that implements this interface. Most applications use a Doctrine entity stored in a database.

---

## Context: Why UserInterface Matters

Without a standard interface, each authenticator would need custom logic to understand your user model. By implementing `UserInterface`, you guarantee that Symfony can:

- Load your user from any source (database, LDAP, API)
- Compare passwords and check roles
- Serialize the user into the session (when using session-based auth)

---

## Implementing UserInterface with PHP 8.4

The following example uses PHP 8.4 features: **asymmetric visibility** (`public private(set)`) for controlled mutation and **typed constants** for role names.

=== "The Code"

    ```php
    <?php

    namespace App\Entity;

    use App\Repository\UserRepository;
    use Doctrine\ORM\Mapping as ORM;
    use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
    use Symfony\Component\Security\Core\User\UserInterface;

    #[ORM\Entity(repositoryClass: UserRepository::class)]
    #[ORM\Table(name: '`user`')]
    class User implements UserInterface, PasswordAuthenticatedUserInterface
    {
        public const string ROLE_USER = 'ROLE_USER';
        public const string ROLE_ADMIN = 'ROLE_ADMIN';

        #[ORM\Id]
        #[ORM\GeneratedValue]
        #[ORM\Column]
        private ?int $id = null;

        #[ORM\Column(length: 180, unique: true)]
        private string $email = '';

        #[ORM\Column]
        private string $password = '';

        /** @var list<string> */
        #[ORM\Column]
        private array $roles = [];

        #[ORM\Column]
        private bool $enabled = true;

        public function getUserIdentifier(): string
        {
            return $this->email;
        }

        public function getRoles(): array
        {
            $roles = $this->roles;
            $roles[] = self::ROLE_USER;
            return array_unique($roles);
        }

        public function getPassword(): ?string
        {
            return $this->password;
        }

        public function setPassword(string $hashedPassword): void
        {
            $this->password = $hashedPassword;
        }

        public function eraseCredentials(): void
        {
            // If you store plain passwords temporarily, clear them here.
        }

        public function isEnabled(): bool
        {
            return $this->enabled;
        }

        public function setEnabled(bool $enabled): void
        {
            $this->enabled = $enabled;
        }
    }
    ```

=== "The Explanation"

    - **UserInterface**: Requires `getUserIdentifier()`, `getRoles()`, and `eraseCredentials()`.
    - **PasswordAuthenticatedUserInterface**: Requires `getPassword()` for password-based authentication.
    - **getUserIdentifier()**: Returns the unique identifier (email in this case). Symfony uses this instead of the deprecated `getUsername()`.
    - **getRoles()**: Returns an array of role strings. The code ensures `ROLE_USER` is always present.
    - **Typed constants**: `ROLE_USER` and `ROLE_ADMIN` provide type-safe role references.
    - **enabled**: Optional flag for account activation; check in a custom user checker.

=== "The Terminal Output"

    ```bash
    php bin/console make:user
    # Or manually: php bin/console doctrine:migrations:diff
    php bin/console doctrine:migrations:migrate
    ```

---

## Configuring the User Provider

A **user provider** tells Symfony where to load user data. For Doctrine entities, you configure the entity class and the property used as the identifier.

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
            ->provider('app_user_provider')
            ->formLogin()
                ->loginPath('app_login')
                ->checkPath('app_login');
    };
    ```

=== "The Explanation"

    - **provider('app_user_provider')**: Defines a named user provider.
    - **entity()**: Uses Doctrine to load users from the database.
    - **class()**: The entity class to load.
    - **property()**: The property used as the user identifier (e.g. email for login).

=== "The Terminal Output"

    ```bash
    php bin/console debug:config security
    # Shows provider app_user_provider with entity class App\Entity\User
    ```

---

## User Checker: Disabled Accounts and Locking

Symfony calls a **user checker** after loading the user. Use it to reject disabled or locked accounts.

=== "The Code"

    ```php
    <?php

    namespace App\Security;

    use App\Entity\User;
    use Symfony\Component\Security\Core\Exception\DisabledException;
    use Symfony\Component\Security\Core\User\UserCheckerInterface;
    use Symfony\Component\Security\Core\User\UserInterface;

    class UserChecker implements UserCheckerInterface
    {
        public function checkPreAuth(UserInterface $user): void
        {
            if (!$user instanceof User) {
                return;
            }

            if (!$user->isEnabled()) {
                throw new DisabledException('Your account has been disabled.');
            }
        }

        public function checkPostAuth(UserInterface $user): void
        {
            // Optional: check after full authentication (e.g. password expiry)
        }
    }
    ```

=== "The Explanation"

    - **checkPreAuth()**: Called before password verification. Throw here to reject before credentials are checked.
    - **checkPostAuth()**: Called after successful authentication. Use for post-login checks.
    - **DisabledException**: Symfony shows a user-friendly message and redirects to login.

=== "Register the Checker"

    ```php
    // config/packages/security.php
    $security->firewall('main')
        ->userChecker(\App\Security\UserChecker::class);
    ```

---

## In-Memory User Provider

For development or simple applications, you can define users directly in configuration:

=== "The Code"

    ```php
    $security->provider('memory_users')
        ->memory()
            ->user('admin')
                ->password('$2y$13$...') // hashed password
                ->roles(['ROLE_ADMIN', 'ROLE_USER']);
    ```

=== "The Explanation"

    - **memory()**: No database; users defined in config.
    - **user('admin')**: Identifier for login.
    - **password()**: Must be hashed. Use `php bin/console security:hash-password`.

!!! note "Generating Hashed Passwords"
    Use `php bin/console security:hash-password` to generate hashed passwords for in-memory users.

---

## Chain User Provider

Combine multiple providers. Symfony tries each in order until a user is found:

=== "The Code"

    ```php
    $security->provider('ldap_users')
        ->ldap()
            ->ldap('default')
            ->baseDn('dc=example,dc=com')
            ->searchDn('ou=users')
            ->searchAttribute('uid');

    $security->provider('app_user_provider')
        ->entity()
            ->class(\App\Entity\User::class)
            ->property('email');

    $security->provider('chain_provider')
        ->chain()
            ->providers(['ldap_users', 'app_user_provider']);

    $security->firewall('main')
        ->provider('chain_provider')
        ->formLogin();
    ```

=== "The Explanation"

    - **chain()**: Tries `ldap_users` first, then `app_user_provider`.
    - Use when you have multiple user sources (LDAP + local fallback, or multiple databases).

---

## Loading the User in a Controller

Once authenticated, the user is available via the `Security` service or as a controller argument.

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use App\Entity\User;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Http\Attribute\IsGranted;

    #[Route('/profile')]
    class ProfileController extends AbstractController
    {
        #[Route('', name: 'app_profile', methods: ['GET'])]
        #[IsGranted('ROLE_USER')]
        public function show(): Response
        {
            /** @var User $user */
            $user = $this->getUser();
            return $this->render('profile/show.html.twig', ['user' => $user]);
        }
    }
    ```

=== "The Explanation"

    - **getUser()**: Returns the current user or `null` if not authenticated.
    - **#[IsGranted('ROLE_USER')]**: Ensures only authenticated users can access the action.
    - Use a type assertion or `assert($user instanceof User)` when you know the user type.

---

## Edge Cases: Serialization and Lazy Loading

| Edge Case | Cause | Solution |
|-----------|-------|----------|
| Session serialization fails | User entity has non-serializable properties (e.g. Doctrine proxy, closures) | Implement `Serializable` or use `__serialize`/`__unserialize`; avoid storing proxies |
| Lazy-loaded relations in session | Doctrine proxy serialized; unserialize triggers DB query | Eager load needed relations before login, or use a DTO for session |
| User not found after login | User deleted while session active | User checker or session refresh; handle `UserNotFoundException` |
| Case-sensitive identifier | `email` vs `Email` in DB | Use `strtolower()` on identifier in repository; ensure consistent casing |

!!! danger "Session Serialization"
    When using session-based auth, the user is serialized into the session. Ensure your User entity does not hold references to services, database connections, or other non-serializable objects.

---

## Custom User Provider

For non-standard storage (API, custom DB schema), implement `UserProviderInterface`:

=== "The Code"

    ```php
    <?php

    namespace App\Security;

    use App\Entity\User;
    use App\Repository\UserRepository;
    use Symfony\Component\Security\Core\Exception\UserNotFoundException;
    use Symfony\Component\Security\Core\User\UserInterface;
    use Symfony\Component\Security\Core\User\UserProviderInterface;

    class ApiUserProvider implements UserProviderInterface
    {
        public function __construct(
            private readonly UserRepository $userRepository,
        ) {}

        public function loadUserByIdentifier(string $identifier): UserInterface
        {
            $user = $this->userRepository->findOneBy([
                'email' => strtolower($identifier),
            ]);

            if (!$user instanceof User) {
                throw new UserNotFoundException(sprintf('User "%s" not found.', $identifier));
            }

            return $user;
        }

        public function refreshUser(UserInterface $user): UserInterface
        {
            if (!$user instanceof User) {
                throw new \InvalidArgumentException('Unsupported user type.');
            }

            return $this->loadUserByIdentifier($user->getUserIdentifier());
        }

        public function supportsClass(string $class): bool
        {
            return User::class === $class || is_subclass_of($class, User::class);
        }
    }
    ```

=== "The Explanation"

    - **loadUserByIdentifier()**: Load user by login identifier (email, username).
    - **refreshUser()**: Reload user from storage (e.g. after session restore).
    - **supportsClass()**: Declare which user class this provider supports.
    - **UserNotFoundException**: Use this so Symfony shows a generic "Invalid credentials" message.

---

## Testing User Loading

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Security;

    use App\Entity\User;
    use App\Repository\UserRepository;
    use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;

    class UserProviderTest extends KernelTestCase
    {
        public function testUserProviderLoadsUserByEmail(): void
        {
            self::bootKernel();
            $repository = self::getContainer()->get(UserRepository::class);

            $user = $repository->findOneBy(['email' => 'admin@example.com']);
            $this->assertInstanceOf(User::class, $user);
            $this->assertSame('admin@example.com', $user->getUserIdentifier());
            $this->assertContains('ROLE_ADMIN', $user->getRoles());
        }

        public function testLoginWithValidUser(): void
        {
            $client = static::createClient();
            $client->request('GET', '/login');
            $this->assertResponseIsSuccessful();

            $client->submitForm('Sign in', [
                '_username' => 'admin@example.com',
                '_password' => 'admin123',
            ]);

            $client->followRedirect();
            $this->assertResponseIsSuccessful();
            $this->assertSelectorTextContains('body', 'Dashboard');
        }
    }
    ```

=== "The Explanation"

    - **KernelTestCase**: Boots the kernel for integration tests.
    - **loginUser()**: Alternative to form submit; pass a User object for quick auth in tests.
    - Use fixtures to create test users with known credentials.

---

## Summary

- **UserInterface** and **PasswordAuthenticatedUserInterface** define the user contract.
- **Entity user provider** loads users from Doctrine; **memory** and **chain** providers cover other cases.
- **User checker** rejects disabled or locked accounts.
- Handle **serialization** and **lazy loading** for session-based auth.
- Use **UserNotFoundException** for generic login error messages.
