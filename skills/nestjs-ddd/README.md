# nestjs-ddd

An [Agent Skill](https://agentskills.io/) that teaches AI coding agents how to apply Domain-Driven Design patterns in NestJS applications.

## What It Does

When activated, this skill instructs the agent to follow DDD tactical patterns when building or refactoring NestJS code:

- **Bounded Contexts** — organize modules by business capability, enforce isolation
- **Entities** — identity-bearing domain objects with encapsulated behavior
- **Value Objects** — immutable, self-validating types replacing primitives
- **Aggregates** — consistency boundaries with domain event collection
- **Repositories** — interface/implementation split decoupling domain from persistence
- **Use Cases** — single-responsibility services named by business intent
- **Domain Events** — loosely coupled inter-context communication
- **Business Rules & Validation** — domain invariants in entities, input validation in DTOs

## Installation

```bash
# Install this skill
npx skills add notcodev/agent-skills --skill nestjs-ddd

# Install for a specific agent
npx skills add notcodev/agent-skills --skill nestjs-ddd -a claude-code

# Preview available skills first
npx skills add notcodev/agent-skills --list
```

## When It Activates

The skill triggers when:
- You ask to scaffold, build, or refactor a NestJS app with DDD
- Your code contains bounded contexts, aggregates, domain entities, value objects, or repository patterns
- You mention "domain-driven", "DDD", "bounded context", "aggregate root", "domain event", or "use case" in a NestJS context

The skill does **not** trigger for:
- Simple CRUD applications with no domain complexity
- Projects using other frameworks (Express alone, Fastify without NestJS)
- When you explicitly opt out of DDD patterns

## File Structure

```
skills/nestjs-ddd/
  ├── SKILL.md                    # Main instructions, rules, and quick reference
  ├── README.md                   # This file
  └── references/
      └── REFERENCE.md            # Detailed code examples and implementation patterns
```

## Covered Patterns

| Pattern | Description |
|---|---|
| Bounded Contexts | NestJS modules as domain boundaries with independent models |
| Entities | Pure domain objects with identity and encapsulated behavior |
| Value Objects | Immutable types with self-validation (Email, Money, Address) |
| Aggregates | Consistency boundaries with event collection via `pullDomainEvents()` |
| Repository (Port/Adapter) | Interface in domain, ORM implementation in infrastructure |
| Use Cases | Single-responsibility services: `RegisterUserService`, `PlaceOrderService` |
| Domain Events | Past-tense events published after persistence succeeds |
| CQRS Alignment | Separate command (write) and query (read) use cases |
| DTO Validation | `class-validator` decorators for input shape validation |
| Domain Exception Filters | Structured HTTP error responses for domain rule violations |
| Module Wiring | Symbol-based DI tokens binding repository interfaces to implementations |

## Source Material

Based on the **"Code the Core: DDD with Node.js & NestJS"** article series by [codanyks](https://codanyks.hashnode.dev/series/code-the-core-ddd-nodejs-nestjs):

1. Intro to Domain-Driven Design with Node.js & NestJS
2. Structuring Your Project with Bounded Contexts in NestJS
3. Entities, Value Objects, and Repositories in NestJS DDD
4. Use Cases & Application Services in NestJS DDD
5. Handling Business Rules and Validation in NestJS with DDD
6. Integrating Domain Events in NestJS with DDD Principles
7. Mastering DDD with NestJS — A Final Reflection

## License

Apache-2.0
