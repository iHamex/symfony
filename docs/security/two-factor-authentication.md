# Two-Factor Authentication

**Two-factor authentication (2FA)** adds a second verification step after password login. Users must provide something they know (password) and something they have (a code from an app or device). This chapter covers SchebTwoFactorBundle with TOTP (Google Authenticator–compatible), trusted devices, backup codes, brute-force protection, and production hardening.

## What You Will Learn

- How to install and configure SchebTwoFactorBundle for Symfony 8
- How to implement TOTP 2FA with the User entity
- Enabling 2FA for users and generating QR codes
- Trusted devices and backup codes
- Production concerns: brute-force protection, time drift, recovery flows
- Testing 2FA flows

## Prerequisites

You should understand [Authentication & Firewalls](authentication-firewalls.md), [Users](users.md), and form-based login. Basic knowledge of TOTP (Time-based One-Time Password) is helpful.

---

## Concept: Two-Factor Authentication

2FA reduces the risk of account takeover when passwords are compromised. After the user enters a correct password, the system requires a second factor: typically a 6-digit code from an authenticator app (TOTP) or sent via email/SMS. The code changes every 30 seconds (TOTP) or is single-use (email/SMS).

**Context:** Password-only authentication is vulnerable to phishing, credential stuffing, and data breaches. 2FA significantly raises the bar for attackers. TOTP is preferred over SMS because it is not vulnerable to SIM swapping.

---

## Installation

=== "The Code"

    ```bash
    composer require scheb/2fa-bundle
    composer require scheb/2fa-totp
    composer require scheb/2fa-trusted-device
    composer require scheb/2fa-backup-code
    ```

=== "The Explanation"

    - **scheb/2fa-bundle**: Core bundle. Requires Symfony 7.4+ or 8.x.
    - **scheb/2fa-totp**: TOTP support (Google Authenticator, FreeOTP, Authy).
    - **scheb/2fa-trusted-device**: Skip 2FA on trusted devices for a configurable period.
    - **scheb/2fa-backup-code**: One-time backup codes for account recovery.
    - Flex registers the bundle automatically.

=== "The Terminal Output"

    ```bash
    # Bundle registered in config/bundles.php
    # Config file created: config/packages/scheb_2fa.yaml
    ```

---

## Routes Configuration

The 2FA form and check routes must be within the firewall's URL pattern.

=== "The Code"

    ```yaml
    # config/routes/scheb_2fa.yaml

    2fa_login:
        path: /2fa
        controller: scheb_two_factor.form_controller::form

    2fa_login_check:
        path: /2fa_check
    ```

=== "The Explanation"

    - **2fa_login**: Renders the 2FA code entry form. Users are redirected here after successful password authentication.
    - **2fa_login_check**: Receives the form submission. The bundle validates the code.
    - Paths must match the firewall pattern (e.g. not under `/api` if the API uses JWT).

---

## Security Configuration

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
            ->pattern('^/(?!api)')
            ->lazy(true)
            ->provider('app_user_provider')
            ->formLogin()
                ->loginPath('app_login')
                ->checkPath('app_login')
            ->logout()
                ->path('app_logout')
            ->twoFactor()
                ->authFormPath('2fa_login')
                ->checkPath('2fa_login_check');

        $security->accessControl()
            ->path('^/logout')
            ->roles('PUBLIC_ACCESS');
        $security->accessControl()
            ->path('^/2fa')
            ->roles('IS_AUTHENTICATED_2FA_IN_PROGRESS');
        $security->accessControl()
            ->path('^/admin')
            ->roles('ROLE_ADMIN');
        $security->accessControl()
            ->path('^/')
            ->roles('IS_AUTHENTICATED_FULLY');
    };
    ```

=== "The Explanation"

    - **twoFactor()**: Enables 2FA on the firewall. After password login, the user is in `IS_AUTHENTICATED_2FA_IN_PROGRESS` until the code is verified.
    - **authFormPath** / **checkPath**: Route names for the 2FA form and submission.
    - **IS_AUTHENTICATED_2FA_IN_PROGRESS**: Role granted after password auth, before 2FA. Only the 2FA form and logout are accessible.
    - **PUBLIC_ACCESS** for logout: Allows users to cancel 2FA and log out.

!!! danger "Access Control Order"
    Place the 2FA and logout access control rules at the **top** of the list. More specific paths must be evaluated first.

---

## User Entity: Implementing TwoFactorInterface

The User entity must implement `TwoFactorInterface` and store the TOTP secret.

=== "The Code"

    ```php
    <?php

    namespace App\Entity;

    use App\Repository\UserRepository;
    use Doctrine\ORM\Mapping as ORM;
    use Scheb\TwoFactorBundle\Model\Totp\TotpConfiguration;
    use Scheb\TwoFactorBundle\Model\Totp\TotpConfigurationInterface;
    use Scheb\TwoFactorBundle\Model\Totp\TwoFactorInterface;
    use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
    use Symfony\Component\Security\Core\User\UserInterface;

    #[ORM\Entity(repositoryClass: UserRepository::class)]
    #[ORM\Table(name: '`user`')]
    class User implements UserInterface, PasswordAuthenticatedUserInterface, TwoFactorInterface
    {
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

        #[ORM\Column(length: 255, nullable: true)]
        private ?string $totpSecret = null;

        public function isTotpAuthenticationEnabled(): bool
        {
            return $this->totpSecret !== null && $this->totpSecret !== '';
        }

        public function getTotpAuthenticationUsername(): string
        {
            return $this->email;
        }

        public function getTotpAuthenticationConfiguration(): ?TotpConfigurationInterface
        {
            if ($this->totpSecret === null) {
                return null;
            }
            return new TotpConfiguration(
                $this->totpSecret,
                TotpConfiguration::ALGORITHM_SHA1,
                30,
                6
            );
        }

        public function setTotpSecret(?string $totpSecret): void
        {
            $this->totpSecret = $totpSecret;
        }

        public function getTotpSecret(): ?string
        {
            return $this->totpSecret;
        }

        // UserInterface, PasswordAuthenticatedUserInterface methods...
    }
    ```

=== "The Explanation"

    - **TwoFactorInterface**: Requires `isTotpAuthenticationEnabled()`, `getTotpAuthenticationUsername()`, and `getTotpAuthenticationConfiguration()`.
    - **totpSecret**: Stored in the database. Generate with `TotpAuthenticatorInterface::generateSecret()`.
    - **TotpConfiguration**: `30` seconds period and `6` digits are Google Authenticator–compatible. Use `ALGORITHM_SHA1` for compatibility.
    - When `totpSecret` is null, 2FA is skipped for that user. Enable per-user.

=== "Migration"

    ```bash
    php bin/console doctrine:migrations:diff
    php bin/console doctrine:migrations:migrate
    ```

---

## Enabling 2FA for a User

Create a controller to generate the secret, display the QR code, and save it to the user.

=== "The Code"

    ```php
    <?php

    namespace App\Controller\Security;

    use App\Entity\User;
    use Endroid\QrCode\Builder\Builder;
    use Endroid\QrCode\Encoding\Encoding;
    use Endroid\QrCode\Writer\PngWriter;
    use Scheb\TwoFactorBundle\Security\TwoFactor\Provider\Totp\TotpAuthenticatorInterface;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Http\Attribute\IsGranted;
    use Doctrine\ORM\EntityManagerInterface;

    #[Route('/account/2fa')]
    #[IsGranted('ROLE_USER')]
    class TwoFactorSetupController extends AbstractController
    {
        public function __construct(
            private TotpAuthenticatorInterface $totpAuthenticator,
            private EntityManagerInterface $entityManager,
        ) {}

        #[Route('/enable', name: 'app_2fa_enable', methods: ['GET', 'POST'])]
        public function enable(Request $request): Response
        {
            /** @var User $user */
            $user = $this->getUser();

            if ($user->isTotpAuthenticationEnabled()) {
                return $this->redirectToRoute('app_profile');
            }

            if ($request->isMethod('POST')) {
                $secret = $this->totpAuthenticator->generateSecret();
                $user->setTotpSecret($secret);
                $this->entityManager->flush();
                return $this->redirectToRoute('app_2fa_confirm', ['secret' => $secret]);
            }

            return $this->render('security/2fa_enable.html.twig');
        }

        #[Route('/confirm', name: 'app_2fa_confirm', methods: ['GET', 'POST'])]
        public function confirm(Request $request): Response
        {
            $secret = $request->query->get('secret');
            if (!$secret) {
                return $this->redirectToRoute('app_2fa_enable');
            }

            $qrContent = $this->totpAuthenticator->getQRContent($this->getUser());
            $qrCode = Builder::create()
                ->writer(new PngWriter())
                ->data($qrContent)
                ->encoding(new Encoding('UTF-8'))
                ->size(200)
                ->build();

            if ($request->isMethod('POST')) {
                $code = $request->request->get('_auth_code');
                if ($this->totpAuthenticator->checkCode($this->getUser(), $code)) {
                    $this->addFlash('success', '2FA enabled.');
                    return $this->redirectToRoute('app_profile');
                }
                $this->addFlash('error', 'Invalid code. Try again.');
            }

            return $this->render('security/2fa_confirm.html.twig', [
                'qrCode' => $qrCode->getDataUri(),
                'secret' => $secret,
            ]);
        }
    }
    ```

=== "The Explanation"

    - **generateSecret()**: Creates a new TOTP secret. Store it in the user entity.
    - **getQRContent()**: Returns the provisioning URI for the QR code. Render with endroid/qr-code or similar.
    - **checkCode()**: Validates the user-entered code before persisting. Ensures the user has configured their app correctly.
    - Install `endroid/qr-code` for QR generation: `composer require endroid/qr-code`.

---

## Scheb 2FA Bundle Configuration

=== "The Code"

    ```yaml
    # config/packages/scheb_2fa.yaml

    scheb_two_factor:
        totp:
            enabled: true
            server_name: "My App"
            issuer: "My App"
            leeway: 1
        trusted_device:
            enabled: true
            lifetime: 2592000  # 30 days
    ```

=== "The Explanation"

    - **server_name** / **issuer**: Shown in the authenticator app. Use your application name.
    - **leeway**: Accepts codes within N seconds of the current period. Use 1 for minor clock drift; avoid values larger than the period (30).
    - **trustedDevice**: When enabled, users can mark a device as trusted and skip 2FA for the configured lifetime.
    - **backup_code**: Enable separately if you installed `scheb/2fa-backup-code`.

---

## Custom 2FA Form Template

Override the default form to match your layout:

=== "The Code"

    ```twig
    {# templates/security/2fa_form.html.twig #}
    {% extends 'base.html.twig' %}

    {% block title %}Two-Factor Authentication{% endblock %}

    {% block body %}
    <h1>Enter your authentication code</h1>

    {% if authError %}
        <div class="alert alert-danger">{{ authError|trans }}</div>
    {% endif %}

    <form method="post" action="{{ path('2fa_login_check') }}">
        <input type="text"
               name="_auth_code"
               autocomplete="one-time-code"
               inputmode="numeric"
               pattern="[0-9]*"
               maxlength="6"
               required
               autofocus>
        <button type="submit">Verify</button>
    </form>

    <p><a href="{{ path('app_logout') }}">Cancel and log out</a></p>
    {% endblock %}
    ```

=== "The Explanation"

    - **authError**: Set by the bundle when the code is invalid.
    - **_auth_code**: Required field name. The bundle validates this.
    - **inputmode="numeric"** and **pattern="[0-9]*"**: Improve mobile keyboard experience.
    - Configure in `scheb_2fa.yaml`: `totp.template: security/2fa_form.html.twig`.

---

## Production Hardening

!!! symfony8 "Production 2FA Checklist"
    Use this checklist before deploying 2FA to production.

| Concern | Recommendation |
|---------|----------------|
| **Brute-force protection** | Enable `scheb_two_factor.brute_force_protection`. Limits failed attempts per user. |
| **Time drift** | Set `leeway` to 1–2 seconds. Ensure server time is synchronized (NTP). Large drift causes valid codes to fail. |
| **Backup codes** | Enable backup codes. Users can recover access if they lose their device. Store hashed. |
| **Trusted devices** | Use a reasonable lifetime (e.g. 30 days). Consider requiring re-2FA for sensitive actions. |
| **Recovery flow** | Provide admin or support flow to disable 2FA for locked-out users (with identity verification). |
| **QR code security** | Render QR codes server-side. Do not pass the secret to external services. |
| **Session fixation** | The bundle regenerates the session after 2FA. Ensure `framework.session.cookie_samesite` is `lax` or `strict`. |

---

## Brute-Force Protection

=== "The Code"

    ```yaml
    # config/packages/scheb_2fa.yaml
    scheb_two_factor:
        brute_force_protection:
            enabled: true
            max_attempts: 5
            ban_duration: 3600  # 1 hour
    ```

=== "The Explanation"

    - **maxAttempts**: Number of failed 2FA attempts before temporary ban.
    - **banDuration**: Seconds the user is blocked. Prevents brute-forcing the 6-digit code (1,000,000 combinations).
    - Requires a persister (Doctrine by default) to track attempts.

---

## Trusted Devices

When enabled, users can check "Trust this device" on the 2FA form. The bundle stores a cookie; 2FA is skipped for that device until the cookie expires.

=== "The Code"

    ```twig
    {# In 2fa_form.html.twig #}
    <form method="post" action="{{ path('2fa_login_check') }}">
        <input type="text" name="_auth_code" required>
        <label>
            <input type="checkbox" name="_trusted" value="1">
            Trust this device for 30 days
        </label>
        <button type="submit">Verify</button>
    </form>
    ```

=== "The Explanation"

    - **name="_trusted"**: The bundle checks for this field. When present and valid, it sets a trusted-device cookie.
    - The cookie is signed. Tampering invalidates it.
    - Configure `trusted_device.lifetime` in `scheb_2fa.yaml`.

---

## Testing 2FA

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Controller;

    use App\Entity\User;
    use Scheb\TwoFactorBundle\Security\TwoFactor\Provider\Totp\TotpAuthenticatorInterface;
    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    class TwoFactorTest extends WebTestCase
    {
        public function test2FAFormShownAfterLogin(): void
        {
            $client = static::createClient();
            $user = $this->createUserWithTotp();
            $client->loginUser($user);
            $client->request('GET', '/');

            $this->assertResponseRedirects();
            $client->followRedirect();
            $this->assertSelectorExists('form[action*="2fa_check"]');
        }

        public function test2FASuccessRedirectsToApp(): void
        {
            $client = static::createClient();
            $user = $this->createUserWithTotp();
            $totp = static::getContainer()->get(TotpAuthenticatorInterface::class);
            $code = $totp->getCode($user);

            $client->loginUser($user);
            $client->request('GET', '/');
            $client->followRedirect();
            $client->submitForm('Verify', ['_auth_code' => $code]);
            $client->followRedirect();

            $this->assertResponseIsSuccessful();
        }

        private function createUserWithTotp(): User
        {
            $user = new User();
            $user->setEmail('test@example.com');
            $user->setTotpSecret('JBSWY3DPEHPK3PXP');
            return $user;
        }
    }
    ```

=== "The Explanation"

    - **loginUser()**: Authenticates with password. User is in `IS_AUTHENTICATED_2FA_IN_PROGRESS`.
    - **getCode()**: Returns the current valid TOTP code for testing. Use a fixed secret for deterministic tests.
    - **submitForm()**: Submits the 2FA form. On success, user reaches `IS_AUTHENTICATED_FULLY`.

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| "Invalid code" with correct code | Server time drift | Sync server with NTP; increase `leeway` slightly |
| 2FA form not shown | User has no totpSecret | Ensure `isTotpAuthenticationEnabled()` returns true when secret is set |
| Redirect loop | Access control misconfigured | Put `IS_AUTHENTICATED_2FA_IN_PROGRESS` for `/2fa` at top of access_control |
| Trusted device not working | Cookie not set | Check `framework.session`; ensure SameSite allows the flow |
| QR code not scanning | Wrong issuer/algorithm | Use `ALGORITHM_SHA1`, period 30, digits 6 for Google Authenticator |

!!! abstract "Related Chapters"
    - [Authentication & Firewalls](authentication-firewalls.md): Form login, firewall configuration
    - [JWT Authentication](jwt-authentication.md): Stateless API auth; 2FA can be combined with custom flows

---

## Summary

- **SchebTwoFactorBundle**: Install core + TOTP (+ trusted device, backup codes).
- **User entity**: Implement `TwoFactorInterface`, store `totpSecret`, return `TotpConfiguration`.
- **Security**: Add `twoFactor()` to firewall; configure access control for 2FA routes.
- **Enabling 2FA**: Generate secret, show QR code, confirm with a valid code before saving.
- **Production**: Brute-force protection, backup codes, time sync, recovery flow.
