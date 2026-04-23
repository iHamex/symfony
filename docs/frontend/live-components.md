# Live Components

**Live Components** are server-rendered Twig components that update automatically as users interact with them. No custom JavaScript is required: Turbo sends AJAX requests when bound inputs change, the server re-renders the component, and Turbo morphs the DOM. This chapter covers the LAST stack's "L" (Live Components), with AssetMapper, Stimulus, and Turbo. It builds on TwigComponent and provides a complete, runnable example.

## What You Will Learn

- How Live Components work and how they fit into the LAST stack
- How to create a Live Component with `#[AsLiveComponent]` and `#[LiveProp]`
- How to add actions with `#[LiveAction]`
- How to bind form inputs with `data-model`
- How to integrate Stimulus controllers with Live Components
- Production considerations and troubleshooting

## Prerequisites

You should understand [Twig templates](../getting-started/templates-twig.md), [AssetMapper](assetmapper.md), and [Symfony UX & Stimulus](symfony-ux-stimulus.md). Turbo is required and is installed with `symfony/ux-turbo`.

---

## Concept: Live Components

A **Live Component** is a PHP class that renders a Twig template. When the user interacts with the component (e.g. types in a search box, clicks a button), Turbo sends an AJAX request to the server with the updated data. The server re-renders the component and returns the new HTML. Turbo morphs the DOM to apply the changes. The result feels like a single-page app, but the logic stays on the server.

**Context:** Building interactive UIs traditionally required either a full JavaScript framework or a lot of custom AJAX. Live Components let you write PHP and Twig; the framework handles the request/response cycle. This aligns with Symfony's server-first philosophy and reduces frontend complexity.

---

## Installation

=== "The Code"

    ```bash
    composer require symfony/ux-live-component symfony/ux-turbo symfony/stimulus-bundle
    ```

=== "The Explanation"

    - **symfony/ux-live-component**: Requires TwigComponent. Flex installs both.
    - **symfony/ux-turbo**: Turbo drives the AJAX requests and DOM updates. Required for Live Components.
    - **symfony/stimulus-bundle**: Loads Stimulus controllers. AssetMapper handles the assets.
    - If using Webpack Encore, run `npm install --force` and `npm run watch`.

=== "The Terminal Output"

    ```bash
    # Routes registered at /_components/...
    # Stimulus controller @symfony/ux-live-component loaded
    ```

---

## A Minimal Live Component

=== "The Code"

    ```php
    <?php

    namespace App\Twig\Components;

    use Symfony\UX\LiveComponent\Attribute\AsLiveComponent;
    use Symfony\UX\LiveComponent\Attribute\LiveProp;
    use Symfony\UX\LiveComponent\DefaultActionTrait;

    #[AsLiveComponent]
    class ProductSearch
    {
        use DefaultActionTrait;

        #[LiveProp(writable: true)]
        public string $query = '';

        public function __construct(
            private \App\Repository\ProductRepository $productRepository,
        ) {}

        public function getProducts(): array
        {
            return $this->productRepository->search($this->query);
        }
    }
    ```

=== "The Template"

    ```twig
    {# templates/components/ProductSearch.html.twig #}
    <div {{ attributes }}>
        <input type="search" data-model="query" placeholder="Search products...">

        <ul>
            {% for product in this.products %}
                <li>{{ product.name }}</li>
            {% endfor %}
        </ul>
    </div>
    ```

=== "Rendering"

    ```twig
    {{ component('ProductSearch') }}
    ```

=== "The Explanation"

    - **#[AsLiveComponent]**: Marks the class as a Live Component. Symfony auto-discovers it.
    - **DefaultActionTrait**: Provides the default `__invoke()` method that renders the component.
    - **#[LiveProp(writable: true)]**: Makes `query` writable from the frontend. `data-model="query"` binds the input to this prop.
    - **{{ attributes }}**: Renders `data-*` attributes required by the Live Component JavaScript (controller, URL, etc.).
    - **Single root element**: The template must have one root element. The `attributes` are applied to it.
    - **this.products**: Calls `getProducts()` in the template. The `this` prefix is TwigComponent convention.

=== "The Terminal Output"

    ```bash
    # As the user types, Turbo sends AJAX requests; the component re-renders; results update.
    ```

---

## How It Works

1. **Initial render**: The page loads. Twig renders the component. The root element gets `data-controller="live"` and `data-live-url-value` (the component's endpoint).
2. **User types**: The input has `data-model="query"`. The Live Component Stimulus controller listens for `input` (or `change`) and debounces.
3. **AJAX request**: Turbo sends a POST to `/_components/ProductSearch` with the updated `query` in the request body.
4. **Server re-render**: The component's `__invoke()` runs with the new `query`. Twig renders the template.
5. **DOM morphing**: Turbo receives the HTML fragment and morphs the DOM. Only the changed parts update.

---

## Live Properties

| Option | Purpose |
|--------|---------|
| `writable: true` | Property can be updated from the frontend via `data-model` |
| `dehydrate: true` | Property is serialized and sent to the client (default for writable) |
| `dehydrate: false` | Property is not sent to the client (e.g. secrets) |
| `hydrateWith` | Custom hydration logic |

=== "The Code"

    ```php
    #[LiveProp(writable: true)]
    public string $query = '';

    #[LiveProp(writable: false, dehydrate: false)]
    public string $internalSecret = '';

    #[LiveProp(writable: true)]
    public int $page = 1;
    ```

=== "The Explanation"

    - **writable**: Only writable props can be bound with `data-model`. Non-writable props are read-only from the server.
    - **dehydrate: false**: Avoid sending sensitive data to the client. The value stays server-side only.
    - **page**: Useful for pagination. Bind to a select or button; increment on action.

---

## Live Actions

Actions are methods that run when the user clicks a button or submits a form. Use `#[LiveAction]` to expose them.

=== "The Code"

    ```php
    <?php

    namespace App\Twig\Components;

    use Symfony\UX\LiveComponent\Attribute\AsLiveComponent;
    use Symfony\UX\LiveComponent\Attribute\LiveAction;
    use Symfony\UX\LiveComponent\Attribute\LiveProp;
    use Symfony\UX\LiveComponent\DefaultActionTrait;

    #[AsLiveComponent]
    class ProductSearch
    {
        use DefaultActionTrait;

        #[LiveProp(writable: true)]
        public string $query = '';

        #[LiveProp(writable: true)]
        public int $page = 1;

        public function __construct(
            private \App\Repository\ProductRepository $productRepository,
        ) {}

        public function getProducts(): array
        {
            return $this->productRepository->search($this->query, $this->page, 10);
        }

        #[LiveAction]
        public function nextPage(): void
        {
            $this->page++;
        }

        #[LiveAction]
        public function previousPage(): void
        {
            if ($this->page > 1) {
                $this->page--;
            }
        }
    }
    ```

=== "The Template"

    ```twig
    <div {{ attributes }}>
        <input type="search" data-model="query" placeholder="Search...">
        <ul>
            {% for product in this.products %}
                <li>{{ product.name }}</li>
            {% endfor %}
        </ul>
        <button data-action="live#action" data-live-action-param="nextPage">
            Next
        </button>
        <button data-action="live#action" data-live-action-param="previousPage">
            Previous
        </button>
    </div>
    ```

=== "The Explanation"

    - **#[LiveAction]**: Exposes the method to the frontend. Called via `data-action="live#action"` and `data-live-action-param="methodName"`.
    - **nextPage**: Increments `page`. The component re-renders with the new page.
    - **data-live-action-param**: Tells the Live controller which action to call.
    - Actions can accept arguments: `data-live-action-param="addToCart(123)"`.

---

## Live Components and Stimulus

Live Components use a Stimulus controller (`live`) under the hood. You can add your own Stimulus controllers to the same element. When Turbo morphs the DOM, Stimulus calls `disconnect()` on removed controllers and `connect()` on new ones. Avoid storing state in the controller that must persist across morphs; use Live Component props instead.

=== "The Code"

    ```twig
    <div {{ attributes }} data-controller="search-highlight">
        <input type="search" data-model="query" data-search-highlight-target="input">
        ...
    </div>
    ```

=== "The Explanation"

    - **data-controller="search-highlight"**: Your custom Stimulus controller. It runs alongside the Live controller.
    - **Morphing**: When the component re-renders, the DOM may be replaced. Ensure your controller handles `connect` and `disconnect` correctly.
    - **State**: Store user preferences or UI state in Live Component props; use Stimulus for transient behavior (e.g. focus, animations).

---

## Argument Validation

Live Components can validate arguments passed from the frontend. Use `#[LiveArg]` for action arguments:

=== "The Code"

    ```php
    <?php

    use Symfony\UX\LiveComponent\Attribute\LiveArg;
    use Symfony\UX\LiveComponent\Attribute\LiveAction;

    #[LiveAction]
    public function addToCart(#[LiveArg] int $productId): void
    {
        // $productId is validated as int
    }
    ```

=== "The Template"

    ```twig
    <button data-action="live#action" data-live-action-param="addToCart({{ product.id }})">
        Add to cart
    </button>
    ```

---

## Pre-rendering and Loading States

For slow components, show a loading state. Use `loading` attribute or a custom Stimulus controller:

=== "The Code"

    ```twig
    <div {{ attributes }} data-controller="live" data-loading="addClass(opacity-50)">
        ...
    </div>
    ```

=== "The Explanation"

    - **data-loading**: Optional. Adds a class or attribute while the request is in flight. Reduces layout shift.
    - **opacity-50**: Example Tailwind class. Adjust for your design.

---

## Production Considerations

| Concern | Recommendation |
|---------|----------------|
| **Debouncing** | The Live controller debounces `input` by default. Adjust if needed for your use case. |
| **Rate limiting** | Live Components can generate many requests. Consider rate limiting for public search components. |
| **Caching** | Component output is not cached by default. Use HTTP cache or fragment cache for static parts. |
| **CSRF** | Live Component requests include the CSRF token. Ensure your base template has `csrf_token()` in a meta tag or the Turbo bundle is configured. |
| **Locale** | For localized apps, add `{_locale}` to the Live Component route prefix so the locale is preserved. |

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Component not updating | Turbo not loaded | Ensure `importmap('app')` includes Turbo; check `symfony/ux-turbo` is installed |
| 404 on `/_components/...` | Route not registered | Run `php bin/console debug:router`; ensure `ux_live_component` routes exist |
| Attributes not on root | Multiple root elements | Use a single root element (e.g. `<div>`) and apply `{{ attributes }}` to it |
| data-model not working | Wrong prop name | Ensure `data-model="query"` matches the `#[LiveProp]` property name |
| Action not firing | Wrong param | Use `data-live-action-param="methodName"` exactly as the method name |
| Stimulus controller re-initializes | DOM morphing | Ensure `connect`/`disconnect` are idempotent; avoid module-level state |

!!! abstract "Related Chapters"
    - [Turbo](turbo.md): How Turbo drives Live Component updates
    - [Symfony UX & Stimulus](symfony-ux-stimulus.md): Stimulus controllers and UX packages
    - [Front-end Introduction](introduction.md): LAST stack overview

---

## Summary

- **Live Components**: PHP classes with `#[AsLiveComponent]`, `#[LiveProp]`, and `#[LiveAction]`.
- **Rendering**: Single root element with `{{ attributes }}`; `data-model` binds inputs to writable props.
- **Actions**: `data-action="live#action"` and `data-live-action-param="methodName"`.
- **LAST stack**: Turbo + AssetMapper + Stimulus. No custom JavaScript required for basic interactivity.
- **Production**: Debouncing, rate limiting, CSRF, locale handling.
