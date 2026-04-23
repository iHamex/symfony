# Setup & Installation

This chapter walks you through installing PHP 8.4, Composer, the Symfony CLI, and creating your first Symfony 8 project. By the end, you will have a working application you can run locally.

## Overview

Symfony 8 is a PHP framework for building web applications. Before writing any code, you need a development environment with the right tools. This chapter covers the minimal setup required to create and run a Symfony 8 project.

## What You Will Learn

- How to verify and install PHP 8.4+
- How to install Composer and the Symfony CLI
- How to create a new Symfony 8 project
- How to start the development server and verify the installation
- How to troubleshoot common installation issues
- How to choose and install optional packs (webapp, API, etc.)

## Prerequisites

You should be comfortable using the command line (Terminal on macOS/Linux, PowerShell or Command Prompt on Windows). Basic familiarity with PHP is helpful but not strictly required for installation.

---

## PHP 8.4 Requirements

Symfony 8 requires **PHP 8.4 or higher**. Check your PHP version:

```bash
php -v
```

You should see output similar to:

```
PHP 8.4.x (cli) (built: ...)
```

!!! danger "PHP Version Matters"
    If you see PHP 8.3 or lower, Symfony 8 will not work. Upgrade to PHP 8.4 before continuing. On macOS, use Homebrew: `brew install php@8.4`. On Windows, download from [windows.php.net](https://windows.php.net/).

### Required PHP Extensions

Symfony 8 requires several PHP extensions. Verify them with:

```bash
php -m
```

| Extension | Purpose |
|-----------|---------|
| `ctype` | Character type checking |
| `curl` | HTTP client |
| `dom` | XML/DOM processing |
| `fileinfo` | MIME type detection |
| `json` | JSON encoding/decoding |
| `mbstring` | Multibyte string handling |
| `openssl` | TLS/SSL, encryption |
| `pcre` | Regular expressions |
| `tokenizer` | PHP tokenizer |
| `xml` | XML parsing |

For database support, you also need `pdo` and the appropriate driver (`pdo_mysql`, `pdo_pgsql`, `pdo_sqlite`).

=== "The Code"

    ```bash
    # Check if required extensions are loaded
    php -r "foreach (['ctype','curl','dom','fileinfo','json','mbstring','openssl','pcre','tokenizer','xml'] as \$ext) { echo \$ext . ': ' . (extension_loaded(\$ext) ? 'ok' : 'MISSING') . PHP_EOL; }"
    ```

=== "The Explanation"

    This one-liner checks each required extension. Any `MISSING` entry must be installed via your system package manager or PHP build.

=== "The Terminal Output"

    ```
    ctype: ok
    curl: ok
    dom: ok
    ...
    ```

---

## Installing Composer

Composer is PHP's dependency manager. Symfony projects use Composer to install the framework and third-party packages.

**Install Composer globally:**

```bash
# Download and install
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
php -r "unlink('composer-setup.php');"
```

Verify the installation:

```bash
composer --version
```

!!! note "Composer on Windows"
    On Windows, use the [Composer installer](https://getcomposer.org/Composer-Setup.exe) or install via Scoop: `scoop install composer`.

### Composer Best Practices

- Run `composer validate` in your project to check `composer.json` for issues.
- Use `composer update --lock` to refresh the lock file without upgrading packages.
- For production, run `composer install --no-dev --optimize-autoloader` to skip dev dependencies and optimize autoloading.

---

## Installing the Symfony CLI (Recommended)

The Symfony CLI provides convenient commands for local development: `symfony serve`, `symfony console`, and automatic environment detection.

**On macOS/Linux:**

```bash
curl -sS https://get.symfony.com/cli/installer | bash
# Add to PATH (often ~/.symfony5/bin)
export PATH="$HOME/.symfony5/bin:$PATH"
```

**On Windows (with Scoop):**

```powershell
scoop install symfony-cli
```

Verify:

```bash
symfony version
```

!!! note "Symfony CLI Is Optional"
    You can run Symfony without the CLI using `php -S localhost:8000 -t public/`. The CLI adds niceties like automatic HTTPS, environment detection, and integration with Symfony tools.

### Useful Symfony CLI Commands

| Command | Purpose |
|---------|---------|
| `symfony serve` | Start the local web server |
| `symfony console` | Run Symfony console commands (alias for `php bin/console`) |
| `symfony check:requirements` | Verify PHP and extension requirements |
| `symfony local:php:list` | List installed PHP versions |
| `symfony var:export` | Export environment variables for local use |

---

## Creating a New Symfony 8 Project

Use Composer to create a new project from the Symfony skeleton:

=== "The Code"

    ```bash
    composer create-project symfony/skeleton:"8.*" my_project
    cd my_project
    ```

=== "The Explanation"

    - `composer create-project` downloads the `symfony/skeleton` package and creates a new directory.
    - `"8.*"` constrains the version to Symfony 8.x.
    - `my_project` is the project directory name—change it as needed.
    - After creation, `cd` into the project directory.

=== "The Terminal Output"

    ```
    Creating a "symfony/skeleton:8.*" project at "./my_project"
    Installing symfony/skeleton (8.0.x)
      - Installing symfony/skeleton (8.0.x): Extracting archive
    Created project in /path/to/my_project
    ...
    ```

### Alternative: API Skeleton

For API-only applications (no Twig, no web UI):

```bash
composer create-project symfony/skeleton:"8.*" my_api
cd my_api
composer require api
```

The `api` pack adds API Platform or REST-related components. Use when building headless backends.

---

## Project Structure

A fresh Symfony 8 skeleton has this layout:

| Directory/File | Purpose |
|----------------|---------|
| `bin/` | Executable scripts (e.g. `console`) |
| `config/` | Configuration files (PHP, YAML) |
| `public/` | Web root; `index.php` is the front controller |
| `src/` | Your application code (controllers, services) |
| `var/` | Cache, logs, and other runtime data |
| `composer.json` | Project dependencies and metadata |
| `composer.lock` | Locked dependency versions |

!!! symfony8 "Symfony 8 Directory Structure"
    Symfony 8 keeps the same structure as Symfony 6/7. The `config/` directory prefers PHP configuration; YAML remains supported for compatibility.

### Important Files

- **`public/index.php`** — Front controller. All web requests are routed here.
- **`config/bundles.php`** — Bundle registration. Controls which Symfony bundles are loaded.
- **`config/services.php`** or **`config/services.yaml`** — Service container configuration.
- **`.env`** — Environment variables (default values; safe to commit).
- **`.env.local`** — Local overrides (never commit; contains secrets).

---

## Installing the Web Application Bundle

The skeleton is minimal. For a typical web app with routing, Twig, and asset support, add the webapp pack:

=== "The Code"

    ```bash
    composer require webapp
    ```

=== "The Explanation"

    The `webapp` pack pulls in common packages: `symfony/routing`, `symfony/twig-bundle`, `symfony/asset-mapper`, and others. This gives you a full web application stack.

=== "The Terminal Output"

    ```
    Using version ^8.0 for symfony/webapp-pack
    ...
    Package operations: 15 installs, 0 updates, 0 removals
    ```

### Other Packs

| Pack | Use Case |
|------|----------|
| `webapp` | Full web app with Twig, templates, AssetMapper |
| `api` | REST/API Platform |
| `orm-pack` | Doctrine ORM only |
| `maker` | Code generators (dev only) |
| `debug` | Debug toolbar and profiler (dev only) |

---

## Starting the Development Server

Run the application locally:

=== "The Code"

    ```bash
    # With Symfony CLI (recommended)
    symfony serve

    # Or with PHP built-in server
    php -S localhost:8000 -t public/
    ```

=== "The Explanation"

    - `symfony serve` starts a server (usually on `http://localhost:8000`) with optional HTTPS.
    - `php -S` uses PHP's built-in web server; `-t public/` sets the document root to the `public/` directory.

=== "The Terminal Output"

    ```
    [OK] Server listening on http://127.0.0.1:8000
    ```

### Custom Port and Host

```bash
symfony serve --port=8080
symfony serve --port=8000 --no-tls
php -S 0.0.0.0:8000 -t public/
```

Use `0.0.0.0` to accept connections from other machines (e.g. for mobile testing).

---

## Verifying the Installation

Open `http://localhost:8000` in your browser. You should see the default Symfony welcome page.

If you see a page with the Symfony logo and "Welcome to Symfony," your installation is successful.

### Verify Requirements

```bash
php bin/console about
```

This shows PHP version, Symfony version, and environment. For a detailed check:

```bash
symfony check:requirements
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `composer: command not found` | Ensure Composer is in your PATH or use `php composer.phar` |
| `PHP version too low` | Install PHP 8.4 and ensure `php` points to it |
| Port 8000 in use | Use `symfony serve --port=8080` or `php -S localhost:8080 -t public/` |
| Permission denied on `var/` | Run `chmod -R 777 var/` (development only) |
| Extension missing | Install via package manager (e.g. `apt install php8.4-mbstring`) |
| Composer memory limit | Run `COMPOSER_MEMORY_LIMIT=-1 composer install` |
| SSL certificate errors | Use `symfony server:ca:install` to trust the local CA |

### Common Pitfalls

!!! danger "Do Not Run as Root"
    Avoid running `composer install` or the web server as root. Use a regular user account.

!!! warning "var/ Directory"
    The `var/` directory must be writable by the web server. In production, ensure proper permissions (e.g. `chown www-data:www-data var/`).

---

## Migration from Symfony 6/7

If upgrading an existing project:

1. Update `composer.json`: `"symfony/skeleton": "^8.0"` (or equivalent).
2. Run `composer update` and resolve any dependency conflicts.
3. Run `php bin/console debug:container` to ensure services load.
4. Migrate YAML config to PHP if desired (see [Configuration & Environment Variables](configuration-env-vars.md)).
5. Run your test suite and fix deprecations.

---

## Next Steps

With your project running, proceed to [Creating Pages](creating-pages.md) to add your first controller and route.
