# Strings & Unicode

Symfony's **String** component provides an object-oriented API for Unicode strings. It works with bytes, code points, and grapheme clusters, and offers methods for case conversion, trimming, replacement, slugification, and more. This chapter covers ByteString, UnicodeString, CodePointString, transformation methods, and production use.

## What You Will Learn

- How to create and manipulate Unicode strings
- The difference between ByteString, CodePointString, and UnicodeString
- How to use case conversion, trimming, replacement, and slugification
- How to handle multibyte strings correctly

## Prerequisites

You should understand PHP strings and basic Unicode concepts. Familiarity with UTF-8 encoding is helpful.

---

## Concept: Strings in Unicode

In Unicode, a "character" can mean different things:

- **Bytes**: Raw storage units (UTF-8 uses 1–4 bytes per code point).
- **Code points**: Atomic units (e.g. `U+0041` for `A`).
- **Grapheme clusters**: What users see as one character (e.g. `ñ` = `n` + combining tilde).

PHP's `strlen()` counts bytes; `mb_strlen()` counts code points. The String component adds grapheme-aware operations and a fluent API.

---

## Context: Why the String Component

PHP's native string functions are byte-oriented and can break multibyte strings. The String component:

- Handles grapheme clusters correctly (e.g. emoji, accented characters)
- Provides locale-aware case conversion
- Offers slugification, truncation, and safe operations
- Returns immutable, chainable objects

---

## Installation

```bash
composer require symfony/string
```

---

## Basic Usage

=== "The Code"

    ```php
    <?php

    use Symfony\Component\String\UnicodeString;

    $text = (new UnicodeString('This is a déjà-vu situation.'))
        ->trimEnd('.')
        ->replace('déjà-vu', 'jamais-vu')
        ->append('!');
    // $text = 'This is a jamais-vu situation!'

    $slug = (new UnicodeString('Hello World!'))->slug();
    // 'hello-world'
    ```

=== "The Explanation"

    - **UnicodeString**: Works with grapheme clusters. Use for user-facing text.
    - **trimEnd**, **replace**, **append**: Return new instances (immutable).
    - **slug()**: Converts to URL-safe slug.

=== "The Terminal Output"

    ```bash
    # No output. Use in application logic.
    ```

---

## String Types

| Class | Unit | Use Case |
|-------|------|----------|
| **ByteString** | Bytes | Binary data, random tokens |
| **CodePointString** | Code points | Low-level Unicode |
| **UnicodeString** | Grapheme clusters | User-facing text |

```php
use Symfony\Component\String\ByteString;
use Symfony\Component\String\CodePointString;
use Symfony\Component\String\UnicodeString;

$bytes = new ByteString('hello');
$codePoints = new CodePointString('hello');
$unicode = new UnicodeString('hello');
```

---

## Shortcut Functions

```php
use function Symfony\Component\String\b;
use function Symfony\Component\String\u;
use function Symfony\Component\String\s;

$foo = b('hello');   // ByteString
$foo = u('hello');   // UnicodeString
$foo = s('hello');   // Auto-detects (ByteString or UnicodeString)
```

---

## Length and Width

```php
$word = 'नमस्ते';

u($word)->length();  // 4 (graphemes)
u($word)->width();   // 4 (display width for monospace)

b($word)->length();  // 18 (bytes)
```

---

## Case Conversion

```php
u('FOO Bar')->lower();   // 'foo bar'
u('foo bar')->upper();   // 'FOO BAR'
u('foo bar')->title();   // 'Foo Bar'
u('foo bar')->camel();   // 'fooBar'
u('foo bar')->snake();   // 'foo_bar'
u('foo bar')->kebab();   // 'foo-bar'
u('foo bar')->pascal();  // 'FooBar'

// Locale-aware (e.g. Turkish dotted I)
u('STRASSE')->localeLower('de');  // 'strasse'
```

---

## Trimming and Whitespace

```php
u('  hello  ')->trim();           // 'hello'
u('  hello  ')->trimStart();      // 'hello  '
u("  \n  hello \t world  ")->collapseWhitespace();  // 'hello world'
```

---

## Prefix and Suffix

```php
u('hello')->startsWith('hel');    // true
u('hello')->endsWith('lo');      // true
u('hello')->ignoreCase()->contains('HEL');  // true
```

---

## Replacement and Slicing

```php
u('hello world')->replace('world', 'Symfony');  // 'hello Symfony'
u('hello')->slice(0, 2);   // 'he'
u('hello')->before('l');   // 'he'
u('hello')->after('l');   // 'lo'
```

---

## Slugification

```php
u('Hello World!')->slug();                    // 'hello-world'
u('Café résumé')->slug();                     // 'cafe-resume'
u('Hello World')->slug()->toString();          // 'hello-world'
```

---

## Random Strings

```php
use Symfony\Component\String\ByteString;

$token = ByteString::fromRandom(32);
$code = ByteString::fromRandom(6, 'AEIOU0123456789');
```

---

## From Code Points

```php
$text = UnicodeString::fromCodePoints(0x928, 0x92E, 0x938, 0x94D, 0x924, 0x947);
// 'नमस्ते'
```

---

## Conversion Between Types

```php
$bytes = u('hello')->toByteString();
$unicode = b('hello')->toUnicodeString();
$codePoints = u('hello')->toCodePointString();
```

---

## Inflector (Pluralization)

```php
use Symfony\Component\String\Inflector\EnglishInflector;

$inflector = new EnglishInflector();
$inflector->singularize('categories');  // ['category']
$inflector->pluralize('category');     // ['categories']
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use UnicodeString for user text | Correct grapheme handling |
| Use ByteString for tokens/IDs | Predictable byte length |
| Prefer slug() over manual sanitization | Handles Unicode and accents |
| Use localeLower/localeUpper for i18n | Correct for Turkish, Greek, etc. |
