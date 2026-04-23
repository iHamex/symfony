# Templates & Twig

Twig is Symfony's default templating engine. It separates presentation from logic, provides escaping to prevent XSS, and supports inheritance and includes. This chapter covers Twig basics, layouts, and integration with the LAST stack.

## Overview

Templates are HTML files with placeholders and logic. Twig uses a simple syntax: `{{ variable }}` for output, `{% block %}`, `{% extends %}`, and `{% include %}` for structure. Symfony's Twig integration automatically escapes output and provides helpers for assets and routing.

## What You Will Learn

- Twig syntax: variables, filters, and control structures
- Template inheritance with `extends` and `block`
- How to pass data from controllers to templates
- Integration with AssetMapper and Stimulus (LAST stack)
- Best practices, escaping, and debugging

## Prerequisites

You should understand [Controllers](controllers.md) and how `render()` passes variables to templates. Basic HTML knowledge is assumed.

---

## Basic Twig Syntax

| Syntax | Purpose |
|--------|---------|
| `{{ var }}` | Output (auto-escaped) |
| `{{ var|raw }}` | Output without escaping (use sparingly) |
| `{% if %}...{% endif %}` | Conditionals |
| `{% for %}...{% endfor %}` | Loops |
| `{{ path('route_name') }}` | Generate URL |
| `{{ asset('styles.css') }}` | Asset URL |

=== "The Code"

    ```twig
    {# templates/blog/show.html.twig #}
    <h1>{{ post.title }}</h1>
    <p>{{ post.body|nl2br }}</p>
    <time>{{ post.publishedAt|date('Y-m-d') }}</time>

    {% if post.comments|length > 0 %}
        <ul>
        {% for comment in post.comments %}
            <li>{{ comment.author }}: {{ comment.text }}</li>
        {% endfor %}
        </ul>
    {% else %}
        <p>No comments yet.</p>
    {% endif %}

    <a href="{{ path('app_blog_index') }}">Back to list</a>
    ```

=== "The Explanation"

    - **Variables**: `post.title`, `post.body` come from the controller's `render()` second argument.
    - **Filters**: `|nl2br` converts newlines to `<br>`, `|date('Y-m-d')` formats dates.
    - **path()**: Global Twig function from Symfony; generates URLs from route names.
    - **Loops**: `post.comments` is iterated; `loop` variable available (e.g. `loop.first`, `loop.index`).

---

## Template Inheritance

Use a base layout and override blocks in child templates:

=== "The Code"

    ```twig
    {# templates/base.html.twig #}
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="UTF-8">
        <title>{% block title %}My App{% endblock %}</title>
        {% block stylesheets %}
            <link rel="stylesheet" href="{{ asset('styles/app.css') }}">
        {% endblock %}
    </head>
    <body>
        <header>
            <nav><a href="{{ path('app_home') }}">Home</a></nav>
        </header>
        <main>
            {% block body %}{% endblock %}
        </main>
        {% block javascripts %}
            <script type="module" src="{{ asset('app.js') }}"></script>
        {% endblock %}
    </body>
    </html>
    ```

    ```twig
    {# templates/blog/show.html.twig #}
    {% extends 'base.html.twig' %}

    {% block title %}{{ post.title }} - My App{% endblock %}

    {% block body %}
        <article>
            <h1>{{ post.title }}</h1>
            {{ post.body|raw }}
        </article>
    {% endblock %}
    ```

=== "The Explanation"

    - **extends**: Child template inherits `base.html.twig`. Only blocks are overridden.
    - **block**: Define a named section. Child fills `title` and `body`; `stylesheets` and `javascripts` use parent defaults.
    - **asset()**: Resolves paths for AssetMapper (or Encore). Use for CSS/JS in `public/` or imported assets.

---

## Block Inheritance and parent()

Use `{{ parent() }}` to include the parent block's content and extend it:

=== "The Code"

    ```twig
    {% block javascripts %}
        {{ parent() }}
        <script src="{{ asset('custom.js') }}"></script>
    {% endblock %}
    ```

=== "The Explanation"

    - **parent()**: Outputs the parent block's content. Use to add scripts without replacing the default.

---

## Controller Integration

Pass variables from the controller to the template:

=== "The Code"

    ```php
    return $this->render('blog/show.html.twig', [
        'post' => $post,
        'comments' => $comments,
    ]);
    ```

=== "The Explanation"

    - Keys become Twig variables: `post` and `comments` in the template.
    - Objects are passed by reference; Twig can call getters (e.g. `post.title` → `$post->getTitle()`).

---

## Includes and Embed

Reuse partial templates with `include` and `embed`:

=== "The Code"

    ```twig
    {# templates/partials/_card.html.twig #}
    <div class="card">
        <h3>{{ title }}</h3>
        {% block content %}{{ content }}{% endblock %}
    </div>

    {# In another template #}
    {% for item in items %}
        {% include 'partials/_card.html.twig' with {
            title: item.name,
            content: item.description
        } %}
    {% endfor %}
    ```

=== "The Explanation"

    - **include**: Inserts the template content. `with` passes variables.
    - **embed**: Like include but allows overriding blocks in the included template.

=== "Embed Example"

    ```twig
    {% embed 'partials/_card.html.twig' with { title: 'Custom', content: 'Text' } %}
        {% block content %}
            <p>Overridden content</p>
        {% endblock %}
    {% endembed %}
    ```

---

## Escaping and Security

Twig auto-escapes output by default. Use `|raw` only when you trust the content:

!!! danger "XSS Risk with raw"
    Never use `|raw` on user-supplied data. Always escape when the source is untrusted.

| Filter | Purpose |
|--------|---------|
| (default) | HTML escaping |
| `|raw` | No escaping |
| `|escape('html')` | Explicit HTML escape |
| `|escape('js')` | JavaScript context |
| `|escape('url')` | URL context |

=== "The Code"

    ```twig
    {# Safe: escaped by default #}
    {{ user.name }}

    {# Dangerous: only for trusted content #}
    {{ trusted_html|raw }}

    {# Explicit escape for different context #}
    <script>var name = {{ user.name|escape('js') }};</script>
    ```

---

## Common Filters and Functions

| Filter/Function | Example |
|----------------|---------|
| `|default` | `{{ name\|default('Anonymous') }}` |
| `|length` | `{{ items\|length }}` |
| `|slice(0, 10)` | First 10 elements |
| `|json_encode` | `{{ data\|json_encode }}` |
| `path()` | `{{ path('app_show', {id: 1}) }}` |
| `url()` | Absolute URL |
| `asset()` | `{{ asset('images/logo.png') }}` |
| `dump()` | Debug output (dev only) |

---

## Macros and Reusable Components

Use macros for repeated logic:

=== "The Code"

    ```twig
    {# templates/macros/forms.html.twig #}
    {% macro input(name, value, type = 'text') %}
        <input type="{{ type }}" name="{{ name }}" value="{{ value }}" />
    {% endmacro %}

    {# Usage #}
    {% import 'macros/forms.html.twig' as forms %}
    {{ forms.input('email', user.email, 'email') }}
    ```

=== "The Explanation"

    - **macro**: Defines a reusable snippet. **import**: Loads macros from another template.
    - Use for form fields, buttons, or other repeated UI elements.

---

## LAST Stack Integration

!!! symfony8 "AssetMapper and Stimulus"
    Symfony 8 recommends the LAST stack: Live Components, AssetMapper, Stimulus, Turbo. Use `asset()` for AssetMapper-managed files. Stimulus controllers are loaded via `importmap` or script tags. See [Front-end Introduction](../frontend/introduction.md) for details.

=== "The Code"

    ```twig
    {% block javascripts %}
        {{ importmap('app') }}
    {% endblock %}
    ```

=== "The Explanation"

    - **importmap()**: Outputs the AssetMapper import map and entry script. Replaces Webpack/Encore for modern setups.

---

## Twig Configuration (PHP)

Configure Twig in `config/packages/twig.php`:

=== "The Code"

    ```php
    <?php

    declare(strict_types=1);

    return [
        'twig' => [
            'default_path' => '%kernel.project_dir%/templates',
            'form_themes' => ['bootstrap_5_layout.html.twig'],
            'globals' => [
                'app_name' => '%env(APP_NAME)%',
            ],
        ],
    ];
    ```

=== "The Explanation"

    - **default_path**: Where Twig looks for templates.
    - **form_themes**: Form rendering templates.
    - **globals**: Variables available in all templates.

!!! note "Legacy YAML Config"
    Twig can be configured in `config/packages/twig.yaml`. Symfony 8 prefers PHP config in `config/packages/twig.php` when customizing.

---

## Debugging Templates

```twig
{# Dump variable (dev only) #}
{{ dump(post) }}

{# Dump and die #}
{{ dump(post) }}{% exit %}
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Prefer `path()` over hardcoded URLs | Survives URL changes |
| Avoid `|raw` on user data | Prevents XSS |
| Use `embed` for partials with blocks | More flexible than `include` |
| Keep logic in controllers | Templates should be thin |
| Use namespaced paths | `@App/blog/show.html.twig` for bundle templates |

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Template not found | Check path; `templates/` is default |
| Variable undefined | Use `|default()` or check `is defined` |
| Block not rendered | Ensure block exists in parent |
| Escaping breaks HTML | Use `|raw` only for trusted content |

---

## Migration from Legacy YAML

If migrating Twig config from YAML:

```yaml
# Old: config/packages/twig.yaml
twig:
    default_path: '%kernel.project_dir%/templates'
```

```php
// New: config/packages/twig.php
return [
    'twig' => [
        'default_path' => '%kernel.project_dir%/templates',
    ],
];
```

---

## Next Steps

Learn how to manage environment-specific settings in [Configuration & Environment Variables](configuration-env-vars.md).
