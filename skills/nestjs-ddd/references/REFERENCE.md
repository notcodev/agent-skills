# NestJS DDD Technical Reference

Detailed implementation patterns, code examples, and guidance for applying Domain-Driven Design in NestJS. This document supplements the main SKILL.md instructions.

---

## Table of Contents

1. [Entities](#entities)
2. [Value Objects](#value-objects)
3. [Aggregates](#aggregates)
4. [Repositories](#repositories)
5. [Use Cases](#use-cases)
6. [Domain Events](#domain-events)
7. [Business Rules & Validation](#business-rules--validation)
8. [Module Wiring & Dependency Injection](#module-wiring--dependency-injection)
9. [Bounded Context Communication](#bounded-context-communication)
10. [Common Pitfalls](#common-pitfalls)

---

## Entities

Entities are objects defined by their identity, not their attributes. Two `User` instances with different `id`s are always different, even if all other fields match.

### Basic Entity

```ts
// src/user/entities/user.entity.ts
import { Email } from '../value-objects/email.vo';

export class User {
  constructor(
    public readonly id: string,
    private name: string,
    private email: Email,
  ) {}

  rename(newName: string): void {
    if (!newName || newName.trim().length === 0) {
      throw new Error('Name cannot be empty');
    }
    this.name = newName.trim();
  }

  changeEmail(newEmail: Email): void {
    this.email = newEmail;
  }

  getName(): string {
    return this.name;
  }

  getEmail(): Email {
    return this.email;
  }
}
```

### Key Points

- The `id` is `readonly` — identity never changes after creation.
- State mutations happen through **named methods** (`rename`, `changeEmail`) that enforce rules — never through direct property assignment from outside.
- The entity uses the `Email` **value object** instead of a raw string, pushing validation into the VO.
- No `@Entity()`, `@Column()`, or any ORM decorator. This class is pure domain.

### Entity with Invariant Enforcement

```ts
// src/order/entities/order.entity.ts
export class Order {
  private items: OrderItem[] = [];
  private status: OrderStatus = OrderStatus.DRAFT;

  constructor(
    public readonly id: string,
    private readonly customerId: string,
  ) {}

  addItem(productId: string, quantity: number, unitPrice: number): void {
    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Cannot add items to a non-draft order');
    }
    if (quantity <= 0) {
      throw new Error('Quantity must be positive');
    }
    this.items.push(new OrderItem(productId, quantity, unitPrice));
  }

  place(customerBalance: number): void {
    if (this.items.length === 0) {
      throw new Error('Cannot place an empty order');
    }
    if (customerBalance < this.getTotal()) {
      throw new Error('Insufficient balance to place the order');
    }
    this.status = OrderStatus.PLACED;
  }

  getTotal(): number {
    return this.items.reduce((sum, item) => sum + item.getSubtotal(), 0);
  }

  getStatus(): OrderStatus {
    return this.status;
  }

  getCustomerId(): string {
    return this.customerId;
  }

  getItems(): ReadonlyArray<OrderItem> {
    return [...this.items];
  }
}

enum OrderStatus {
  DRAFT = 'DRAFT',
  PLACED = 'PLACED',
  SHIPPED = 'SHIPPED',
  CANCELLED = 'CANCELLED',
}

class OrderItem {
  constructor(
    public readonly productId: string,
    public readonly quantity: number,
    public readonly unitPrice: number,
  ) {}

  getSubtotal(): number {
    return this.quantity * this.unitPrice;
  }
}
```

---

## Value Objects

Value objects model domain concepts that are defined by their attributes, not by identity. They are immutable and self-validating.

### Basic Value Object

```ts
// src/user/value-objects/email.vo.ts
export class Email {
  private readonly value: string;

  constructor(value: string) {
    if (!value || !/^[^@]+@[^@]+\.[^@]+$/.test(value)) {
      throw new Error('Invalid email format');
    }
    this.value = value.toLowerCase();
  }

  getValue(): string {
    return this.value;
  }

  equals(other: Email): boolean {
    return this.value === other.value;
  }

  toString(): string {
    return this.value;
  }
}
```

### Compound Value Object

```ts
// src/payment/value-objects/money.vo.ts
export class Money {
  constructor(
    private readonly amount: number,
    private readonly currency: string,
  ) {
    if (amount < 0) {
      throw new Error('Amount cannot be negative');
    }
    if (!currency || currency.length !== 3) {
      throw new Error('Currency must be a 3-letter ISO code');
    }
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot add different currencies');
    }
    return new Money(this.amount + other.amount, this.currency);
  }

  subtract(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot subtract different currencies');
    }
    return new Money(this.amount - other.amount, this.currency);
  }

  getAmount(): number {
    return this.amount;
  }

  getCurrency(): string {
    return this.currency;
  }

  equals(other: Money): boolean {
    return this.amount === other.amount && this.currency === other.currency;
  }
}
```

### Key Points

- Constructor validates **all rules** and throws immediately on violation.
- All properties are `private readonly` — no mutations after construction.
- Operations return **new instances** (e.g., `add()` returns a new `Money`, it does not mutate).
- `equals()` compares by value, not by reference.
- Good candidates for value objects: email, phone, address, money, date range, coordinates, percentage, color, URL.

---

## Aggregates

An aggregate is a cluster of entities and value objects with a single root entity that serves as the external access point.

### Aggregate Root with Domain Events

```ts
// src/order/entities/order.entity.ts
import { OrderPlacedEvent } from '../events/order-placed.event';

export abstract class AggregateRoot {
  private domainEvents: any[] = [];

  protected addDomainEvent(event: any): void {
    this.domainEvents.push(event);
  }

  pullDomainEvents(): any[] {
    const events = [...this.domainEvents];
    this.domainEvents = [];
    return events;
  }
}

export class Order extends AggregateRoot {
  private items: OrderItem[] = [];
  private status: OrderStatus = OrderStatus.DRAFT;

  constructor(
    public readonly id: string,
    private readonly customerId: string,
  ) {
    super();
  }

  place(customerBalance: number): void {
    if (this.items.length === 0) {
      throw new Error('Cannot place an empty order');
    }
    if (customerBalance < this.getTotal()) {
      throw new Error('Insufficient balance');
    }
    this.status = OrderStatus.PLACED;
    this.addDomainEvent(
      new OrderPlacedEvent(this.id, this.customerId, this.getTotal()),
    );
  }

  // ... other methods
}
```

### Key Points

- Create a base `AggregateRoot` class that all aggregate roots extend.
- Domain events are collected during the operation and pulled out after persistence succeeds.
- External code accesses child entities **only through the aggregate root** — never directly.
- Keep aggregates small. If an entity doesn't need to be immediately consistent with the root, it belongs in a different aggregate communicating via events.

---

## Repositories

Repositories abstract persistence. The domain defines what it needs (interface); infrastructure provides how (implementation).

### Repository Interface (Port)

```ts
// src/user/repositories/user.repository.ts
import { User } from '../entities/user.entity';

export interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<void>;
  delete(id: string): Promise<void>;
}

// Token for dependency injection
export const USER_REPOSITORY = Symbol('UserRepository');
```

### Repository Implementation (Adapter) — Prisma

```ts
// src/user/repositories/user-prisma.repository.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../../shared/prisma/prisma.service';
import { User } from '../entities/user.entity';
import { Email } from '../value-objects/email.vo';
import { UserRepository } from './user.repository';

@Injectable()
export class PrismaUserRepository implements UserRepository {
  constructor(private readonly prisma: PrismaService) {}

  async findById(id: string): Promise<User | null> {
    const record = await this.prisma.user.findUnique({ where: { id } });
    if (!record) return null;
    return this.toDomain(record);
  }

  async findByEmail(email: string): Promise<User | null> {
    const record = await this.prisma.user.findUnique({ where: { email } });
    if (!record) return null;
    return this.toDomain(record);
  }

  async save(user: User): Promise<void> {
    await this.prisma.user.upsert({
      where: { id: user.id },
      update: {
        name: user.getName(),
        email: user.getEmail().getValue(),
      },
      create: {
        id: user.id,
        name: user.getName(),
        email: user.getEmail().getValue(),
      },
    });
  }

  async delete(id: string): Promise<void> {
    await this.prisma.user.delete({ where: { id } });
  }

  private toDomain(record: { id: string; name: string; email: string }): User {
    return new User(record.id, record.name, new Email(record.email));
  }
}
```

### Repository Implementation (Adapter) — TypeORM

```ts
// src/user/repositories/user-typeorm.repository.ts
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { UserOrmEntity } from '../infra/user.orm-entity';
import { User } from '../entities/user.entity';
import { Email } from '../value-objects/email.vo';
import { UserRepository } from './user.repository';

@Injectable()
export class TypeOrmUserRepository implements UserRepository {
  constructor(
    @InjectRepository(UserOrmEntity)
    private readonly ormRepo: Repository<UserOrmEntity>,
  ) {}

  async findById(id: string): Promise<User | null> {
    const record = await this.ormRepo.findOne({ where: { id } });
    if (!record) return null;
    return new User(record.id, record.name, new Email(record.email));
  }

  // ... other methods follow same pattern
}
```

### Key Points

- Use a `Symbol` token (e.g., `USER_REPOSITORY`) for DI binding — this avoids string-based tokens.
- The `toDomain()` mapper reconstructs full domain objects, including value objects. Never leak raw DB records.
- One repository per aggregate root. The repository handles persistence of the entire aggregate (root + children).
- If using TypeORM, create a separate **ORM entity** (`user.orm-entity.ts`) with decorators — this is the persistence model, separate from the domain entity.

---

## Use Cases

Use cases are single-responsibility services that orchestrate a business operation.

### Command Use Case (Write)

```ts
// src/user/use-cases/register-user.service.ts
import { Injectable, Inject, ConflictException } from '@nestjs/common';
import { User } from '../entities/user.entity';
import { Email } from '../value-objects/email.vo';
import { UserRepository, USER_REPOSITORY } from '../repositories/user.repository';
import { CreateUserDto } from '../dto/create-user.dto';
import { randomUUID } from 'crypto';

@Injectable()
export class RegisterUserService {
  constructor(
    @Inject(USER_REPOSITORY)
    private readonly userRepository: UserRepository,
  ) {}

  async execute(dto: CreateUserDto): Promise<User> {
    const email = new Email(dto.email);

    const existing = await this.userRepository.findByEmail(email.getValue());
    if (existing) {
      throw new ConflictException('Email already registered');
    }

    const user = new User(randomUUID(), dto.name, email);
    await this.userRepository.save(user);
    return user;
  }
}
```

### Command Use Case with Domain Events

```ts
// src/order/use-cases/place-order.service.ts
import { Injectable, Inject } from '@nestjs/common';
import { EventBus } from '@nestjs/cqrs';
import { Order } from '../entities/order.entity';
import { OrderRepository, ORDER_REPOSITORY } from '../repositories/order.repository';

@Injectable()
export class PlaceOrderService {
  constructor(
    @Inject(ORDER_REPOSITORY)
    private readonly orderRepository: OrderRepository,
    private readonly eventBus: EventBus,
  ) {}

  async execute(orderId: string, customerBalance: number): Promise<void> {
    const order = await this.orderRepository.findById(orderId);
    if (!order) {
      throw new Error('Order not found');
    }

    order.place(customerBalance);
    await this.orderRepository.save(order);

    // Publish domain events AFTER successful persistence
    const events = order.pullDomainEvents();
    for (const event of events) {
      this.eventBus.publish(event);
    }
  }
}
```

### Query Use Case (Read)

```ts
// src/user/use-cases/get-user-profile.service.ts
import { Injectable, Inject, NotFoundException } from '@nestjs/common';
import { UserRepository, USER_REPOSITORY } from '../repositories/user.repository';

@Injectable()
export class GetUserProfileService {
  constructor(
    @Inject(USER_REPOSITORY)
    private readonly userRepository: UserRepository,
  ) {}

  async execute(userId: string) {
    const user = await this.userRepository.findById(userId);
    if (!user) {
      throw new NotFoundException('User not found');
    }
    return {
      id: user.id,
      name: user.getName(),
      email: user.getEmail().getValue(),
    };
  }
}
```

### Key Points

- Name by **business intent**: `RegisterUserService`, not `UserService.register()`.
- Inject the **repository interface** via token, not the concrete class.
- Domain events are published **after** `save()` succeeds — never before.
- Query use cases can return plain objects (read models) — they don't need to return full domain entities.
- Each use case has exactly one public `execute()` method.

---

## Domain Events

### Event Definition

```ts
// src/order/events/order-placed.event.ts
export class OrderPlacedEvent {
  public readonly occurredAt: Date;

  constructor(
    public readonly orderId: string,
    public readonly customerId: string,
    public readonly totalAmount: number,
  ) {
    this.occurredAt = new Date();
  }
}
```

### Event Handler

```ts
// src/notification/event-handlers/send-order-confirmation.handler.ts
import { Injectable } from '@nestjs/common';
import { OnEvent } from '@nestjs/event-emitter';
import { OrderPlacedEvent } from '../../order/events/order-placed.event';

@Injectable()
export class SendOrderConfirmationHandler {
  constructor(private readonly emailService: EmailService) {}

  @OnEvent('OrderPlacedEvent', { async: true })
  async handle(event: OrderPlacedEvent): Promise<void> {
    await this.emailService.sendOrderConfirmation(
      event.customerId,
      event.orderId,
      event.totalAmount,
    );
  }
}
```

### Custom In-Memory Event Bus (Alternative to @nestjs/cqrs)

```ts
// src/shared/events/event-bus.ts
import { Injectable } from '@nestjs/common';

type EventHandler = (event: any) => void | Promise<void>;

@Injectable()
export class DomainEventBus {
  private handlers = new Map<string, EventHandler[]>();

  subscribe(eventName: string, handler: EventHandler): void {
    const existing = this.handlers.get(eventName) || [];
    existing.push(handler);
    this.handlers.set(eventName, existing);
  }

  async publish(event: any): Promise<void> {
    const eventName = event.constructor.name;
    const handlers = this.handlers.get(eventName) || [];
    await Promise.all(handlers.map((handler) => handler(event)));
  }
}
```

### Key Points

- Events carry **immutable data** — only `readonly` properties and constructor assignment.
- Include `occurredAt` timestamp for traceability.
- Use `@nestjs/event-emitter` with `@OnEvent()` for simple cases, or `@nestjs/cqrs` `EventBus` for CQRS setups.
- Mark handlers as `{ async: true }` when they perform I/O (email, HTTP, database).
- Event handlers can live in a **different bounded context** — this is how contexts communicate without direct imports.

---

## Business Rules & Validation

### Input Validation (Application Layer — DTOs)

```ts
// src/user/dto/create-user.dto.ts
import { IsEmail, IsNotEmpty, IsString, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsNotEmpty()
  @IsString()
  @MinLength(2)
  name: string;

  @IsNotEmpty()
  @IsEmail()
  email: string;
}
```

```ts
// src/order/dto/create-order.dto.ts
import { IsNotEmpty, IsNumber, IsString, Min, ValidateNested, ArrayMinSize } from 'class-validator';
import { Type } from 'class-transformer';

class OrderItemDto {
  @IsString()
  @IsNotEmpty()
  productId: string;

  @IsNumber()
  @Min(1)
  quantity: number;
}

export class CreateOrderDto {
  @IsString()
  @IsNotEmpty()
  customerId: string;

  @ValidateNested({ each: true })
  @Type(() => OrderItemDto)
  @ArrayMinSize(1)
  items: OrderItemDto[];
}
```

### Custom Validation Decorator

```ts
// src/shared/validators/is-positive-number.decorator.ts
import {
  registerDecorator,
  ValidationOptions,
  ValidationArguments,
} from 'class-validator';

export function IsPositiveNumber(validationOptions?: ValidationOptions) {
  return (object: Object, propertyName: string) => {
    registerDecorator({
      name: 'IsPositiveNumber',
      target: object.constructor,
      propertyName,
      options: validationOptions,
      validator: {
        validate(value: any, _args: ValidationArguments) {
          return typeof value === 'number' && value > 0;
        },
        defaultMessage(_args: ValidationArguments) {
          return `${propertyName} must be a positive number`;
        },
      },
    });
  };
}
```

### Domain Exception Filter

```ts
// src/shared/filters/domain-exception.filter.ts
import { Catch, ExceptionFilter, ArgumentsHost, HttpStatus } from '@nestjs/common';
import { Response } from 'express';

export class DomainException extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'DomainException';
  }
}

@Catch(DomainException)
export class DomainExceptionFilter implements ExceptionFilter {
  catch(exception: DomainException, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse<Response>();
    response.status(HttpStatus.UNPROCESSABLE_ENTITY).json({
      statusCode: HttpStatus.UNPROCESSABLE_ENTITY,
      error: 'Domain Rule Violation',
      message: exception.message,
    });
  }
}
```

### Key Points

- **DTOs validate input shape** at the boundary: required fields, types, formats.
- **Entities validate business rules** inside the domain: "can this order be placed?", "is the balance sufficient?".
- Enable the global `ValidationPipe` in `main.ts`: `app.useGlobalPipes(new ValidationPipe({ transform: true, whitelist: true }))`.
- Register exception filters globally or per-controller to convert domain errors into structured HTTP responses.
- Domain exceptions should extend a base `DomainException` class for consistent filtering.

---

## Module Wiring & Dependency Injection

### Binding Repository Interface to Implementation

```ts
// src/user/user.module.ts
import { Module } from '@nestjs/common';
import { UserController } from './user.controller';
import { RegisterUserService } from './use-cases/register-user.service';
import { GetUserProfileService } from './use-cases/get-user-profile.service';
import { USER_REPOSITORY } from './repositories/user.repository';
import { PrismaUserRepository } from './repositories/user-prisma.repository';
import { PrismaModule } from '../shared/prisma/prisma.module';

@Module({
  imports: [PrismaModule],
  controllers: [UserController],
  providers: [
    RegisterUserService,
    GetUserProfileService,
    {
      provide: USER_REPOSITORY,
      useClass: PrismaUserRepository,
    },
  ],
})
export class UserModule {}
```

### Thin Controller

```ts
// src/user/user.controller.ts
import { Controller, Post, Get, Param, Body } from '@nestjs/common';
import { RegisterUserService } from './use-cases/register-user.service';
import { GetUserProfileService } from './use-cases/get-user-profile.service';
import { CreateUserDto } from './dto/create-user.dto';

@Controller('users')
export class UserController {
  constructor(
    private readonly registerUser: RegisterUserService,
    private readonly getUserProfile: GetUserProfileService,
  ) {}

  @Post()
  async register(@Body() dto: CreateUserDto) {
    const user = await this.registerUser.execute(dto);
    return { id: user.id, name: user.getName(), email: user.getEmail().getValue() };
  }

  @Get(':id')
  async getProfile(@Param('id') id: string) {
    return this.getUserProfile.execute(id);
  }
}
```

### Key Points

- Use `Symbol` tokens for repository injection, not string tokens.
- Controllers depend on **use case classes**, never on repositories directly.
- Map domain objects to response shapes in the controller — don't expose internal domain structure to API consumers.
- Each module declares its own providers. Cross-module dependencies use `exports` and `imports`.

---

## Bounded Context Communication

### Via Domain Events (Preferred)

Context A publishes an event after a domain operation. Context B subscribes and reacts.

```
[Order Context] --OrderPlacedEvent--> [Notification Context]
                                       └─ sends confirmation email

[User Context]  --UserRegisteredEvent--> [Analytics Context]
                                          └─ tracks signup metrics
```

- Contexts remain decoupled — neither imports the other's entities or services.
- Events flow through a shared event bus (`@nestjs/event-emitter` or `@nestjs/cqrs`).

### Via Exported Service Interface

When synchronous data access is needed, the source context exports a narrowly-scoped service:

```ts
// src/user/user.module.ts — exports a query service for other contexts
@Module({
  // ...
  providers: [GetUserProfileService, /* ... */],
  exports: [GetUserProfileService],
})
export class UserModule {}

// src/order/order.module.ts — imports UserModule for profile lookup
@Module({
  imports: [UserModule],
  // ...
})
export class OrderModule {}
```

**Only export the minimal interface needed.** Never export repository implementations, entities, or value objects.

---

## Common Pitfalls

| Pitfall | Why It's Wrong | What to Do Instead |
|---|---|---|
| ORM decorators on domain entities | Couples domain to infrastructure | Create separate ORM entities in `infra/` for persistence mapping |
| Business logic in controllers | Controllers become untestable, hard to reuse | Move logic to use cases; controllers only parse/delegate/respond |
| Business logic in services | God services grow uncontrollably | Split into focused use cases, one per business operation |
| Sharing entities across contexts | Creates tight coupling, naming collisions | Each context owns its models; communicate via events/DTOs |
| Domain logic in `shared/` | Shared becomes a dumping ground | Keep `shared/` for infrastructure only (logger, config, guards) |
| Returning raw DB records from repos | Leaks persistence details into domain | Reconstruct full domain objects with value objects in repository |
| Publishing events before persistence | Events fire for operations that might fail | Collect events during operation, publish after `save()` succeeds |
| Mutable value objects | Breaks equality guarantees, causes subtle bugs | All VO properties `readonly`, operations return new instances |
| Anemic entities (data-only, no behavior) | Domain logic scattered across services | Put state-transition methods on the entity itself |
| Forcing DDD on simple CRUD modules | Unnecessary complexity | Only apply DDD where domain complexity warrants it |
