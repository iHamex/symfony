# Symfony 8 Book

This is an **advanced, production-focused Symfony 8 handbook** for developers who want to move from "can build features" to "can design and lead systems".

The content is still live-code and runnable, but the orientation is architectural: trade-offs, scale, failure modes, security posture, and operational excellence.

## Who This Is For

- Developers already shipping Symfony applications
- Team leads and architects defining standards across multiple services/apps
- Engineers preparing for high-traffic, security-sensitive, or enterprise deployments

!!! symfony8 "Baseline for this book"
    Symfony 8 + PHP 8.4+ only. Attribute-first development, PHP config-first conventions, and LAST stack frontend defaults are treated as the modern baseline.

## What You Will Build Mastery In

| Domain | Outcome |
|---|---|
| **Architecture** | Design request lifecycles, DI boundaries, extension points, and clean module contracts |
| **API Engineering** | Build type-safe APIs, versioning strategy, streaming responses, error contracts |
| **Security** | Implement modern auth flows (OIDC/JWT/2FA), robust authorization, and hardening practices |
| **Data Layer** | Model and operate CRUD across SQL, Oracle, MongoDB, and Redis use cases |
| **Frontend (LAST)** | Build reactive server-driven UX with Live Components, Turbo, and Stimulus |
| **Operations** | Deploy safely, observe systems, implement resilience patterns, and handle incidents |

## Recommended Learning Tracks

Choose one track and follow it end-to-end:

1. **Architect Track**
   - [Architecture](architecture/requests-responses.md)
   - [The API Era](advanced/api-era.md)
   - [Production: Observability](production/observability.md)
   - [Production: Resilience](production/resilience.md)

2. **Security Track**
   - [Security Introduction](security/introduction.md)
   - [Authentication & Firewalls](security/authentication-firewalls.md)
   - [JWT Authentication](security/jwt-authentication.md)
   - [Two-Factor Authentication](security/two-factor-authentication.md)
   - [Authorization & Voters](security/authorization-voters.md)

3. **Data & Workflow Track**
   - [Databases & Doctrine](basics/databases-doctrine.md)
   - [MySQL CRUD](basics/mysql-crud.md)
   - [Oracle CRUD](basics/oracle-crud.md)
   - [NoSQL CRUD (MongoDB)](basics/nosql-crud.md)
   - [Redis CRUD](basics/redis-crud.md)
   - [Multi-Step Forms](basics/multi-step-forms.md)

4. **Performance & Scale Track**
   - [HTTP Client](utilities/http-client.md)
   - [Messaging & Queues](advanced/messaging-queues.md)
   - [Performance](production/performance.md)
   - [Deployment](production/deployment.md)
   - [HTTP Cache](production/http-cache.md)

## Core Symfony 8 Direction

| Area | Direction |
|---|---|
| **Language** | PHP 8.4 features used in real examples (property hooks, asymmetric visibility, typed constants) |
| **Configuration** | Pure PHP config and attributes first; YAML/XML shown only for migration context |
| **Controllers** | DTO mapping attributes (`MapRequestPayload`, `MapQueryString`, etc.) for explicit input contracts |
| **API** | Type safety and streaming patterns via [TypeInfo](advanced/typeinfo.md) and [JsonStreamer](advanced/json-streamer.md) |
| **Security** | Stateless-first API posture with modern authenticators and explainable authorization |
| **Frontend** | LAST stack: Live Components, AssetMapper, Stimulus, Turbo |

## How to Run the Examples

```bash
composer create-project symfony/skeleton:"8.*" my_project
cd my_project
composer install
symfony serve
```

Then open `http://localhost:8000`.

## Standards Used In This Book

- Complete runnable files, no pseudo-code placeholders
- Explicit code contracts and production caveats
- "Concept -> Context -> Code -> Analysis" flow in each chapter
- Attribute-first examples with practical CLI verification steps

## Migration Lens (6/7 -> 8)

| Area | Upgrade Focus |
|---|---|
| **PHP** | Move to 8.4+, remove deprecated patterns, enforce strict typing |
| **Configuration** | Consolidate to PHP config and remove mixed-style drift |
| **Frontend** | Migrate from Encore-heavy setups toward LAST stack where possible |
| **Security** | Adopt stateless CSRF/API patterns and modern auth architecture |
| **APIs** | Move toward typed DTO contracts and streaming where payloads are large |

## Prerequisites

- PHP 8.4+
- Composer
- Comfortable with OOP, HTTP fundamentals, and CLI workflows

## Start Here

- New to this codebase: [Setup & Installation](getting-started/setup-installation.md)
- Already shipping Symfony: jump directly to [The API Era](advanced/api-era.md) or [Architecture](architecture/requests-responses.md)
