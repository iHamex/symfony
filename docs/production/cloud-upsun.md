# Cloud & Upsun

**Upsun** (formerly Platform.sh) is a cloud platform that supports Symfony out of the box. It provides managed databases, scaling, and Git-based deployments. This chapter covers deploying a Symfony 8 application to Upsun and configuring it for production.

## What You Will Learn

- How to configure a Symfony project for Upsun
- How to use Upsun's environment variables and services
- How to run deployments and migrations

## Prerequisites

You should understand Git, environment variables, and the Symfony deployment process. An Upsun account is required for deployment.

---

## Concept: Upsun

Upsun is a Platform-as-a-Service (PaaS) that builds and runs your application from a Git repository. You push code; Upsun builds it, runs migrations, and serves traffic. It provides MySQL, PostgreSQL, Redis, and other services as add-ons. Configuration is stored in `.upsun/config.yaml` in your repository.

---

## Context: Why Upsun for Symfony

Symfony and Upsun have a long-standing partnership. Upsun's build and deploy process is tailored for PHP and Symfony:

- Automatic Composer install
- Cache warmup
- Migration support
- Native support for Symfony's directory structure

---

## Project Setup

=== "The Code"

    ```yaml
    # .upsun/config.yaml

    name: my-symfony-app
    type: php:8.4
    runtime:
      extensions:
        - intl
        - opcache
        - pdo_mysql
    build:
      flavor: symfony
    web:
      commands:
        start: "php-fpm"
      upstream:
        socket_family: unix
        socket: "php-fpm.sock"
    relationships:
      database: "db:mysql"
    variables:
      env:
        APP_ENV: prod
        APP_DEBUG: 0
    ```

=== "The Explanation"

    - **type: php:8.4**: Uses PHP 8.4. Adjust for your requirement.
    - **flavor: symfony**: Uses the Symfony build flavor (Composer, cache warmup, etc.).
    - **relationships**: Connects to a MySQL service named `db`. Upsun injects `DATABASE_URL` from this.
    - **variables.env**: Sets production environment variables.

=== "The Terminal Output"

    ```bash
    upsun project:create
    # Follow prompts to create project and link repository.
    ```

---

## Services Configuration

Define a MySQL database in `.upsun/services.yaml`:

```yaml
db:
  type: mysql:8.0
  disk: 1024
```

Upsun creates the service and provides a relationship. The `DATABASE_URL` is automatically set from the relationship.

---

## Build and Deploy

On Git push, Upsun:

1. Clones the repository
2. Runs the build (Composer, asset compilation if configured)
3. Runs `cache:warmup`
4. Runs `doctrine:migrations:migrate` if the migration hook is enabled
5. Switches traffic to the new deployment

Enable migrations in the build hook:

```yaml
hooks:
  build: |
    composer install --no-dev --optimize-autoloader
    php bin/console cache:warmup --env=prod
  deploy: |
    php bin/console doctrine:migrations:migrate --no-interaction
```

---

## Environment Variables

Set secrets and configuration in the Upsun dashboard or via CLI:

```bash
upsun variable:create env:APP_SECRET --value "your-secret"
upsun variable:create env:MAILER_DSN --value "smtp://..."
```

Sensitive values should not be committed. Use Upsun's variable management.

---

## Local Development with Upsun CLI

Use the Upsun CLI to simulate the cloud environment locally:

```bash
upsun tunnel:open
# Provides local access to remote services (database, Redis)
```

Then set `DATABASE_URL` to the tunnel connection string for local development against the cloud database.

---

## Redis and Other Services

Add Redis in `.upsun/services.yaml`:

```yaml
redis:
  type: redis:7
```

Reference in `.upsun/config.yaml`:

```yaml
relationships:
  redis: "redis:redis"
```

Symfony receives `REDIS_URL` automatically. Use for sessions, cache, or Messenger.

---

## Cron Jobs

Define cron in `.upsun/config.yaml`:

```yaml
crons:
  sync:
    spec: "0 * * * *"
    cmd: "php bin/console app:sync"
```

---

## Multiple Applications

For monorepos or multiple apps, use the `applications` key and define each app with its own `type`, `relationships`, and `crons`.

---

## Production Checklist for Upsun

| Item | Action |
|------|--------|
| PHP 8.4 | `type: php:8.4` |
| Migrations | Enable in deploy hook |
| Secrets | Use Upsun variables, not .env |
| Logs | `upsun log` for streaming |
