# Workflows

Symfony's **Workflow** component models processes as state machines. A **workflow** defines states (e.g. draft, published, archived) and transitions between them (e.g. publish, archive). The component enforces that only valid transitions can be applied and provides events for integrating with your application logic.

## What You Will Learn

- How to define workflows with states and transitions
- How to apply transitions to objects
- How to use workflow events and guards

## Prerequisites

You should understand state machines and the concept of states and transitions. Familiarity with events and dependency injection is assumed.

---

## Concept: State Machines

A state machine has a finite set of **states** and **transitions**. At any time, the system is in one state. A transition moves it to another state. Not all transitions are allowed from every state (e.g. you cannot "unpublish" from "draft"). The Workflow component enforces these rules and triggers events when transitions occur.

---

## Context: Why Workflows

Without a workflow, you might use flags like `$post->setPublished(true)` scattered in controllers. It's easy to forget validation (can this post be published?) or to miss side effects (send notification on publish). A workflow centralizes the logic: you define valid transitions, and the component ensures they are followed. Events let you react (e.g. send email when state becomes "published").

---

## Installing the Workflow Component

```bash
composer require symfony/workflow
```

---

## Defining a Workflow

=== "The Code"

    ```php
    <?php

    // config/packages/workflow.php

    use Symfony\Config\FrameworkConfig;

    return static function (FrameworkConfig $framework): void {
        $framework->workflows('blog_posting')
            ->type('state_machine')
            ->markingStore()
                ->property('state')
            ->supports(\App\Entity\BlogPost::class)
            ->place()
                ->place('draft')
                ->place('review')
                ->place('published')
                ->place('archived')
            ->transition()
                ->name('to_review')
                ->from('draft')
                ->to('review')
            ->transition()
                ->name('publish')
                ->from('review')
                ->to('published')
            ->transition()
                ->name('archive')
                ->from(['draft', 'published'])
                ->to('archived');
    };
    ```

=== "The Explanation"

    - **type('state_machine')**: Use a state machine (one state at a time). Alternative: `workflow` for multiple simultaneous states.
    - **markingStore()->property('state')**: The workflow reads and writes the current state from the `state` property of the object.
    - **supports(BlogPost::class)**: This workflow applies to `BlogPost` entities.
    - **place()**: Defines states. **transition()**: Defines allowed moves. `from` and `to` can be arrays for multiple sources or targets.

=== "The Terminal Output"

    ```bash
    php bin/console debug:workflow blog_posting
    # Places: draft, review, published, archived
    # Transitions: to_review, publish, archive
    ```

---

## Applying a Transition

=== "The Code"

    ```php
    <?php

    namespace App\Controller;

    use App\Entity\BlogPost;
    use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Workflow\WorkflowInterface;

    class BlogPostController extends AbstractController
    {
        #[Route('/post/{id}/publish', name: 'app_post_publish', methods: ['POST'])]
        public function publish(BlogPost $post, WorkflowInterface $blogPostingWorkflow): Response
        {
            $blogPostingWorkflow->apply($post, 'publish');

            return $this->redirectToRoute('app_post_show', ['id' => $post->getId()]);
        }
    }
    ```

=== "The Explanation"

    - **WorkflowInterface $blogPostingWorkflow**: Symfony injects the workflow by name. The parameter name `blogPostingWorkflow` matches the workflow name `blog_posting` (camelCase).
    - **apply($post, 'publish')**: Applies the transition. Throws `NotEnabledTransitionException` if the transition is not allowed from the current state.
    - The workflow updates the `state` property on the entity. Persist the entity if using Doctrine.

=== "The Terminal Output"

    ```bash
    # POST /post/1/publish
    # Redirects to post show page. State changes from 'review' to 'published'.
    ```

---

## Checking Enabled Transitions

Before showing a "Publish" button, check if the transition is allowed:

```php
$enabledTransitions = $blogPostingWorkflow->getEnabledTransitions($post);

foreach ($enabledTransitions as $transition) {
    // $transition->getName() => 'publish', 'archive', etc.
}
```

In Twig, use the `workflow_can()` function:

```twig
{% if workflow_can(post, 'publish', 'blog_posting') %}
    <button form="publish-form">Publish</button>
{% endif %}
```

---

## Workflow Events

Listen to workflow events to run side effects:

```php
use Symfony\Component\Workflow\Event\Event;
use Symfony\Component\Workflow\WorkflowEvents;

#[AsEventListener(event: 'workflow.blog_posting.completed')]
public function onPublishCompleted(Event $event): void
{
    $post = $event->getSubject();
    if ($event->getTransition()->getName() === 'publish') {
        $this->mailer->sendPublishNotification($post);
    }
}
```

Event names: `workflow.{name}.entered`, `workflow.{name}.completed`, `workflow.{name}.guard`, etc.

---

## Guards

Guards prevent transitions based on runtime conditions:

```php
use Symfony\Component\Workflow\Event\GuardEvent;

#[AsEventListener(event: 'workflow.blog_posting.guard')]
public function guardPublish(GuardEvent $event): void
{
    if ($event->getTransition()->getName() !== 'publish') {
        return;
    }

    $post = $event->getSubject();
    if (!$post->hasValidContent()) {
        $event->blockTransition('Content must be valid before publishing.');
    }
}
```

---

## Workflow vs State Machine

| Type | Use Case |
|------|----------|
| **state_machine** | One state at a time (draft, review, published) |
| **workflow** | Multiple simultaneous states (e.g. a task can be "in_progress" and "urgent") |

For a blog post, use `state_machine`. For a task board with tags, use `workflow`.

---

## Event Reference

| Event | When |
|-------|------|
| `workflow.{name}.guard` | Before transition; use to block |
| `workflow.{name}.leave` | Before leaving a place |
| `workflow.{name}.transition` | During transition |
| `workflow.{name}.enter` | After entering a place |
| `workflow.{name}.entered` | Alias for enter |
| `workflow.{name}.completed` | After transition completed |

---

## Transition Metadata

Add metadata to transitions for UI or logic:

```php
->transition()
    ->name('publish')
    ->from('review')
    ->to('published')
    ->metadata(['color' => 'green', 'icon' => 'check'])
->end()
```

Access via `$transition->getMetadata()`.

---

## Persisting State

The workflow updates the marking store property on the subject. With Doctrine, persist the entity after applying:

```php
$this->workflow->apply($post, 'publish');
$this->entityManager->flush();
```

---

## Debugging Workflows

```bash
php bin/console debug:workflow blog_posting
```

Shows places, transitions, and supported class.
