# Bundles

A bundle is a self-contained package of code, configuration, and resources that extends Symfony. The framework itself is a collection of bundles (FrameworkBundle, TwigBundle, etc.). Third-party packages and your own reusable features are also distributed as bundles.

## Overview

Bundles are the primary way to add functionality to a Symfony application. They can register services, define routes, load configuration, and provide templates or assets. Understanding bundles helps you organize your application and integrate third-party packages.

## What You Will Learn

- What a bundle is and how it integrates with Symfony
- How to create a custom bundle
- How bundles register services, routes, and config
- How to install and configure third-party bundles
- Best practices and when to create a bundle

## Prerequisites

You should understand [Services & Dependency Injection](services-di.md) and [Configuration & Environment Variables](../getting-started/configuration-env-vars.md). Basic Composer usage is assumed.

---

## Bundle Structure

A bundle typically has this layout:

```
MyBundle/
├── MyBundle.php          # Bundle class
├── Resources/
│   ├── config/           # Default configuration
│   │   └── definition.php
│   ├── views/            # Templates
│   └── public/           # Assets (optional)
├── DependencyInjection/
│   ├── MyBundleExtension.php
│   └── Configuration.php
└── ...
```

---

## The Bundle Class

The bundle class extends `AbstractBundle` and is the entry point for the bundle:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\MyFeature;

    use Symfony\Component\HttpKernel\Bundle\AbstractBundle;

    final class MyFeatureBundle extends AbstractBundle
    {
        public function getPath(): string
        {
            return \dirname(__DIR__);
        }
    }
    ```

=== "The Explanation"

    - **AbstractBundle**: Provides default implementations. Override methods to customize.
    - **getPath()**: Returns the bundle directory. Used for loading resources.
    - **Registration**: Add to `config/bundles.php` to enable the bundle.

---

## Registering a Bundle

Bundles are registered in `config/bundles.php`:

=== "The Code"

    ```php
    <?php

    return [
        Symfony\Bundle\FrameworkBundle\FrameworkBundle::class => ['all' => true],
        Symfony\Bundle\TwigBundle\TwigBundle::class => ['all' => true],
        App\MyFeature\MyFeatureBundle::class => ['all' => true],
    ];
    ```

=== "The Explanation"

    - **Key**: Bundle class name.
    - **Value**: Environment(s) where the bundle is loaded. `['all' => true]` loads in all envs. Use `['dev' => true, 'test' => true]` for dev-only bundles.

---

## Bundle Extension and Configuration

The extension loads configuration and registers services:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\MyFeature\DependencyInjection;

    use Symfony\Component\Config\FileLocator;
    use Symfony\Component\DependencyInjection\ContainerBuilder;
    use Symfony\Component\DependencyInjection\Loader\PhpFileLoader;
    use Symfony\Component\HttpKernel\DependencyInjection\Extension;

    final class MyFeatureExtension extends Extension
    {
        public function load(array $configs, ContainerBuilder $container): void
        {
            $loader = new PhpFileLoader($container, new FileLocator(__DIR__ . '/../../Resources/config'));
            $loader->load('services.php');

            $configuration = new Configuration();
            $config = $this->processConfiguration($configuration, $configs);

            $container->setParameter('my_feature.api_url', $config['api_url']);
        }
    }
    ```

=== "The Explanation"

    - **load()**: Called when the container is built. Load service definitions and process config.
    - **processConfiguration()**: Validates and merges config from `config/packages/my_feature.php`.
    - **setParameter()**: Expose config as container parameters.

---

## Configuration Class

Define the structure and defaults for bundle configuration:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    namespace App\MyFeature\DependencyInjection;

    use Symfony\Component\Config\Definition\Builder\TreeBuilder;
    use Symfony\Component\Config\Definition\ConfigurationInterface;

    final class Configuration implements ConfigurationInterface
    {
        public function getConfigTreeBuilder(): TreeBuilder
        {
            $treeBuilder = new TreeBuilder('my_feature');
            $rootNode = $treeBuilder->getRootNode();

            $rootNode
                ->children()
                    ->scalarNode('api_url')->defaultValue('https://api.example.com')->end()
                    ->integerNode('timeout')->defaultValue(30)->end()
                ->end();

            return $treeBuilder;
        }
    }
    ```

=== "The Explanation"

    - **TreeBuilder**: Defines the config schema. Validates and provides defaults.
    - **my_feature**: Root key. Users configure under `my_feature:` in YAML or `'my_feature' => [...]` in PHP.
    - **scalarNode/integerNode**: Type validation. Invalid config throws at boot.

---

## Loading Routes from a Bundle

Bundles can expose routes:

=== "The Code"

    ```php
    // config/routes.php (or in the bundle)
    return [
        '_my_feature' => [
            'resource' => '@MyFeatureBundle/config/routes.php',
            'prefix' => '/my-feature',
        ],
    ];
    ```

=== "The Explanation"

    - **resource**: Path to a route file. `@MyFeatureBundle` resolves to the bundle path.
    - **prefix**: All routes from that file get the prefix.

---

## Installing Third-Party Bundles

Use Composer to add bundles. Many bundles use Symfony Flex for auto-configuration:

```bash
composer require symfony/orm-pack
composer require symfony/maker-bundle --dev
```

Flex may run recipes that add config files and modify `bundles.php`. For bundles without Flex, you register the bundle manually and copy config from the package docs.

!!! note "Flex Recipes"
    Symfony Flex applies "recipes" when installing packages. Recipes can add config, create directories, and register bundles. Review changes before committing.

---

## When to Create a Bundle

| Scenario | Recommendation |
|----------|----------------|
| Reusable across projects | Create a bundle |
| Feature only in one app | Use `src/` and services |
| Third-party integration | Use existing bundle or create one |
| Microservice or API-only | Minimal bundles; avoid unnecessary ones |

!!! symfony8 "Bundles in Symfony 8"
    Symfony 8 continues to use bundles for core and third-party features. The trend is toward lighter bundles with more convention over configuration. Many features are enabled by default with minimal config.

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use Configuration class | Validated, documented config |
| Prefix parameters | Avoid conflicts (`my_feature.`) |
| Document config options | Help users configure correctly |
| Keep bundle focused | Single responsibility |

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Extension not loaded | Naming: `MyFeatureExtension` for `MyFeatureBundle` |
| Config not found | Ensure `config/packages/my_feature.php` exists |
| Routes not registered | Add to `config/routes.php` or bundle routes |
| Services not autowired | Check `load()` and service definitions |

---

## CLI Workflows

```bash
# List registered bundles
php bin/console debug:container --tag=kernel.bundle

# Show bundle config
php bin/console debug:config my_feature
```

---

## Next Steps

With the architecture section complete, proceed to [Databases & Doctrine](../basics/databases-doctrine.md) for database and Doctrine integration, or explore other sections from the navigation.
