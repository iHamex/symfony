# Files & Filesystem

Symfony's **Filesystem** component provides platform-independent utilities for filesystem operations: creating directories, copying and moving files, removing paths, and handling permissions. It abstracts differences between operating systems and throws consistent exceptions on failure. This chapter covers installation, core operations, path handling, atomic writes, mirrors, and production best practices.

## What You Will Learn

- How to install and use the Filesystem component
- How to create directories, copy files, remove paths, and check existence
- How to use mirror for directory sync and dumpFile for atomic writes
- How to handle exceptions and permissions
- Production considerations for temp files, storage, and security

## Prerequisites

You should understand file paths, permissions, and basic PHP I/O. Familiarity with dependency injection is helpful.

---

## Concept: The Filesystem Component

The Filesystem component wraps common filesystem operations behind a single `Filesystem` class. It creates directories recursively, copies and moves files, removes paths (including non-empty directories), and checks existence. All operations throw `IOException` or `IOExceptionInterface` on failure, providing consistent error handling across platforms.

---

## Context: Why the Filesystem Component

PHP's native `mkdir()`, `copy()`, and `unlink()` have inconsistent behavior and error reporting across platforms. The Filesystem component:

- Creates parent directories automatically
- Handles paths as strings, arrays, or Traversable
- Provides atomic file writes via `dumpFile`
- Supports directory mirroring with `mirror`
- Throws typed exceptions for all failures

---

## Installation

```bash
composer require symfony/filesystem
```

The component is typically installed as a dependency of FrameworkBundle. In Symfony, the `filesystem` service is available for injection.

---

## Basic Usage

=== "The Code"

    ```php
    <?php

    namespace App\Service;

    use Symfony\Component\Filesystem\Filesystem;
    use Symfony\Component\Filesystem\Exception\IOException;

    final class ExportService
    {
        public function __construct(
            private readonly Filesystem $filesystem,
        ) {}

        public function ensureExportDir(string $path): void
        {
            if (!$this->filesystem->exists($path)) {
                $this->filesystem->mkdir($path, 0755);
            }
        }

        public function exportToFile(string $path, string $content): void
        {
            $this->filesystem->dumpFile($path, $content);
        }
    }
    ```

=== "The Explanation"

    - **exists($path)**: Returns `true` if the path exists. Accepts string, array, or Traversable; returns `false` if any path is missing.
    - **mkdir($path, $mode)**: Creates directories recursively. Ignores already existing directories. `$mode` defaults to 0777.
    - **dumpFile($path, $content)**: Writes content atomically (writes to temp, then renames). Creates parent directories if needed.

=== "The Terminal Output"

    ```bash
    # No direct output. Use in service or command.
    ```

---

## Creating Directories

```php
// Single directory
$this->filesystem->mkdir('/var/www/myapp/var/export');

// Multiple directories
$this->filesystem->mkdir(['/var/export', '/var/backup']);

// Custom permissions (octal)
$this->filesystem->mkdir('/var/private', 0700);

// With umask applied (default 0000)
$this->filesystem->mkdir($path, 0755);
```

`mkdir` ignores directories that already exist; it does not throw on existing paths.

---

## Copying Files

```php
// Copy file (only if source newer than target)

$this->filesystem->copy('/path/to/source.txt', '/path/to/dest.txt');

// Force overwrite
$this->filesystem->copy('/path/to/source.txt', '/path/to/dest.txt', true);
```

For copying directories, use `mirror()` instead of `copy()`.

---

## Moving and Renaming

```php
$this->filesystem->rename('/path/to/old.txt', '/path/to/new.txt');
```

`rename` works across filesystems when the underlying PHP `rename()` supports it. On some systems, moving across partitions may fail.

---

## Removing Paths

```php
// Single file or directory
$this->filesystem->remove('/path/to/file.txt');
$this->filesystem->remove('/path/to/directory');

// Multiple paths
$this->filesystem->remove(['/tmp/a', '/tmp/b', '/tmp/c']);
```

`remove` recursively deletes directories and their contents. It does not throw if the path does not exist.

---

## Checking Existence

```php
$exists = $this->filesystem->exists('/path/to/file');
// true or false

if ($this->filesystem->exists($path)) {
    // ...
}

// Multiple paths: returns false if any is missing
$allExist = $this->filesystem->exists(['file1.txt', 'file2.txt']);
```

---

## Atomic Writes with dumpFile

`dumpFile` writes content to a temporary file and atomically renames it to the target. This prevents partial writes if the process is interrupted:

```php
$this->filesystem->dumpFile('/var/export/report.json', json_encode($data, JSON_PRETTY_PRINT));
```

Parent directories are created automatically. The operation is atomic at the filesystem level.

---

## Mirroring Directories

```php
// Sync source directory to target

$this->filesystem->mirror('/path/to/source', '/path/to/target');

// With options: delete files in target that don't exist in source
$this->filesystem->mirror('/path/to/source', '/path/to/target', null, [
    'delete' => true,
]);

// Copy options (e.g. override)
$this->filesystem->mirror('/path/to/source', '/path/to/target', null, [
    'delete' => true,
    'override' => true,
]);
```

`mirror` creates the target directory if it does not exist and copies files recursively. `delete` removes files in the target that are not in the source.

---

## Path Handling

The component provides `Path` and `PathException` for path manipulation:

```php
use Symfony\Component\Filesystem\Path;

$base = '/var/www/myapp';
$full = Path::join($base, 'var', 'cache', 'prod');
// /var/www/myapp/var/cache/prod

$relative = Path::makeRelative('/var/www/myapp/var/log', '/var/www/myapp');
// var/log

$canonical = Path::canonicalize('/var/www/../www/myapp');
// /var/www/myapp
```

---

## Chmod and Touch

```php
$this->filesystem->chmod('/path/to/file', 0644);
$this->filesystem->chmod(['/path/a', '/path/b'], 0755);

$this->filesystem->touch('/path/to/file');
$this->filesystem->touch('/path/to/file', time(), time());
```

`chmod` and `touch` accept strings, arrays, or Traversable for multiple paths.

---

## Symlinks

```php
// Create symbolic link
$this->filesystem->symlink('/path/to/source', '/path/to/link');

// Fallback to copy on filesystems that don't support symlinks (e.g. Windows)
$this->filesystem->symlink('/path/to/source', '/path/to/link', true);

// Read link target
$target = $this->filesystem->readlink('/path/to/link');
$canonical = $this->filesystem->readlink('/path/to/link', true);
```

---

## Temporary Files

```php
$tempPath = $this->filesystem->tempnam('/tmp', 'export_');
$tempPath = $this->filesystem->tempnam('/tmp', 'export_', '.csv');
```

---

## Append and Read

```php
$this->filesystem->appendToFile('/path/to/log.txt', "New log entry\n");
$this->filesystem->appendToFile('/path/to/log.txt', "Entry\n", true); // with lock

$content = $this->filesystem->readFile('/path/to/file.txt');
```

---

## Ownership and Permissions

```php
// Change owner (requires appropriate privileges)
$this->filesystem->chown('/path/to/file', 'www-data');
$this->filesystem->chown('/path/to/dir', 'www-data', true); // recursive

// Change group
$this->filesystem->chgrp('/path/to/file', 'nginx');
```

---

## Exception Handling

All operations throw `Symfony\Component\Filesystem\Exception\IOException` (or `IOExceptionInterface`) on failure:

```php
use Symfony\Component\Filesystem\Exception\IOException;

try {
    $this->filesystem->dumpFile($path, $content);
} catch (IOException $e) {
    $this->logger->error('Failed to write file', [
        'path' => $path,
        'message' => $e->getMessage(),
    ]);
    throw $e;
}
```

---

## Production Best Practices

| Practice | Reason |
|----------|--------|
| Use `dumpFile` for critical writes | Atomic writes prevent partial/corrupt files |
| Store user uploads outside `public/` | Serve via controller to control access |
| Use `var/` for cache and temp | Excluded from version control; writable |

---

## Integration with Symfony

Symfony uses the Filesystem component for cache warmup, log rotation, and asset handling. Inject `Filesystem` in your services:

```php
use Symfony\Component\Filesystem\Filesystem;

public function __construct(
    private readonly Filesystem $filesystem,
) {}
```

---

## Complete Example: Export Command

=== "The Code"

    ```php
    <?php

    namespace App\Command;

    use Symfony\Component\Console\Attribute\AsCommand;
    use Symfony\Component\Console\Command\Command;
    use Symfony\Component\Console\Input\InputInterface;
    use Symfony\Component\Console\Output\OutputInterface;
    use Symfony\Component\Filesystem\Filesystem;
    use Symfony\Component\Filesystem\Exception\IOException;

    #[AsCommand(name: 'app:export-products')]
    final class ExportProductsCommand extends Command
    {
        public function __construct(
            private readonly Filesystem $filesystem,
            private readonly string $projectDir,
        ) {
            parent::__construct();
        }

        protected function execute(InputInterface $input, OutputInterface $output): int
        {
            $exportDir = $this->projectDir . '/var/export';
            $this->filesystem->mkdir($exportDir);

            $data = [/* ... */];
            $path = $exportDir . '/products-' . date('Y-m-d') . '.json';

            try {
                $this->filesystem->dumpFile($path, json_encode($data, JSON_PRETTY_PRINT));
                $output->writeln('Exported to ' . $path);
                return Command::SUCCESS;
            } catch (IOException $e) {
                $output->getErrorOutput()->writeln('Export failed: ' . $e->getMessage());
                return Command::FAILURE;
            }
        }
    }
    ```

=== "The Explanation"

    - **mkdir**: Creates `var/export` if it does not exist.
    - **dumpFile**: Atomic write; no partial file on failure.
    - **IOException**: Catches filesystem errors.
