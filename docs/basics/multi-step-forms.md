# Multi-Step Forms

Multi-step forms split a long form into smaller steps. Users complete one step at a time, reducing cognitive load and improving completion rates. Symfony 7.4+ provides native **form flows**; you can also build robust multi-step forms with a step controller and session storage.

## What You Will Learn

- What multi-step forms are and when to use them
- Step validation strategy (validation groups per step)
- Storing partial state (session, database)
- Resuming a flow after interruption
- Security and CSRF for multi-step forms
- Native Form Flows (Symfony 7.4+) and step controller fallback
- UX enhancements with Live Components where relevant

**Prerequisites:** You should understand [Forms](forms.md), [Sessions](sessions.md), and validation groups. Basic Twig and controller knowledge is required.

---

## Concept: Multi-Step Forms

A **multi-step form** (wizard) divides a long form into sequential steps. Each step shows a subset of fields. The user moves forward or backward; data is validated per step and stored until the final submission.

**Context:** Long forms cause abandonment. Splitting them into steps reduces perceived effort, allows progressive disclosure, and lets you validate incrementally. Common use cases: registration, checkout, onboarding, KYC (Know Your Customer) flows.

---

## Step Validation Strategy

Validate only the fields of the **current step**. Use validation groups so that step 2 constraints are not applied when the user is on step 1.

| Approach | When to Use |
|----------|-------------|
| **Validation groups** | Each step maps to a group; only that group runs for the current step |
| **Separate DTOs per step** | Each step has its own form type and DTO; merge on completion |
| **Conditional constraints** | Use `When` or callbacks; more complex, less declarative |

The recommended approach is **validation groups** keyed by step name.

---

## Storing Partial State

Until the user completes the flow, you must persist data between requests.

| Storage | Pros | Cons |
|---------|------|------|
| **Session** | Simple, no DB; works for anonymous users | Lost when session expires; not shareable across devices |
| **Database** | Survives session expiry; resumable; shareable | Requires entity and cleanup; more setup |
| **Encrypted cookie** | Stateless; works without session | Size limit; sensitive data risk |

For most flows, **session storage** is sufficient. Use the database when users must resume later or across devices.

---

## Native Form Flows (Symfony 7.4+)

!!! symfony8 "Form Flows in Symfony 7.4+"
    Symfony 7.4 introduced native form flows via `AbstractFlowType`. Symfony 8 inherits this feature. Form flows handle step navigation, validation groups, and session storage automatically.

=== "The Code"

    ```php
    // src/Form/Flow/CheckoutFlowType.php
    <?php

    namespace App\Form\Flow;

    use App\Form\CheckoutAddressType;
    use App\Form\CheckoutPaymentType;
    use App\Form\CheckoutReviewType;
    use App\Model\CheckoutFlow;
    use Symfony\Component\Form\Flow\AbstractFlowType;
    use Symfony\Component\Form\Flow\FormFlowBuilderInterface;
    use Symfony\Component\Form\Flow\NavigatorFlowType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class CheckoutFlowType extends AbstractFlowType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            // AbstractFlowType uses buildFormFlow; this method can be empty
        }

        public function buildFormFlow(FormFlowBuilderInterface $builder, array $options): void
        {
            $builder
                ->addStep('address', CheckoutAddressType::class)
                ->addStep('payment', CheckoutPaymentType::class)
                ->addStep('review', CheckoutReviewType::class)
                ->add('navigator', NavigatorFlowType::class);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => CheckoutFlow::class,
                'step_property_path' => 'currentStep',
            ]);
        }
    }
    ```

    ```php
    // src/Model/CheckoutFlow.php
    <?php

    namespace App\Model;

    use Symfony\Component\Validator\Constraints as Assert;

    class CheckoutFlow
    {
        #[Assert\Valid(groups: ['address'])]
        public AddressData $address;

        #[Assert\Valid(groups: ['payment'])]
        public PaymentData $payment;

        #[Assert\Valid(groups: ['review'])]
        public ReviewData $review;

        public string $currentStep = 'address';

        public function __construct()
        {
            $this->address = new AddressData();
            $this->payment = new PaymentData();
            $this->review = new ReviewData();
        }
    }
    ```

    ```php
    // src/Model/AddressData.php
    <?php

    namespace App\Model;

    use Symfony\Component\Validator\Constraints as Assert;

    class AddressData
    {
        #[Assert\NotBlank(groups: ['address'])]
        #[Assert\Length(min: 2, max: 100, groups: ['address'])]
        public string $street = '';

        #[Assert\NotBlank(groups: ['address'])]
        #[Assert\Length(min: 2, max: 50, groups: ['address'])]
        public string $city = '';

        #[Assert\NotBlank(groups: ['address'])]
        #[Assert\Regex(pattern: '/^\d{5}(-\d{4})?$/', groups: ['address'])]
        public string $postalCode = '';
    }
    ```

    ```php
    // src/Model/PaymentData.php
    <?php

    namespace App\Model;

    use Symfony\Component\Validator\Constraints as Assert;

    class PaymentData
    {
        #[Assert\NotBlank(groups: ['payment'])]
        #[Assert\Length(min: 13, max: 19, groups: ['payment'])]
        public string $cardNumber = '';

        #[Assert\NotBlank(groups: ['payment'])]
        #[Assert\Regex(pattern: '/^\d{2}\/\d{2}$/', groups: ['payment'])]
        public string $expiry = '';

        #[Assert\NotBlank(groups: ['payment'])]
        #[Assert\Length(min: 3, max: 4, groups: ['payment'])]
        public string $cvv = '';
    }
    ```

    ```php
    // src/Model/ReviewData.php
    <?php

    namespace App\Model;

    use Symfony\Component\Validator\Constraints as Assert;

    class ReviewData
    {
        #[Assert\IsTrue(groups: ['review'], message: 'You must accept the terms.')]
        public bool $acceptTerms = false;
    }
    ```

    ```php
    // src/Form/CheckoutAddressType.php
    <?php

    namespace App\Form;

    use App\Model\AddressData;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class CheckoutAddressType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('street', TextType::class, ['label' => 'Street'])
                ->add('city', TextType::class, ['label' => 'City'])
                ->add('postalCode', TextType::class, ['label' => 'Postal code']);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => AddressData::class,
            ]);
        }
    }
    ```

    ```php
    // src/Form/CheckoutPaymentType.php
    <?php

    namespace App\Form;

    use App\Model\PaymentData;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class CheckoutPaymentType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('cardNumber', TextType::class, ['label' => 'Card number'])
                ->add('expiry', TextType::class, ['label' => 'Expiry (MM/YY)'])
                ->add('cvv', TextType::class, ['label' => 'CVV']);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => PaymentData::class,
            ]);
        }
    }
    ```

    ```php
    // src/Form/CheckoutReviewType.php
    <?php

    namespace App\Form;

    use App\Model\ReviewData;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\CheckboxType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class CheckoutReviewType extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder->add('acceptTerms', CheckboxType::class, [
                'label' => 'I accept the terms and conditions',
                'required' => true,
            ]);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => ReviewData::class,
            ]);
        }
    }
    ```

    ```php
    // src/Controller/CheckoutController.php
    <?php

    namespace App\Controller;

    use App\Form\Flow\CheckoutFlowType;
    use App\Model\CheckoutFlow;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;

    class CheckoutController extends AbstractController
    {
        #[Route('/checkout', name: 'app_checkout', methods: ['GET', 'POST'])]
        public function checkout(Request $request): Response
        {
            $flow = $this->createForm(CheckoutFlowType::class, new CheckoutFlow())
                ->handleRequest($request);

            if ($flow->isSubmitted() && $flow->isValid() && $flow->isFinished()) {
                $data = $flow->getData();
                // Persist order, send confirmation, etc.
                return $this->redirectToRoute('app_checkout_success');
            }

            return $this->render('checkout/flow.html.twig', [
                'flow' => $flow,
                'form' => $flow->getStepForm(),
            ]);
        }

        #[Route('/checkout/success', name: 'app_checkout_success', methods: ['GET'])]
        public function success(): Response
        {
            return $this->render('checkout/success.html.twig');
        }
    }
    ```

    ```twig
    {# templates/checkout/flow.html.twig #}
    {% extends 'base.html.twig' %}

    {% block title %}Checkout{% endblock %}

    {% block body %}
    <h1>Checkout</h1>

    <p>Step {{ flow.currentStepNumber }} of {{ flow.stepCount }}</p>

    {{ form_start(flow) }}
        {{ form_row(form) }}
        {{ form_row(flow.navigator) }}
    {{ form_end(flow) }}
    {% endblock %}
    ```

=== "The Explanation"

    - **`buildFormFlow`** defines steps via `addStep(name, FormType::class)`. The step name becomes the active validation group.
    - **`step_property_path`** points to the property holding the current step (e.g. `currentStep`). The flow updates it automatically.
    - **`NavigatorFlowType`** adds Next, Previous, and Finish buttons. The flow handles navigation and validation.
    - **`$flow->getStepForm()`** returns the form for the current step. Render this in Twig.
    - **`$flow->isFinished()`** is true when the user completes the last step. Only then is the full data valid.
    - **`#[Assert\Valid(groups: ['address'])]`** ensures `AddressData` is validated only when the `address` step is active.

=== "The Terminal Output"

    ```bash
    symfony serve
    # Visit http://localhost:8000/checkout
    # Complete address -> payment -> review -> Finish
    ```

---

## Robust Step Controller Implementation

When native Form Flows are not available (Symfony &lt; 7.4) or you need full control, use a **step controller** with session storage.

=== "The Code"

    ```php
    // src/Controller/RegistrationStepController.php
    <?php

    namespace App\Controller;

    use App\Form\RegistrationStep1Type;
    use App\Form\RegistrationStep2Type;
    use App\Form\RegistrationStep3Type;
    use App\Model\RegistrationWizard;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\HttpFoundation\Session\SessionInterface;
    use Symfony\Component\Routing\Attribute\Route;

    #[Route('/register')]
    class RegistrationStepController extends AbstractController
    {
        private const SESSION_KEY = 'registration_wizard';
        private const STEPS = ['personal', 'contact', 'confirm'];
        private const STEP_FORMS = [
            'personal' => RegistrationStep1Type::class,
            'contact' => RegistrationStep2Type::class,
            'confirm' => RegistrationStep3Type::class,
        ];

        #[Route('', name: 'app_register', methods: ['GET', 'POST'])]
        public function wizard(Request $request, SessionInterface $session): Response
        {
            $data = $this->getOrCreateWizardData($session);
            $currentStep = $data->currentStep;
            $stepIndex = array_search($currentStep, self::STEPS, true);

            if ($stepIndex === false) {
                $data->currentStep = self::STEPS[0];
                $stepIndex = 0;
            }

            $formType = self::STEP_FORMS[$currentStep];
            $form = $this->createForm($formType, $data, [
                'validation_groups' => [$currentStep],
            ]);
            $form->handleRequest($request);

            if ($form->isSubmitted() && $form->isValid()) {
                $session->set(self::SESSION_KEY, $data);

                if ($request->request->has('_next')) {
                    if ($stepIndex < count(self::STEPS) - 1) {
                        $data->currentStep = self::STEPS[$stepIndex + 1];
                        $session->set(self::SESSION_KEY, $data);
                        return $this->redirectToRoute('app_register');
                    }
                }

                if ($request->request->has('_finish') || $stepIndex === count(self::STEPS) - 1) {
                    $session->remove(self::SESSION_KEY);
                    return $this->redirectToRoute('app_register_success');
                }
            }

            return $this->render('registration/wizard.html.twig', [
                'form' => $form,
                'data' => $data,
                'currentStep' => $currentStep,
                'stepIndex' => $stepIndex,
                'stepCount' => count(self::STEPS),
                'canGoBack' => $stepIndex > 0,
            ]);
        }

        #[Route('/reset', name: 'app_register_reset', methods: ['POST'])]
        public function reset(SessionInterface $session): Response
        {
            $session->remove(self::SESSION_KEY);
            return $this->redirectToRoute('app_register');
        }

        private function getOrCreateWizardData(SessionInterface $session): RegistrationWizard
        {
            $stored = $session->get(self::SESSION_KEY);
            if ($stored instanceof RegistrationWizard) {
                return $stored;
            }
            return new RegistrationWizard();
        }
    }
    ```

    ```php
    // src/Model/RegistrationWizard.php
    <?php

    namespace App\Model;

    use Symfony\Component\Validator\Constraints as Assert;

    class RegistrationWizard
    {
        #[Assert\NotBlank(groups: ['personal'])]
        #[Assert\Length(min: 2, max: 100, groups: ['personal'])]
        public string $name = '';

        #[Assert\NotBlank(groups: ['personal'])]
        #[Assert\Email(groups: ['personal'])]
        public string $email = '';

        #[Assert\NotBlank(groups: ['contact'])]
        #[Assert\Length(min: 5, max: 20, groups: ['contact'])]
        public string $phone = '';

        #[Assert\NotBlank(groups: ['contact'])]
        #[Assert\Length(min: 5, max: 100, groups: ['contact'])]
        public string $address = '';

        #[Assert\IsTrue(groups: ['confirm'], message: 'You must accept the terms.')]
        public bool $acceptTerms = false;

        public string $currentStep = 'personal';
    }
    ```

    ```php
    // src/Form/RegistrationStep1Type.php
    <?php

    namespace App\Form;

    use App\Model\RegistrationWizard;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\EmailType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class RegistrationStep1Type extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('name', TextType::class, ['label' => 'Full name'])
                ->add('email', EmailType::class, ['label' => 'Email'])
                ->add('next', SubmitType::class, ['label' => 'Next']);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => RegistrationWizard::class,
            ]);
        }
    }
    ```

    ```php
    // src/Form/RegistrationStep2Type.php
    <?php

    namespace App\Form;

    use App\Model\RegistrationWizard;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\Extension\Core\Type\TelType;
    use Symfony\Component\Form\Extension\Core\Type\TextType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class RegistrationStep2Type extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('phone', TelType::class, ['label' => 'Phone'])
                ->add('address', TextType::class, ['label' => 'Address'])
                ->add('back', SubmitType::class, ['label' => 'Back', 'attr' => ['formnovalidate' => 'formnovalidate']])
                ->add('next', SubmitType::class, ['label' => 'Next']);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => RegistrationWizard::class,
            ]);
        }
    }
    ```

    ```php
    // src/Form/RegistrationStep3Type.php
    <?php

    namespace App\Form;

    use App\Model\RegistrationWizard;
    use Symfony\Component\Form\AbstractType;
    use Symfony\Component\Form\Extension\Core\Type\CheckboxType;
    use Symfony\Component\Form\Extension\Core\Type\SubmitType;
    use Symfony\Component\Form\FormBuilderInterface;
    use Symfony\Component\OptionsResolver\OptionsResolver;

    class RegistrationStep3Type extends AbstractType
    {
        public function buildForm(FormBuilderInterface $builder, array $options): void
        {
            $builder
                ->add('acceptTerms', CheckboxType::class, [
                    'label' => 'I accept the terms and conditions',
                    'required' => true,
                ])
                ->add('back', SubmitType::class, ['label' => 'Back', 'attr' => ['formnovalidate' => 'formnovalidate']])
                ->add('finish', SubmitType::class, ['label' => 'Finish']);
        }

        public function configureOptions(OptionsResolver $resolver): void
        {
            $resolver->setDefaults([
                'data_class' => RegistrationWizard::class,
            ]);
        }
    }
    ```

    ```twig
    {# templates/registration/wizard.html.twig #}
    {% extends 'base.html.twig' %}

    {% block title %}Registration{% endblock %}

    {% block body %}
    <h1>Registration</h1>
    <p>Step {{ stepIndex + 1 }} of {{ stepCount }}</p>

    {{ form_start(form) }}
        {{ form_row(form) }}
    {{ form_end(form) }}

    <form action="{{ path('app_register_reset') }}" method="post" class="mt-3">
        <input type="hidden" name="_token" value="{{ csrf_token('register_reset') }}">
        <button type="submit" class="btn btn-link text-muted">Start over</button>
    </form>
    {% endblock %}
    ```

=== "The Explanation"

    - **Session key** (`registration_wizard`) stores the wizard DTO. `getOrCreateWizardData` loads or creates it.
    - **`validation_groups`** is set to the current step name so only that step's constraints run.
    - **Submit button names** (`_next`, `_finish`, `_back`) distinguish actions. Use `formnovalidate` on Back to skip validation.
    - **Reset route** clears the session and redirects to step 1. Protects with CSRF.
    - **Back navigation** can use a link (no validation) or a submit button with `formnovalidate`.

=== "The Terminal Output"

    ```bash
    symfony serve
    # Visit http://localhost:8000/register
    # Complete personal -> contact -> confirm -> Finish
    ```

---

## Resuming a Flow

To let users resume after leaving, store the flow in the database and provide a unique link.

=== "The Code"

    ```php
    // src/Entity/CheckoutDraft.php
    <?php

    namespace App\Entity;

    use Doctrine\ORM\Mapping as ORM;

    #[ORM\Entity]
    #[ORM\Table(name: 'checkout_draft')]
    class CheckoutDraft
    {
        #[ORM\Id]
        #[ORM\Column(type: 'string', length: 64, unique: true)]
        public string $token;

        #[ORM\Column(type: 'text')]
        public string $data;

        #[ORM\Column]
        public \DateTimeImmutable $updatedAt;

        public function __construct()
        {
            $this->token = bin2hex(random_bytes(32));
            $this->data = '{}';
            $this->updatedAt = new \DateTimeImmutable();
        }
    }
    ```

    ```php
    // src/Service/CheckoutDraftStorage.php
    <?php

    namespace App\Service;

    use App\Entity\CheckoutDraft;
    use App\Repository\CheckoutDraftRepository;
    use Doctrine\ORM\EntityManagerInterface;

    class CheckoutDraftStorage
    {
        public function __construct(
            private EntityManagerInterface $em,
            private CheckoutDraftRepository $repo,
        ) {}

        public function load(string $token): ?array
        {
            $draft = $this->repo->find($token);
            if (!$draft) {
                return null;
            }
            return json_decode($draft->data, true, 512, JSON_THROW_ON_ERROR);
        }

        public function save(string $token, array $data): void
        {
            $draft = $this->repo->find($token) ?? new CheckoutDraft();
            $draft->token = $token;
            $draft->data = json_encode($data);
            $draft->updatedAt = new \DateTimeImmutable();
            $this->em->persist($draft);
            $this->em->flush();
        }

        public function remove(string $token): void
        {
            $draft = $this->repo->find($token);
            if ($draft) {
                $this->em->remove($draft);
                $this->em->flush();
            }
        }
    }
    ```

    ```php
    // In controller: use token from URL or session
    #[Route('/checkout/{token?}', name: 'app_checkout', requirements: ['token' => '[a-f0-9]{64}'])]
    public function checkout(Request $request, ?string $token, CheckoutDraftStorage $storage): Response
    {
        $token = $token ?? bin2hex(random_bytes(32));
        $stored = $storage->load($token);
        $data = $stored ? CheckoutFlow::fromArray($stored) : new CheckoutFlow();

        $flow = $this->createForm(CheckoutFlowType::class, $data)->handleRequest($request);

        if ($flow->isSubmitted() && $flow->isValid()) {
            $storage->save($token, $flow->getData()->toArray());
            if ($flow->isFinished()) {
                $storage->remove($token);
                return $this->redirectToRoute('app_checkout_success');
            }
            return $this->redirectToRoute('app_checkout', ['token' => $token]);
        }

        return $this->render('checkout/flow.html.twig', [
            'flow' => $flow,
            'form' => $flow->getStepForm(),
            'resumeUrl' => $this->generateUrl('app_checkout', ['token' => $token]),
        ]);
    }
    ```

=== "The Explanation"

    - **Token** in the URL identifies the draft. Share the URL to resume on another device.
    - **`CheckoutDraftStorage`** serializes flow data to JSON and persists it. Load on request, save after each valid step.
    - **Resume URL** can be emailed or shown so the user can return later.

---

## Security and CSRF

Multi-step forms use the same CSRF protection as regular forms. The form component includes the token automatically.

!!! danger "CSRF on Every Step"
    Each step submission must include a valid CSRF token. `form_end(form)` renders it. For stateless CSRF, add the flow's `csrf_token_id` to `stateless_token_ids` in framework config.

=== "The Code"

    ```php
    // In form flow type
    $resolver->setDefaults([
        'data_class' => CheckoutFlow::class,
        'csrf_token_id' => 'checkout_flow',
    ]);
    ```

    ```php
    // config/packages/framework.php
    $config->csrfProtection()
        ->statelessTokenIds(['submit', 'authenticate', 'logout', 'checkout_flow']);
    ```

=== "The Explanation"

    - **`csrf_token_id`** isolates the token for this flow. Prevents reuse across forms.
    - For **stateless CSRF**, add the ID to `stateless_token_ids` so validation works without session.

---

## UX with Live Components

Live Components can enhance multi-step forms with partial updates and instant feedback without full page reloads.

!!! note "When to Use Live Components"
    Use Live Components when you want step transitions without full page reloads, real-time validation feedback, or dynamic step content. For simple flows, standard form submission is sufficient.

=== "The Code"

    ```php
    // src/LiveComponent/CheckoutFlowComponent.php
    <?php

    namespace App\LiveComponent;

    use App\Form\Flow\CheckoutFlowType;
    use App\Model\CheckoutFlow;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\UX\LiveComponent\Attribute\AsLiveComponent;
    use Symfony\UX\LiveComponent\Attribute\LiveProp;
    use Symfony\UX\LiveComponent\ComponentWithFormTrait;

    #[AsLiveComponent('CheckoutFlow')]
    class CheckoutFlowComponent extends AbstractController
    {
        use ComponentWithFormTrait;

        #[LiveProp]
        public ?string $sessionKey = null;

        protected function instantiateForm(): \Symfony\Component\Form\FormInterface
        {
            $data = $this->getSessionData();
            return $this->createForm(CheckoutFlowType::class, $data);
        }

        private function getSessionData(): CheckoutFlow
        {
            $session = $this->container->get('request_stack')->getSession();
            $key = $this->sessionKey ?? 'checkout_flow';
            $stored = $session->get($key);
            if ($stored instanceof CheckoutFlow) {
                return $stored;
            }
            return new CheckoutFlow();
        }
    }
    ```

    ```twig
    {# templates/components/CheckoutFlow.html.twig #}
    <div {{ attributes }}>
        {{ form_start(form) }}
            {{ form_row(form) }}
            {{ form_row(form.navigator) }}
        {{ form_end(form) }}
    </div>
    ```

=== "The Explanation"

    - **`ComponentWithFormTrait`** handles form binding and re-rendering. The component re-renders on submit without full page reload.
    - **`#[LiveProp]`** for `sessionKey` allows multiple flows on the same page (e.g. guest vs logged-in).
    - Requires `symfony/ux-live-component` and Turbo. Form Flow integration with Live Components may require additional wiring; see [Symfony UX & Stimulus](../frontend/symfony-ux-stimulus.md).

---

## Production Concerns

| Concern | Recommendation |
|---------|----------------|
| **Session expiry** | Use database storage for long flows; show a message when session is lost |
| **Step tampering** | Validate step order server-side; do not trust `currentStep` from client |
| **Sensitive data** | Avoid storing payment details in session; use tokens or process immediately |
| **Abandoned drafts** | Add a cron job to delete old `CheckoutDraft` records |
| **Back button** | Allow going back without re-validation; use `formnovalidate` on Back |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Validation fails on step 2 for step 1 fields | Ensure `validation_groups` is set to the current step name |
| Data lost between steps | Check session is started; verify session key is consistent |
| "Form flow not found" | Ensure you extend `AbstractFlowType` and use `buildFormFlow`; Symfony 7.4+ required |
| CSRF token invalid | Ensure `form_end(form)` is in template; check `csrf_token_id` matches config |
| Step controller: Back submits form | Use a link or button with `formnovalidate`; handle Back without `handleRequest` validation |

!!! abstract "Form Flow Availability"
    Native Form Flows require Symfony 7.4 or higher. For Symfony 6.x or 7.0–7.3, use the step controller approach or [CraueFormFlowBundle](https://github.com/craue/CraueFormFlowBundle).

---

## Summary

- **Multi-step forms** split long forms into steps; validate per step with validation groups.
- **Native Form Flows** (Symfony 7.4+): extend `AbstractFlowType`, use `buildFormFlow`, add `NavigatorFlowType`, render `$flow->getStepForm()`.
- **Step controller**: store DTO in session, set `validation_groups` per step, use submit button names to distinguish Next/Back/Finish.
- **Resuming**: persist flow data in database with a token; include token in URL.
- **CSRF**: enabled by default; use `csrf_token_id` for stateless flows.
- **Live Components**: optional UX enhancement for partial updates and instant feedback.
