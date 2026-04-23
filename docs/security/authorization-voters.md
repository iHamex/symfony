# Authorization & Voters

**Authorization** answers the question: "Is this user allowed to do this?" Symfony uses **voters** to make these decisions. Each voter receives a subject (e.g. a blog post) and an attribute (e.g. `EDIT`), and returns whether access should be granted, denied, or abstained. Symfony 8 introduces **explainable voters**, which can provide human-readable reasons for their decisions—essential for debugging and user-facing error messages.

## What You Will Learn

- How voters work and how to implement them
- How to use the `#[IsGranted]` attribute and `$this->isGranted()` in controllers
- How to implement explainable voters in Symfony 8
- Role hierarchy and access control rules
- Edge cases: null subjects, multiple voters, performance
- Testing authorization logic

## Prerequisites

You should understand authentication and the Symfony security component. Familiarity with PHP 8.4 is helpful.

---

## Concept: Voters

A voter is a class that implements `VoterInterface`. Symfony calls it with:

- **Subject**: The object being accessed (e.g. a `Post` entity, or `null` for role-only checks)
- **Attribute**: The action being performed (e.g. `EDIT`, `DELETE`, `ROLE_ADMIN`)

The voter returns one of three values:

| Constant | Meaning |
|----------|---------|
| `ACCESS_GRANTED` | The user is allowed |
| `ACCESS_DENIED` | The user is explicitly denied |
| `ACCESS_ABSTAIN` | This voter has no opinion; other voters may decide |

If any voter returns `ACCESS_DENIED`, access is denied. If at least one returns `ACCESS_GRANTED` and none deny, access is granted.

---

## Context: Why Voters Matter

Without voters, you would scatter authorization logic in controllers: `if ($user->getId() !== $post->getAuthorId()) { throw ... }`. Voters centralize this logic in one place, making it reusable and testable. You can have multiple voters for different subjects (posts, comments, users) and combine them cleanly.

!!! symfony8 "Explainable Voters in Symfony 8"
    Symfony 8 supports **explainable voters** via the `ExplainableVoterInterface`. When a voter implements this interface, it can return a reason for its decision. This is used by the security system to provide meaningful error messages and to support debugging and audit workflows.

---

## Basic Voter Implementation

=== "The Code"

    ```php
    <?php

    namespace App\Security\Voter;

    use App\Entity\Post;
    use App\Entity\User;
    use Symfony\Bundle\SecurityBundle\Security;
    use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
    use Symfony\Component\Security\Core\Authorization\Voter\Voter;

    class PostVoter extends Voter
    {
        public const string EDIT = 'POST_EDIT';
        public const string DELETE = 'POST_DELETE';
        public const string VIEW = 'POST_VIEW';

        public function __construct(
            private readonly Security $security,
        ) {}

        protected function supports(string $attribute, mixed $subject): bool
        {
            return in_array($attribute, [self::EDIT, self::DELETE, self::VIEW], true)
                && ($subject instanceof Post || $subject === null);
        }

        protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token): bool
        {
            $user = $token->getUser();
            if (!$user instanceof User) {
                return false;
            }

            if ($this->security->isGranted('ROLE_ADMIN')) {
                return true;
            }

            if ($subject === null) {
                return $attribute === self::VIEW;
            }

            return match ($attribute) {
                self::EDIT, self::DELETE => $subject->getAuthorId() === $user->getId(),
                self::VIEW => true,
                default => false,
            };
        }
    }
    ```

=== "The Explanation"

    - **extends Voter**: The abstract `Voter` class handles the `supports`/`voteOnAttribute` split. You override `supports` to declare which attributes and subjects this voter handles.
    - **voteOnAttribute**: Contains the actual logic. Admins can do anything; otherwise, only the author can edit or delete.
    - **Typed constants**: `EDIT`, `DELETE`, `VIEW` provide type-safe attribute names.
    - **null subject**: Handle role-only checks (e.g. "can this user edit any post?").

=== "The Terminal Output"

    ```bash
    # No direct output. Use in controllers:
    # $this->denyAccessUnlessGranted(PostVoter::EDIT, $post);
    ```

---

## Using the Voter in a Controller

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use App\Entity\Post;
    use App\Security\Voter\PostVoter;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Security\Http\Attribute\IsGranted;

    #[Route('/post')]
    class PostController extends AbstractController
    {
        #[Route('/{id}/edit', name: 'app_post_edit', methods: ['GET', 'POST'])]
        #[IsGranted(PostVoter::EDIT, subject: 'post')]
        public function edit(Post $post): Response
        {
            return $this->render('post/edit.html.twig', ['post' => $post]);
        }

        #[Route('/{id}/delete', name: 'app_post_delete', methods: ['POST'])]
        public function delete(Post $post): Response
        {
            $this->denyAccessUnlessGranted(PostVoter::DELETE, $post);
            // ... delete logic
            return $this->redirectToRoute('app_post_list');
        }
    }
    ```

=== "The Explanation"

    - **#[IsGranted(PostVoter::EDIT, subject: 'post')]**: The `subject` parameter tells Symfony to pass the `$post` argument to the voter. The parameter name must match the argument name.
    - **denyAccessUnlessGranted()**: Programmatic check. Throws `AccessDeniedException` if denied.
    - If the voter denies access, Symfony throws `AccessDeniedException` and the user sees a 403 response.

---

## Explainable Voter

!!! symfony8 "Explainable Voters in Symfony 8"
    Symfony 7.3+ (and Symfony 8) supports **explainable voters**. The `voteOnAttribute()` method receives an optional `Vote` object. Call `$vote->addReason()` to attach a human-readable explanation. Reasons appear in the profiler, exception pages, and logs—making access control debugging much easier.

=== "The Code"

    ```php
    <?php

    namespace App\Security\Voter;

    use App\Entity\Post;
    use App\Entity\User;
    use Symfony\Bundle\SecurityBundle\Security;
    use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
    use Symfony\Component\Security\Core\Authorization\Voter\Vote;
    use Symfony\Component\Security\Core\Authorization\Voter\Voter;

    class PostVoter extends Voter
    {
        public const string EDIT = 'POST_EDIT';
        public const string DELETE = 'POST_DELETE';

        public function __construct(
            private readonly Security $security,
        ) {}

        protected function supports(string $attribute, mixed $subject): bool
        {
            return in_array($attribute, [self::EDIT, self::DELETE], true)
                && $subject instanceof Post;
        }

        protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token, ?Vote $vote = null): bool
        {
            $user = $token->getUser();
            if (!$user instanceof User) {
                $vote?->addReason('You must be logged in to edit or delete posts.');
                return false;
            }

            if ($this->security->isGranted('ROLE_ADMIN')) {
                return true;
            }

            $isAuthor = $subject->getAuthorId() === $user->getId();
            if (!$isAuthor) {
                $vote?->addReason('You can only edit or delete your own posts.');
            }
            return $isAuthor;
        }
    }
    ```

=== "The Explanation"

    - **Vote $vote = null**: The optional fourth parameter. When the security system passes it, you can attach reasons.
    - **$vote?->addReason(...)**: Adds a human-readable explanation. The null-safe operator handles cases where `$vote` is not provided (e.g. older Symfony versions).
    - Reasons are collected and displayed when access is denied, aiding debugging and user-facing error messages.

=== "The Terminal Output"

    ```bash
    # When access is denied, the reason appears in the Symfony profiler
    # and in the AccessDeniedException. Example: "You can only edit or delete your own posts."
    ```

---

## Access Denied Handler

When a voter denies access with a reason, the `AccessDeniedException` includes it. A custom `AccessDeniedHandlerInterface` can read the exception message and render a user-friendly 403 page:

=== "The Code"

    ```php
    <?php

    namespace App\Security;

    use Symfony\Component\HttpFoundation\Request;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Security\Core\Exception\AccessDeniedException;
    use Symfony\Component\Security\Http\Authorization\AccessDeniedHandlerInterface;
    use Twig\Environment;

    class CustomAccessDeniedHandler implements AccessDeniedHandlerInterface
    {
        public function __construct(
            private readonly Environment $twig,
        ) {}

        public function handle(Request $request, AccessDeniedException $accessDeniedException): ?Response
        {
            $reason = $accessDeniedException->getMessage();
            $content = $this->twig->render('error/403.html.twig', [
                'reason' => $reason,
            ]);
            return new Response($content, 403);
        }
    }
    ```

=== "Register the Handler"

    ```php
    // config/packages/security.php
    $security->accessDeniedHandler(\App\Security\CustomAccessDeniedHandler::class);
    ```

---

## Role Hierarchy

For role-based checks, you can define a hierarchy so that higher roles inherit permissions:

=== "The Code"

    ```php
    $security->roleHierarchy('ROLE_SUPER_ADMIN', ['ROLE_ADMIN', 'ROLE_ALLOWED_TO_SWITCH']);
    $security->roleHierarchy('ROLE_ADMIN', ['ROLE_USER', 'ROLE_MODERATOR']);
    $security->roleHierarchy('ROLE_MODERATOR', ['ROLE_USER']);
    ```

=== "The Explanation"

    - Users with `ROLE_ADMIN` are automatically granted `ROLE_USER` and `ROLE_MODERATOR` when `isGranted('ROLE_USER')` is checked.
    - **ROLE_ALLOWED_TO_SWITCH**: Allows impersonation (switch user) in dev.

---

## Access Control Rules

URL-based access control complements voters. Define rules in security config:

=== "The Code"

    ```php
    $security->accessControl()
        ->path('^/admin')
        ->roles('ROLE_ADMIN');
    $security->accessControl()
        ->path('^/api')
        ->roles('IS_AUTHENTICATED_FULLY');
    $security->accessControl()
        ->path('^/')
        ->roles('IS_AUTHENTICATED_REMEMBERED');
    ```

=== "The Explanation"

    - **path**: Regex pattern. First matching rule wins.
    - **roles**: `ROLE_*` for role checks; `IS_AUTHENTICATED_FULLY` (logged in this session), `IS_AUTHENTICATED_REMEMBERED` (logged in or remember-me), `PUBLIC_ACCESS` (no auth required).
    - Order matters: put more specific paths first.

---

## Edge Cases and Pitfalls

| Edge Case | Cause | Solution |
|-----------|-------|----------|
| Voter not called | `supports()` returns false | Ensure attribute and subject match; check for typos in attribute names |
| Abstain causes denial | No voter grants; default deny | At least one voter must return `ACCESS_GRANTED` for role-only checks |
| Circular dependency | Voter calls `isGranted()` which triggers another voter | Avoid `isGranted()` in voters when possible; use direct role check on token |
| Performance: many voters | Each request runs all voters | Keep `supports()` fast; return false early for unrelated attributes |
| Null subject | Role-only check (e.g. "can create post") | Handle `$subject === null` in `supports` and `voteOnAttribute` |
| Subject from ParamConverter | 404 before voter runs | Use `#[IsGranted(..., subject: 'post')]`; ParamConverter runs first, so 404 for missing entity |

---

## Testing Voters

=== "The Code"

    ```php
    <?php

    namespace App\Tests\Security\Voter;

    use App\Entity\Post;
    use App\Entity\User;
    use App\Security\Voter\PostVoter;
    use PHPUnit\Framework\TestCase;
    use Symfony\Bundle\SecurityBundle\Security;
    use Symfony\Component\Security\Core\Authentication\Token\UsernamePasswordToken;
    use Symfony\Component\Security\Core\Authorization\Voter\VoterInterface;

    class PostVoterTest extends TestCase
    {
        private function createVoter(bool $isAdmin = false): PostVoter
        {
            $security = $this->createMock(Security::class);
            $security->method('isGranted')->with('ROLE_ADMIN')->willReturn($isAdmin);
            return new PostVoter($security);
        }

        public function testAuthorCanEditOwnPost(): void
        {
            $voter = $this->createVoter(false);
            $post = $this->createPost(authorId: 1);
            $user = $this->createUser(id: 1);
            $token = new UsernamePasswordToken($user, 'main', ['ROLE_USER']);

            $this->assertSame(
                VoterInterface::ACCESS_GRANTED,
                $voter->vote($token, $post, [PostVoter::EDIT])
            );
        }

        public function testNonAuthorCannotEditPost(): void
        {
            $voter = $this->createVoter(false);
            $post = $this->createPost(authorId: 1);
            $user = $this->createUser(id: 2);
            $token = new UsernamePasswordToken($user, 'main', ['ROLE_USER']);

            $this->assertSame(
                VoterInterface::ACCESS_DENIED,
                $voter->vote($token, $post, [PostVoter::EDIT])
            );
        }

        public function testAdminCanEditAnyPost(): void
        {
            $voter = $this->createVoter(true);
            $post = $this->createPost(authorId: 99);
            $user = $this->createUser(id: 1);
            $token = new UsernamePasswordToken($user, 'main', ['ROLE_ADMIN']);

            $this->assertSame(
                VoterInterface::ACCESS_GRANTED,
                $voter->vote($token, $post, [PostVoter::EDIT])
            );
        }

        private function createPost(int $authorId): Post
        {
            $post = new Post();
            $post->setAuthorId($authorId);
            return $post;
        }

        private function createUser(int $id): User
        {
            $user = $this->createStub(User::class);
            $user->method('getId')->willReturn($id);
            $user->method('getUserIdentifier')->willReturn('user@example.com');
            return $user;
        }
    }
    ```

=== "The Explanation"

    - **createMock(Security::class)**: Mock the Security service to control `isGranted('ROLE_ADMIN')`.
    - **UsernamePasswordToken**: Create a token with a user and roles.
    - **$voter->vote()**: Call the voter directly. Returns `ACCESS_GRANTED` (true) or `ACCESS_DENIED` (false) depending on implementation.
    - Unit test voters in isolation; use WebTestCase for full controller integration.

!!! note "Voter Return Values"
    The abstract `Voter` class's `vote()` method returns `ACCESS_GRANTED` (1), `ACCESS_DENIED` (-1), or `ACCESS_ABSTAIN` (0). In tests, compare against `VoterInterface::ACCESS_GRANTED` etc., or check the boolean from `voteOnAttribute` if your voter uses the abstract base.
