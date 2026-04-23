# Passwords

Symfony's password hashing system ensures that user passwords are stored securely. It uses the **PasswordHasher** component, which supports multiple algorithms (Argon2id, bcrypt) and automatically selects the best available. This chapter covers hashing, verification, migration strategies, edge cases, and testing.

## What You Will Learn

- How to hash and verify passwords in Symfony 8
- How to configure password hashers for your user entity
- How to migrate from weak algorithms to stronger ones
- Password strength validation and best practices
- Edge cases: empty passwords, migration failures
- Testing password hashing and verification

## Prerequisites

You should understand the User entity and the security configuration. Basic knowledge of password hashing concepts (salt, cost factor) is helpful.

---

## Concept: Password Hashing

Passwords must never be stored in plain text. A **hash** is a one-way function: given a password, you can compute a hash, but you cannot reverse the hash to recover the password. When a user logs in, you hash the submitted password and compare it to the stored hash. If they match, the password is correct.

Symfony uses **adaptive** algorithms (Argon2id, bcrypt) that include a cost factor, making brute-force attacks computationally expensive.

---

## Context: Why Symfony's Password Hasher Matters

PHP's built-in `password_hash()` works, but Symfony's component integrates with the security system: it automatically hashes passwords during registration and verifies them during login. It also supports **password migration**: when you upgrade to a stronger algorithm, Symfony can rehash passwords on successful login, gradually migrating your database.

---

## Configuring the Password Hasher

=== "The Code"

    ```php
    <?php

    // config/packages/security.php

    use Symfony\Config\SecurityConfig;

    return static function (SecurityConfig $security): void {
        $security->passwordHasher(\App\Entity\User::class, 'auto');
    };
    ```

=== "The Explanation"

    - **passwordHasher(User::class, 'auto')**: Tells Symfony to use the best available algorithm for the `User` entity. On PHP 8.2+, this typically selects Argon2id.
    - You can also use `'bcrypt'` or `'sodium'` explicitly, or a custom hasher service.

=== "The Terminal Output"

    ```bash
    php bin/console debug:config security password_hashers
    # App\Entity\User: auto
    ```

---

## Advanced Hasher Configuration

=== "The Code"

    ```php
    $security->passwordHasher(\App\Entity\User::class)
        ->algorithm('auto')
        ->cost(4)  // Argon2 memory cost (2^4 = 16 MiB)
        ->migrateFrom(['bcrypt', 'argon2i']);
    ```

=== "The Explanation"

    - **algorithm**: `auto` (best available), `argon2id`, `argon2i`, `bcrypt`, or `sodium`.
    - **cost**: Memory cost for Argon2. Higher is more secure but slower. Default is 65536 (2^16).
    - **migrateFrom**: List of old algorithms. On successful login, if the stored hash uses one of these, Symfony rehashes with the new algorithm and updates the user.

---

## Hashing a Password in Code

When creating or updating a user, use the `UserPasswordHasherInterface` to hash the plain password before storing it.

=== "The Code"

    ```php
    <?php

    namespace App\Controller\Registration;

    use App\Entity\User;
    use Doctrine\ORM\EntityManagerInterface;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;
    use Symfony\Component\Routing\Attribute\Route;

    class RegisterController extends AbstractController
    {
        #[Route('/register', name: 'app_register', methods: ['GET', 'POST'])]
        public function register(
            Request $request,
            UserPasswordHasherInterface $passwordHasher,
            EntityManagerInterface $entityManager,
        ): Response {
            $email = $request->request->getString('email');
            $plainPassword = $request->request->getString('password');

            if ($plainPassword === '') {
                return $this->render('registration/register.html.twig', [
                    'error' => 'Password is required.',
                ], new Response('', 422));
            }

            $user = new User();
            $user->setEmail($email);
            $hashedPassword = $passwordHasher->hashPassword($user, $plainPassword);
            $user->setPassword($hashedPassword);

            $entityManager->persist($user);
            $entityManager->flush();

            return $this->redirectToRoute('app_login');
        }
    }
    ```

=== "The Explanation"

    - **UserPasswordHasherInterface**: Injected by Symfony; uses the hasher configured for your User entity.
    - **hashPassword($user, $plainPassword)**: Returns the hashed string. The user object is passed so Symfony can apply entity-specific hasher configuration.
    - **setPassword($hashedPassword)**: Store only the hash, never the plain password.
    - **Empty password check**: Reject empty passwords before hashing to avoid edge cases.

=== "The Terminal Output"

    ```bash
    # After registration, the user can log in. The form login authenticator
    # verifies the password automatically using the same hasher.
    ```

---

## Verifying a Password

The form login and JSON login authenticators verify passwords automatically. If you need to verify manually (e.g. for a password change form):

=== "The Code"

    ```php
    <?php

    use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

    public function changePassword(
        User $user,
        string $currentPassword,
        string $newPassword,
        UserPasswordHasherInterface $passwordHasher,
    ): void {
        if (!$passwordHasher->isPasswordValid($user, $currentPassword)) {
            throw new \InvalidArgumentException('Current password is incorrect.');
        }

        $user->setPassword($passwordHasher->hashPassword($user, $newPassword));
    }
    ```

=== "The Explanation"

    - **isPasswordValid($user, $plainPassword)**: Returns `true` if the plain password matches the stored hash.
    - **hashPassword**: Use for the new password. The hasher will also trigger migration if configured.

---

## Password Migration (Rehashing)

When you upgrade to a stronger algorithm, existing hashes remain valid, but new logins can be rehashed. Enable migration in the password hasher config:

=== "The Code"

    ```php
    $security->passwordHasher(\App\Entity\User::class)
        ->algorithm('auto')
        ->migrateFrom(['bcrypt', 'argon2i']);
    ```

=== "The Explanation"

    - On each successful login, if the stored hash uses `bcrypt` or `argon2i`, Symfony rehashes the password with the new algorithm and updates the user.
    - Migration happens automatically during `isPasswordValid` when the password is correct. You must persist and flush the user after login for the update to be saved.
    - The form login authenticator handles this when using Doctrine: the user is loaded, validated, and the entity manager can persist changes. Ensure your user provider returns a managed entity.

!!! note "Migration Requires User Persistence"
    Password migration only works when your user entity is persisted (e.g. via Doctrine). The hasher updates the entity and you must flush the changes. The form login authenticator does this when using the entity user provider with Doctrine.

---

## Password Strength Validation

Use the Symfony Validator to enforce password strength:

=== "The Code"

    ```php
    <?php

    namespace App\Validator;

    use Symfony\Component\Validator\Constraint;

    #[\Attribute]
    class StrongPassword extends Constraint
    {
        public string $message = 'Password must be at least 12 characters and contain uppercase, lowercase, number, and special character.';
    }
    ```

    ```php
    <?php

    namespace App\Validator;

    use Symfony\Component\Validator\ConstraintValidator;
    use Symfony\Component\Validator\Exception\UnexpectedValueException;

    class StrongPasswordValidator extends ConstraintValidator
    {
        public function validate(mixed $value, Constraint $constraint): void
        {
            if (!$constraint instanceof StrongPassword) {
                return;
            }
            if (!\is_string($value)) {
                throw new UnexpectedValueException($value, 'string');
            }
            if (\strlen($value) < 12) {
                $this->context->buildViolation($constraint->message)->addViolation();
                return;
            }
            if (!preg_match('/[A-Z]/', $value) || !preg_match('/[a-z]/', $value)
                || !preg_match('/[0-9]/', $value) || !preg_match('/[^A-Za-z0-9]/', $value)) {
                $this->context->buildViolation($constraint->message)->addViolation();
            }
        }
    }
    ```

=== "Usage in Form"

    ```php
    $builder->add('plainPassword', PasswordType::class, [
        'constraints' => [new StrongPassword()],
        'mapped' => false,
    ]);
    ```

---

## Hashing from the Command Line

For creating initial users or testing, use the `security:hash-password` command:

=== "The Code"

    ```bash
    php bin/console security:hash-password
    # Enter password when prompted; output is the hash to store.
    ```

=== "The Explanation"

    - Use for in-memory users or seed data.
    - The command uses the default hasher; for entity-specific config, use `--user-class` if supported.

---

## Edge Cases and Pitfalls

| Edge Case | Cause | Solution |
|-----------|-------|----------|
| Migration not persisting | User not managed by Doctrine | Ensure user provider returns entity from repository; form login uses it |
| Empty password hashed | No validation before hash | Validate length and reject empty before `hashPassword` |
| Timing attack on verification | Early exit on length mismatch | Symfony's hasher uses constant-time comparison; do not add custom shortcuts |
| Cost too high | Server slow on login | Reduce Argon2 cost for development; use 4-5 for production |
| Legacy MD5/SHA hashes | Old system migration | Create custom hasher that verifies old format and rehashes; register as migratable |

!!! danger "Never Use Weak Algorithms"
    Do not use MD5, SHA1, or plain SHA-256 for passwords. They are too fast to compute and vulnerable to brute force. Use Argon2id or bcrypt only.

---

## Testing Password Hashing

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Security;

    use App\Entity\User;
    use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;
    use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

    class PasswordHasherTest extends KernelTestCase
    {
        public function testPasswordIsHashed(): void
        {
            self::bootKernel();
            $hasher = self::getContainer()->get(UserPasswordHasherInterface::class);
            $user = new User();
            $user->setEmail('test@example.com');

            $hash = $hasher->hashPassword($user, 'secret123');
            $this->assertNotSame('secret123', $hash);
            $this->assertStringStartsWith('$argon2id$', $hash);
        }

        public function testPasswordVerification(): void
        {
            self::bootKernel();
            $hasher = self::getContainer()->get(UserPasswordHasherInterface::class);
            $user = new User();
            $user->setEmail('test@example.com');
            $user->setPassword($hasher->hashPassword($user, 'secret123'));

            $this->assertTrue($hasher->isPasswordValid($user, 'secret123'));
            $this->assertFalse($hasher->isPasswordValid($user, 'wrong'));
        }

        public function testSamePasswordProducesDifferentHashes(): void
        {
            self::bootKernel();
            $hasher = self::getContainer()->get(UserPasswordHasherInterface::class);
            $user = new User();
            $user->setEmail('test@example.com');

            $hash1 = $hasher->hashPassword($user, 'secret123');
            $hash2 = $hasher->hashPassword($user, 'secret123');
            $this->assertNotSame($hash1, $hash2);
            $this->assertTrue($hasher->isPasswordValid($user, 'secret123'));
            $user->setPassword($hash1);
            $this->assertTrue($hasher->isPasswordValid($user, 'secret123'));
        }
    }
    ```

=== "The Explanation"

    - **KernelTestCase**: Boots the kernel to get the real hasher from the container.
    - **hashPassword**: Each call uses a new salt, so hashes differ. Both verify correctly.
    - **isPasswordValid**: Verifies the plain password against the stored hash.
