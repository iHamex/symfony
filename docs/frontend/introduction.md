# Front-end Introduction

Symfony's front-end story has evolved significantly. The modern approach for Symfony 8 is the **LAST stack**: Live Components, AssetMapper, Stimulus, and Turbo. This chapter introduces these technologies and explains why they are the recommended default for new applications.

## What You Will Learn

- What the LAST stack is and how its parts fit together
- How Symfony 8 approaches front-end development without Node-based build tools
- When to use AssetMapper vs Webpack Encore
- Deep dive into each LAST component
- Troubleshooting common issues
- Production considerations

## Prerequisites

You should understand basic HTML, CSS, and JavaScript. Familiarity with Twig templates and Symfony controllers is helpful.

---

## Concept: The LAST Stack

**LAST** is an acronym for four technologies that work together:

| Letter | Technology | Purpose |
|--------|------------|---------|
| L | **Live Components** | Server-rendered interactive components that update without full page reloads |
| A | **AssetMapper** | Built-in asset pipeline; no Node.js or Webpack required |
| S | **Stimulus** | Lightweight JavaScript framework for sprinkling behavior onto HTML |
| T | **Turbo** | Makes navigation feel like a SPA; drives Live Components |

Together, they provide a modern, interactive experience without the complexity of a full JavaScript framework or a heavy build pipeline.

---

## Context: Why the LAST Stack

Traditional Symfony applications often used Webpack Encore: a Node-based build system that compiles JavaScript and CSS. This works, but it adds:

- Node.js and npm as dependencies
- Build steps and compilation time
- Configuration complexity

AssetMapper uses PHP and the browser's native ES module support. No build step is required for basic setups. Stimulus keeps JavaScript minimal and focused. Turbo and Live Components provide interactivity without writing a separate API or SPA.

!!! symfony8 "LAST Stack as Default in Symfony 8"
    Symfony 8 documentation and the Flex recipe for new applications prioritize the LAST stack. Webpack Encore remains supported for migration and legacy projects, but new projects are encouraged to start with AssetMapper.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│  Twig Templates                                              │
│  - Base layout with AssetMapper imports                      │
│  - Live Component tags: {{ component('SearchForm') }}         │
│  - Stimulus controllers: data-controller="search"            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  AssetMapper                                                  │
│  - Serves assets from assets/ directory                      │
│  - Resolves import maps; no bundling by default              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Stimulus + Turbo                                             │
│  - Stimulus: small JS controllers for behavior               │
│  - Turbo: intercepts links/forms, fetches HTML, updates DOM   │
└─────────────────────────────────────────────────────────────┘
```

---

## Quick Start: A Minimal Setup

=== "The Code"

    ```twig
    {# templates/base.html.twig #}
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="UTF-8">
        <title>{% block title %}My App{% endblock %}</title>
        {% block stylesheets %}
            {{ importmap('app') }}
        {% endblock %}
    </head>
    <body>
        {% block body %}{% endblock %}
        {% block javascripts %}
            {{ importmap('app') }}
        {% endblock %}
    </body>
    </html>
    ```

=== "The Explanation"

    - **importmap('app')**: AssetMapper's Twig function. It outputs the `<link>` and `<script>` tags for the `app` entry point defined in `importmap.php`.
    - The same entry point can include both CSS and JS. AssetMapper resolves the import map and serves the correct files.

=== "The Terminal Output"

    ```bash
    # No build step. Visit the page; assets are served on demand.
    symfony serve
    ```

---

## Import Map Configuration

AssetMapper uses an import map to define entry points and dependencies:

```php
<?php

// importmap.php

return [
    'app' => [
        'path' => 'app.js',
        'preload' => true,
    ],
    'controllers' => [
        'path' => 'controllers/hello_controller.js',
        'preload' => true,
    ],
];
```

The `app` entry loads `assets/app.js`. That file can import Stimulus controllers and other modules.

---

## When to Use What

| Need | Use |
|------|-----|
| CSS, vanilla JS, Stimulus | AssetMapper |
| React, Vue, TypeScript compilation | Webpack Encore (or Vite) |
| Interactive components without full page reload | Live Components + Turbo |
| Migration from Encore | See Webpack Encore chapter |

---

## LAST Stack Deep Dive

**Live Components (L)**: PHP classes with `#[AsLiveComponent]` that render Twig. `#[LiveProp]` and `#[LiveAction]` enable interactivity. Turbo sends AJAX requests; server re-renders the component; Turbo morphs the DOM. See [Live Components](live-components.md) for a full guide.

**AssetMapper (A)**: Serves JS/CSS from `assets/`. Uses import maps; no Node.js. `importmap('app')` in Twig loads the entry point.

**Stimulus (S)**: Controllers attach via `data-controller`, `data-*-target`, `data-*-action`. Small, focused behavior.

**Turbo (T)**: Intercepts links/forms; fetches HTML; replaces body or frames. Enables SPA-like navigation. See [Turbo](turbo.md) for Drive, Frames, and Streams.

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| 404 on assets | Asset paths wrong | Ensure files in `assets/`; check `importmap.php` paths |
| Stimulus controller not found | Naming or path mismatch | `*_controller.js` in `assets/controllers/` maps to `data-controller="*"` |
| Turbo not intercepting | Script load order | Load Turbo before other scripts; ensure `importmap` in body |
| Live Component not updating | Missing Turbo | Install `symfony/ux-turbo`; ensure Live Components extend `AbstractLiveComponent` |
| CORS errors on fetch | Cross-origin | Same-origin; ensure assets served from same domain |

---

## Production Tuning

| Setting | Purpose |
|---------|---------|
| `APP_ENV=prod` | Enables asset versioning (hashes in filenames) |
| `preload: true` | Adds `modulepreload` for critical assets |
| CDN | Serve assets from CDN; configure `asset_package` |
| Compression | Enable gzip/brotli on web server for JS/CSS |

---

## Next Steps

- **[Live Components](live-components.md)**: Build interactive components without custom JavaScript.
- **[Turbo](turbo.md)**: Understand Drive, Frames, and Streams for SPA-like navigation.
- **AssetMapper**: Configure entry points, add CSS and JavaScript.
- **Symfony UX & Stimulus**: Add Stimulus controllers and UX packages.
- **Webpack Encore**: Migrate from Encore to AssetMapper, or understand when Encore is still needed.
- **WebLink**: Add preload and prefetch hints for performance.
