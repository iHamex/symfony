# Configuration & Environment Variables

Configuration in Symfony is split across environment-specific files and environment variables. This chapter covers how to define, use, and validate configuration using PHP config and `.env` files.

## Overview

Symfony loads configuration from `config/` based on the environment (`dev`, `prod`, `test`). Sensitive or environment-specific values live in `.env` files or server environment variables. PHP configuration is preferred over YAML in Symfony 8.

## What You Will Learn

- How the configuration hierarchy works (framework, packages, env)
- How to use and define environment variables
- How to create custom configuration with PHP
- Best practices for secrets and deployment
- Validation, debugging, and migration from YAML

## Prerequisites

You should understand the basic Symfony project structure. Familiarity with PHP arrays and the concept of "environment" (dev vs prod) is helpful.

---

## Configuration Structure

```
config/
├── bundles.php          # Bundle registration
├── routes.php           # Route imports (optional)
├── services.php         # Service definitions
└── packages/
    ├── framework.php    # Framework config
    ├── twig.php
    └── ...
```

Environment-specific overrides live in `config/packages/dev/` and `config/packages/prod/`.

---

## Environment Variables

Symfony reads from `.env` and `.env.local` (git-ignored). Variables are referenced in config with `%env(VAR_NAME)%` or `$_ENV['VAR_NAME']`.

=== "The Code"

    ```bash
    # .env
    APP_ENV=dev
    APP_SECRET=your-secret-key
    DATABASE_URL="mysql://user:pass@127.0.0.1:3306/dbname"
    MAILER_DSN=null://null
    ```

    ```php
    // config/packages/doctrine.php
    return [
        'doctrine' => [
            'dbal' => [
                'url' => '%env(resolve:DATABASE_URL)%',
            ],
        ],
    ];
    ```

=== "The Explanation"

    - **.env**: Default values. Committed to version control (no secrets).
    - **.env.local**: Overrides. Never commit; use for local secrets.
    - **%env(...)%**: Processor syntax. `resolve:` resolves `DATABASE_URL` (e.g. for Docker-style URLs).

---

## Environment File Priority

Symfony loads env files in this order (later overrides earlier):

1. `.env`
2. `.env.local`
3. `.env.$APP_ENV` (e.g. `.env.dev`)
4. `.env.$APP_ENV.local` (e.g. `.env.dev.local`)

!!! danger "Never Commit Secrets"
    Do not put API keys, passwords, or tokens in `.env` if it is committed. Use `.env.local` (git-ignored) or Symfony secrets.

---

## Common Env Processors

| Processor | Purpose |
|-----------|---------|
| `default:value` | Fallback if var unset |
| `bool` | Cast to boolean |
| `int` | Cast to integer |
| `resolve` | Resolve DSN-style vars |
| `url` | Parse and validate URL |
| `json` | Parse JSON string |
| `csv` | Parse comma-separated list |

=== "The Code"

    ```php
    'api_key' => '%env(default:api_key_default:API_KEY)%',
    'debug' => '%env(bool:APP_DEBUG)%',
    'port' => '%env(int:SERVER_PORT)%',
    'allowed_hosts' => '%env(csv:ALLOWED_HOSTS)%',
    ```

=== "The Explanation"

    - **default**: If `API_KEY` is not set, use `api_key_default`.
    - **bool**: `APP_DEBUG=1` or `true` becomes `true`.
    - **int**: `SERVER_PORT=8000` becomes integer `8000`.
    - **csv**: `ALLOWED_HOSTS=host1.com,host2.com` becomes `['host1.com', 'host2.com']`.

---

## PHP Configuration

Symfony 8 prefers PHP config. Each package has a corresponding `.php` file returning an array:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    return [
        'framework' => [
            'secret' => '%env(APP_SECRET)%',
            'http_method_override' => false,
            'session' => true,
            'php_errors' => [
                'log' => true,
            ],
        ],
    ];
    ```

=== "The Explanation"

    - **config/packages/framework.php**: Returns the framework config. Keys match YAML structure.
    - **%env(APP_SECRET)%**: Injected at runtime from environment.

---

## Custom Configuration

Define your own config parameters and use them in services:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    // config/packages/my_app.php
    return [
        'my_app' => [
            'api_url' => '%env(MY_APP_API_URL)%',
            'max_items' => 100,
        ],
    ];
    ```

    ```php
    // In a service
    use Symfony\Component\DependencyInjection\Attribute\Autowire;

    public function __construct(
        #[Autowire('%my_app.api_url%')] private readonly string $apiUrl,
        #[Autowire('%my_app.max_items%')] private readonly int $maxItems,
    ) {}
    ```

=== "The Explanation"

    - **my_app**: Custom config key. Access via `%my_app.api_url%` and `%my_app.max_items%`.
    - **Autowire**: Injects the parameter value into the constructor.

!!! note "Parameter Naming"
    Use lowercase with underscores. Avoid conflicts with Symfony's reserved parameters (e.g. `kernel.project_dir`).

---

## Environment-Specific Overrides

Override config per environment:

=== "The Code"

    ```php
    <?php

    // config/packages/dev/web_profiler.php
    return [
        'web_profiler' => [
            'toolbar' => true,
            'intercept_redirects' => false,
        ],
    ];
    ```

    ```php
    <?php

    // config/packages/prod/monolog.php
    return [
        'monolog' => [
            'handlers' => [
                'main' => [
                    'type' => 'fingers_crossed',
                    'action_level' => 'error',
                    'handler' => 'nested',
                ],
            ],
        ],
    ];
    ```

=== "The Explanation"

    - **dev/**: Loaded when `APP_ENV=dev`. Enables toolbar, verbose logging.
    - **prod/**: Loaded when `APP_ENV=prod`. Optimized handlers, no toolbar.

---

## Secrets Management

For production, use Symfony's secrets or vaults instead of `.env`:

```bash
# Generate keys (first time)
php bin/console secrets:generate-keys

# Set a secret
php bin/console secrets:set DATABASE_URL

# List secrets (names only)
php bin/console secrets:list
```

Secrets are stored in `config/secrets/{env}/` and decrypted at runtime.

!!! danger "Never Commit Secrets"
    Do not put API keys, passwords, or tokens in `.env` if it is committed. Use `.env.local` (git-ignored) or Symfony secrets.

---

## Validation

Validate required env vars at boot. Options:

=== "Option 1: Config Processor"

    ```php
    // config/packages/framework.php
    'my_app' => [
        'api_url' => '%env(notempty:MY_APP_API_URL)%',
    ],
    ```

=== "Option 2: Bootstrap Check"

    ```php
    // config/bootstrap.php or early in Kernel
    if (!isset($_ENV['REQUIRED_API_KEY'])) {
        throw new \RuntimeException('REQUIRED_API_KEY must be set');
    }
    ```

=== "The Explanation"

    - **notempty**: Env processor that throws if the var is empty.
    - Failing early prevents runtime errors when a required var is missing.

---

## Debugging Configuration

```bash
# List all parameters
php bin/console debug:container --parameters

# Show a specific parameter
php bin/console debug:container --parameter=kernel.project_dir

# Validate config (no boot)
php bin/console lint:container
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use `.env.local` for secrets | Never committed |
| Prefer env processors | Type safety, validation |
| Use Symfony secrets in prod | Encrypted storage |
| Validate required vars | Fail fast |
| Document env vars | Add to README or .env.example |

---

## Migration from YAML

=== "Before (YAML)"

    ```yaml
    # config/packages/framework.yaml
    framework:
        secret: '%env(APP_SECRET)%'
        session: true
    ```

=== "After (PHP)"

    ```php
    // config/packages/framework.php
    <?php
    return [
        'framework' => [
            'secret' => '%env(APP_SECRET)%',
            'session' => true,
        ],
    ];
    ```

!!! symfony8 "PHP Config in Symfony 8"
    YAML and XML config remain supported. New projects and examples in this book use PHP config for consistency with modern Symfony 8 practices.

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Env var not found | Check `.env` and `.env.local`; ensure no typos |
| Config not loaded | Check `config/packages/` and environment |
| Secret in git | Use `secrets:set` or `.env.local`; rotate exposed secrets |
| Wrong type | Use `bool:`, `int:`, etc. processors |

---

## Next Steps

Explore how HTTP requests and responses flow through the application in [Requests & Responses](../architecture/requests-responses.md).
