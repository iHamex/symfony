# Validation

Symfony's Validator component validates data against constraints. It works with forms, entities, and plain objects. Constraints can be defined via PHP attributes, YAML, or XML.

## What You Will Learn

- How to validate objects with attributes
- How to use built-in and custom constraints
- How to validate in controllers and forms
- How to create custom validators

**Prerequisites:** You should understand PHP attributes and object-oriented concepts. Form and entity knowledge is helpful.

---

## Concept: Constraints and Validation

A **constraint** is a rule that data must satisfy (e.g. not blank, valid email, length between 2 and 100). The **validator** checks an object against its constraints and returns a list of violations. Constraints are attached via attributes on properties or getters.

**Context:** Manual validation is repetitive and error-prone. The Validator centralizes rules and produces structured error messages for forms and APIs.

---

## Validating an Object with Attributes

=== "The Code"

    ```php
    // src/Dto/RegisterUserDto.php
    <?php

    namespace App\Dto;

    use Symfony\Component\Validator\Constraints as Assert;

    class RegisterUserDto
    {
        #[Assert\NotBlank]
        #[Assert\Length(min: 2, max: 100)]
        public string $name = '';

        #[Assert\NotBlank]
        #[Assert\Email]
        public string $email = '';

        #[Assert\NotBlank]
        #[Assert\Length(min: 8)]
        #[Assert\Regex(pattern: '/[A-Z]/', message: 'Password must contain at least one uppercase letter')]
        #[Assert\Regex(pattern: '/[0-9]/', message: 'Password must contain at least one digit')]
        public string $password = '';
    }
    ```

    ```php
    // src/Controller/RegistrationController.php
    <?php

    namespace App\Controller;

    use App\Dto\RegisterUserDto;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Validator\Validator\ValidatorInterface;

    class RegistrationController extends AbstractController
    {
        #[Route('/register', name: 'register', methods: ['GET', 'POST'])]
        public function register(Request $request, ValidatorInterface $validator): Response
        {
            $dto = new RegisterUserDto();
            $dto->name = $request->request->getString('name');
            $dto->email = $request->request->getString('email');
            $dto->password = $request->request->getString('password');

            $violations = $validator->validate($dto);

            if (count($violations) > 0) {
                foreach ($violations as $violation) {
                    $this->addFlash('error', $violation->getMessage());
                }
                return $this->render('registration/form.html.twig', ['dto' => $dto]);
            }

            // Create user...
            return $this->redirectToRoute('home');
        }
    }
    ```

=== "The Explanation"

    - **`#[Assert\NotBlank]`**, **`#[Assert\Email]`**, **`#[Assert\Length]`**, **`#[Assert\Regex]`** are constraint attributes.
    - **`ValidatorInterface::validate($object)`** returns a `ConstraintViolationList`. Each violation has `getMessage()` and `getPropertyPath()`.
    - Validation runs on the whole object. Use **validation groups** to validate subsets.

=== "The Terminal Output"

    ```bash
    # Invalid data produces flash messages and re-renders form
    # Valid data proceeds to user creation
    ```

---

## Validation Groups

Use groups to validate different subsets of constraints (e.g. create vs update):

=== "The Code"

    ```php
    // src/Entity/Product.php
    <?php

    namespace App\Entity;

    use Symfony\Component\Validator\Constraints as Assert;

    class Product
    {
        #[Assert\NotBlank(groups: ['create', 'update'])]
        #[Assert\Length(max: 255, groups: ['create', 'update'])]
        public string $name = '';

        #[Assert\NotBlank(groups: ['create'])]
        #[Assert\Length(min: 8, groups: ['create'])]
        public string $sku = '';

        #[Assert\PositiveOrZero(groups: ['create', 'update'])]
        public float $price = 0.0;
    }
    ```

    ```php
    $violations = $validator->validate($product, groups: ['create']);
    // Validates name, sku, price with create-group constraints
    ```

=== "The Explanation"

    - **`groups`** limits which constraints apply. **`validate($obj, groups: ['create'])`** runs only create-group constraints.
    - Use **`Default`** group for constraints that always run. Constraints without a group are in `Default`.

=== "The Terminal Output"

    ```bash
    # create: name, sku, price
    # update: name, price (sku unchanged)
    ```

---

## Custom Constraint and Validator

=== "The Code"

    ```php
    // src/Validator/StrongPassword.php
    <?php

    namespace App\Validator;

    use Attribute;

    #[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_METHOD)]
    class StrongPassword extends \Symfony\Component\Validator\Constraint
    {
        public string $message = 'Password is too weak.';
    }
    ```

    ```php
    // src/Validator/StrongPasswordValidator.php
    <?php

    namespace App\Validator;

    use Symfony\Component\Validator\Constraint;
    use Symfony\Component\Validator\ConstraintValidator;
    use Symfony\Component\Validator\Exception\UnexpectedTypeException;

    class StrongPasswordValidator extends ConstraintValidator
    {
        public function validate(mixed $value, Constraint $constraint): void
        {
            if (!$constraint instanceof StrongPassword) {
                throw new UnexpectedTypeException($constraint, StrongPassword::class);
            }

            if (null === $value || '' === $value) {
                return;
            }

            if (strlen($value) < 12 || !preg_match('/[A-Za-z]/', $value) || !preg_match('/[0-9]/', $value)) {
                $this->context->buildViolation($constraint->message)
                    ->addViolation();
            }
        }
    }
    ```

    ```php
    // Usage
    #[StrongPassword]
    public string $password = '';
    ```

=== "The Explanation"

    - **`Constraint`** is the attribute. **`ConstraintValidator`** implements the logic.
    - **`validate($value, $constraint)`** receives the property value. Use **`$this->context->buildViolation()`** to add errors.
    - Symfony discovers validators by naming: `StrongPassword` constraint uses `StrongPasswordValidator`.

=== "The Terminal Output"

    ```bash
    # Weak password triggers "Password is too weak."
    ```

---

## Common Constraints

| Constraint | Purpose |
|------------|---------|
| `NotBlank` | Not null, not empty string |
| `NotNull` | Not null |
| `Email` | Valid email format |
| `Length` | String length min/max |
| `Range` | Numeric value in range |
| `Regex` | Matches pattern |
| `Unique` | Entity field unique in DB |
| `Callback` | Custom PHP logic |

!!! abstract "Form Integration"
    Forms automatically validate the data object when `handleRequest` is called. Failed validation sets form errors; `isValid()` returns false.

---

---

## Validating Arrays and Nested Objects

Use `All` and `Valid` constraints for collections and nested objects.

=== "The Code"

    ```php
    use Symfony\Component\Validator\Constraints as Assert;

    class OrderDto
    {
        #[Assert\All([
            new Assert\Type('int'),
            new Assert\Positive(),
        ])]
        public array $productIds = [];

        #[Assert\Valid]
        public AddressDto $shippingAddress;
    }
    ```

=== "The Explanation"

    - **`All`** applies constraints to each element of an array.
    - **`Valid`** triggers validation of nested objects. Without it, nested constraints are skipped.
    - Use **`Collection`** to validate array keys and structure.

---

## Validation in APIs with MapRequestPayload

Symfony 6.3+ supports `#[MapRequestPayload]` to validate JSON/form request bodies automatically.

=== "The Code"

    ```php
    use Symfony\Component\HttpKernel\Attribute\MapRequestPayload;

    #[Route('/api/orders', name: 'api_order_create', methods: ['POST'])]
    public function create(#[MapRequestPayload] CreateOrderDto $dto): JsonResponse
    {
        // $dto is validated; 422 is returned automatically on validation failure
        return new JsonResponse(['id' => $this->orderService->create($dto)], 201);
    }
    ```

=== "The Explanation"

    - **`MapRequestPayload`** deserializes the request body into the DTO and validates it.
    - On validation failure, Symfony returns 422 with a structured error response.
    - The DTO must have a constructor that accepts the payload or public properties.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Message translation** | Use `message` with translation keys; translate in templates or API responses |
| **Performance** | Cache constraint metadata; validation is fast but avoid validating huge payloads repeatedly |
| **Security** | Never trust client data; validate all input; use `Unique` for entity uniqueness |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Constraint not applied | Check property is public or has getter; ensure validation groups include the constraint |
| "This value should not be blank" on optional field | Use `NotNull` + `NotBlank`; `NotBlank` allows null by default, but empty string fails |
| Nested validation skipped | Add `#[Valid]` on the nested property |
| Custom validator not found | Ensure class is named `{Constraint}Validator` and in same namespace or registered |

!!! abstract "Validation Debugging"
    Use `debug:validator` to list constraints. The profiler shows validation errors per request.

---

## Summary

- **Constraint attributes** define rules on properties. **`ValidatorInterface::validate()`** checks objects.
- **Validation groups** limit which constraints run. Use for create vs update flows.
- **Custom constraints** extend `Constraint`; validators extend `ConstraintValidator`.
- Forms validate automatically; use the validator directly for APIs and DTOs.
- **`All`** and **`Valid`** for arrays and nested objects; **`MapRequestPayload`** for API validation.
