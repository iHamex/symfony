# Symfony AI

**Symfony AI** refers to tooling and integrations that use artificial intelligence to assist Symfony development. This includes IDE plugins, code generation, and documentation helpers. This chapter covers available tools and how they can accelerate your workflow with Symfony 8.

## What You Will Learn

- What Symfony AI tools are available
- How AI can assist with code generation and refactoring
- How to use AI responsibly in Symfony development

## Prerequisites

You should be familiar with Symfony development and have used an IDE or AI-assisted coding tool. No AI expertise is required.

---

## Concept: AI-Assisted Development

AI-assisted development uses language models to suggest code, explain errors, and generate boilerplate. For Symfony, this can mean:

- Generating controllers, entities, and forms from natural language descriptions
- Explaining Symfony concepts and documentation
- Refactoring code to use newer Symfony or PHP features
- Writing tests based on existing code

The AI does not replace understanding; it accelerates repetitive tasks and exploration.

---

## Context: Why AI for Symfony

Symfony has a large surface area: many components, configuration options, and conventions. AI can help developers:

- Onboard faster by generating examples
- Migrate from older Symfony versions
- Explore components they haven't used before
- Reduce boilerplate for CRUD and API endpoints

---

## Available Tools

| Tool | Purpose |
|------|---------|
| **Cursor / GitHub Copilot** | Inline code suggestions, chat for explanations |
| **Symfony CLI** | Local development, not AI-specific |
| **Documentation search** | AI can search and summarize Symfony docs |
| **Custom prompts** | Project-specific rules (e.g. .cursor/rules) |

Symfony does not ship an official AI product. "Symfony AI" in this context means using general-purpose AI tools with Symfony-specific context (documentation, codebase, rules).

---

## Effective Use of AI with Symfony

**Provide context**: When asking for code, mention Symfony 8, PHP 8.4, and relevant components. Example: "Create a Symfony 8 controller that returns JSON using PHP 8.4 attributes."

**Use project rules**: In Cursor, `.cursor/rules` can specify that all examples use PHP config, AssetMapper, and the LAST stack. This keeps AI output aligned with your standards.

**Verify output**: AI can hallucinate or use deprecated APIs. Always run generated code, run tests, and check the official documentation for current best practices.

---

## Example: Generating a Controller

A well-formed prompt:

> "Create a Symfony 8 controller for a product API. Use PHP 8.4 attributes for routing. The controller should have a show action that returns a Product as JSON. Use the Serializer component. Include proper error handling for 404."

The AI can generate a complete controller. You then adapt it to your entity names, routes, and project structure.

---

## Limitations

- **Accuracy**: AI may suggest deprecated or incorrect code. Always validate.
- **Security**: Do not paste secrets, API keys, or sensitive data into AI tools.
- **Licensing**: Generated code may have licensing implications depending on the tool and your use case. Review your tool's terms.

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Specify Symfony and PHP versions | Ensures modern, compatible output |
| Use project rules for conventions | Keeps style consistent |
| Run and test generated code | Catches errors and API misuse |
| Prefer small, focused prompts | Easier to verify and iterate |
| Keep sensitive data out of prompts | Protects credentials and user data |

---

## Project Rules Example

In `.cursor/rules` or project-specific rules:

```
- All examples use Symfony 8 and PHP 8.4
- Prefer PHP config over YAML
- Use attribute-based routing
- Use the LAST stack (Live Components, AssetMapper, Stimulus, Turbo)
- No Webpack Encore unless explicitly requested
```

---

## Prompt Templates

**Controller**: "Create a Symfony 8 controller for a REST API endpoint GET /api/products that returns a JSON list of products. Use PHP 8.4 attributes and the Serializer component."

**Entity**: "Create a Doctrine entity for Order with id (UUID v7), createdAt, total, and a OneToMany relation to OrderItem. Use PHP 8.4 property hooks."

**Form**: "Create a Symfony form for UserRegistration with email, password, and passwordConfirmation. Add validation and use the LAST stack for the form component."

---

## Future of Symfony AI

Symfony may introduce official AI tooling. For now, use general-purpose AI with Symfony-specific context. Stay updated with symfony.com/blog for announcements.
