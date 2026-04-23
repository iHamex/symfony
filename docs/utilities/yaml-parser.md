# YAML Parser

Symfony's **Yaml** component parses and dumps YAML files. While Symfony 8 encourages PHP configuration, YAML is still widely used for configuration files, translations, and data exchange. This chapter covers parsing, dumping, and best practices for using the Yaml component.

## What You Will Learn

- How to parse YAML files and strings
- How to dump PHP data to YAML
- How to handle inline and multi-line strings

## Prerequisites

You should understand YAML syntax (key-value pairs, lists, nesting). Basic PHP arrays and objects are assumed.

---

## Concept: YAML

YAML (YAML Ain't Markup Language) is a human-readable data format. It uses indentation for structure and supports strings, numbers, lists, and nested maps. Symfony uses YAML for configuration (e.g. `config/packages/framework.yaml`) and for translation files. The Yaml component provides a PHP API to read and write it.

---

## Context: Why the Yaml Component

PHP has no built-in YAML support. The Yaml component:

- Parses YAML 1.1 and 1.2
- Handles Symfony-specific features (e.g. environment variable parsing in config)
- Provides a consistent API for parsing and dumping
- Is used internally by the Config component

---

## Installing the Yaml Component

```bash
composer require symfony/yaml
```

The component is typically installed as a dependency of the FrameworkBundle.

---

## Parsing YAML

=== "The Code"

    ```php
    <?php

    use Symfony\Component\Yaml\Yaml;

    $yaml = <<<YAML
    app:
      name: My Application
      version: 1.0
      features:
        - auth
        - api
    YAML;

    $data = Yaml::parse($yaml);
    // [
    //   'app' => [
    //     'name' => 'My Application',
    //     'version' => 1.0,
    //     'features' => ['auth', 'api'],
    //   ],
    // ]
    ```

=== "The Explanation"

    - **Yaml::parse($input)**: Parses a YAML string or stream. Returns a PHP array (or object with `Yaml::PARSE_OBJECT` flag).
    - **Nested structure**: Indentation defines nesting. Lists use `-` prefix.
    - **Types**: Strings, numbers, booleans, null are parsed to PHP types.

=== "The Terminal Output"

    ```bash
    # No output. Use in application logic.
    ```

---

## Parsing a File

```php
$data = Yaml::parseFile('/path/to/config.yaml');
```

`parseFile()` reads from a file path. Throws `ParseException` on invalid YAML.

---

## Dumping to YAML

```php
$data = [
    'database' => [
        'host' => 'localhost',
        'port' => 3306,
    ],
];

$yaml = Yaml::dump($data, 4, 2);
// database:
//   host: localhost
//   port: 3306
```

Parameters: `dump($data, $inlineLevel, $indentSize, $flags)`. `$inlineLevel` controls when nested structures are inlined vs. multi-line.

---

## Writing to a File

```php
$yaml = Yaml::dump($data, 4, 2);
file_put_contents('/path/to/output.yaml', $yaml);
```

Or use the Filesystem component for safer writes.

---

## Parse Flags

```php
$data = Yaml::parse($yaml, Yaml::PARSE_OBJECT_FOR_MAP);
// Converts maps to stdClass objects instead of arrays

$data = Yaml::parse($yaml, Yaml::PARSE_CUSTOM_TAGS);
// Enables custom tag handling
```

---

## Dump Flags

```php
$yaml = Yaml::dump($data, 4, 2, Yaml::DUMP_MULTI_LINE_LITERAL_BLOCK);
// Uses literal block style for multi-line strings
```

---

## Integration with Symfony Config

Symfony's config loader uses the Yaml component to parse `config/packages/*.yaml`. When you migrate to PHP config, you replace YAML files with PHP files that return arrays. The structure is equivalent; only the syntax changes.

---

## Security: Untrusted Input

When parsing YAML from untrusted sources, use `Yaml::parse()` with caution. YAML can deserialize objects, which may lead to unsafe behavior. Prefer `Yaml::parse($input, Yaml::PARSE_OBJECT_FOR_MAP)` or avoid parsing untrusted YAML entirely. For user-provided config, validate the result before use.

---

## Parse and Dump Flags Reference

| Flag | Purpose |
|------|---------|
| `Yaml::PARSE_OBJECT_FOR_MAP` | Convert maps to stdClass |
| `Yaml::PARSE_OBJECT` | Alias for above |
| `Yaml::PARSE_CUSTOM_TAGS` | Enable custom tag handling |
| `Yaml::PARSE_EXCEPTION_ON_INVALID_TYPE` | Throw on invalid types |
| `Yaml::DUMP_MULTI_LINE_LITERAL_BLOCK` | Use literal block for multi-line |
| `Yaml::DUMP_EMPTY_ARRAY_AS_SEQUENCE` | Dump `[]` as `[]` not `{}` |

---

## Custom Tags

```php
$data = Yaml::parse($yaml, Yaml::PARSE_CUSTOM_TAGS);

// Define custom tag handlers via TaggedValue
```

---

## Inline Level and Indent

```php
$yaml = Yaml::dump($data, 2, 4);
// $inlineLevel: 2 = inline up to 2 levels deep
// $indent: 4 = 4 spaces per level
```

---

## Integration with Config Component

Symfony's Config component uses Yaml for `config/packages/*.yaml`. When migrating to PHP config, the structure is equivalent; only the syntax changes. Use `Yaml::dump()` to export existing YAML config to PHP arrays for reference.

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use PARSE_OBJECT_FOR_MAP for untrusted input | Prevents object injection |
| Prefer parseFile() for files | Handles encoding and path errors |
| Set inline level in dump() for readability | Controls when to break to multi-line |
