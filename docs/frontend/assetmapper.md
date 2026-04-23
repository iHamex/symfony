# AssetMapper

**AssetMapper** is Symfony's built-in asset pipeline. It serves JavaScript and CSS directly from the `assets/` directory without a build step. It uses the browser's native ES module support and import maps to resolve dependencies. This chapter covers configuration, entry points, production tuning, and troubleshooting.

## What You Will Learn

- How to configure AssetMapper and define entry points
- How to organize assets and use import maps
- How to integrate Stimulus controllers with AssetMapper
- Production tuning: versioning, CDN, compression
- Adding npm packages without Node
- Troubleshooting common issues

## Prerequisites

You should understand basic JavaScript modules (import/export) and CSS. Familiarity with Twig is assumed.

---

## Concept: Import Maps and No-Build Assets

An **import map** tells the browser how to resolve module specifiers. When your JavaScript has `import 'lodash'`, the import map says: "fetch that from this URL." AssetMapper generates the import map from your `importmap.php` and `assets/` directory. The browser loads modules natively—no bundling required.

This works well for:

- Modern browsers with ES module support
- Applications that don't need heavy transpilation (TypeScript, JSX)
- Fast iteration without waiting for a build

---

## Context: Why AssetMapper

Webpack and similar tools bundle all JavaScript into one or a few files. This is powerful but adds complexity. AssetMapper keeps files separate and uses HTTP/2 multiplexing. For many applications, the result is simpler configuration and faster development. You edit a file, refresh the browser, and see changes immediately.

---

## Installing AssetMapper

```bash
composer require symfony/asset-mapper
```

The bundle is typically installed by default in Symfony 8 applications. It scans the `assets/` directory and builds the import map.

---

## Directory Structure

```
assets/
├── app.js              # Main entry point
├── app.css             # Main stylesheet
├── controllers/        # Stimulus controllers
│   ├── hello_controller.js
│   └── search_controller.js
└── images/
    └── logo.svg
```

Place all public assets under `assets/`. AssetMapper exposes them at URLs like `/assets/app.js`.

---

## Configuring the Import Map

=== "The Code"

    ```php
    <?php

    // importmap.php

    return [
        'app' => [
            'path' => 'app.js',
            'preload' => true,
        ],
        'bootstrap' => [
            'path' => 'https://cdn.jsdelivr.net/npm/bootstrap@5.3/dist/js/bootstrap.bundle.min.js',
            'type' => 'js',
            'preload' => true,
        ],
    ];
    ```

=== "The Explanation"

    - **app**: Entry point for your application. `path` is relative to `assets/`.
    - **bootstrap**: External dependency. AssetMapper can fetch and cache it, or the browser loads it from the CDN.
    - **preload**: Adds `<link rel="modulepreload">` for faster loading.

=== "The Terminal Output"

    ```bash
    php bin/console importmap:list
    # app       assets/app.js
    # bootstrap https://cdn.jsdelivr.net/npm/bootstrap@5.3/...
    ```

---

## Main Entry Point (app.js)

=== "The Code"

    ```javascript
    // assets/app.js

    import './app.css';
    import './bootstrap/bootstrap';

    import { application } from './controllers/application';
    import HelloController from './controllers/hello_controller';
    import SearchController from './controllers/search_controller';

    application.register('hello', HelloController);
    application.register('search', SearchController);
    application.start();
    ```

=== "The Explanation"

    - **import './app.css'**: AssetMapper supports CSS imports. They are converted to `<link>` tags.
    - **application**: The Stimulus application instance. Controllers are registered and started here.
    - **register('hello', HelloController)**: Connects the controller to `data-controller="hello"` in HTML.

=== "The Terminal Output"

    ```bash
    # No output. The import map is generated when the page is rendered.
    ```

---

## Using Assets in Twig

=== "The Code"

    ```twig
    {% extends 'base.html.twig' %}

    {% block stylesheets %}
        {{ parent() }}
        <link rel="stylesheet" href="{{ asset('app.css') }}">
    {% endblock %}

    {% block javascripts %}
        {{ importmap('app') }}
    {% endblock %}

    {% block body %}
        <div data-controller="hello" data-hello-name-value="World">
            <input data-hello-target="name" type="text">
            <span data-hello-target="output"></span>
        </div>
    {% endblock %}
    ```

=== "The Explanation"

    - **asset('app.css')**: Resolves to the URL of `assets/app.css`.
    - **importmap('app')**: Outputs the full import map and script tag for the `app` entry. This loads `app.js` and all its dependencies.
    - **data-controller="hello"**: Stimulus connects the `hello` controller to this element.

=== "The Terminal Output"

    ```bash
    # Rendered HTML includes:
    # <script type="importmap">{"imports":{"app":"/assets/app-abc123.js"}}</script>
    # <script type="module" src="/assets/app-abc123.js"></script>
    ```

---

## Adding npm Packages

AssetMapper can use packages from npm without a full Node build. Use the `importmap:require` command:

```bash
php bin/console importmap:require lodash
```

This adds the package to `importmap.php` and downloads it to `assets/vendor/`. You can then import it:

```javascript
import _ from 'lodash';
```

Not all npm packages work (they must be ES modules). For complex dependencies, Webpack Encore may be needed.

!!! note "ES Module Requirement"
    Packages must provide an ES module build. CommonJS-only packages will not work. Check the package's `module` or `exports` field in its `package.json`.

---

## Production Tuning

=== "Asset Versioning"

    In production (`APP_ENV=prod`), AssetMapper appends a hash to filenames (e.g. `app-abc123.js`) for cache busting. Configure in `config/packages/asset_mapper.php`:

    ```php
    // config/packages/asset_mapper.php
    use Symfony\Config\AssetMapperConfig;

    return static function (AssetMapperConfig $config): void {
        $config->path('assets/', 'assets');
    };
    ```

    Versioning is automatic when `framework.asset_mapper` is enabled and `APP_ENV=prod`.

=== "CDN and Asset Packages"

    Serve assets from a CDN by configuring an asset package:

    ```php
    // config/packages/framework.php
    $config->assets()
        ->basePath('build/')
        ->baseUrls(['https://cdn.example.com/']);
    ```

    Or use the `asset()` function with a package name when you have multiple packages.

=== "Compression"

    Enable gzip or Brotli on your web server (Nginx, Apache) for `.js` and `.css` files. AssetMapper does not compress; the server handles it.

=== "Preloading"

    Set `preload: true` for critical entry points in `importmap.php`. This adds `<link rel="modulepreload">` so the browser fetches modules earlier.

---

## Configuration Reference

=== "config/packages/asset_mapper.php"

    ```php
    <?php

    use Symfony\Config\AssetMapperConfig;

    return static function (AssetMapperConfig $config): void {
        $config->path('assets/', 'assets');
        // Exclude patterns if needed
        // $config->excludedPatterns(['*.map']);
    };
    ```

=== "Framework Integration"

    The `symfony/asset-mapper` bundle registers with the framework. Ensure `framework.asset_mapper` is enabled (default when the bundle is installed).

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| 404 on `/assets/app.js` | File not in `assets/` or wrong path | Ensure `assets/app.js` exists; path in importmap is relative to `assets/` |
| Import map empty | Syntax error in `importmap.php` | Run `php bin/console importmap:list`; check PHP syntax |
| Module not found | Wrong import path or package not installed | Use `importmap:require` for npm packages; use relative paths for local files |
| CSS not loading | CSS import in JS may need explicit handling | Ensure `import './app.css'` in entry; AssetMapper converts to link |
| Hash not in prod URL | `APP_ENV` not prod | Set `APP_ENV=prod`; clear cache |
| CORS on assets | Different domain | Serve assets from same origin or configure CORS headers |
| Stimulus controller 404 | Controller path wrong | Controllers in `assets/controllers/`; name `*_controller.js` |

!!! danger "Cache Clearing"
    After changing `importmap.php` or adding assets, run `php bin/console cache:clear` in production. In dev, the cache is usually cleared automatically.

---

## Versioned Asset URLs

AssetMapper appends a hash to filenames in production (e.g. `app-abc123.js`) for cache busting. The `asset()` and `importmap()` Twig functions automatically use the versioned URLs. No additional configuration needed when using the default setup.

---

## Summary

- **Import map**: Defines entry points and dependencies. Edit `importmap.php`.
- **Entry points**: Main JS file (e.g. `app.js`) imports CSS and registers Stimulus controllers.
- **npm packages**: Use `importmap:require` for ES-module-compatible packages.
- **Production**: Versioning automatic; enable CDN and compression on server.
- **Troubleshooting**: Check paths, run `importmap:list`, clear cache.
