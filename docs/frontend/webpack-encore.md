# Webpack Encore

**Webpack Encore** is Symfony's wrapper around Webpack. It provides a simplified configuration for compiling JavaScript, CSS, and other assets. In Symfony 8, the recommended default is **AssetMapper**; this chapter focuses on **migrating from Webpack Encore to AssetMapper** and when Encore remains the right choice.

## What You Will Learn

- When to use Webpack Encore vs AssetMapper
- How to migrate an existing Encore project to AssetMapper
- How to run Encore alongside AssetMapper during a transition
- Handling TypeScript and Sass during migration
- Troubleshooting migration issues

## Prerequisites

You should understand AssetMapper, Stimulus, and the LAST stack. Familiarity with npm and JavaScript build tools is helpful.

---

## Concept: Webpack Encore

Encore wraps Webpack with a Symfony-friendly API. You define entry points in `webpack.config.js`, and Encore compiles them into bundled files. It supports:

- JavaScript transpilation (Babel, TypeScript)
- CSS preprocessing (Sass, Less)
- Code splitting and lazy loading
- Asset versioning

The trade-off: you need Node.js, npm, and a build step. AssetMapper avoids this for simpler setups.

---

## Context: Why Migrate to AssetMapper

Many Symfony applications were built with Encore before AssetMapper existed. Migrating can:

- Remove Node.js from the deployment pipeline
- Simplify development (no `npm run watch`)
- Align with the LAST stack and Symfony 8 recommendations

Migration is feasible when your front-end does not rely on heavy transpilation or complex bundling. If you use React, Vue, or TypeScript with strict compilation, Encore (or Vite) may still be necessary.

---

## When to Keep Encore

| Scenario | Recommendation |
|----------|----------------|
| Vanilla JS, Stimulus, simple CSS | Migrate to AssetMapper |
| TypeScript with strict checks | Keep Encore or use Vite |
| React, Vue, or similar framework | Keep Encore or use Vite |
| Complex Sass/Less with many partials | Evaluate; AssetMapper supports CSS imports |
| Large legacy codebase with many entry points | Gradual migration possible |

---

## Migration Strategy: Step by Step

### Step 1: Audit Current Assets

List what Encore compiles:

```bash
cat webpack.config.js
```

Note entry points (e.g. `app`, `admin`), external dependencies (jQuery, Bootstrap), and any special loaders (Sass, TypeScript).

### Step 2: Install AssetMapper

```bash
composer require symfony/asset-mapper
```

### Step 3: Move Assets to assets/

Copy or move your source files from `assets/` (Encore) or `Resources/assets/` to the AssetMapper `assets/` directory. Restructure if needed:

```
assets/
├── app.js          # Main entry (was webpack entry)
├── app.css         # Or app.scss if you had Sass
├── controllers/    # Stimulus controllers
└── vendor/         # npm packages via importmap:require
```

### Step 4: Replace npm Imports with importmap:require

For each npm package you use:

```bash
php bin/console importmap:require lodash
php bin/console importmap:require bootstrap
```

Update your JavaScript imports to use the same module specifiers. Some packages may not work (no ES module build); those require Encore or a CDN fallback.

### Step 5: Update Twig Templates

Replace Encore's Twig helpers with AssetMapper's:

```twig
{# Before (Encore) #}
{{ encore_entry_link_tags('app') }}
{{ encore_entry_script_tags('app') }}

{# After (AssetMapper) #}
{{ importmap('app') }}
```

If you had multiple entry points (e.g. `app`, `admin`), define them in `importmap.php` and use `{{ importmap('admin') }}` where needed.

### Step 6: Remove Encore

Once the migration is complete:

```bash
npm uninstall @symfony/webpack-encore webpack
composer remove symfony/webpack-encore-bundle
```

Delete `webpack.config.js` and `package.json` scripts that referenced Encore.

---

## Running Both During Migration

You can run Encore and AssetMapper in parallel during a gradual migration. Use different entry point names:

- Encore: `encore_entry_script_tags('app')` for legacy pages
- AssetMapper: `{{ importmap('new_app') }}` for migrated pages

Migrate page by page or section by section. Once all pages use AssetMapper, remove Encore.

---

## Handling TypeScript

AssetMapper does not compile TypeScript. Options:

| Option | Approach |
|--------|----------|
| 1. Use JavaScript | Rewrite `.ts` files as `.js`. Modern browsers support the syntax you need for Stimulus. |
| 2. Separate TypeScript build | Compile TS to JS in a separate step, output to `assets/`, and let AssetMapper serve the output. |
| 3. Keep Encore for TypeScript | Use Encore only for TS entry points; use AssetMapper for simple JS/CSS. |

=== "Option 2: Separate Build"

    ```bash
    # package.json
    "scripts": {
        "build:ts": "tsc --outDir assets/compiled"
    }
    ```

    Add a pre-deploy or dev script that compiles TypeScript. AssetMapper serves `assets/compiled/*.js`.

---

## Handling Sass

AssetMapper does not compile Sass. Options:

| Option | Approach |
|--------|----------|
| 1. Use plain CSS | Modern CSS (variables, nesting in some browsers) may suffice. Convert Sass to CSS. |
| 2. Use the Sass CLI | `sass assets/app.scss assets/app.css` as a pre-deploy step. |
| 3. Use a minimal build | A small script or Encore with a single Sass entry can compile styles; AssetMapper serves the result. |

=== "Option 2: Sass CLI"

    ```bash
    npm install sass --save-dev
    # package.json
    "scripts": {
        "build:css": "sass assets/app.scss assets/app.css"
    }
    ```

    Run before deploy or in dev watch mode.

---

## Encore Configuration Reference (Legacy)

For projects that must keep Encore, the typical config:

=== "The Code"

    ```javascript
    // webpack.config.js

    const Encore = require('@symfony/webpack-encore');

    Encore
        .setOutputPath('public/build/')
        .setPublicPath('/build')
        .addEntry('app', './assets/app.js')
        .enableSingleRuntimeChunk()
        .enableStimulusBridge('./assets/controllers.json')
        .enableSassLoader()
        .enableSourceMaps(!Encore.isProduction())
    ;

    module.exports = Encore.getWebpackConfig();
    ```

=== "The Explanation"

    - **setOutputPath** / **setPublicPath**: Where compiled assets go.
    - **addEntry**: Entry points. Each becomes a bundle.
    - **enableStimulusBridge**: Auto-loads controllers from `controllers.json`.
    - **enableSassLoader**: Compiles `.scss` to CSS.
    - With AssetMapper, you register controllers manually in `app.js` or use the Stimulus Bundle's loader.

---

## Troubleshooting Migration

| Issue | Cause | Solution |
|-------|-------|----------|
| Module not found after migration | Different import paths | Use relative paths from `assets/`; run `importmap:require` for npm packages |
| jQuery/legacy lib not working | No ES module build | Use CDN or keep Encore for that entry; or find ESM alternative |
| Styles missing | Sass not compiled | Use Sass CLI or plain CSS; check `import './app.css'` in entry |
| Stimulus controllers not loading | Different registration | Register in `app.js` or use Stimulus Bundle auto-import |
| Multiple entry points | importmap has one app | Define multiple entries in `importmap.php`; use `importmap('admin')` etc. |
| Build fails during migration | Encore and AssetMapper conflict | Use different paths; Encore outputs to `public/build/`, AssetMapper to `public/assets/` |

!!! note "Controllers JSON"
    Encore's `enableStimulusBridge('./assets/controllers.json')` uses a JSON file to map controllers. With AssetMapper and the Stimulus Bundle, controllers are auto-discovered from `assets/controllers/*_controller.js`. No JSON file needed.

---

## Summary

- **Migrate when**: Vanilla JS, Stimulus, simple CSS. No TypeScript or complex Sass.
- **Keep Encore when**: React, Vue, TypeScript, or complex build requirements.
- **Gradual migration**: Run both; migrate page by page.
- **TypeScript/Sass**: Use separate build step or keep Encore for those assets.
- **Troubleshooting**: Check import paths, npm package compatibility, and Stimulus registration.
