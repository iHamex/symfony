# Locks

Symfony's **Lock** component provides a mechanism for exclusive access to a resource. When multiple processes (e.g. cron jobs, queue workers) might run the same task, a lock ensures only one process executes it at a time. This chapter covers lock factories, store backends (flock, Redis, PDO, Memcached), blocking and non-blocking modes, auto-expiry, and production best practices.

## What You Will Learn

- How to create and use locks
- How to choose a lock store (flock, Redis, PDO, Memcached)
- How to implement blocking and non-blocking locks

## Prerequisites

You should understand processes, concurrency, and why exclusive access is needed. Basic knowledge of Redis or databases is helpful for store configuration.

---

## Concept: Locks

A **lock** is a token that grants exclusive access. Process A acquires the lock, does work, and releases it. Process B tries to acquire the same lock; if A holds it, B waits (blocking) or fails immediately (non-blocking). When A releases, B can acquire. Locks prevent duplicate execution (e.g. two cron jobs running the same import).

---

## Context: Why the Lock Component

Implementing locks correctly is tricky (expiration, deadlocks, store consistency). Symfony's Lock component provides:

- A consistent API regardless of the backend (file, Redis, database, Memcached)
- Automatic expiration to prevent stuck locks
- Blocking and non-blocking modes
- Integration with Symfony's service container

---

## Installation

```bash
composer require symfony/lock
```

---

## Basic Usage

=== "The Code"

    ```php
    <?php

    namespace App\Command;

    use Symfony\Component\Console\Attribute\AsCommand;
    use Symfony\Component\Console\Command\Command;
    use Symfony\Component\Console\Input\InputInterface;
    use Symfony\Component\Console\Output\OutputInterface;
    use Symfony\Component\Lock\LockFactory;
    use Symfony\Component\Lock\Store\FlockStore;

    #[AsCommand(name: 'app:import-data')]
    class ImportDataCommand extends Command
    {
        public function __construct(
            private readonly LockFactory $lockFactory,
        ) {
            parent::__construct();
        }

        protected function execute(InputInterface $input, OutputInterface $output): int
        {
            $lock = $this->lockFactory->createLock('import-data');

            if (!$lock->acquire()) {
                $output->writeln('Another import is already running.');
                return Command::FAILURE;
            }

            try {
                // Do the import
                $output->writeln('Import completed.');
                return Command::SUCCESS;
            } finally {
                $lock->release();
            }
        }
    }
    ```

=== "The Explanation"

    - **LockFactory**: Creates locks. Injected by Symfony when the Lock component is configured.
    - **createLock('import-data')**: Creates a lock with the given resource name. The same name is used across all processes.
    - **acquire()**: Tries to acquire the lock. Returns `false` if another process holds it (non-blocking).
    - **release()**: Releases the lock. Always call in `finally` so the lock is released even if an exception occurs.

=== "The Terminal Output"

    ```bash
    php bin/console app:import-data
    # Import completed.

    # In another terminal while the first is running:
    php bin/console app:import-data
    # Another import is already running.
    ```

---

## Blocking Locks

To wait until the lock is available:

```php
$lock->acquire(true);  // Block until acquired
```

Use with caution: set a timeout to avoid infinite waits:

```php
$lock = $this->lockFactory->createLock('import-data', 30);
$lock->acquire(true);  // Blocks up to 30 seconds (auto-expiry)
```

---

## Lock Stores

The default store is **flock** (file-based), which works for single-server setups. For multiple servers, use Redis or PDO.

**Redis store** (distributed locking):

```bash
composer require symfony/lock symfony/lock-store-redis
```

Configure Redis in `config/packages/framework.php` or YAML:

```yaml
# config/packages/framework.yaml
framework:
    lock: 'redis://localhost'
```

Or for named locks:

```yaml
framework:
    lock:
        default: 'redis://localhost'
        import-data: 'redis://localhost'
```

Set `REDIS_URL` or configure the Redis DSN. Locks use Redis keys with TTL for auto-expiry.

**PDO store** (database-backed locking):

```bash
composer require symfony/lock symfony/lock-store-pdo
```

The PDO store creates a table for lock metadata and works with MySQL, PostgreSQL, or SQLite. Use when Redis is not available.

**Memcached store**:

```bash
composer require symfony/lock symfony/lock-store-memcached
```

Use Memcached for distributed locking when the store is already in your stack.

---

## Standalone Usage

Without the framework, create a factory manually:

```php
use Symfony\Component\Lock\LockFactory;
use Symfony\Component\Lock\Store\FlockStore;
use Symfony\Component\Lock\Store\RedisStore;

$store = new FlockStore('/tmp/locks');
$factory = new LockFactory($store);

$lock = $factory->createLock('my-resource', 30);
if ($lock->acquire()) {
    try {
        // ...
    } finally {
        $lock->release();
    }
}
```

---

## Keyed Locks

Use different lock names for different resources (e.g. per-user or per-entity):

```php
$lock = $this->lockFactory->createLock('order-update-' . $orderId);
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Always release in `finally` | Ensures lock is released on exception |
| Use short-lived locks | Reduces risk of deadlocks |
| Prefer non-blocking for CLI | Fail fast; let the user retry |
| Use blocking for workers | Wait for the previous job to finish |
| Name locks uniquely | Avoid collisions between different features |
| Use Redis/PDO for multi-server | Flock is file-based and not shared across hosts |
