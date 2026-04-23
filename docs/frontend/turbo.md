# Turbo

**Turbo** is the "T" in the LAST stack. It intercepts link clicks and form submissions, performs them via AJAX, and updates the DOM without full page reloads. The result feels like a single-page app, but you write standard server-rendered HTML. This chapter covers Turbo Drive, Turbo Frames, Turbo Streams, form handling, and integration with Live Components and AssetMapper.

## What You Will Learn

- How Turbo Drive accelerates navigation and form submissions
- How Turbo Frames decompose pages into independently updatable sections
- How Turbo Streams push DOM updates from the server
- Form validation and 422 response codes
- Asset versioning and `data-turbo-track`
- Production considerations and troubleshooting

## Prerequisites

You should understand [AssetMapper](assetmapper.md), [Symfony UX & Stimulus](symfony-ux-stimulus.md), and basic HTML. [Live Components](live-components.md) use Turbo under the hood.

---

## Concept: Turbo

Turbo is part of the Hotwire stack (HTML Over The Wire). Instead of returning JSON and rendering in JavaScript, the server returns HTML. Turbo fetches that HTML and swaps it into the page. Links and forms work as usual, but navigation feels instant. No custom JavaScript is required for basic behavior.

**Context:** Traditional SPAs require a separate API, client-side routing, and state management. Turbo keeps the server in charge: controllers return HTML, and Turbo handles the fetch-and-replace. This reduces complexity and works well with Symfony's server-rendered approach.

---

## Installation

=== "The Code"

    ```bash
    composer require symfony/ux-turbo
    ```

=== "The Explanation"

    - **symfony/ux-turbo**: Integrates Hotwire Turbo. Flex installs the bundle and adds the Stimulus controller.
    - With AssetMapper, no `npm install` is needed. The bundle registers the Turbo script.
    - With Webpack Encore, run `npm install --force` and `npm run watch`.

=== "The Terminal Output"

    ```bash
    # Turbo is loaded via importmap when you use {{ importmap('app') }}
    ```

---

## Turbo Drive

Turbo Drive is enabled by default. It intercepts:

- **Link clicks**: Fetches the target URL, extracts the `<body>` and `<head>` updates, and merges them into the current page.
- **Form submissions**: Submits via AJAX. On redirect (302/303), follows the redirect. On 422, re-renders the form with errors.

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
    </body>
    </html>
    ```

=== "The Explanation"

    - **importmap('app')**: Loads your entry point, which includes Turbo. Place scripts in `<head>` with `defer` so they persist across Turbo Drive navigations.
    - **Scripts in body**: Turbo re-executes `<script>` tags in `<body>` on each navigation. Prefer Stimulus controllers and keep scripts in `<head>` for persistent behavior.
    - No configuration needed: Turbo Drive activates automatically when the page loads.

---

## Form Validation and 422

When a form has validation errors, Turbo expects a **422 Unprocessable Entity** response so it can replace the form with the error state. Symfony 6.2+ does this automatically when you use `$this->render()` with a submitted, invalid form.

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use App\Form\ProductType;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class ProductController extends AbstractController
    {
        #[Route('/product/new', name: 'product_new', methods: ['GET', 'POST'])]
        public function new(Request $request): Response
        {
            $form = $this->createForm(ProductType::class);
            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                // persist...
                return $this->redirectToRoute('product_list');
            }

            return $this->render('product/new.html.twig', [
                'form' => $form,
            ]);
        }
    }
    ```

=== "The Explanation"

    - **Symfony 6.2+**: When the form is submitted and invalid, `render()` returns a 422 response. Turbo replaces the form with the rendered HTML (including errors).
    - **Pre-6.2**: Pass a Response with status 422: `$this->render(..., new Response(null, $form->isSubmitted() ? 422 : 200))`.
    - **Redirect on success**: 302 or 303. Turbo follows the redirect and loads the new page.

---

## Reloading When Assets Change

When you deploy new JavaScript or CSS, users may have cached the old version. Turbo can perform a full reload when asset URLs change. Add `data-turbo-track="reload"` to script and link tags.

=== "The Code"

    ```twig
    {% block stylesheets %}
        {{ importmap('app', { turbo_track: 'reload' }) }}
    {% endblock %}
    ```

=== "The Explanation"

    - **turbo_track**: When set to `reload`, Turbo compares the `src`/`href` of these assets on each request. If they change (e.g. new hash after deploy), Turbo does a full page reload.
    - **AssetMapper**: In production, AssetMapper appends hashes to filenames. When you deploy, the hash changes, and Turbo triggers a reload.
    - Check the UX Turbo bundle docs for the exact Twig parameter name; it may vary by version.

---

## Turbo Frames

Turbo Frames let you split a page into independent sections. A link or form inside a frame only updates that frame's content, not the whole page.

=== "The Code"

    ```twig
    {# templates/product/list.html.twig #}
    {% extends 'base.html.twig' %}

    {% block body %}
    <h1>Products</h1>
    <turbo-frame id="product_list">
        {% for product in products %}
            <div>
                <a href="{{ path('product_show', {id: product.id}) }}">{{ product.name }}</a>
            </div>
        {% endfor %}
    </turbo-frame>
    {% endblock %}
    ```

    ```twig
    {# templates/product/show.html.twig #}
    {% extends 'base.html.twig' %}

    {% block body %}
    <turbo-frame id="product_list">
        <h2>{{ product.name }}</h2>
        <p>{{ product.description }}</p>
        <a href="{{ path('product_list') }}">Back to list</a>
    </turbo-frame>
    {% endblock %}
    ```

=== "The Explanation"

    - **turbo-frame id="product_list"**: Defines a frame. When a link inside it is clicked, Turbo fetches the target page and looks for a matching `<turbo-frame id="product_list">`. Only that frame's content is replaced.
    - **Matching frame**: The response must contain a frame with the same ID. Content outside the frame is ignored for that navigation.
    - **Full page navigation**: Use `data-turbo-frame="_top"` on a link to break out of the frame and update the whole page.

---

## Lazy-Loaded Frames

Frames can load their content on demand with the `src` attribute.

=== "The Code"

    ```twig
    <turbo-frame id="sidebar" src="{{ path('sidebar_content') }}" loading="lazy">
        <p>Loading...</p>
    </turbo-frame>
    ```

=== "The Explanation"

    - **src**: URL to fetch. When the frame is visible, Turbo requests this URL and replaces the frame's content with the response.
    - **loading="lazy"**: Defers the request until the frame is near the viewport. Omit for eager loading.
    - **Placeholder**: The inner content is shown until the request completes. The response should include a matching `<turbo-frame id="sidebar">`.

---

## Turbo Streams

Turbo Streams let the server push DOM updates. Useful for real-time features (e.g. chat, notifications) when combined with Mercure or Server-Sent Events.

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\UX\Turbo\TurboBundle;

    class MessageController extends AbstractController
    {
        #[Route('/message', name: 'message_create', methods: ['POST'])]
        public function create(Request $request): Response
        {
            // persist message...
            $message = new Message($request->request->get('content'));

            $request->setRequestFormat(TurboBundle::STREAM_FORMAT);
            return $this->render('message/stream.html.twig', [
                'message' => $message,
            ], new Response('', 201));
        }
    }
    ```

    ```twig
    {# templates/message/stream.html.twig #}
    {% block turbo_stream %}
    <turbo-stream action="append" target="messages">
        <template>
            <div id="message_{{ message.id }}">{{ message.content }}</div>
        </template>
    </turbo-stream>
    {% endblock %}
    ```

=== "The Explanation"

    - **TurboBundle::STREAM_FORMAT**: Sets the request format so the response is interpreted as Turbo Streams.
    - **turbo-stream**: Actions include `append`, `prepend`, `replace`, `update`, `remove`. Target is a CSS selector or element ID.
    - **Mercure**: For broadcasting to all clients, use Symfony Mercure. The bundle can send Turbo Streams over Mercure.
    - **Content-Type**: Must be `text/vnd.turbo-stream.html` for stream responses.

---

## Detecting Turbo Frame Requests

Controllers can detect when a request was triggered by a Turbo Frame and return different content.

=== "The Code"

    ```php
    #[Route('/product/{id}', name: 'product_show', methods: ['GET'])]
    public function show(int $id, Request $request): Response
    {
        $product = $this->productRepository->find($id);
        $frameId = $request->headers->get('Turbo-Frame');

        if ($frameId === 'product_detail') {
            return $this->render('product/_detail_frame.html.twig', [
                'product' => $product,
            ]);
        }

        return $this->render('product/show.html.twig', [
            'product' => $product,
        ]);
    }
    ```

=== "The Explanation"

    - **Turbo-Frame header**: Set by Turbo when the request originates from a frame. Value is the frame's `id`.
    - **Conditional rendering**: Return a minimal template (just the frame content) for frame requests, or a full page for direct visits.
    - **Performance**: Avoid rendering the full layout when only a frame is needed.

---

## Disabling Turbo on Specific Elements

Use `data-turbo="false"` to opt out of Turbo for a link or form.

=== "The Code"

    ```twig
    <a href="{{ path('app_logout') }}" data-turbo="false">Log out</a>
    <form action="{{ path('file_upload') }}" data-turbo="false" enctype="multipart/form-data">
        ...
    </form>
    ```

=== "The Explanation"

    - **data-turbo="false"**: The element and its descendants use normal full-page navigation.
    - **Logout**: Some apps disable Turbo on logout to ensure a clean session reset.
    - **File uploads**: Large uploads or forms with `enctype="multipart/form-data"` may work better without Turbo in some setups.

---

## Live Components and Turbo

Live Components use Turbo to send AJAX requests when props change or actions are triggered. The Live Component JavaScript controller posts to `/_components/...` and receives HTML. Turbo morphs the DOM with the response. Ensure Turbo is loaded before Live Components; the UX Turbo bundle handles the order when using `importmap('app')`.

---

## Production Considerations

| Concern | Recommendation |
|--------|----------------|
| **Script placement** | Place scripts in `<head>` with `defer` so they persist across Turbo Drive navigations |
| **Stimulus** | Use Stimulus for behavior. Controllers survive navigation when in the head |
| **422 for forms** | Ensure invalid form submissions return 422 (automatic in Symfony 6.2+) |
| **Asset versioning** | Use `data-turbo-track="reload"` so users get fresh assets after deploy |
| **Caching** | Turbo respects cache headers. Use appropriate cache control for dynamic content |
| **Redirects** | Use 303 See Other for POST-redirect-GET to avoid caching issues |

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Full page reload on link click | Turbo not loaded | Ensure `importmap('app')` includes Turbo; check script is in head |
| Form errors not showing | 200 instead of 422 | Return 422 for invalid form; upgrade to Symfony 6.2+ for automatic behavior |
| Frame not updating | No matching frame in response | Response must contain `<turbo-frame id="...">` with same ID |
| Script runs multiple times | Script in body | Move to head with defer; use Stimulus for persistent behavior |
| Live Component not updating | Turbo not loaded before Live | Ensure UX Turbo and UX Live Component are both installed; check load order |
| Cached old assets | No turbo-track | Add `data-turbo-track="reload"` to script/link tags |

!!! abstract "Related Chapters"
    - [Live Components](live-components.md): Turbo powers Live Component updates
    - [Symfony UX & Stimulus](symfony-ux-stimulus.md): Stimulus and Turbo work together
    - [Front-end Introduction](introduction.md): LAST stack overview

---

## Summary

- **Turbo Drive**: Intercepts links and forms; fetches HTML; updates the page without full reload.
- **Turbo Frames**: Scope navigation to a section. Use `id` to match request and response.
- **Turbo Streams**: Push DOM updates from the server. Use with Mercure for real-time.
- **Forms**: Return 422 on validation error so Turbo can re-render the form.
- **Assets**: Use `data-turbo-track="reload"` for cache busting after deploy.
