# Expression Language

Symfony's **ExpressionLanguage** component lets you evaluate expressions at runtime. Expressions are small strings (e.g. `"user.getRole() == 'admin'"`) that are parsed and executed in a controlled environment. Symfony uses them for security voters, validation rules, routing conditions, and more. This chapter covers evaluation, compilation, custom functions, syntax reference, security integration, validation, and production considerations.

## What You Will Learn

- How to create and evaluate expressions
- How to compile expressions for performance
- How to register custom functions and variables
- How Symfony uses expressions in security, validation, and routing
- Expression syntax reference and best practices

## Prerequisites

You should understand PHP expressions and basic security concepts. Familiarity with the security component is helpful.

---

## Concept: Expression Language

An expression is a string that describes a computation. The ExpressionLanguage component parses it, compiles it to PHP (or interprets it), and executes it with a set of variables. For example, `"a + b"` with `a=1, b=2` evaluates to `3`. Expressions are useful when the logic is configured (e.g. in YAML or PHP config) rather than hard-coded in PHP.

---

## Context: Why Expressions

Instead of writing a custom voter for every permission rule, you can use an expression: `"subject.getAuthor() == user"`. This keeps simple rules in configuration and avoids boilerplate. The trade-off: expressions can be harder to debug and test than plain PHP. Use them for simple, declarative rules.

---

## Installation

```bash
composer require symfony/expression-language
```

The component is often installed as a dependency of the Security and Validator bundles.

---

## Basic Evaluation

=== "The Code"

    ```php
    <?php

    use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

    $language = new ExpressionLanguage();

    $result = $language->evaluate('1 + 2');
    // $result = 3

    $result = $language->evaluate('a * b', ['a' => 4, 'b' => 5]);
    // $result = 20

    $result = $language->evaluate('user.role == "admin"', [
        'user' => (object) ['role' => 'admin'],
    ]);
    // $result = true
    ```

=== "The Explanation"

    - **evaluate($expr, $vars)**: Parses and evaluates the expression. Variables are passed as the second argument.
    - **Object access**: `user.role` accesses the `role` property of the `user` variable. Works with arrays (`user['role']`) and objects.
    - **Method calls**: `user.getRole()` works if the object has that method.

=== "The Terminal Output"

    ```bash
    # No output. Use in application logic.
    ```

---

## Compiling Expressions

For repeated evaluation (e.g. in a loop or per-request), compile the expression once and reuse:

=== "The Code"

    ```php
    <?php

    use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

    $language = new ExpressionLanguage();
    $compiled = $language->compile('user.role == "admin" and user.isActive', ['user']);

    // $compiled is PHP code: "($user->role == "admin" && $user->isActive)"

    foreach ($users as $user) {
        $isAdmin = eval('return ' . $compiled . ';');
    }
    ```

=== "The Explanation"

    - **compile($expr, $names)**: Returns a PHP string. The second argument lists variable names that will be in scope.
    - **Performance**: Compilation parses once; evaluation reuses the parsed form. Use for hot paths.

---

## Custom Functions

Register custom functions for use in expressions. Each function needs a compiler (for `compile()`) and an evaluator (for `evaluate()`):

=== "The Code"

    ```php
    <?php

    use Symfony\Component\ExpressionLanguage\ExpressionFunction;
    use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

    $language = new ExpressionLanguage();

    $language->register('upper', function (string $str): string {
        return sprintf('mb_strtoupper(%s)', $str);
    }, function (array $variables, string $str): string {
        return mb_strtoupper($str);
    });

    $language->register('in_array', function (string $needle, string $haystack): string {
        return sprintf('in_array(%s, %s, true)', $needle, $haystack);
    }, function (array $variables, $needle, $haystack): bool {
        return in_array($needle, $haystack, true);
    });

    $result = $language->evaluate('upper("hello")');
    // "HELLO"

    $result = $language->evaluate('in_array("a", roles)', ['roles' => ['a', 'b']]);
    // true
    ```

=== "The Explanation"

    - **register($name, $compiler, $evaluator)**: Compiler returns PHP code; evaluator returns the runtime result.
    - **ExpressionFunction**: Use `ExpressionFunction::fromPhp('strtoupper')` for simple PHP function wrappers.

---

## Expression Syntax Reference

| Syntax | Example |
|--------|---------|
| Variables | `user`, `request` |
| Property access | `user.email` |
| Array access | `user['email']` |
| Method call | `user.getName()` |
| Comparison | `a == b`, `a != b`, `a > b`, `a >= b` |
| Logical | `a and b`, `a or b`, `not a` |
| Ternary | `a ? b : c` |
| Null coalesce | `user.name ?? "Anonymous"` |
| Containment | `"admin" in user.roles` |
| Matches | `value matches "/^[a-z]+$/"` |
| Constant | `constant("App\\Entity\\Status::ACTIVE")` |

---

## Security: is_granted() in Expressions

Symfony's security component uses expressions in access control:

```php
// config/packages/security.php

$container->extension('security', [
    'access_control' => [
        ['path' => '^/post/(\d+)/edit', 'roles' => 'is_granted("POST_EDIT", request.get("post"))'],
        ['path' => '^/admin', 'roles' => 'is_granted("ROLE_ADMIN")'],
    ],
]);
```

The expression has access to `request`, `user`, and other variables. The `is_granted()` function calls the security system.

---

## Validation Constraints with Expressions

The `Expression` constraint evaluates an expression for validation:

=== "The Code"

    ```php
    <?php

    namespace App\Dto;

    use Symfony\Component\Validator\Constraints as Assert;

    #[Assert\Expression(
        expression: 'this.getPassword() == this.getPasswordConfirmation()',
        message: 'Passwords do not match.',
    )]
    final class UserRegistrationDto
    {
        public function __construct(
            public readonly string $email,
            public readonly string $password,
            public readonly string $passwordConfirmation,
        ) {}

        public function getPassword(): string
        {
            return $this->password;
        }

        public function getPasswordConfirmation(): string
        {
            return $this->passwordConfirmation;
        }
    }
    ```

=== "The Explanation"

    - **expression**: Has access to `this` (the validated object).
    - **message**: Shown when the expression evaluates to false.

---

## Routing Conditions

Use expressions in route conditions:

```php
#[Route('/post/{id}', name: 'post_show', condition: 'request.headers.get("Accept") matches "/application\\/json/"')]
```

---

## Cached Expression Language

For production, inject a PSR-6 cache to avoid repeated parsing of the same expressions:

```php
use Symfony\Component\Cache\Adapter\FilesystemAdapter;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

$cache = new FilesystemAdapter('expression_language');
$language = new ExpressionLanguage($cache);
```

The component caches parsed expressions internally. Use `compile()` and cache the result yourself for maximum performance when evaluating the same expression with different variables.

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Prefer compile() for hot paths | Avoids repeated parsing |
| Keep expressions simple | Easier to debug and test |
| Use custom functions for reuse | Encapsulate logic in one place |
| Avoid side effects in expressions | Expressions should be pure |
