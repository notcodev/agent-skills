---
name: nestjs-ddd
description: >
  Apply Domain-Driven Design (DDD) patterns in NestJS/TypeScript applications.
  TRIGGER when: user asks to scaffold, build, or refactor a NestJS app with DDD;
  code contains bounded contexts, aggregates, domain entities, value objects, or
  repository patterns; user mentions "domain-driven", "DDD", "bounded context",
  "aggregate root", "domain event", "use case" in the context of NestJS or Node.js.
  DO NOT TRIGGER when: user is building a simple CRUD with no domain complexity;
  project uses a different framework (Express alone, Fastify without NestJS);
  user explicitly opts out of DDD patterns.
license: Apache-2.0
metadata:
  author: notcodev
  version: "1.0"
  source: "Code the Core: DDD with Node.js & NestJS series by codanyks"
---

# NestJS Domain-Driven Design

Apply DDD tactical patterns to NestJS applications: bounded contexts, entities, value objects, aggregates, repositories, use cases, domain events, and validation — while keeping the domain layer pure and framework-independent.

## Quick Reference

| Concept | Location | Naming | Key Rule |
|---|---|---|---|
| Bounded Context | `src/<context>/` | Feature module name | Owns its models, language, rules |
| Entity | `entities/<name>.entity.ts` | PascalCase class | Has identity (`id`), encapsulates behavior |
| Value Object | `value-objects/<name>.vo.ts` | PascalCase class | Immutable, self-validating, no identity |
| Aggregate | `entities/<name>.entity.ts` | Root entity class | Consistency boundary, collects domain events |
| Repository | `repositories/<name>.repository.ts` | Interface + Impl | Interface = port, Impl = adapter |
| Use Case | `use-cases/<action>-<name>.service.ts` | Verb-Noun | Single responsibility, injectable |
| Domain Event | `events/<name>.event.ts` | Past-tense PascalCase | Immutable, carries minimal data |
| DTO | `dto/<name>.dto.ts` | PascalCase + Dto suffix | Input validation only (`class-validator`) |

## Decision Framework

Before applying DDD patterns, evaluate what the situation calls for:

```
Is the module mostly CRUD with little business logic?
  YES → Use standard NestJS service + controller. Skip DDD ceremony.
  NO  ↓

Does the module have business rules, invariants, or complex state transitions?
  YES → Apply full DDD: entities, value objects, use cases, repositories.
  NO  ↓

Is it a coordination layer between other contexts?
  YES → Use application services with event-based communication.
```

**Default to the simplest approach that protects domain invariants.** DDD is not all-or-nothing — apply tactical patterns where complexity warrants it.

## Project Structure

Organize by **bounded context** (business capability), not by technical layer.

```
src/
  ├── <context>/                         # One NestJS module = one bounded context
  │   ├── <context>.module.ts            # Module definition with DI bindings
  │   ├── <context>.controller.ts        # Thin HTTP adapter
  │   ├── entities/
  │   │   └── <name>.entity.ts           # Pure domain entity (NO ORM decorators)
  │   ├── value-objects/
  │   │   └── <name>.vo.ts              # Immutable, self-validating
  │   ├── repositories/
  │   │   ├── <name>.repository.ts       # Interface (port)
  │   │   └── <name>-<orm>.repository.ts # Implementation (adapter)
  │   ├── use-cases/
  │   │   └── <action>-<name>.service.ts # Single-responsibility orchestrator
  │   ├── events/
  │   │   └── <name>.event.ts            # Domain events
  │   ├── dto/
  │   │   └── <action>-<name>.dto.ts     # Input validation with class-validator
  │   └── domain-services/
  │       └── <name>.domain-service.ts   # Cross-entity domain logic (rare)
  └── shared/                            # ONLY cross-cutting infrastructure
      ├── logger/
      ├── config/
      └── guards/
```

**CRITICAL: Do NOT create a separate top-level `domain/` folder.** Each feature module already encapsulates its domain. This keeps related code co-located and avoids artificial separation.

## Rules

### 1. Bounded Contexts

- **Each NestJS module is a bounded context** that owns its domain models, application logic, and API surface.
- Contexts MUST NOT import each other's entities, value objects, or internal services.
- The same business term (e.g. "User", "Transaction") in different contexts gets its own separate model in each context. Do NOT reuse entity classes across boundaries.
- `shared/` is ONLY for cross-cutting infrastructure (logger, config, guards, common decorators). NEVER place domain logic in `shared/`.
- Inter-context communication uses one of:
  - **Domain Events** (preferred for async decoupling)
  - **REST/GraphQL endpoints** (for synchronous cross-context queries)
  - **Abstract interfaces with DI** (for in-process integration)

### 2. Entities

- An entity has a **unique identity** (`id`) that persists across state changes — two entities with the same data but different IDs are different objects.
- **Behavior lives on the entity**, not in services. Methods like `order.place()`, `user.rename()` encapsulate state transitions.
- Entities are **pure domain objects**: zero ORM decorators, zero framework imports, zero infrastructure dependencies.
- Entity constructors and methods **enforce invariants** — throw immediately on invalid state rather than allowing corruption.
- Keep entities focused: if an entity grows beyond ~200 lines, it likely contains logic that belongs in a value object or domain service.

### 3. Value Objects

- Value objects are **immutable** — all properties are `readonly`, no setters.
- They **self-validate in the constructor** and throw on invalid input (fail fast).
- Equality is based on **structural value**, not identity — two `Email("a@b.com")` instances are equal.
- Use value objects to **replace primitive types** that carry domain meaning: `Email` instead of `string`, `Money` instead of `number`, `Address` instead of a plain object.
- Value objects encapsulate domain rules about their data — formatting, parsing, comparison logic all lives inside the VO.

### 4. Aggregates

- An aggregate is a **consistency boundary** — a cluster of entities and value objects treated as a single unit for data changes.
- All modifications go through the **aggregate root** (the top-level entity). External code never reaches into child entities directly.
- Aggregates collect domain events internally via an array and expose them through `pullDomainEvents()`.
- Keep aggregates **small** — only include what must be immediately consistent. Use eventual consistency (via events) for everything else.

### 5. Repositories

- Define repository as an **interface (port)** in the domain — this is a contract, not an implementation.
- The implementation **(adapter)** uses your ORM (Prisma, TypeORM, etc.) and handles mapping between domain entities and persistence models.
- Repositories **reconstruct full domain objects** from persistence — including nested value objects. They do not return raw DB records.
- Bind interface to implementation via **NestJS dependency injection** using custom provider tokens.
- One repository per aggregate root. Child entities are persisted through their aggregate's repository.

### 6. Use Cases & Application Services

- Each use case is a **single-responsibility injectable class** named by business intent: `RegisterUserService`, `PlaceOrderService`, `CancelSubscriptionService`.
- Use cases **depend on repository interfaces**, never on ORM or database directly.
- Use cases **coordinate domain objects** — they call entity methods and repository operations. They do NOT contain business logic themselves.
- Accept **input DTOs**, return **meaningful results** (domain objects or result types). Never return raw DB records.
- Use cases are **testable without NestJS** — no framework coupling, no HTTP concerns.
- Align with **CQRS** when appropriate: commands (write use cases) and queries (read handlers) are separate classes.
- Traditional `XxxService` files either become thin delegates to use cases or are replaced entirely.

### 7. Domain Events

- Events represent **something that happened** in the domain — always named in past tense: `OrderPlacedEvent`, `UserRegisteredEvent`.
- Events are **immutable** and carry only the data needed by handlers — not entire entity snapshots.
- Aggregates **collect events** during operations and expose them via `pullDomainEvents()`. Events are published **after** the operation succeeds.
- Event handlers are **separate injectable classes** that react to events without coupling to the publisher.
- Use **`@nestjs/cqrs` EventBus** or a custom in-memory event bus for publishing and subscribing.
- Prefer **asynchronous handling** for side effects (email, notifications, analytics). Only use synchronous handling when immediate consistency is required.

### 8. Business Rules & Validation

- **Domain invariants** (business rules) live inside entities and aggregates — they throw on invalid state transitions.
- **Input validation** (format, presence, type checks) lives in DTOs using `class-validator` decorators — this is the application layer's job.
- These are **separate concerns**: DTOs validate shape of external input; entities enforce business constraints on domain operations.
- Create **custom validation decorators** for domain-specific rules that apply at the input boundary.
- Use NestJS **exception filters** to catch and format validation/domain errors into structured HTTP responses.
- Validation at the boundary is the **first line of defense**; domain invariants are the **last line**. Both are required.

### 9. Controllers & API Layer

- Controllers are **thin HTTP adapters**: parse request, delegate to use case, format response. No business logic.
- Controllers depend on **use cases**, not on repositories or entities directly.
- Map between HTTP DTOs and domain objects at the **controller boundary** — the domain never sees HTTP concerns.

### 10. General Principles

- The domain layer has **ZERO dependencies** on frameworks, ORMs, or infrastructure. It is pure TypeScript.
- **Favor explicit, intention-revealing names**: `PlaceOrderService` over `OrderService`, `Email` VO over raw `string`.
- When two contexts need the same data, **communicate via events or DTOs** — never share entity classes.
- **Don't over-engineer**: if a module is simple CRUD, don't force DDD patterns onto it. Apply tactical DDD where domain complexity justifies it.

For detailed code examples, patterns, and implementation guidance, see [references/REFERENCE.md](references/REFERENCE.md).
