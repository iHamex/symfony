# Scheduler & Cron Tasks

Symfony Scheduler provides a way to run recurring tasks without external cron. Tasks are defined in PHP, and a single cron entry or supervisor process triggers the scheduler, which then runs due tasks.

## What You Will Learn

- How to define recurring tasks with the Scheduler
- How to run the scheduler via cron or a long-running process
- How to schedule messages for Messenger
- How to migrate from traditional cron to Symfony Scheduler

**Prerequisites:** You should understand Messenger and console commands. Basic cron syntax helps but is not required.

---

## Concept: Scheduler vs Cron

**Cron** runs commands at fixed times (e.g. every hour, daily at midnight). **Symfony Scheduler** lets you define recurring tasks in PHP and run them through a single entry point. The scheduler decides which tasks are due and dispatches them (e.g. to Messenger). One cron job or daemon can drive all scheduled tasks.

**Context:** Managing many cron entries is error-prone. The Scheduler centralizes schedule logic in code, supports time zones, and integrates with Messenger for async execution.

---

## Installing the Scheduler

The Scheduler is part of the Messenger component. Ensure you have `symfony/messenger` and the scheduler support:

=== "The Code"

    ```bash
    composer require symfony/scheduler
    ```

=== "The Explanation"

    - The Scheduler component adds schedule definitions and a runner command.
    - It works with Messenger to dispatch messages at the right time.

=== "The Terminal Output"

    ```bash
    composer require symfony/scheduler
    # Installs scheduler component
    ```

---

## Defining a Recurring Task

=== "The Code"

    ```php
    // src/Scheduler/DailyReportScheduleProvider.php
    <?php

    namespace App\Scheduler;

    use App\Message\GenerateDailyReportMessage;
    use Symfony\Component\Scheduler\Attribute\AsSchedule;
    use Symfony\Component\Scheduler\RecurringMessage;
    use Symfony\Component\Scheduler\Schedule;
    use Symfony\Component\Scheduler\ScheduleProviderInterface;

    #[AsSchedule]
    class DailyReportScheduleProvider implements ScheduleProviderInterface
    {
        public function getSchedule(): Schedule
        {
            return (new Schedule())
                ->add(
                    RecurringMessage::every('1 day', new GenerateDailyReportMessage())
                );
        }
    }
    ```

    ```php
    // src/Message/GenerateDailyReportMessage.php
    <?php

    namespace App\Message;

    class GenerateDailyReportMessage
    {
    }
    ```

    ```php
    // src/MessageHandler/GenerateDailyReportMessageHandler.php
    <?php

    namespace App\MessageHandler;

    use App\Message\GenerateDailyReportMessage;
    use Symfony\Component\Messenger\Attribute\AsMessageHandler;

    #[AsMessageHandler]
    class GenerateDailyReportMessageHandler
    {
        public function __invoke(GenerateDailyReportMessage $message): void
        {
            // Generate and send daily report
        }
    }
    ```

=== "The Explanation"

    - **`ScheduleProviderInterface`** returns a `Schedule` with `RecurringMessage` entries.
    - **`RecurringMessage::every('1 day', $message)`** schedules the message daily. The message is dispatched to Messenger.
    - **`#[AsSchedule]`** registers the provider. Multiple providers can exist.

=== "The Terminal Output"

    ```bash
    php bin/console scheduler:run
    # Runs due tasks; dispatch messages to the configured transport
    ```

---

## Schedule Frequencies

| Expression | Meaning |
|------------|---------|
| `every('1 minute')` | Every minute |
| `every('1 hour')` | Every hour |
| `every('1 day')` | Every day |
| `every('1 week')` | Every week |
| `cron('0 2 * * *')` | Daily at 2:00 AM |
| `cron('0 */6 * * *')` | Every 6 hours |

=== "The Code"

    ```php
    return (new Schedule())
        ->add(RecurringMessage::every('1 hour', new SyncInventoryMessage()))
        ->add(RecurringMessage::cron('0 3 * * *', new CleanupOldLogsMessage()));
    ```

=== "The Explanation"

    - **`every()`** uses a simple interval. **`cron()`** uses cron syntax for precise timing.
    - Use **`cron()`** for "every day at 3 AM" or "every Monday at 9 AM".

=== "The Terminal Output"

    ```bash
    # scheduler:run checks which tasks are due and dispatches them
    ```

---

## Running the Scheduler via Cron

=== "The Code"

    ```cron
    # Crontab entry - run every minute
    * * * * * cd /path/to/project && php bin/console scheduler:run >> /dev/null 2>&1
    ```

=== "The Explanation"

    - One cron entry runs every minute. The scheduler command determines which tasks are due and runs them.
    - Alternatively, run **`scheduler:run --daemon`** in a long-running process (e.g. under supervisor).

=== "The Terminal Output"

    ```bash
    # Every minute, cron triggers scheduler:run
    # Scheduler dispatches due messages to Messenger
    # Worker consumes messages: messenger:consume async
    ```

---

---

## Schedule with Context and Timezone

Pass context to messages and set timezone for cron expressions.

=== "The Code"

    ```php
    return (new Schedule())
        ->add(RecurringMessage::every('1 day', new GenerateReportMessage('sales')))
        ->add(RecurringMessage::cron('0 9 * * 1', new WeeklyDigestMessage(), new \DateTimeZone('Europe/Paris')));
    ```

=== "The Explanation"

    - **RecurringMessage** accepts the message and optional context. The handler receives the message.
    - **`cron()`** with `DateTimeZone` runs the task at the specified time in that timezone.
    - Use for reports, digests, and timezone-sensitive jobs.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Cron frequency** | Run `scheduler:run` every minute; the scheduler determines what is due |
| **Daemon mode** | Use `--daemon` with Supervisor for long-running; or rely on cron |
| **Overlap** | Use locks in handlers to prevent overlapping runs; or ensure tasks complete quickly |
| **Monitoring** | Log scheduler runs; alert if `scheduler:run` fails or tasks are missed |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Task not running | Ensure `scheduler:run` is in cron; check schedule expression; verify message is dispatched |
| Duplicate runs | Use Lock in handler; or run scheduler as single instance |
| Wrong time | Set timezone in `cron()`; check server timezone |

!!! abstract "Scheduler Debugging"
    Use `scheduler:run --verbose` to see which tasks are due. List schedules with `debug:config scheduler` if available.

---

## Summary

- **ScheduleProviderInterface** defines recurring tasks with **RecurringMessage**.
- **`every()`** and **`cron()`** set frequencies. Messages are dispatched to Messenger.
- Run **`scheduler:run`** every minute via cron, or use **`--daemon`** for a long-running process.
- Use **timezone** for cron; **locks** to prevent overlap; **Supervisor** for daemon mode.
