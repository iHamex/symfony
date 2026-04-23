# PHP Polyfills

Symfony's **PHP Polyfills** are Composer packages that provide implementations of PHP functions, classes, and extensions for older PHP versions. They allow you to use modern PHP features while maintaining compatibility with environments that don't yet support them. This chapter covers when and how to use polyfills in a Symfony 8 context.

## What You Will Learn

- What polyfills are and when they are useful
- Which Symfony polyfill packages exist
- How Symfony 8's PHP 8.4 requirement affects polyfill usage

## Prerequisites

You should understand PHP version requirements and Composer dependencies. Basic knowledge of PHP extensions (intl, mbstring, etc.) is helpful.

---

## Concept: Polyfills

A **polyfill** is a library that implements a feature (function, class, or extension) so that code written for a newer environment can run on an older one. For example, `symfony/polyfill-php83` provides PHP 8.3 functions like `mb_str_pad` for PHP 8.2. When you run on PHP 8.3, the native implementation is used; on older versions, the polyfill fills in.

---

## Context: Polyfills in Symfony 8

Symfony 8 requires **PHP 8.4+**. For new Symfony 8 projects, you typically don't need polyfills for PHP language features—your runtime already supports them. Polyfills remain relevant for:

- **Extensions**: `intl`, `mbstring`, `iconv`—some functions may be missing in minimal PHP builds
- **Libraries**: Third-party code that supports older PHP may depend on polyfills
- **Legacy projects**: Migrating from PHP 7.4 or 8.0 to 8.4; polyfills can ease the transition

---

## Common Polyfill Packages

| Package | Purpose |
|---------|----------|
| `symfony/polyfill-php83` | PHP 8.3 functions (e.g. `mb_str_pad`, `json_validate`) |
| `symfony/polyfill-php82` | PHP 8.2 features |
| `symfony/polyfill-intl-icu` | Intl extension (when `intl` uses ICU) |
| `symfony/polyfill-mbstring` | Mbstring extension (multibyte string functions) |
| `symfony/polyfill-ctype` | Ctype extension |
| `symfony/polyfill-iconv` | Iconv extension |

---

## How Polyfills Work

Polyfills typically use `function_exists()` checks:

```php
if (!function_exists('mb_str_pad')) {
    function mb_str_pad(string $string, int $length, string $pad_string = ' ', int $pad_type = STR_PAD_RIGHT, ?string $encoding = null): string {
        // Polyfill implementation
    }
}
```

If the function exists (native PHP), the polyfill does nothing. If not, it defines the function.

---

## When Symfony Adds Polyfills

Symfony components declare polyfills as dependencies when they use features that might not be available. For example, `symfony/string` depends on `symfony/polyfill-mbstring` because it uses `mb_*` functions. You usually don't need to add polyfills manually—Composer resolves them.

---

## Checking Your Environment

To see which polyfills are installed:

```bash
composer show symfony/polyfill-*
```

To verify PHP extension availability:

```bash
php -m
```

---

## Symfony 8 Recommendation

For new Symfony 8 projects on PHP 8.4:

- **Do not** add PHP version polyfills (php83, php82) unless you have a specific compatibility requirement.
- **Rely on** Symfony's transitive dependencies for extension polyfills (mbstring, intl, etc.).
- **Remove** polyfills when upgrading: if you no longer support PHP 8.2, you can remove `symfony/polyfill-php83` once you've upgraded all environments.

---

## Polyfill-php84

Symfony 8 targets PHP 8.4. If you run on PHP 8.3 and need PHP 8.4 features (e.g. property hooks, `new` without class name), use:

```bash
composer require symfony/polyfill-php84
```

For new projects, prefer running PHP 8.4 natively.

---

## Polyfill-intl-icu

When the `intl` extension uses ICU (common on Linux), `symfony/polyfill-intl-icu` can provide fallbacks for missing ICU data or functions. Check `php -i | grep intl` and ICU version.

---

## Verifying Polyfill Usage

```bash
composer why symfony/polyfill-mbstring
composer why-not symfony/polyfill-php83
```

---

## Migration: Removing Polyfills

When upgrading from PHP 8.2 to 8.4:

1. Update `composer.json` PHP requirement to `^8.4`.
2. Run `composer update`.
3. Remove explicit `symfony/polyfill-php83` if no longer required.
4. Run tests and fix any compatibility issues.
