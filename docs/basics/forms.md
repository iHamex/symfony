# Forms

Symfony's Form component turns PHP classes into HTML forms, handles validation, and maps submitted data back to objects. It integrates with Twig for rendering and with Doctrine for persistence.

## What You Will Learn

- How to build forms from PHP classes
- How to render forms in Twig and handle submission in controllers
- How to use form types, options, and validation
- How to work with form events and dynamic fields

**Prerequisites:** You should understand controllers, Twig templates, and basic PHP classes. Knowledge of Doctrine entities is helpful.

!!! abstract "Multi-Step Forms"
    For long forms split into steps (wizards, checkout, registration), see [Multi-Step Forms](multi-step-forms.md). That chapter covers native Form Flows (Symfony 7.4+), step validation, session storage, resuming flows, and CSRF.

---

## Concept: Form Types and Data Objects

A **form type** defines the structure of a form: which fields exist, how they are rendered, and how they are validated. A **data object** (often an entity or DTO) holds the form's data. Symfony maps form submission to the data object and back.

**Context:** Without a form component, you manually read `$_POST`, validate each field, and map to objects. The Form component centralizes this logic and keeps your controllers clean.

---

## A Simple Contact Form

=== "The Code"

    ```php
    // src/Form/ContactType.php
    <?php

    namespace App\Form;

    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\EmailType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\Extension\Core\Type\TextareaType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;
    use Symfony\Component\Validator\Constraints as Assert;

    class ContactType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('name', TextType::class, [
                    'label' => 'Your name',
                    'constraints' => [
                        new Assert\NotBlank(),
                        new Assert\Length(min: 2, max: 100),
                    ],
                ])
                ->add('email', EmailType::class, [
                    'label' => 'Email address',
                    'constraints' => [
                        new Assert\NotBlank(),
                        new Assert\Email(),
                    ],
                ])
                ->add('message', TextareaType::class, [
                    'label' => 'Message',
                    'constraints' => [
                        new Assert\NotBlank(),
                        new Assert\Length(min: 10),
                    ],
                ])
                ->add('submit', SubmitType::class, ['label' => 'Send']);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => ContactDto::class,
            ]);
        }
    }
    ```

    ```php
    // src/Dto/ContactDto.php
    <?php

    namespace App\Dto;

    class ContactDto
    {
        public string $name = '';
        public string $email = '';
        public string $message = '';
    }
    ```

    ```php
    // src/Controller/ContactController.php
    <?php

    namespace App\Controller;

    use App\Dto\ContactDto;
    use App\Form\ContactType;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class ContactController extends AbstractController
    {
        #[Route('/contact', name: 'contact', methods: ['GET', 'POST'])]
        public function contact(Request $request): Response
        {
            $dto = new ContactDto();
            $form = $this->createForm(ContactType::class, $dto);

            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                // $dto is populated with validated data
                return $this->redirectToRoute('contact_success');
            }

            return $this->render('contact/form.html.twig', [
                'form' => $form,
            ]);
        }
    }
    ```

    ```twig
    {# templates/contact/form.html.twig #}
    {{ form_start(form) }}
        {{ form_row(form.name) }}
        {{ form_row(form.email) }}
        {{ form_row(form.message) }}
        {{ form_row(form.submit) }}
    {{ form_end(form) }}
    ```

=== "The Explanation"

    - **`ContactType`** extends `AbstractType` and defines fields with `buildForm`. **`constraints`** add validation rules.
    - **`ContactDto`** is a plain PHP object. Using `public` properties (or getters/setters) lets the form map data to it.
    - **`createForm(ContactType::class, $dto)`** builds the form bound to the DTO. **`handleRequest`** processes submission.
    - **`form_row`** renders a field with its label and errors. **`form_start`** and **`form_end`** output the form tag and CSRF token.

=== "The Terminal Output"

    ```bash
    symfony serve
    # Visit /contact, fill the form, submit
    # On valid submission, redirects to contact_success
    ```

---

## Entity-Backed Form with Asymmetric Visibility

When the form maps to an entity, you can use **asymmetric visibility** to control how data is exposed:

!!! symfony8 "PHP 8.4 Asymmetric Visibility in Forms"
    Use `public private(set)` for properties that the form should read but only change through controlled setters.

=== "The Code"

    ```php
    // src/Entity/Product.php
    <?php

    namespace App\Entity;

    use Doctrine\ORM\Mapping as ORM;

    #[ORM\Entity]
    #[ORM\Table(name: 'product')]
    class Product
    {
        #[ORM\Id]
        #[ORM\GeneratedValue]
        #[ORM\Column]
        private ?int $id = null;

        #[ORM\Column(length: 255)]
        private string $name = '';

        #[ORM\Column]
        private float $price = 0.0;

        public function getId(): ?int
        {
            return $this->id;
        }

        public function getName(): string
        {
            return $this->name;
        }

        public function setName(string $name): static
        {
            $this->name = $name;
            return $this;
        }

        public function getPrice(): float
        {
            return $this->price;
        }

        public function setPrice(float $price): static
        {
            $this->price = max(0, $price);
            return $this;
        }
    }
    ```

    ```php
    // src/Form/ProductType.php
    <?php

    namespace App\Form;

    use App\Entity\Product;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\MoneyType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class ProductType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('name', TextType::class)
                ->add('price', MoneyType::class, [
                    'currency' => 'EUR',
                    'divisor' => 100,
                ])
                ->add('save', SubmitType::class);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => Product::class,
            ]);
        }
    }
    ```

=== "The Explanation"

    - **`MoneyType`** renders a currency input. `divisor: 100` stores cents in the database (e.g. 19.99 as 1999).
    - **`data_class => Product::class`** tells the form to map to the Product entity. The form uses getters and setters automatically.

=== "The Terminal Output"

    ```bash
    # Controller creates form with new Product() or existing entity
    $form = $this->createForm(ProductType::class, $product);
    ```

---

## Form Events and Dynamic Fields

Use **form events** to add or modify fields based on other field values:

=== "The Code"

    ```php
    // src/Form/OrderType.php
    <?php

    namespace App\Form;

    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\ChoiceType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\Form\FormEvent;
    use Symfony\Component\Form\FormEvents;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class OrderType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('shippingMethod', ChoiceType::class, [
                    'choices' => [
                        'Standard' => 'standard',
                        'Express' => 'express',
                    ],
                ])
                ->add('submit', SubmitType::class);

            $builder->addEventListener(FormEvents::PRE_SET_DATA, function (FormEvent $event): void {
                $form = $event->getForm();
                $data = $event->getData();

                if ($data && $data->shippingMethod === 'express') {
                    $form->add('trackingNumber', TextType::class, [
                        'required' => false,
                    ]);
                }
            });

            $builder->addEventListener(FormEvents::PRE_SUBMIT, function (FormEvent $event): void {
                $form = $event->getForm();
                $data = $event->getData();

                if (($data['shippingMethod'] ?? '') === 'express') {
                    $form->add('trackingNumber', TextType::class, [
                        'required' => false,
                    ]);
                }
            });
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => OrderDto::class, // DTO with shippingMethod and optional trackingNumber
            ]);
        }
    }
    ```

    ```php
    // src/Dto/OrderDto.php
    <?php

    namespace App\Dto;

    class OrderDto
    {
        public string $shippingMethod = 'standard';
        public ?string $trackingNumber = null;
    }
    ```

=== "The Explanation"

    - **`PRE_SET_DATA`** runs when the form is built with initial data. Use it to add fields based on existing values.
    - **`PRE_SUBMIT`** runs when the form receives submitted data but before validation. Use it to add fields based on user input (e.g. "Express" selected).
    - Both events add `trackingNumber` only when "Express" is chosen.

=== "The Terminal Output"

    ```bash
    # Form dynamically shows trackingNumber field when Express is selected
    ```

---

---

## CSRF Protection

Forms include a CSRF token by default. Symfony validates it on submission. Disable only for stateless APIs.

=== "The Code"

    ```php
    // Disable CSRF for a specific form (e.g. API)
    $form = $this->createForm(ContactType::class, $dto, [
        'csrf_protection' => false,
    ]);

    // Customize CSRF field name
    $form = $this->createForm(ContactType::class, $dto, [
        'csrf_field_name' => '_token',
        'csrf_token_id' => 'contact_form',
    ]);
    ```

    ```twig
    {# form_end(form) outputs the CSRF token automatically #}
    {{ form_end(form) }}

    {# Or render manually #}
    {{ form_row(form._token) }}
    ```

=== "The Explanation"

    - **`csrf_protection`** defaults to `true`. Set to `false` only when the form is not rendered by Twig (e.g. JSON API).
    - **`csrf_token_id`** isolates tokens per form type. Use for stateless CSRF (Symfony 7.2+).
    - **`form_end(form)`** renders the token. Never omit it for user-facing forms.

---

## File Upload

Use `FileType` for file uploads. Configure validation and storage separately.

=== "The Code"

    ```php
    // src/Form/DocumentType.php
    <?php

    namespace App\Form;

    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\FileType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;
    use Symfony\Component\Validator\Constraints as Assert;

    class DocumentType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('file', FileType::class, [
                    'label' => 'Upload document',
                    'constraints' => [
                        new Assert\File([
                            'maxSize' => '5M',
                            'mimeTypes' => ['application/pdf', 'image/jpeg', 'image/png'],
                            'mimeTypesMessage' => 'Please upload a PDF or image.',
                        ]),
                    ],
                ])
                ->add('submit', SubmitType::class);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults(['data_class' => DocumentDto::class]);
        }
    }
    ```

    ```php
    // src/Dto/DocumentDto.php
    <?php

    namespace App\Dto;

    use Symfony\Component\HttpFoundation\File\UploadedFile;

    class DocumentDto
    {
        public ?UploadedFile $file = null;
    }
    ```

    ```php
    // src/Controller/DocumentController.php
    public function upload(Request $request, DocumentUploader $uploader): Response
    {
        $dto = new DocumentDto();
        $form = $this->createForm(DocumentType::class, $dto);
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $file = $dto->file;
            $path = $uploader->upload($file, 'documents');
            // Store $path in database, etc.
            return $this->redirectToRoute('document_list');
        }

        return $this->render('document/upload.html.twig', ['form' => $form]);
    }
    ```

=== "The Explanation"

    - **`FileType`** renders a file input. The data is a `UploadedFile` object.
    - **`Assert\File`** validates size and MIME type. Never trust client-provided MIME types alone; validate server-side.
    - Move the file to a permanent location (e.g. `uploads/`) and store the path. Use a service like `Flysystem` for cloud storage.

---

## Data Transformers

Transformers convert between display format and storage format (e.g. string tags to Tag entities).

=== "The Code"

    ```php
    // src/Form/DataTransformer/TagsTransformer.php
    <?php

    namespace App\Form\DataTransformer;

    use App\Entity\Tag;
    use App\Repository\TagRepository;
    use Symfony\Component\Form\DataTransformerInterface;

    class TagsTransformer implements DataTransformerInterface
    {
        public function __construct(
            private TagRepository $tagRepository,
        ) {}

        public function transform(mixed $value): string
        {
            if ($value instanceof \Traversable) {
                $value = iterator_to_array($value);
            }
            $tags = is_array($value) ? $value : [];
            return implode(', ', array_map(fn (Tag $t) => $t->getName(), $tags));
        }

        public function reverseTransform(mixed $value): array
        {
            if (!is_string($value) || trim($value) === '') {
                return [];
            }
            $names = array_map('trim', explode(',', $value));
            $tags = [];
            foreach ($names as $name) {
                $tag = $this->tagRepository->findOneBy(['name' => $name])
                    ?? new Tag();
                $tag->setName($name);
                $tags[] = $tag;
            }
            return $tags;
        }
    }
    ```

    ```php
    // In form type
    $builder->add('tags', TextType::class);
    $builder->get('tags')->addModelTransformer(new TagsTransformer($this->tagRepository));
    ```

=== "The Explanation"

    - **`transform`** converts entity/array to string for the form (e.g. "php, symfony").
    - **`reverseTransform`** converts submitted string back to entities. Creates new tags if they do not exist.
    - Use **`addModelTransformer`** for model data; **`addViewTransformer`** for view data.

---

## Form Testing

Test form submission and validation in functional tests.

=== "The Code"

    ```php
    // tests/Controller/ContactControllerTest.php
    <?php

    namespace App\Tests\Controller;

    use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

    class ContactControllerTest extends WebTestCase
    {
        public function testContactFormSubmission(): void
        {
            $client = static::createClient();
            $crawler = $client->request('GET', '/contact');

            $form = $crawler->selectButton('Send')->form([
                'contact[name]' => 'Alice',
                'contact[email]' => 'alice@example.com',
                'contact[message]' => 'Hello, this is a test message.',
            ]);

            $client->submit($form);

            $this->assertResponseRedirects();
            $client->followRedirect();
            $this->assertSelectorTextContains('.alert-success', 'Message sent');
        }

        public function testContactFormValidationFails(): void
        {
            $client = static::createClient();
            $crawler = $client->request('GET', '/contact');

            $form = $crawler->selectButton('Send')->form([
                'contact[name]' => '',
                'contact[email]' => 'invalid',
                'contact[message]' => 'short',
            ]);

            $client->submit($form);

            $this->assertResponseStatusCodeSame(200);
            $this->assertSelectorExists('.invalid-feedback');
        }
    }
    ```

=== "The Explanation"

    - **`selectButton`** finds the submit button; **`form()`** returns the form with default values.
    - Override with array keys matching the form's name (e.g. `contact[name]` for `ContactType` with name `contact`).
    - **`submit($form)`** submits; assert redirect on success, 200 and errors on validation failure.

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **CSRF** | Keep enabled for all user-facing forms; use stateless CSRF for APIs |
| **File uploads** | Validate MIME type server-side; limit size; store outside web root or use signed URLs |
| **Validation** | Use both form constraints and entity/DTO constraints; validate on client and server |
| **Performance** | Avoid loading large entity lists in ChoiceType; use autocomplete or AJAX for big datasets |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Form always invalid | Check CSRF token is rendered (`form_end(form)`); ensure `handleRequest` is called before `isValid` |
| "This form should not contain extra fields" | Submitted data has keys not in the form; remove or add corresponding fields |
| File upload empty | Check `php.ini` `upload_max_filesize` and `post_max_size`; ensure form has `enctype="multipart/form-data"` |
| ChoiceType "Unable to find a choice" | Ensure choices exist and match the value type; use `choice_value` callback for entities |
| Form not mapping to entity | Verify `data_class`; ensure entity has getters/setters or public properties for each field |

!!! abstract "Form Debugging"
    Use `{{ form(form) }}` or `{{ dump(form) }}` in Twig to inspect the form structure. The profiler shows form data and errors per request.

---

## Multi-Step Forms

When a form has many fields, splitting it into steps improves UX and completion rates. Symfony 7.4+ provides native **form flows**; you can also build a step controller with session storage.

| Topic | See |
|-------|-----|
| Native Form Flows (Symfony 7.4+) | [Multi-Step Forms: Native Form Flows](multi-step-forms.md#native-form-flows-symfony-74) |
| Step controller with session | [Multi-Step Forms: Step Controller](multi-step-forms.md#robust-step-controller-implementation) |
| Per-step validation groups | [Multi-Step Forms: Step Validation](multi-step-forms.md#step-validation-strategy) |
| Resuming flows, CSRF, Live Components | [Multi-Step Forms](multi-step-forms.md) |

---

## Summary

- **Form types** define structure; **data objects** hold the data.
- Use **`createForm`**, **`handleRequest`**, **`isSubmitted`**, and **`isValid`** in controllers.
- **`form_row`**, **`form_start`**, and **`form_end`** render forms in Twig with CSRF protection.
- **Form events** (`PRE_SET_DATA`, `PRE_SUBMIT`) enable dynamic fields.
- **CSRF** is enabled by default; keep it for user forms.
- **FileType** and **Assert\File** handle uploads; validate and store securely.
- **Data transformers** convert between display and model formats.
