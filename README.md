# SOLID principles for system development

A while ago, an intern at a company I was working for asked me to help track down a bug in an API.

I opened the codebase and found a single `app.py` file with more than 3,500 lines. Routes, business logic, database access, validation and supporting functions were all mixed together. This was a production API.

The bug itself was simple. Finding it was not. I kept scrolling between sections of the file, checking related code, switching back to Postman, then returning to the file because I had lost the surrounding context.

After we fixed it, I asked why the whole application had been written in one file. The answer was simple: it had been easier that way.

That makes sense for a small script or a university assignment. I have old projects that look exactly like that. If something is short-lived, self-contained and unlikely to grow, adding layers of structure can be unnecessary.

A production API is different. Once more endpoints are added, more people work on it, and requirements start changing, the convenience of keeping everything together disappears quickly.

I showed the intern another project where routes, application logic and data access were separated. The difference was less about making the code look clean and more about making changes easier to understand.

The codebase had also been largely generated with AI. That was not unusual. AI coding tools are good at producing working code quickly, but working code and maintainable code are different goals. Structure still has to be considered deliberately.

That experience made me spend more time understanding SOLID. I had seen the acronym plenty of times before, but it became more useful once I started treating the principles as practical design tools rather than rules to memorize.

---

## Table of contents

1. [SOLID](#solid)
2. [The five principles](#the-five-principles)
   - [Single Responsibility](#single-responsibility)
   - [Open/Closed](#openclosed)
   - [Liskov Substitution](#liskov-substitution)
   - [Interface Segregation](#interface-segregation)
   - [Dependency Inversion](#dependency-inversion)
3. [Applying SOLID beyond individual classes](#applying-solid-beyond-individual-classes)
4. [SOLID and AI-generated code](#solid-and-ai-generated-code)
5. [When SOLID becomes too much](#when-solid-becomes-too-much)
6. [Quick reference](#quick-reference)

---

## SOLID

SOLID is a group of five software design principles associated with Robert C. Martin and object-oriented design.

Each principle addresses a different way software can become difficult to modify as it grows.

Although the examples are usually written using classes and interfaces, the ideas apply much more broadly. The same design problems appear in backend services, APIs, SDKs, frontend components and distributed systems.

SOLID also complements ideas such as DRY and KISS. DRY is concerned with unnecessary duplication. KISS encourages simplicity. SOLID is mainly concerned with boundaries, responsibilities and dependencies.

---

## The five principles

### Single Responsibility

> A class should have one reason to change.

This is the principle that would have helped most with the 3,500-line `app.py`.

A module becomes harder to work with when it owns unrelated responsibilities. A change to one concern can affect another simply because they share the same code and state.

Consider a service that validates an order, calculates its total, stores it and sends an email:

```python
class OrderService:
    def create_order(self, order_data):
        if not order_data.get("items"):
            raise ValueError("Order must contain items")

        total = sum(item["price"] for item in order_data["items"])
        self._save_to_database(order_data, total)
        self._send_confirmation_email(order_data)

    def _save_to_database(self, order_data, total):
        print("Saving order to database...")

    def _send_confirmation_email(self, order_data):
        print("Sending confirmation email...")
```

There are several responsibilities in one class:

- validation
- price calculation
- persistence
- notification

If the email implementation changes, the same class that contains order calculation has to be edited. If database persistence changes, that file is touched again.

A cleaner split is:

```python
class OrderValidator:
    def validate(self, order_data):
        if not order_data.get("items"):
            raise ValueError("Order must contain items")


class OrderCalculator:
    def calculate_total(self, order_data):
        return sum(item["price"] for item in order_data["items"])


class OrderRepository:
    def save(self, order_data, total):
        print("Saving order to database...")


class EmailService:
    def send_confirmation(self, order_data):
        print("Sending confirmation email...")


class OrderService:
    def __init__(self, validator, calculator, repository, email_service):
        self.validator = validator
        self.calculator = calculator
        self.repository = repository
        self.email_service = email_service

    def create_order(self, order_data):
        self.validator.validate(order_data)
        total = self.calculator.calculate_total(order_data)
        self.repository.save(order_data, total)
        self.email_service.send_confirmation(order_data)
```

Each class now owns a smaller, clearer responsibility.

A practical test is whether a class can be tested without setting up unrelated parts of the system. If testing a price calculation requires a database connection and an email service, the boundaries are probably wrong.

---

### Open/Closed

> Software should be open for extension but closed for modification.

Once a piece of code is stable and tested, adding new behaviour should ideally involve adding code rather than repeatedly modifying the same implementation.

Payment processing is a common example:

```python
class PaymentProcessor:
    def process(self, payment_type, amount):
        if payment_type == "credit_card":
            self._process_credit_card(amount)
        elif payment_type == "paypal":
            self._process_paypal(amount)
        elif payment_type == "bank_transfer":
            self._process_bank_transfer(amount)
        else:
            raise ValueError("Unsupported payment type")
```

Every payment method extends the conditional chain. Adding another method means modifying the processor again.

An abstraction moves the variation outside the processor:

```python
from abc import ABC, abstractmethod


class PaymentMethod(ABC):
    @abstractmethod
    def process(self, amount: float) -> None:
        pass


class CreditCardPayment(PaymentMethod):
    def process(self, amount: float) -> None:
        print(f"Processing credit card payment of ${amount}")


class PayPalPayment(PaymentMethod):
    def process(self, amount: float) -> None:
        print(f"Processing PayPal payment of ${amount}")


class PaymentProcessor:
    def process(self, payment_method: PaymentMethod, amount: float) -> None:
        payment_method.process(amount)
```

Adding another payment method now means creating another implementation of `PaymentMethod`.

The processor does not need to change.

That matters most when the existing code is already tested and used in production. New functionality can be introduced without repeatedly editing the part that coordinates existing behaviour.

---

### Liskov Substitution

> Subtypes must be substitutable for their base types without breaking the behaviour callers expect.

Barbara Liskov formalised this idea in 1987.

The practical question is straightforward: if some code accepts a base type, should it continue to work correctly when given any subtype?

The usual rectangle and square example shows where inheritance can go wrong:

```python
class Rectangle:
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def set_width(self, width: float):
        self.width = width

    def set_height(self, height: float):
        self.height = height

    def area(self) -> float:
        return self.width * self.height


class Square(Rectangle):
    def set_width(self, width: float):
        self.width = width
        self.height = width

    def set_height(self, height: float):
        self.width = height
        self.height = height
```

Geometrically, a square is a rectangle.

The software model is more complicated because `Rectangle` allows width and height to change independently.

```python
def resize(rect: Rectangle):
    rect.set_width(5)
    rect.set_height(10)
    assert rect.area() == 50
```

The assertion works for `Rectangle` and fails for `Square`.

The caller is using the public behaviour promised by `Rectangle`. `Square` changes that behaviour, so it is not a safe substitute.

A better model is:

```python
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        pass


class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height


class Square(Shape):
    def __init__(self, side: float):
        self.side = side

    def area(self) -> float:
        return self.side ** 2
```

Both types satisfy the `Shape` contract without pretending to support behaviour they cannot honour.

Inheritance should describe compatible behaviour, not simply a convenient relationship between two data structures.

---

### Interface Segregation

> Clients should not be forced to depend on methods they don't use.

Large interfaces often force implementations to provide methods that make no sense for them.

For example:

```python
class Worker:
    def work(self) -> None:
        pass

    def eat(self) -> None:
        pass

    def sleep(self) -> None:
        pass
```

This is reasonable for a human worker.

A robot can implement `work()`, but `eat()` and `sleep()` do not apply. It either has to provide meaningless implementations or raise errors for methods the interface says it supports.

Smaller interfaces describe the real capabilities more accurately:

```python
from abc import ABC, abstractmethod


class Workable(ABC):
    @abstractmethod
    def work(self) -> None:
        pass


class Eatable(ABC):
    @abstractmethod
    def eat(self) -> None:
        pass


class HumanWorker(Workable, Eatable):
    def work(self) -> None:
        print("Human working")

    def eat(self) -> None:
        print("Human eating")


class Robot(Workable):
    def work(self) -> None:
        print("Robot working")
```

`Robot` implements only the behaviour that applies to it.

The same issue appears outside class design. An API that exposes one large interface for several unrelated client types often forces each client to depend on data or operations it does not need.

Smaller contracts usually make those relationships easier to understand.

---

### Dependency Inversion

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

This principle has a direct effect on testing and infrastructure changes.

Business logic should not need to know whether data is stored in MySQL or Postgres, whether email is sent through SES or SendGrid, or whether events are published through Kafka or RabbitMQ.

Consider this implementation:

```python
class MySQLDatabase:
    def save(self, data: dict) -> None:
        print("Saving to MySQL...")


class UserService:
    def __init__(self):
        self.database = MySQLDatabase()

    def create_user(self, user: dict) -> None:
        self.database.save(user)
```

`UserService` constructs and depends directly on `MySQLDatabase`.

That causes two immediate problems. Replacing MySQL requires changing application logic, and testing `UserService` becomes tied to a specific infrastructure implementation.

Using an abstraction changes the dependency:

```python
from abc import ABC, abstractmethod


class Database(ABC):
    @abstractmethod
    def save(self, data: dict) -> None:
        pass


class MySQLDatabase(Database):
    def save(self, data: dict) -> None:
        print("Saving to MySQL...")


class InMemoryDatabase(Database):
    def __init__(self):
        self.store = []

    def save(self, data: dict) -> None:
        self.store.append(data)


class UserService:
    def __init__(self, database: Database):
        self.database = database

    def create_user(self, user: dict) -> None:
        self.database.save(user)


# Production
service = UserService(database=MySQLDatabase())

# Tests
service = UserService(database=InMemoryDatabase())
```

`UserService` now depends on a database contract rather than a particular database.

Tests can use an in-memory implementation. Production can use MySQL. A future implementation could use Postgres without changing the service itself.

Clean Architecture and Hexagonal Architecture build heavily on this dependency direction: application logic remains independent of infrastructure, while infrastructure implements contracts defined closer to the application.

---

## Applying SOLID beyond individual classes

SOLID is usually taught through class design, but the same problems appear at larger scales.

A service that handles authentication, order processing and notifications has several unrelated reasons to change. A platform that requires its core code to be edited for every new client integration has an extension problem. An application where every layer knows the details of the database schema has tightly coupled dependencies.

These decisions affect everyday engineering work.

They influence how much code has to be understood before making a change, how isolated a test can be, how easily one implementation can be replaced, and how likely unrelated features are to break together.

The class-level examples are useful because they make the principles easier to see. The architectural versions of the same problems are usually more expensive.

---

## SOLID and AI-generated code

The 3,500-line `app.py` is also a useful example of how AI-generated code can go wrong.

The code worked. The problem was the structure.

AI coding tools often optimise for the request they are given. If the request is simply to create an endpoint, add payment support or make a feature work, the generated solution may put validation, database access and application logic in the same place because that is the shortest route to a working result.

That does not make the tool bad. It means architectural requirements need to be part of the request.

Compare these two prompts:

> Create an order service.

and:

> Create an order service where validation, business logic and persistence are separated, and the service depends on repository interfaces rather than a concrete database implementation.

They are likely to produce very different structures.

SOLID gives developers useful language for expressing those structural requirements.

It is also useful when reviewing generated code. If a class keeps growing, you can ask which responsibilities it owns. If a conditional gains another branch every time a new type is added, you can look for an extensible abstraction. If unit tests require real infrastructure, the dependency direction may need attention.

AI can help with the refactoring, but someone still has to recognise which design problem needs to be solved.

---

## When SOLID becomes too much

Not every application needs every abstraction shown in this guide.

A one-off script probably does not need an abstract database interface. A prototype may not benefit from dependency injection. A small module can legitimately contain several operations when they belong to the same responsibility.

Applying SOLID mechanically can make code harder to follow.

It is easy to end up with interfaces that have only one implementation, factories that create objects used in one place, inheritance hierarchies that never vary, or dependency injection added to applications where direct construction would have been clearer.

The principles are more useful as signals.

If the same class keeps changing for unrelated reasons, Single Responsibility may help.

If every new feature requires editing a growing conditional, Open/Closed may be relevant.

If one subtype needs special handling everywhere it is used, check whether it really satisfies the parent contract.

If implementations contain methods they cannot meaningfully support, the interface may be too broad.

If business logic cannot be tested without starting a database, message broker or external service, the dependency direction is worth reviewing.

The principle identifies the kind of design pressure you are seeing. Whether the code actually needs to change still depends on the size, lifetime and requirements of the system.

---

## Quick reference

| Principle | Core idea |
|-----------|-----------|
| Single Responsibility | One class should have one reason to change |
| Open/Closed | Extend behaviour without repeatedly modifying stable code |
| Liskov Substitution | Subtypes must honour the behaviour expected from the base type |
| Interface Segregation | Interfaces should contain only the behaviour their clients need |
| Dependency Inversion | Business logic should depend on abstractions rather than infrastructure details |

---

## Further reading

- [Clean Code](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) by Robert C. Martin
- [Clean Architecture](https://www.oreilly.com/library/view/clean-architecture-a/9780134494272/) by Robert C. Martin
- [Refactoring](https://martinfowler.com/books/refactoring.html) by Martin Fowler
- [A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) by John Ousterhout

---

*Contributions are welcome. If you find an error or want to add an example in another language, open a pull request.*
