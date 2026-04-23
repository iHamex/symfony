# Deployment

Deploying a Symfony 8 application to production involves preparing the codebase, configuring the environment, and running the application behind a web server. This chapter covers the standard deployment workflow, environment variables, and common server setups.

## What You Will Learn

- How to prepare a Symfony application for production
- How to configure environment variables and secrets
- How to deploy behind Apache or Nginx
- How to set up CI/CD workflows and blue-green or canary rollouts
- How to implement liveness and readiness health checks
- How to manage secrets lifecycle and rotation

## Prerequisites

You should understand the Symfony directory structure, the `APP_ENV` and `APP_DEBUG` settings, and basic server administration. Familiarity with PHP-FPM and reverse proxies is helpful.

---

## Concept: Production Deployment

**Deployment** is the process of making your application available to users. For Symfony, this typically means:

1. Installing dependencies (Composer)
2. Building assets (if using Encore or similar)
3. Clearing and warming the cache
4. Running migrations
5. Configuring the web server to route requests to PHP

The application runs with `APP_ENV=prod` and `APP_DEBUG=0` for security and performance.

---

## Context: Why a Structured Deployment Matters

Ad-hoc deployments (copying files, manual cache clears) lead to inconsistencies and downtime. A repeatable process ensures:

- All environments get the same steps
- Secrets are not committed
- Cache is rebuilt correctly
- Migrations run before traffic hits new code

---

## Preparing for Production

=== "The Code"

    ```bash
    # Install dependencies (no dev packages)
    composer install --no-dev --optimize-autoloader

    # Clear and warm cache
    php bin/console cache:clear --env=prod

    # Run migrations (if using Doctrine)
    php bin/console doctrine:migrations:migrate --no-interaction
    ```

=== "The Explanation"

    - **--no-dev**: Skips dev dependencies (PHPUnit, profiler, etc.). Reduces size and avoids loading dev code.
    - **--optimize-autoloader**: Generates a class map for faster autoloading.
    - **cache:clear --env=prod**: Rebuilds the production cache. The cache is precompiled for better performance.
    - **doctrine:migrations:migrate**: Applies pending migrations. Use `--no-interaction` for automated deployments.

=== "The Terminal Output"

    ```bash
    composer install --no-dev --optimize-autoloader
    # Installing dependencies from lock file...

    php bin/console cache:clear --env=prod
    # [OK] Cache for the "prod" environment has been successfully cleared.

    php bin/console doctrine:migrations:migrate --no-interaction
    # Migrating up to Migration20240101120000
    # [OK] Migration Migration20240101120000 executed
    ```

---

## Environment Variables

Symfony reads configuration from `.env` and environment variables. In production, set variables at the server level—never commit `.env.local` or secrets.

| Variable | Purpose |
|----------|---------|
| `APP_ENV` | Set to `prod` |
| `APP_DEBUG` | Set to `0` |
| `APP_SECRET` | Random string for CSRF, sessions, etc. |
| `DATABASE_URL` | Database connection string |
| `MAILER_DSN` | Mailer configuration |

Generate a strong `APP_SECRET`:

```bash
php -r "echo bin2hex(random_bytes(16));"
```

---

## Nginx Configuration

=== "The Code"

    ```nginx
    server {
        listen 80;
        server_name example.com;
        root /var/www/myapp/public;

        location / {
            try_files $uri /index.php$is_args$args;
        }

        location ~ ^/index\.php(/|$) {
            fastcgi_pass unix:/var/run/php/php8.4-fpm.sock;
            fastcgi_split_path_info ^(.+\.php)(/.*)$;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
            fastcgi_param DOCUMENT_ROOT $realpath_root;
            internal;
        }

        location ~ \.php$ {
            return 404;
        }
    }
    ```

=== "The Explanation"

    - **root**: Points to `public/` so only that directory is exposed. `index.php` and assets are served from here.
    - **try_files**: Sends all requests to `index.php` if no static file matches.
    - **fastcgi_pass**: Forwards to PHP-FPM. Adjust the socket path for your system.
    - **internal**: Ensures `index.php` is only reachable via internal redirect.

=== "The Terminal Output"

    ```bash
    # After configuring, reload Nginx:
    sudo nginx -t && sudo systemctl reload nginx
    ```

---

## Apache Configuration

Using `public/.htaccess` (included in Symfony):

```apache
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/myapp/public

    <Directory /var/www/myapp/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

The default `.htaccess` rewrites all requests to `index.php`.

---

## Asset Compilation

If using Webpack Encore:

```bash
npm ci
npm run build
```

If using AssetMapper, no build step is needed. Ensure `public/build/` or `assets/` is deployed as appropriate.

---

## Zero-Downtime Deployments

For zero-downtime:

1. Deploy to a new directory or versioned path
2. Run migrations (backward compatible)
3. Warm cache
4. Switch symlink or load balancer to new version
5. Run post-deploy commands (e.g. messenger restart)

Use tools like Capistrano, Deployer, or GitLab CI to automate this.

---

## Deployment Checklist

| Step | Command / Action |
|------|------------------|
| Install deps | `composer install --no-dev --optimize-autoloader` |
| Build assets | `npm run build` (Encore) or none (AssetMapper) |
| Warm cache | `php bin/console cache:warmup --env=prod` |
| Migrations | `php bin/console doctrine:migrations:migrate --no-interaction` |
| Restart workers | `php bin/console messenger:stop-workers` or supervisor reload |

---

## Environment Variables in Production

Never commit `.env.local` or secrets. Use:

- Server environment (systemd, Apache, Nginx)
- Platform variables (Upsun, Heroku, etc.)
- Secret managers (Vault, AWS Secrets Manager)

---

## PHP-FPM Tuning

```ini
; php-fpm pool config
pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
pm.max_requests = 500
```

Adjust `pm.max_children` based on memory and expected load.

---

## Health Checks: Liveness and Readiness

Orchestrators (Kubernetes, Docker Swarm, ECS) use probes to decide when to restart containers or route traffic.

| Probe | Purpose | Failure action |
|-------|---------|----------------|
| **Liveness** | Is the process alive? | Restart container |
| **Readiness** | Can the app accept traffic? | Remove from load balancer |

=== "The Code"

    ```php
    // src/Controller/HealthController.php
    <?php

    namespace App\Controller;

    use Doctrine\DBAL\Connection;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Contracts\Cache\CacheInterface;

    #[Route('/health', name: 'health_')]
    class HealthController extends AbstractController
    {
        public function __construct(
            private ?Connection $connection = null,
            private ?CacheInterface $cache = null,
        ) {}

        #[Route('/live', name: 'liveness', methods: ['GET'])]
        public function liveness(): Response
        {
            return new Response('OK', 200, ['Content-Type' => 'text/plain']);
        }

        #[Route('/ready', name: 'readiness', methods: ['GET'])]
        public function readiness(): Response
        {
            $checks = [
                'database' => $this->checkDatabase(),
                'cache' => $this->checkCache(),
            ];
            $healthy = !in_array(false, $checks, true);
            return new JsonResponse([
                'status' => $healthy ? 'ready' : 'not_ready',
                'checks' => $checks,
            ], $healthy ? 200 : 503);
        }

        private function checkDatabase(): bool
        {
            if ($this->connection === null) return true;
            try {
                $this->connection->executeQuery('SELECT 1');
                return true;
            } catch (\Throwable) {
                return false;
            }
        }

        private function checkCache(): bool
        {
            if ($this->cache === null) return true;
            try {
                $this->cache->get('health_check', fn () => true);
                return true;
            } catch (\Throwable) {
                return false;
            }
        }
    }
    ```

=== "The Explanation"

    - **Liveness** is minimal: return 200 if the process runs. No DB or cache. Fast and cheap.
    - **Readiness** verifies dependencies. If DB is down, return 503 so the orchestrator stops sending traffic.
    - Keep checks under 1 second. Use `SELECT 1` for DB; avoid heavy queries.

=== "Kubernetes Example"

    ```yaml
    livenessProbe:
      httpGet:
        path: /health/live
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 5
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 3
    ```

---

## CI/CD Workflow

A concrete GitHub Actions workflow for building, testing, and deploying a Symfony 8 application.

=== "The Code"

    ```yaml
    # .github/workflows/deploy.yml
    name: Deploy

    on:
      push:
        branches: [main]

    env:
      PHP_VERSION: '8.4'

    jobs:
      test:
        runs-on: ubuntu-latest
        services:
          mysql:
            image: mysql:8.0
            env:
              MYSQL_ROOT_PASSWORD: root
              MYSQL_DATABASE: test
            ports:
              - 3306:3306
            options: --health-cmd="mysqladmin ping" --health-interval=10s --health-timeout=5s --health-retries=3
        steps:
          - uses: actions/checkout@v4

          - name: Setup PHP
            uses: shivammathur/setup-php@v2
            with:
              php-version: ${{ env.PHP_VERSION }}
              extensions: intl, pdo_mysql
              coverage: none

          - name: Install dependencies
            run: composer install --no-progress --prefer-dist

          - name: Run tests
            run: php bin/phpunit
            env:
              APP_ENV: test
              DATABASE_URL: mysql://root:root@127.0.0.1:3306/test
              KERNEL_CLASS: App\Kernel

      deploy:
        needs: test
        runs-on: ubuntu-latest
        if: github.ref == 'refs/heads/main'
        steps:
          - uses: actions/checkout@v4

          - name: Setup PHP
            uses: shivammathur/setup-php@v2
            with:
              php-version: ${{ env.PHP_VERSION }}

          - name: Install dependencies
            run: composer install --no-dev --optimize-autoloader --no-progress

          - name: Warm cache
            run: php bin/console cache:warmup --env=prod

          - name: Deploy to production
            run: |
              # rsync, scp, or platform-specific CLI (e.g. upsun deploy)
              echo "Deploy step - replace with your deployment command"
    ```

=== "The Explanation"

    - **test** job runs on every push. **deploy** runs only on `main` after tests pass.
    - **composer install --no-dev** in deploy skips dev dependencies. **--optimize-autoloader** improves autoloading.
    - **cache:warmup --env=prod** precompiles config, routes, and Twig. Run before switching traffic.
    - Replace the deploy step with rsync, Capistrano, Deployer, or platform CLI (Upsun, Heroku).

=== "GitLab CI Alternative"

    ```yaml
    # .gitlab-ci.yml
    stages:
      - test
      - deploy

    test:
      stage: test
      image: php:8.4-cli
      script:
        - composer install
        - php bin/phpunit
      variables:
        APP_ENV: test
        DATABASE_URL: mysql://root:root@mysql:3306/test

    deploy:
      stage: deploy
      script:
        - composer install --no-dev --optimize-autoloader
        - php bin/console cache:warmup --env=prod
        - upsun deploy
      only:
        - main
    ```

---

## Blue-Green and Canary Rollouts

**Blue-green**: Deploy to a parallel environment (green), validate, then switch traffic. **Canary**: Route a small percentage of traffic to the new version, then gradually increase.

=== "Blue-Green with Symlink"

    ```bash
    # Directory layout: /var/www/myapp/releases/20250220120000
    # Current symlink: /var/www/myapp/current -> releases/20250220120000

    # 1. Deploy to new release directory
    rsync -avz ./build/ deploy@server:/var/www/myapp/releases/20250220130000/

    # 2. On server: run migrations, warm cache
    cd /var/www/myapp/releases/20250220130000
    php bin/console doctrine:migrations:migrate --no-interaction
    php bin/console cache:warmup --env=prod

    # 3. Switch symlink atomically
    ln -sfn /var/www/myapp/releases/20250220130000 /var/www/myapp/current

    # 4. Reload PHP-FPM to pick up new code
    sudo systemctl reload php8.4-fpm
    ```

=== "Canary with Nginx"

    ```nginx
    # Split traffic: 10% to canary, 90% to stable
    upstream backend {
        server 127.0.0.1:9000 weight=9;
        server 127.0.0.1:9001 weight=1;
    }

    server {
        location / {
            proxy_pass http://backend;
        }
    }
    ```

    Run two PHP-FPM pools (port 9000 = stable, 9001 = canary). Deploy new code to canary pool, monitor errors and latency, then promote.

=== "Kubernetes Rolling Update"

    ```yaml
    spec:
      replicas: 3
      strategy:
        type: RollingUpdate
        rollingUpdate:
          maxSurge: 1
          maxUnavailable: 0
    ```

    New pods are created before old ones are terminated. **maxUnavailable: 0** ensures capacity during rollout. Use **readinessProbe** so new pods receive traffic only when ready.

!!! abstract "Rollout Best Practices"
    Migrations must be backward compatible (add columns, avoid dropping until next release). Warm cache before switching. Use health checks so load balancers only route to ready instances.

---

## Secrets Lifecycle Management

Secrets (API keys, DB passwords, tokens) must be injected at runtime, rotated periodically, and never committed.

=== "Symfony Secrets"

    ```bash
    # Generate keys (first time, per environment)
    php bin/console secrets:generate-keys --env=prod

    # Set a secret (prompts for value)
    php bin/console secrets:set DATABASE_URL --env=prod

    # Set from file or stdin
    echo -n "mysql://user:pass@host/db" | php bin/console secrets:set DATABASE_URL --env=prod

    # List secrets (names only, not values)
    php bin/console secrets:list --env=prod

    # Remove a secret
    php bin/console secrets:remove APP_OLD_KEY --env=prod
    ```

    Secrets are stored in `config/secrets/prod/` encrypted. The decryption key (`prod.decrypt.private.php`) must be on the server or in the deployment pipeline.

=== "Vault and External Stores"

    For production, use HashiCorp Vault, AWS Secrets Manager, or Azure Key Vault. Inject secrets as environment variables at container start:

    ```yaml
    # Kubernetes: mount secret as env
    env:
      - name: DATABASE_URL
        valueFrom:
          secretKeyRef:
            name: app-secrets
            key: database-url
    ```

    Or use a sidecar that fetches secrets and writes to a file; the app reads from the file.

=== "Rotation Workflow"

    | Step | Action |
    |------|--------|
    | 1. Generate new secret | Create new password/API key in vault or secrets manager |
    | 2. Deploy with both | Support old and new (e.g. read replica with new creds) |
    | 3. Switch primary | Update app to use new secret |
    | 4. Remove old | Delete old secret after verification |

    For `APP_SECRET` (CSRF, sessions): rotating invalidates existing sessions. Prefer low-frequency rotation or use stateless CSRF (Symfony 7.2+).

!!! danger "Secrets in CI/CD"
    Never log secrets. Use masked variables in GitHub Actions (`::add-mask::`). Store decryption keys in secure storage (e.g. GitHub Secrets). Restrict secret access to production deploy jobs only.

---

## Rollback Strategy

Keep previous release directory. On failure, switch symlink back and run `cache:clear`. Ensure migrations are backward compatible so rollback does not require down migrations.

=== "Quick Rollback"

    ```bash
    ln -sfn /var/www/myapp/releases/20250220120000 /var/www/myapp/current
    sudo systemctl reload php8.4-fpm
    ```

=== "Rollback Checklist"

    | Item | Action |
    |------|--------|
    | Code | Switch symlink to previous release |
    | Cache | Run `cache:clear --env=prod` or delete `var/cache/prod` |
    | Migrations | Do not run down migrations; schema must stay compatible |
    | Workers | Restart messenger workers to pick up old code |
