# SOLID Principles for System Development

A while back, an intern at the company I was working at asked me to help them track down a bug in their API. Fair enough, debugging is part of the job. I pulled up the codebase and was met with a single `app.py` file, somewhere past 3500 lines. Routes, business logic, database calls, everything in one place. This was a production API.

Finding the bug meant scrolling up and down, cross-referencing lines, losing context, going back to Postman, repeating. It took far longer than it should have for what turned out to be a fairly simple issue.

After we fixed it, I asked them why everything was in one file. They said it was easier. And I get the instinct. When you're moving fast and just trying to get something working, structure feels like overhead. But in a production API that's going to grow, that tradeoff flips quickly. I showed them a project I had structured differently, with clear separation between routes, logic, and data access.

After that conversation I did go back and look at some of my earlier repos from university. They had long single files too, but the context was different. Small assignments, self-contained scripts, things that were never meant to scale. That's a reasonable choice for what they were. A production API with multiple endpoints and team members working on it is a different situation entirely, and that's exactly where structure starts to matter.

The codebase was largely AI-generated, which makes sense. It's how a lot of people build things now. AI is good at producing code that works. Structure is a separate concern, and it's one that still requires intentional thought regardless of how the code gets written.

That experience is what pushed me to properly understand SOLID. Not as a set of rules to follow, but as a way of thinking about how to write software that doesn't become a burden as it grows. This guide is my attempt to explain it the way I wish someone had explained it to me.

---

## Table of Contents

1. [What SOLID Is](#what-solid-is)
2. [The Five Principles](#the-five-principles)
   - [Single Responsibility](#single-responsibility)
   - [Open/Closed](#openclosed)
   - [Liskov Substitution](#liskov-substitution)
   - [Interface Segregation](#interface-segregation)
   - [Dependency Inversion](#dependency-inversion)
3. [SOLID at the System Level](#solid-at-the-system-level)
4. [SOLID and AI-Generated Code](#solid-and-ai-generated-code)
5. [Knowing When to Hold Back](#knowing-when-to-hold-back)
6. [Quick Reference](#quick-reference)

---

## What SOLID Is

SOLID is a set of five design principles documented by Robert C. Martin in the early 2000s. Each one addresses a specific way that software tends to become hard to change over time. They came from the object-oriented world, but the thinking applies to most systems: backend services, microservices, APIs, SDKs, frontend components.

The principles pair well with other ideas you've probably come across, like DRY (Don't Repeat Yourself) and KISS (Keep It Simple). SOLID sits at the structural level. It's specifically about how you organize code so that changes in one area don't create unexpected problems somewhere else.

---

## The Five Principles

---

### Single Responsibility

> A class should have one reason to change.

This is the one that would have saved that 3500-line `app.py`.

When a module owns multiple concerns, changes in any one of them can affect the others. Not always obviously, and not always immediately, which is actually what makes it dangerous. You change the email template and something in the order calculation breaks. You update the database query and an unrelated validation stops working. The connection isn't clear because the responsibilities were never clearly separated.

Here's what the problem looks like in a smaller but familiar shape:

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

Validation, calculation, persistence, notification. All in one class. The moment you need to change how emails are sent, you're opening the same file as your pricing logic. That's where unintended breakage quietly starts.

Splitting by concern changes this:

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

Now each piece has one job and one owner. A useful way to check if you've got this right: each class should be testable on its own without needing to set up a bunch of unrelated things to do it.

---

### Open/Closed

> Software should be open for extension but closed for modification.

Once a module is stable and tested, adding new behavior should mean writing new code, not editing what's already working. Editing stable code always carries some risk of breaking something that was fine before.

A pattern that violates this shows up constantly in payment systems:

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

Every new payment method means opening this file and modifying it. The chain gets longer, and every change risks the existing ones. Compare that to pushing the variation outward:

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

Adding crypto support now means writing a new class. The processor stays untouched. Credit card and PayPal flows can't be accidentally broken by a new addition.

---

### Liskov Substitution

> Subtypes must be substitutable for their base types without breaking the behavior callers expect.

This one is named after Barbara Liskov, who formalized the idea in 1987. The practical version: if you write code that works with a parent type, it should work correctly with any subtype, without needing to know which one it's dealing with.

The classic example uses shapes, and it's worth going through because it shows how a violation can look completely reasonable:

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

A square is a rectangle, geometrically. But look at what happens in code that treats them the same:

```python
def resize(rect: Rectangle):
    rect.set_width(5)
    rect.set_height(10)
    assert rect.area() == 50  # fails when rect is actually a Square
```

The caller had every right to expect that setting width and height independently would work. Passing a `Square` silently breaks that. The fix is to rethink the abstraction rather than force the inheritance:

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

Both now extend `Shape` honestly. Neither surprises anything that uses them. The broader point is that inheritance should reflect a real behavioral relationship, not just a structural shortcut.

---

### Interface Segregation

> Clients should not be forced to depend on methods they don't use.

When an interface grows large, implementing it means providing methods that have nothing to do with the class that's implementing them. That leads to empty stubs, misleading `NotImplementedError` raises, and contracts that don't reflect reality.

```python
class Worker:
    def work(self) -> None:
        pass

    def eat(self) -> None:
        pass

    def sleep(self) -> None:
        pass
```

Works fine for a human. A `Robot` implementing this interface has to deal with `eat()` and `sleep()` despite neither applying. The interface is lying about what it represents.

Smaller interfaces fix this cleanly:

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

Each class carries only the contract that applies to it. The same idea scales to API design. One large generic endpoint that does everything for everyone tends to become harder to maintain than focused endpoints with clear responsibilities.

---

### Dependency Inversion

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

This is probably the one with the most practical impact on day-to-day work.

Business logic shouldn't care whether data lives in MySQL or Postgres, whether emails go through SendGrid or SES, whether events are on Kafka or RabbitMQ. When it does care, swapping infrastructure means touching business logic, and testing means standing up real infrastructure. Both are problems that compound over time.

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

`UserService` knows it's talking to MySQL. That's a detail it has no business knowing. Inverting the dependency:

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

# Tests, no real infrastructure needed
service = UserService(database=InMemoryDatabase())
```

Now the service works with anything that satisfies the `Database` contract. Tests run without a real database. Switching infrastructure is a configuration decision, not a code change. This is what Clean Architecture and Hexagonal Architecture are both built on. Business logic at the center, infrastructure at the edges, connected through well-defined interfaces.

---

## SOLID at the System Level

These principles don't stop at the class boundary. The same thinking applies at the service and architecture level.

A microservice that handles authentication, order processing, and email notifications is doing too much, and the teams working on it will eventually start stepping on each other. A platform that requires internal modification every time a new client integration is onboarded isn't following Open/Closed. A system where every layer of the application knows about the database schema has the dependency direction backwards.

These aren't abstract concerns. They show up in how fast a team can ship, how risky deployments feel, and how long it takes to onboard someone new. SOLID at the architecture level is what keeps systems workable as they grow.

---

## SOLID and AI-Generated Code

That 3500-line `app.py` is a good example of something worth understanding about AI-generated code. The code worked. It just wasn't structured for longevity, and that's not a flaw in the tool. It's a reflection of what was asked for. AI coding tools are good at producing functional code quickly. They tend to merge concerns, reach for conditionals instead of abstractions, hardcode dependencies, and duplicate logic. Not because they're bad tools, but because "make this work" and "make this maintainable" are different prompts.

The engineers who get the most out of AI assistance bring architectural intent to what they ask for. Asking for an order service where validation, logic, and persistence are separated gets a different result than just asking for an order service. Asking for a new payment method class that implements an existing interface gets a different result than asking to add payment support. The vocabulary that SOLID gives you is directly useful here. It lets you describe what you want structurally, not just functionally.

AI can also help move in the other direction. If you have a class doing too much, you can ask it to identify the responsibilities and suggest how to split them. If a conditional keeps growing, you can ask what abstraction might replace it. It works reasonably well when you know what outcome you're looking for.

---

## Knowing When to Hold Back

Not every project needs all of this. A script that runs once doesn't need an abstract base class. A prototype you're validating doesn't need dependency injection. Some things that look like violations are just code that genuinely belongs together.

The risk of applying SOLID too rigidly is ending up with a system that's impressively structured and practically confusing. Interfaces for behavior that never varies, injection frameworks for applications with two dependencies, inheritance hierarchies for code that never gets subclassed. Premature abstraction is its own form of debt.

The more useful approach is to treat these principles as something to reach for when you feel friction. The same class being changed for three different reasons is a signal. A conditional chain that keeps growing is pointing somewhere. A test that requires a real database to verify business logic is telling you something about the dependency structure. SOLID gives you the patterns to respond to those signals. Whether and when to respond is still a judgment call.

---

## Quick Reference

| Principle | Core idea |
|-----------|-----------|
| Single Responsibility | One class, one reason to change |
| Open/Closed | Add behavior through new code, not edits to existing code |
| Liskov Substitution | Subtypes honor the contracts of their parents |
| Interface Segregation | Interfaces should fit their implementors, not the other way around |
| Dependency Inversion | Business logic depends on abstractions, not infrastructure details |

---

## Further Reading

- [Clean Code](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) by Robert C. Martin
- [Clean Architecture](https://www.oreilly.com/library/view/clean-architecture-a/9780134494272/) by Robert C. Martin
- [Refactoring](https://martinfowler.com/books/refactoring.html) by Martin Fowler
- [A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) by John Ousterhout

---

*Contributions welcome. If you spot an error or want to add an example in another language, open a pull request.*
