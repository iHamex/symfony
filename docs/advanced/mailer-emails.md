# Mailer & Emails

Symfony's Mailer component sends emails through configurable transports (SMTP, Sendmail, API-based). It integrates with Twig for HTML templates and supports attachments, inline images, and async sending.

## What You Will Learn

- How to configure the mailer and send emails
- How to use Twig for email templates
- How to send HTML and plain-text emails
- How to use async transport and message events

**Prerequisites:** You should understand services, Twig, and dependency injection. Basic email concepts (SMTP, MIME) help but are not required.

---

## Concept: Email and Transport

An **email** is represented by an `Email` object with a sender, recipients, subject, body, and attachments. A **transport** is the backend that delivers the email (SMTP server, Sendmail, or an API like Mailgun). Symfony's Mailer abstracts the transport so you can switch providers without changing code.

**Context:** Sending email directly with `mail()` is unreliable and lacks features. The Mailer component supports HTML, attachments, and multiple transports with a consistent API.

---

## Configuring the Mailer

=== "The Code"

    ```php
    // config/packages/mailer.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->mailer()
            ->dsn('%env(MAILER_DSN)%');
    };
    ```

    ```
    # .env
    MAILER_DSN=null://null
    # Development: no emails sent
    # MAILER_DSN=smtp://localhost:1025
    # Mailpit / MailHog
    # MAILER_DSN=smtp://user:pass@smtp.example.com:587
    # Production SMTP
    ```

=== "The Explanation"

    - **`MAILER_DSN`** defines the transport. `null://null` discards emails (useful in dev).
    - **`smtp://localhost:1025`** targets Mailpit or MailHog for local testing.
    - **`smtp://user:pass@host:587`** uses SMTP with authentication.

=== "The Terminal Output"

    ```bash
    # With null transport, emails are logged but not sent
    # With smtp://localhost:1025, use Mailpit to view emails
    ```

---

## Sending a Simple Email

=== "The Code"

    ```php
    // src/Controller/ContactController.php
    <?php

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Mailer\MailerInterface;
    use Symfony\Component\Mime\Email;
    use Symfony\Component\Routing\Attribute\Route;

    class ContactController extends AbstractController
    {
        #[Route('/contact', name: 'contact', methods: ['GET', 'POST'])]
        public function contact(Request $request, MailerInterface $mailer): Response
        {
            if ($request->isMethod('POST')) {
                $email = (new Email())
                    ->from('noreply@example.com')
                    ->to('admin@example.com')
                    ->subject('Contact form submission')
                    ->text($request->request->getString('message', ''));

                $mailer->send($email);

                $this->addFlash('success', 'Message sent.');
                return $this->redirectToRoute('contact');
            }

            return $this->render('contact/form.html.twig');
        }
    }
    ```

=== "The Explanation"

    - **`MailerInterface`** is injected. **`Email`** is the message object.
    - **`from`**, **`to`**, **`subject`**, **`text`** set the basic fields. **`send()`** dispatches the email.
    - Use **`html()`** for HTML body, or both **`text()`** and **`html()`** for multipart emails.

=== "The Terminal Output"

    ```bash
    # POST to /contact sends the email via configured transport
    ```

---

## Email with Twig Template

=== "The Code"

    ```php
    // src/Service/WelcomeMailer.php
    <?php

    namespace App\Service;

    use Symfony\Bridge\Twig\Mime\TemplatedEmail;
    use Symfony\Component\Mailer\MailerInterface;
    use Symfony\Component\Mime\Address;

    class WelcomeMailer
    {
        public function __construct(
            private MailerInterface $mailer,
            private string $fromEmail = 'noreply@example.com',
        ) {}

        public function sendWelcome(string $toEmail, string $userName): void
        {
            $email = (new TemplatedEmail())
                ->from(new Address($this->fromEmail, 'My App'))
                ->to(new Address($toEmail, $userName))
                ->subject('Welcome to My App')
                ->htmlTemplate('emails/welcome.html.twig')
                ->textTemplate('emails/welcome.txt.twig')
                ->context([
                    'userName' => $userName,
                    'loginUrl' => 'https://example.com/login',
                ]);

            $this->mailer->send($email);
        }
    }
    ```

    ```twig
    {# templates/emails/welcome.html.twig #}
    <h1>Welcome, {{ userName }}!</h1>
    <p>Thanks for signing up. <a href="{{ loginUrl }}">Log in here</a>.</p>
    ```

    ```twig
    {# templates/emails/welcome.txt.twig #}
    Welcome, {{ userName }}!

    Thanks for signing up. Log in here: {{ loginUrl }}
    ```

=== "The Explanation"

    - **`TemplatedEmail`** uses Twig for the body. **`htmlTemplate`** and **`textTemplate`** set both formats.
    - **`context()`** passes variables to the template. **`Address`** allows a display name.
    - The mailer renders both templates and sends a multipart/alternative email.

=== "The Terminal Output"

    ```bash
    # $welcomeMailer->sendWelcome('alice@example.com', 'Alice');
    # Sends HTML + plain text welcome email
    ```

---

## Async Transport

For long-running requests, send emails asynchronously so the response is not delayed:

=== "The Code"

    ```php
    // config/packages/messenger.php (if using Messenger)
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->messenger()
            ->transport('async')
            ->dsn('doctrine://default?queue_name=async');
    };
    ```

    ```php
    // config/packages/mailer.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->mailer()
            ->dsn('%env(MAILER_DSN)%')
            ->messageBus('messenger.default_bus');
    };
    ```

=== "The Explanation"

    - **`messageBus`** routes emails through Messenger. They are queued and sent by a worker.
    - Run **`php bin/console messenger:consume async`** to process the queue.
    - Requires `symfony/messenger` and a configured transport.

=== "The Terminal Output"

    ```bash
    php bin/console messenger:consume async
    # Consumes queued emails and sends them
    ```

---

---

## Attachments and Inline Images

Add file attachments and inline images (e.g. for HTML email logos).

=== "The Code"

    ```php
    use Symfony\Component\Mime\Part\DataPart;
    use Symfony\Component\Mime\Part\File;

    $email = (new Email())
        ->from('noreply@example.com')
        ->to('user@example.com')
        ->subject('Your invoice')
        ->html('<p>See attached invoice. <img src="cid:logo" /></p>')
        ->attach(new DataPart(fopen('/path/to/invoice.pdf', 'r'), 'invoice.pdf', 'application/pdf'))
        ->embed(fopen('/path/to/logo.png', 'r'), 'logo', 'image/png');
    ```

=== "The Explanation"

    - **`attach()`** adds a file attachment. **`DataPart`** wraps the content and sets filename/MIME type.
    - **`embed()`** adds an inline image. Use `cid:logo` in HTML to reference it.
    - Use **`new File('/path/to/file')`** for files; it infers MIME type automatically.

---

## Message Events

Hook into the mailer lifecycle with `MessageEvents` (before send, after send, failed).

=== "The Code"

    ```php
    use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
    use Symfony\Component\Mailer\Event\MessageEvent;

    #[AsEventListener(event: MessageEvent::class)]
    class MailerMessageListener
    {
        public function __invoke(MessageEvent $event): void
        {
            $email = $event->getMessage();
            $email->getHeaders()->addTextHeader('X-Custom-Header', 'value');
        }
    }
    ```

=== "The Explanation"

    - **`MessageEvent`** fires before the email is sent. Modify headers, add BCC, or log.
    - **`SentMessageEvent`** fires after success; **`FailedMessageEvent`** on failure (when using Messenger).
    - Use for logging, adding tracking headers, or conditional modifications.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Transport** | Use a reliable SMTP or API (SendGrid, Mailgun, Amazon SES) in production |
| **Async** | Route emails through Messenger to avoid blocking the response |
| **Bounces** | Configure bounce handling with your provider; use webhooks for failures |
| **Rate limits** | Respect provider limits; use throttling or queue for bulk sends |

---

## Testing Strategy

- Use **`null://null`** transport in test environment; emails are discarded.
- Assert that `MailerInterface::send()` was called with expected arguments using a mock.
- For integration tests, use Mailpit or MailHog to capture and assert on sent emails.

=== "The Code"

    ```php
    // tests/Service/WelcomeMailerTest.php
    use Symfony\Component\Mailer\MailerInterface;
    use Symfony\Bridge\Twig\Mime\TemplatedEmail;

    public function testSendWelcomeSendsEmail(): void
    {
        $mailer = $this->createMock(MailerInterface::class);
        $mailer->expects($this->once())
            ->method('send')
            ->with($this->callback(function (TemplatedEmail $email) {
                return $email->getSubject() === 'Welcome to My App'
                    && $email->getTo()[0]->getAddress() === 'alice@example.com';
            }));

        $welcomeMailer = new WelcomeMailer($mailer, 'noreply@example.com');
        $welcomeMailer->sendWelcome('alice@example.com', 'Alice');
    }
    ```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Emails not sent | Check MAILER_DSN; with null transport, emails are discarded; verify SMTP credentials |
| Async emails stuck | Run `messenger:consume`; check failed transport; ensure message bus is configured |
| Encoding issues | Use `$email->html($content, 'utf-8')`; ensure templates output UTF-8 |
| Attachments too large | Check provider limits; compress or use links instead |

!!! abstract "Mailer Debugging"
    With `null://null`, emails are logged. Use Mailpit (`smtp://localhost:1025`) to inspect emails locally.

---

## Summary

- **`MailerInterface::send(Email $email)`** sends emails. **`Email`** and **`TemplatedEmail`** build messages.
- **`TemplatedEmail`** uses **`htmlTemplate`** and **`textTemplate`** with **`context()`**.
- Configure **`MAILER_DSN`** for SMTP, null, or API transports.
- Use **`messageBus`** for async sending with Messenger.
- **Attachments** and **embed()** for files and inline images; **MessageEvents** for customization.
