# Symfony UX & Stimulus

**Symfony UX** is a collection of PHP and JavaScript packages that add common front-end features to Symfony applications. These packages use **Stimulus** under the hood: a small JavaScript framework that connects behavior to HTML via `data-*` attributes. This chapter covers UX packages, Stimulus controllers, the Stimulus Bridge, and troubleshooting.

## What You Will Learn

- How Stimulus controllers work and how to create them
- How to install and use Symfony UX packages
- How the Stimulus Bridge connects PHP and JavaScript
- Values, targets, actions, and outlets
- Live Components and Stimulus integration
- Troubleshooting common issues

## Prerequisites

You should understand basic JavaScript and HTML. AssetMapper or another way to load JavaScript is assumed.

---

## Concept: Stimulus

Stimulus is a "modest" JavaScript framework. You don't build a single-page app; you add small **controllers** that attach to specific DOM elements. Each controller has a limited scope (its element and descendants) and responds to events. The HTML drives the behavior via `data-controller`, `data-*-target`, and `data-*-action` attributes.

This fits Symfony's server-rendered approach: Twig outputs HTML with the right attributes, and Stimulus brings it to life.

---

## Context: Why Symfony UX

Building dropdowns, modals, file uploads, and autocomplete from scratch is tedious. Symfony UX packages provide these as Composer packages that install both PHP (Twig components, form types) and JavaScript (Stimulus controllers). You get consistent, tested behavior without maintaining custom JavaScript.

---

## Installing the UX Stack

```bash
composer require symfony/ux-turbo symfony/stimulus-bundle
```

For specific UX packages:

```bash
composer require symfony/ux-dropdown
composer require symfony/ux-autocomplete
composer require symfony/ux-cropper
```

Each package adds its Stimulus controller and any PHP/Twig integration.

---

## Creating a Stimulus Controller

=== "The Code"

    ```javascript
    // assets/controllers/search_controller.js

    import { Controller } from '@hotwired/stimulus';

    export default class extends Controller {
        static values = {
            url: String,
            minLength: { type: Number, default: 2 },
        };

        static targets = ['input', 'results'];

        connect() {
            this.inputTarget.addEventListener('input', this.debounce(this.search.bind(this), 300));
        }

        disconnect() {
            this.inputTarget.removeEventListener('input', this.search);
        }

        async search() {
            const query = this.inputTarget.value.trim();
            if (query.length < this.minLengthValue) {
                this.resultsTarget.innerHTML = '';
                return;
            }

            const response = await fetch(`${this.urlValue}?q=${encodeURIComponent(query)}`);
            const html = await response.text();
            this.resultsTarget.innerHTML = html;
        }

        debounce(fn, ms) {
            let timeout;
            return (...args) => {
                clearTimeout(timeout);
                timeout = setTimeout(() => fn(...args), ms);
            };
        }
    }
    ```

=== "The Explanation"

    - **Controller**: Base class from Stimulus. Your controller extends it.
    - **static values**: Declares `data-search-url-value` and `data-search-min-length-value`. Values are typed and have defaults.
    - **static targets**: Declares `data-search-target="input"` and `data-search-target="results"`. Access via `this.inputTarget` and `this.resultsTarget`.
    - **connect()**: Called when the controller is attached to the DOM. Set up event listeners here.
    - **disconnect()**: Called when the element is removed. Clean up to avoid memory leaks.
    - **debounce**: Reduces API calls while typing.

=== "The Terminal Output"

    ```bash
    # No output. Use in HTML:
    # <div data-controller="search" data-search-url-value="/api/search" data-search-min-length-value="3">
    #   <input data-search-target="input">
    #   <div data-search-target="results"></div>
    # </div>
    ```

---

## Using the Controller in Twig

```twig
<div data-controller="search"
     data-search-url-value="{{ path('app_search') }}"
     data-search-min-length-value="3">
    <input type="text" data-search-target="input" placeholder="Search...">
    <div data-search-target="results"></div>
</div>
```

The Stimulus naming convention: `search_controller.js` maps to `data-controller="search"`. Values use `data-{controller}-{value}-value`, targets use `data-{controller}-target`.

---

## Values, Targets, and Actions

| Concept | HTML | Controller |
|---------|------|------------|
| Controller | `data-controller="search"` | Class scope |
| Target | `data-search-target="input"` | `this.inputTarget` |
| Value | `data-search-url-value="/api"` | `this.urlValue` |
| Action | `data-action="click->search#search"` | `search()` method |

=== "Actions"

    ```html
    <button data-controller="counter" data-action="click->counter#increment">
        Count: <span data-counter-target="output">0</span>
    </button>
    ```

    `click->counter#increment` means: on `click`, call the `increment` method of the `counter` controller.

=== "Multiple Actions"

    ```html
    <input data-controller="search"
           data-action="input->search#search focus->search#highlight blur->search#unhighlight">
    ```

=== "Action Parameters"

    ```html
    <button data-action="click->search#select" data-search-id-param="123">
    ```

    Access via `event.params.id` in the controller.

---

## Symfony UX Dropdown Example

After installing `symfony/ux-dropdown`:

```twig
<div data-controller="symfony--ux-dropdown--dropdown">
    <button data-symfony--ux-dropdown--dropdown-target="toggle">
        Menu
    </button>
    <div data-symfony--ux-dropdown--dropdown-target="menu" class="hidden">
        <a href="#">Item 1</a>
        <a href="#">Item 2</a>
    </div>
</div>
```

The UX package registers the controller automatically. No manual registration in `app.js` is needed when using the Stimulus Bundle's auto-import.

---

## Stimulus Bundle Auto-Import

The Stimulus Bundle can auto-load controllers from `assets/controllers/`:

```javascript
// assets/controllers/application.js

import { application } from '@hotwired/stimulus';
import controllers from './controllers';

application.load(controllers);
application.start();
```

The `@symfony/stimulus-bundle` package provides the loader. Controllers are named automatically from the file path: `search_controller.js` becomes `search`.

---

## Outlets: Controller Communication

Stimulus outlets let one controller communicate with another:

```html
<div data-controller="parent" data-parent-child-outlet=".child">
    <div data-controller="child" class="child">
        ...
    </div>
</div>
```

In the parent controller: `this.childOutlet` gives access to the child controller instance.

---

## Live Components and Stimulus

Live Components can include Stimulus controllers. When a Live Component re-renders, Turbo morphs the DOM. Stimulus controllers on the new HTML are initialized automatically. Ensure your controller handles `connect` and `disconnect` properly so it cleans up when the element is replaced.

!!! note "Morphing and Controllers"
    When Turbo morphs the DOM, elements may be replaced. Stimulus calls `disconnect()` on removed controllers and `connect()` on new ones. Avoid storing state in the controller that must persist across morphs; use the server (Live Component props) instead.

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Controller not running | Not registered or wrong name | Ensure `*_controller.js` in `assets/controllers/`; name matches `data-controller` |
| Target not found | Target missing or typo | Use `hasXTarget` before accessing; ensure `data-{controller}-target="x"` |
| Value not updating | Values are static by default | Set `writable: true` in value definition for `data-*-value` updates |
| Action not firing | Wrong event or selector | Use correct event (`click`, `input`, `submit`); ensure element is inside controller scope |
| Multiple instances conflict | Shared state | Each controller instance is isolated; avoid module-level variables |
| UX package controller 404 | Package not installed or path wrong | Run `composer require symfony/ux-*`; check `assets/controllers/` for installed controllers |
| Stimulus not defined | Script load order | Ensure Stimulus loads before controllers; use `importmap('app')` which loads in order |

!!! danger "Controller Naming"
    The controller name is derived from the filename: `search_controller.js` becomes `search`. Use lowercase with hyphens for multi-word names: `search_form_controller.js` becomes `search-form`.

---

## Production Considerations

- **Minification**: AssetMapper does not minify. For production, consider a simple build step or serve unminified (acceptable for small Stimulus controllers).
- **Tree shaking**: Not applicable; each controller is a separate module. Lazy-load controllers for large apps if needed.
- **Error handling**: Wrap async logic in try/catch; log errors. Stimulus does not have built-in error boundaries.

---

## Summary

- **Stimulus**: Controllers, targets, values, actions. HTML-driven behavior.
- **Symfony UX**: Composer packages that add Stimulus controllers and PHP integration.
- **Auto-import**: Stimulus Bundle loads controllers from `assets/controllers/`.
- **Live Components**: Work with Stimulus; handle connect/disconnect for morphing.
- **Troubleshooting**: Check naming, registration, and load order.
