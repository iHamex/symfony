# Translation & i18n

Symfony's Translation component provides message translation (i18n) and locale-aware formatting. Messages are stored in files (PHP, XLIFF, YAML) and selected by the user's locale. The framework integrates translation with Twig, forms, and validation.

## What You Will Learn

- How to use the translator in PHP and Twig
- How to organize translation files and fallbacks
- How to extract translatable strings
- How to handle pluralization and parameters

**Prerequisites:** You should understand Twig and services. Basic i18n concepts (locale, message keys) help.

---

## Concept: Messages and Locales

A **message** is a string identified by a key (e.g. `app.greeting`). A **locale** (e.g. `en`, `fr_FR`) determines which translation is used. Translation files map keys to strings per locale. The **Translator** resolves the key for the current locale and optional fallbacks.

**Context:** Hardcoding strings prevents supporting multiple languages. The Translation component centralizes messages and makes adding locales a matter of adding files.

---

## Configuring Translation

=== "The Code"

    ```php
    // config/packages/translation.php
    <?php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->defaultLocale('en');
        $framework->translator()
            ->defaultPath('%kernel.project_dir%/translations')
            ->fallbacks(['en'])
            ->enabled(true);
    };
    ```

=== "The Explanation"

    - **`defaultLocale`** is used when no locale is set. **`fallbacks`** are used when a translation is missing.
    - **`defaultPath`** is the directory for translation files. File names follow `messages.en.php`, `messages.fr.php`, etc.

=== "The Terminal Output"

    ```bash
    # translations/messages.en.php, translations/messages.fr.php
    ```

---

## Translation Files

=== "The Code"

    ```php
    // translations/messages.en.php
    <?php

    return [
        'app.greeting' => 'Hello, %name%!',
        'app.welcome' => 'Welcome to our application.',
        'app.items_count' => '{0} No items|{1} One item|]1,Inf] %count% items',
    ];
    ```

    ```php
    // translations/messages.fr.php
    <?php

    return [
        'app.greeting' => 'Bonjour, %name% !',
        'app.welcome' => 'Bienvenue sur notre application.',
        'app.items_count' => '{0} Aucun élément|{1} Un élément|]1,Inf] %count% éléments',
    ];
    ```

=== "The Explanation"

    - **`%name%`** and **`%count%`** are placeholders replaced at runtime.
    - **`{0}`, `{1}`, `]1,Inf]`** are pluralization rules. ICU format: `{0}` for zero, `{1}` for one, `]1,Inf]` for more.

=== "The Terminal Output"

    ```bash
    # Translator resolves key + locale to the correct string
    ```

---

## Using the Translator in PHP

=== "The Code"

    ```php
    // src/Controller/HomeController.php
    <?php

    namespace App\Controller;

    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Contracts\Translation\TranslatorInterface;

    class HomeController extends AbstractController
    {
        #[Route('/', name: 'home', methods: ['GET'])]
        public function index(TranslatorInterface $translator): Response
        {
            $greeting = $translator->trans('app.greeting', ['%name%' => 'Alice']);
            $count = $translator->trans('app.items_count', ['%count%' => 5], 'messages', 'fr');

            return $this->render('home/index.html.twig', [
                'greeting' => $greeting,
                'count' => $count,
            ]);
        }
    }
    ```

=== "The Explanation"

    - **`trans($id, $parameters, $domain, $locale)`** translates the key. **`$parameters`** replaces placeholders.
    - **`$domain`** is the translation domain (default `messages`). **`$locale`** overrides the current locale.
    - Omit `$locale` to use the current request locale.

=== "The Terminal Output"

    ```bash
    # en: "Hello, Alice!"
    # fr: "5 éléments"
    ```

---

## Using the Translator in Twig

=== "The Code"

    ```twig
    {# templates/home/index.html.twig #}
    <h1>{{ 'app.greeting'|trans({'%name%': app.user.name ?? 'Guest'}) }}</h1>
    <p>{{ 'app.welcome'|trans }}</p>
    <p>{{ 'app.items_count'|trans({'%count%': products|length}) }}</p>
    ```

=== "The Explanation"

    - **`|trans`** is the Twig filter. Pass parameters as an argument.
    - **`|trans(..., 'messages', 'fr')`** specifies domain and locale.
    - Use **`|transchoice`** for ICU pluralization (or rely on `trans` with plural rules in the message).

=== "The Terminal Output"

    ```bash
    # Renders translated strings based on current locale
    ```

---

## Extracting Translatable Strings

=== "The Code"

    ```bash
    php bin/console translation:extract en --dir=./src --output-dir=./translations
    ```

=== "The Explanation"

    - **`translation:extract`** scans PHP and Twig for `trans()`, `|trans`, and similar calls.
    - It creates or updates translation files with new keys. Existing translations are preserved.
    - Use `--force` to overwrite, or run without it to merge new keys.

=== "The Terminal Output"

    ```bash
    # Extracted 12 messages into translations/messages.en.php
    ```

---

## Setting the Locale

The locale is typically set from the request (e.g. URL prefix, session, or cookie):

=== "The Code"

    ```php
    // config/routes/attributes.php or routing config
    #[Route('/{_locale}/', name: 'home', requirements: ['_locale' => 'en|fr|de'])]
    ```

    ```php
    // config/packages/framework.php
    $framework->translator()
        ->enabled(true)
        ->defaultLocale('en');
    ```

=== "The Explanation"

    - **`_locale`** in the route is a special parameter. Symfony sets the request locale from it.
    - The translator uses the request locale automatically. Override with `trans(..., $locale)` when needed.

=== "The Terminal Output"

    ```bash
    # /en/ uses English; /fr/ uses French
    ```

---

---

## Translation in PHP 8.4 and Services

Inject the translator and use it in services, not just controllers.

=== "The Code"

    ```php
    use Symfony\Contracts\Translation\TranslatorInterface;

    class OrderService
    {
        public function __construct(
            private TranslatorInterface $translator,
        ) {}

        public function getStatusLabel(string $status): string
        {
            return $this->translator->trans(
                'order.status.' . $status,
                [],
                'orders',
                $this->translator->getLocale()
            );
        }
    }
    ```

=== "The Explanation"

    - **`trans($id, $parameters, $domain, $locale)`** translates. Omit `$locale` to use current request locale.
    - **`getLocale()`** returns the current locale. In CLI, it may be the default locale.
    - Use **domains** to organize translations (e.g. `messages`, `orders`, `validation`).

---

## Date and Number Formatting

Use `Intl` or Twig filters for locale-aware date and number formatting.

=== "The Code"

    ```php
    use Symfony\Component\Intl\DateFormatter\IntlDateFormatter;

    $formatter = new IntlDateFormatter(
        $locale,
        IntlDateFormatter::MEDIUM,
        IntlDateFormatter::SHORT
    );
    $formatted = $formatter->format($date);
    ```

    ```twig
    {{ product.price|format_currency('EUR', locale=app.request.locale) }}
    {{ order.createdAt|format_datetime('medium', 'short', locale=app.request.locale) }}
    ```

=== "The Explanation"

    - **`format_currency`** and **`format_datetime`** are Twig filters from `symfony/twig-bundle` (with Intl).
    - **`locale`** from the request ensures correct formatting per user.
    - Install `symfony/intl` for full Intl support.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Caching** | Translation catalog is cached in prod; clear cache after adding translations |
| **Missing translations** | Use fallbacks; log missing keys in dev; avoid empty strings in prod |
| **XLIFF** | Use XLIFF for professional translation workflows; PHP arrays for simple cases |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Translation not found | Check domain; verify file exists (`messages.fr.php`); clear cache |
| Wrong locale | Set `_locale` in route or session; check `LocaleListener` order |
| Pluralization wrong | Use ICU format `{0}...|{1}...|]1,Inf]...`; ensure `symfony/translation` is installed |

!!! abstract "Translation Debugging"
    Use `translation:extract` to find missing keys. In dev, missing translations may show the key; in prod, fallback is used.

---

## Summary

- **`TranslatorInterface::trans($id, $parameters, $domain, $locale)`** translates keys.
- **`|trans`** in Twig does the same. Use **`%param%`** for placeholders.
- **Pluralization** uses ICU format in the message. **`translation:extract`** finds translatable strings.
- Configure **defaultLocale** and **fallbacks** in `config/packages/translation.php`.
- **Date/number formatting** with Intl and Twig filters; **domains** for organization.
