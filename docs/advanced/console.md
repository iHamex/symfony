# Console

Symfony's Console component lets you create CLI commands. Commands can use the same services as web controllers, access the database, and integrate with Symfony's environment and configuration.

## What You Will Learn

- How to create and register console commands
- How to define arguments and options
- How to use the question helper and output formatting
- How to run commands programmatically and from cron

**Prerequisites:** You should understand services and dependency injection. Basic CLI usage is assumed.

---

## Concept: Commands and the Console Application

A **command** is a class that extends `Command` and implements `execute()`. The **Console application** discovers commands from the container and runs them when you call `php bin/console <name>`. Commands have access to input (arguments, options) and output (stdout, stderr).

**Context:** CLI tools automate deployment, data imports, cleanup jobs, and maintenance. Symfony's console integrates with the framework so commands can use Doctrine, the mailer, and other services.

---

## Creating a Command

=== "The Code"

    ```php
    // src/Command/HelloCommand.php
    <?php

    namespace App\Command;

    use Symfony\Component\Console\Attribute\AsCommand;
    use Symfony\Component\Console\Command\Command;
    use Symfony\Component\Console\Input\InputArgument;
    use Symfony\Component\Console\Input\InputInterface;
    use Symfony\Component\Console\Output\OutputInterface;
    use Symfony\Component\Console\Style\SymfonyStyle;

    #[AsCommand(
        name: 'app:hello',
        description: 'Greets a user by name',
    )]
    class HelloCommand extends Command
    {
        protected function configure(): void
        {
            $this
                ->addArgument('name', InputArgument::OPTIONAL, 'The name to greet', 'World')
                ->addOption('yell', null, \Symfony\Component\Console\Input\InputOption::VALUE_NONE, 'Use uppercase');
        }

        protected function execute(InputInterface $input, OutputInterface $output): int
        {
            $io = new SymfonyStyle($input, $output);
            $name = $input->getArgument('name');
            $yell = $input->getOption('yell');

            $message = "Hello, {$name}!";
            if ($yell) {
                $message = strtoupper($message);
            }

            $io->success($message);

            return Command::SUCCESS;
        }
    }
    ```

=== "The Explanation"

    - **`#[AsCommand]`** registers the command with a name and description. Symfony auto-discovers commands in `src/Command/`.
    - **`addArgument`** defines positional arguments. **`addOption`** defines optional flags or values.
    - **`SymfonyStyle`** provides formatted output (`success`, `error`, `table`, etc.).
    - **`Command::SUCCESS`** (0) or **`Command::FAILURE`** (1) indicates exit status.

=== "The Terminal Output"

    ```bash
    php bin/console app:hello
    # Hello, World!
    php bin/console app:hello Alice --yell
    # HELLO, ALICE!
    ```

---

## Command with Services

=== "The Code"

    ```php
    // src/Command/ReportOrdersCommand.php
    <?php

    namespace App\Command;

    use App\Repository\OrderRepository;
    use Symfony\Component\Console\Attribute\AsCommand;
    use Symfony\Component\Console\Command\Command;
    use Symfony\Component\Console\Input\InputInterface;
    use Symfony\Component\Console\Input\InputOption;
    use Symfony\Component\Console\Output\OutputInterface;
    use Symfony\Component\Console\Style\SymfonyStyle;

    #[AsCommand(
        name: 'app:report:orders',
        description: 'Report orders from the last N days',
    )]
    class ReportOrdersCommand extends Command
    {
        public function __construct(
            private OrderRepository $orderRepository,
        ) {
            parent::__construct();
        }

        protected function configure(): void
        {
            $this->addOption('days', 'd', InputOption::VALUE_REQUIRED, 'Number of days', 7);
        }

        protected function execute(InputInterface $input, OutputInterface $output): int
        {
            $io = new SymfonyStyle($input, $output);
            $days = (int) $input->getOption('days');

            $orders = $this->orderRepository->findSinceDays($days);
            $total = array_sum(array_map(fn ($o) => $o->getTotal(), $orders));

            $io->title("Orders (last {$days} days)");
            $io->table(
                ['ID', 'Date', 'Total'],
                array_map(fn ($o) => [$o->getId(), $o->getCreatedAt()->format('Y-m-d'), $o->getTotal()], $orders)
            );
            $io->success("Total: {$total}");

            return Command::SUCCESS;
        }
    }
    ```

=== "The Explanation"

    - **`OrderRepository`** is injected via the constructor. All services are available in commands.
    - **`$io->table()`** renders a formatted table. **`$io->title()`** and **`$io->success()`** add structure.
    - Commands run in the same environment as the app (`APP_ENV`). Use `--env=prod` to run in production context.

=== "The Terminal Output"

    ```bash
    php bin/console app:report:orders --days=30
    # Orders (last 30 days)
    # ----- ------- -----
    # 1     2025-02-01  99.99
    # ...
    # Total: 1234.56
    ```

---

## Interactive Questions

=== "The Code"

    ```php
    // src/Command/CreateUserCommand.php
    <?php

    namespace App\Command;

    use Symfony\Component\Console\Attribute\AsCommand;
    use Symfony\Component\Console\Command\Command;
    use Symfony\Component\Console\Input\InputInterface;
    use Symfony\Component\Console\Output\OutputInterface;
    use Symfony\Component\Console\Question\Question;
    use Symfony\Component\Console\Style\SymfonyStyle;

    #[AsCommand(name: 'app:user:create', description: 'Create a new user')]
    class CreateUserCommand extends Command
    {
        protected function execute(InputInterface $input, OutputInterface $output): int
        {
            $io = new SymfonyStyle($input, $output);
            $helper = $this->getHelper('question');

            $question = new Question('Enter email: ');
            $email = $helper->ask($input, $output, $question);

            $question = new Question('Enter password: ', 'changeme');
            $question->setHidden(true);
            $password = $helper->ask($input, $output, $question);

            $io->success("User {$email} created.");

            return Command::SUCCESS;
        }
    }
    ```

=== "The Explanation"

    - **`Question`** defines a prompt. **`setHidden(true)`** masks input for passwords.
    - **`$helper->ask()`** returns the user's input. In non-interactive mode (e.g. piped input), it uses the default or fails.
    - Use **`$input->isInteractive()`** to skip questions when running from cron.

=== "The Terminal Output"

    ```bash
    php bin/console app:user:create
    # Enter email: alice@example.com
    # Enter password: ****
    # User alice@example.com created.
    ```

---

## Running Commands Programmatically

=== "The Code"

    ```php
    // src/Service/ReportService.php
    <?php

    namespace App\Service;

    use Symfony\Bundle\FrameworkBundle\Console\Application;
    use Symfony\Component\Console\Input\ArrayInput;
    use Symfony\Component\Console\Output\BufferedOutput;
    use Symfony\Component\HttpKernel\KernelInterface;

    class ReportService
    {
        public function __construct(
            private KernelInterface $kernel,
        ) {}

        public function runOrderReport(int $days): string
        {
            $application = new Application($this->kernel);
            $application->setAutoExit(false);

            $input = new ArrayInput([
                'command' => 'app:report:orders',
                '--days' => $days,
            ]);
            $output = new BufferedOutput();

            $application->run($input, $output);

            return $output->fetch();
        }
    }
    ```

=== "The Explanation"

    - **`Application`** from `Symfony\Bundle\FrameworkBundle\Console\Application` is instantiated with the kernel to obtain the Console application.
    - **`ArrayInput`** provides input as an array. **`BufferedOutput`** captures output as a string.
    - Use this when you need to run a command from a web request or another command.

=== "The Terminal Output"

    ```bash
    # Called from controller or another service; output is returned as string
    ```

---

## Progress Bar and Output

For long-running tasks, use the progress bar to show progress.

=== "The Code"

    ```php
    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $io = new SymfonyStyle($input, $output);
        $items = $this->repository->findAll();
        $io->progressStart(count($items));

        foreach ($items as $item) {
            $this->processItem($item);
            $io->progressAdvance();
        }

        $io->progressFinish();
        $io->success('Done.');
        return Command::SUCCESS;
    }
    ```

=== "The Explanation"

    - **`progressStart($max)`** initializes the bar. **`progressAdvance()`** increments. **`progressFinish()`** completes.
    - Use **`$output->writeln()`** for verbose output. **`$output->isVerbose()`** checks if `-v` was passed.
    - **`SymfonyStyle::section()`** for subsections; **`listing()`** for bullet lists.

---

## Locking and Concurrency

Prevent multiple instances of a command from running simultaneously with the Lock component.

=== "The Code"

    ```php
    use Symfony\Component\Lock\LockFactory;

    public function __construct(
        private LockFactory $lockFactory,
    ) {}

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $lock = $this->lockFactory->createLock('app:sync:orders');
        if (!$lock->acquire()) {
            $output->writeln('<error>Command already running.</error>');
            return Command::FAILURE;
        }

        try {
            // ... do work
        } finally {
            $lock->release();
        }
        return Command::SUCCESS;
    }
    ```

=== "The Explanation"

    - **`createLock($name)`** creates a named lock. **`acquire()`** returns false if another process holds it.
    - Use **FlockStore** for filesystem; **RedisStore** for Redis. Release in `finally` to avoid deadlocks.
    - Install `symfony/lock` for LockFactory.

---

## Production and Cron

For cron, run commands with `--env=prod` and `--no-interaction`. Use `2>&1` to capture errors.

=== "The Code"

    ```cron
    # Crontab - run daily at 2 AM
    0 2 * * * cd /var/www/app && php bin/console app:report:daily --env=prod --no-interaction >> /var/log/app.log 2>&1
    ```

=== "The Explanation"

    - **`--no-interaction`** prevents prompts; required for cron. **`--env=prod`** uses production config.
    - **`$input->isInteractive()`** returns false when input is piped or `-n` is used.
    - Consider using Supervisor for long-running workers instead of cron.

---

## Testing Commands

Test commands by running them with `ArrayInput` and capturing output.

=== "The Code"

    ```php
    // tests/Command/HelloCommandTest.php
    <?php

    namespace App\Tests\Command;

    use Symfony\Bundle\FrameworkBundle\Console\Application;
    use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;
    use Symfony\Component\Console\Tester\CommandTester;

    class HelloCommandTest extends KernelTestCase
    {
        public function testExecuteOutputsGreeting(): void
        {
            $kernel = self::bootKernel();
            $application = new Application($kernel);

            $command = $application->find('app:hello');
            $tester = new CommandTester($command);

            $tester->execute(['name' => 'Alice', '--yell' => true]);

            $tester->assertCommandIsSuccessful();
            $this->assertStringContainsString('HELLO, ALICE!', $tester->getDisplay());
        }
    }
    ```

=== "The Explanation"

    - **CommandTester** runs the command and captures output. **`execute($input)`** passes arguments and options.
    - **`assertCommandIsSuccessful()`** checks exit code is 0. **`getDisplay()`** returns stdout.
    - Use **KernelTestCase** when the command needs services from the container.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Command not found | Ensure class is in `src/Command/`; clear cache; check `#[AsCommand]` name |
| Service not injected | Commands must be in container; use `parent::__construct()` when extending Command |
| `ask()` blocks in cron | Use `--no-interaction`; provide defaults; check `$input->isInteractive()` |
| Output not captured | Use `BufferedOutput`; avoid `exit()` in command |

!!! abstract "Command Debugging"
    Use `php bin/console list` to see all commands. `php bin/console app:hello --help` shows arguments and options.

---

## Summary

- **`#[AsCommand]`** registers commands. Use **`addArgument`** and **`addOption`** for input.
- **`SymfonyStyle`** provides formatted output. **`Question`** and **`ask()`** enable interactive input.
- Commands can inject any service. Use **`Command::SUCCESS`** and **`Command::FAILURE`** for exit codes.
- Run commands programmatically with **`ArrayInput`** and **`BufferedOutput`**.
- **Progress bar** for long tasks; **Lock** for concurrency; **CommandTester** for testing.
