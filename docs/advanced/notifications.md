# Notifications

Symfony Notifier sends notifications through multiple channels (email, SMS, Slack, etc.) with a unified API. A single notification can be sent to several channels, and each channel has its own formatter.

## What You Will Learn

- How to send notifications via email, SMS, and chat
- How to create custom notifications and channels
- How to use the Notifier with Symfony's built-in channels
- How to configure multiple transports

**Prerequisites:** You should understand the Mailer and services. Basic knowledge of SMS or chat APIs helps but is not required.

---

## Concept: Notifications and Channels

A **notification** is a message object with a subject and content. A **channel** is a delivery mechanism (email, SMS, Slack, etc.). The **Notifier** sends a notification to one or more channels. Each channel can format the notification differently (e.g. short for SMS, rich for email).

**Context:** Sending the same alert via email, SMS, and Slack usually means writing separate code for each. The Notifier abstracts channels so one notification reaches multiple destinations with minimal code.

---

## Installing the Notifier

=== "The Code"

    ```bash
    composer require symfony/notifier
    # For email channel (uses Mailer):
    composer require symfony/mailer
    # For SMS (e.g. Twilio):
    composer require symfony/twilio-notifier
    # For Slack:
    composer require symfony/slack-notifier
    ```

=== "The Explanation"

    - **`symfony/notifier`** is the core. Channel-specific packages add transports.
    - Email uses the Mailer component. SMS and Slack use their own DSNs.

=== "The Terminal Output"

    ```bash
    composer require symfony/notifier symfony/twilio-notifier
    # Installs notifier and Twilio SMS support
    ```

---

## Sending a Simple Notification

=== "The Code"

    ```php
    // src/Service/AlertService.php
    <?php

    namespace App\Service;

    use Symfony\Component\Notifier\Notification\Notification;
    use Symfony\Component\Notifier\NotifierInterface;
    use Symfony\Component\Notifier\Recipient\Recipient;

    class AlertService
    {
        public function __construct(
            private NotifierInterface $notifier,
        ) {}

        public function sendOrderAlert(string $email, string $phone, string $orderId): void
        {
            $notification = (new Notification('Order Shipped', ['email']))
                ->content("Your order {$orderId} has been shipped.");

            $recipient = new Recipient($email, $phone);

            $this->notifier->send($notification, $recipient);
        }
    }
    ```

=== "The Explanation"

    - **`Notification`** takes a subject and a list of channels. **`content()`** sets the body.
    - **`Recipient`** holds email and/or phone. The notifier uses the appropriate channel based on what's available.
    - **`NotifierInterface::send($notification, $recipient)`** dispatches to configured channels.

=== "The Terminal Output"

    ```bash
    # Sends email to $email; SMS to $phone if SMS transport is configured
    ```

---

## Configuring Transports

=== "The Code"

    ```php
    // config/packages/notifier.php
    <?php

    use Symfony\Config\NotifierConfig;

    return static function (NotifierConfig $notifier): void {
        $notifier->channel('email')
            ->email()
            ->from('noreply@example.com');

        $notifier->channel('sms')
            ->sms()
            ->from('+1234567890');

        $notifier->channel('slack')
            ->slack()
            ->webhookDsn('%env(SLACK_DSN)%');
    };
    ```

    ```
    # .env
    MAILER_DSN=smtp://localhost:1025
    TWILIO_DSN=twilio://ACCOUNT_SID:AUTH_TOKEN@default?from=+1234567890
    SLACK_DSN=https://hooks.slack.com/services/xxx/yyy/zzz
    ```

=== "The Explanation"

    - **`channel('email')`** configures the email channel using the Mailer DSN.
    - **`channel('sms')`** uses Twilio (or another SMS provider) via DSN.
    - **`channel('slack')`** uses a Slack webhook. Each channel has its own DSN or config.

=== "The Terminal Output"

    ```bash
    # Notification with ['email','sms','slack'] goes to all three
    ```

---

## Custom Notification Class

=== "The Code"

    ```php
    // src/Notification/OrderShippedNotification.php
    <?php

    namespace App\Notification;

    use Symfony\Component\Notifier\Message\EmailMessage;
    use Symfony\Component\Notifier\Message\SmsMessage;
    use Symfony\Component\Notifier\Notification\EmailNotificationInterface;
    use Symfony\Component\Notifier\Notification\Notification;
    use Symfony\Component\Notifier\Notification\SmsNotificationInterface;
    use Symfony\Component\Notifier\Recipient\EmailRecipientInterface;
    use Symfony\Component\Notifier\Recipient\SmsRecipientInterface;

    class OrderShippedNotification extends Notification implements
        EmailNotificationInterface,
        SmsNotificationInterface
    {
        public function __construct(
            private string $orderId,
            private string $trackingNumber,
        ) {
            parent::__construct('Order Shipped', ['email', 'sms']);
        }

        public function asEmailMessage(EmailRecipientInterface $recipient, string $transport = null): ?EmailMessage
        {
            return EmailMessage::fromNotification($this, $recipient)
                ->htmlTemplate('emails/order_shipped.html.twig')
                ->context([
                    'orderId' => $this->orderId,
                    'trackingNumber' => $this->trackingNumber,
                ]);
        }

        public function asSmsMessage(SmsRecipientInterface $recipient, string $transport = null): ?SmsMessage
        {
            return new SmsMessage(
                $recipient->getPhone(),
                "Order {$this->orderId} shipped. Track: {$this->trackingNumber}"
            );
        }
    }
    ```

=== "The Explanation"

    - **`EmailNotificationInterface`** and **`SmsNotificationInterface`** provide channel-specific formatting.
    - **`asEmailMessage`** returns a rich email (e.g. Twig template). **`asSmsMessage`** returns a short SMS.
    - Use this pattern when email and SMS need different content.

=== "The Terminal Output"

    ```bash
    $this->notifier->send(new OrderShippedNotification('ORD-123', '1Z999...'), $recipient);
    # Email: HTML template; SMS: short text
    ```

---

---

## Chat Channels (Slack, Microsoft Teams)

Send notifications to Slack, Teams, or other chat platforms via webhooks.

=== "The Code"

    ```php
    use Symfony\Component\Notifier\Channel\ChatChannel;
    use Symfony\Component\Notifier\Message\ChatMessage;

    $notification = (new Notification('Alert', ['chat/slack']))
        ->content('Deployment completed successfully.');

    $chatMessage = new ChatMessage($notification->getContent());
    $chatMessage->transport('slack');

    $this->notifier->send($notification, $recipient);
    ```

=== "The Explanation"

    - **ChatChannel** uses the configured Slack/Teams DSN. **`chat/slack`** or **`chat/teams`** in channel list.
    - **ChatMessage** can be customized with blocks, attachments for rich formatting.
    - Install `symfony/slack-notifier` or `symfony/microsoft-teams-notifier`.

---

## Push Notifications

Send push notifications via Firebase Cloud Messaging (FCM) or similar.

=== "The Code"

    ```bash
    composer require symfony/firebase-notifier
    ```

    ```php
    $notification = (new Notification('New message', ['chat/firebase']))
        ->content('You have a new message from Alice.');
    $recipient = new Recipient('', '', 'device-fcm-token');
    $this->notifier->send($notification, $recipient);
    ```

=== "The Explanation"

    - **Firebase** requires FCM credentials. Configure DSN with project and credentials.
    - **Recipient** can hold device token for push. Each channel uses the relevant recipient data.
    - Use for mobile app notifications and web push.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Rate limits** | SMS and some chat APIs have limits; throttle or queue notifications |
| **Fallbacks** | If SMS fails, log and optionally retry; consider email as fallback |
| **Testing** | Use null transport or mock NotifierInterface in tests |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Notification not sent | Check channel DSN; verify recipient has required data (email for email, phone for SMS) |
| Slack/Teams not working | Verify webhook URL; check payload format; ensure channel exists |
| SMS not delivered | Verify provider credentials; check phone number format (E.164) |

!!! abstract "Notifier Debugging"
    Use null transport in dev to avoid sending real notifications. Log or dump notifications for inspection.

---

## Summary

- **NotifierInterface::send($notification, $recipient)** sends to configured channels.
- **Notification** specifies subject, content, and channels. **Recipient** holds email/phone.
- **Custom notifications** implement **EmailNotificationInterface** and **SmsNotificationInterface** for per-channel formatting.
- Configure channels in `config/packages/notifier.php` with DSNs for each transport.
- **Chat** and **push** channels extend reach; use **null** transport in dev/test.
