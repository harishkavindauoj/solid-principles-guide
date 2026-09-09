# SOLID principles for system development

An intern I worked with once asked me to help debug an API. The entire production codebase was in a single `app.py` file with more than 3,500 lines. Routes, business logic, database access, and everything else lived together.

Finding a simple bug meant scrolling between unrelated sections, checking requests in Postman, losing context, and repeating the process.

After fixing it, I asked why the project had been built that way. The answer was simple: keeping everything in one file had been easier while getting the API working.

That approach can be reasonable for a small script or university assignment. It becomes difficult to maintain when the application grows, gains more endpoints, or has several developers working on it.

The codebase was mostly AI-generated. That was not unusual. AI can produce working code quickly, but maintainable structure still depends on the instructions and architectural decisions behind that code.

That experience pushed me to learn SOLID properly. The principles are useful because they give developers a way to recognise structural problems before those problems spread through a codebase.

## SOLID

SOLID is a set of software design principles associated with Robert C. Martin and object-oriented software design. The principles focus on keeping software easier to change as requirements grow.

They are commonly used alongside ideas such as DRY (Don't Repeat Yourself) and KISS (Keep It Simple). SOLID focuses mainly on how responsibilities and dependencies are organised.

The acronym stands for:

* Single Responsibility Principle
* Open/Closed Principle
* Liskov Substitution Principle
* Interface Segregation Principle
* Dependency Inversion Principle

## Single Responsibility Principle

> A class should have one reason to change.

A class becomes harder to maintain when it owns several unrelated responsibilities.

Consider an order service that validates input, calculates totals, writes to the database, and sends confirmation emails:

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

Changing how confirmation emails are sent requires editing the same class that contains pricing and persistence logic. Tests for one responsibility can also require setup for unrelated responsibilities.

Separating those concerns gives each class a clearer job:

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

Each component can now change and be tested independently.

## Open/Closed Principle

> Software should be open for extension but closed for modification.

Once code is stable, adding new behaviour should ideally require extending it rather than repeatedly editing the same implementation.

A payment processor built around conditionals becomes harder to maintain as new payment methods are added:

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

Every new payment method requires another modification to `PaymentProcessor`.

An abstraction allows payment methods to be added independently:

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

Adding another payment method now means implementing `PaymentMethod`. The processor does not need to change.

## Liskov Substitution Principle

> Subtypes must be usable wherever their base types are expected without changing expected behaviour.

Inheritance works only when the subtype preserves the behaviour promised by its parent.

Consider a mutable `Rectangle`:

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
```

It may seem reasonable for `Square` to inherit from it:

```python
class Square(Rectangle):
    def set_width(self, width: float):
        self.width = width
        self.height = width

    def set_height(self, height: float):
        self.width = height
        self.height = height
```

The problem appears when code expects width and height to change independently:

```python
def resize(rect: Rectangle):
    rect.set_width(5)
    rect.set_height(10)
    assert rect.area() == 50
```

That works for `Rectangle` and fails for `Square`.

A better abstraction gives both shapes the behaviour they genuinely share:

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

Both fulfil the `Shape` contract without introducing unexpected behaviour.

## Interface Segregation Principle

> Clients should not be forced to depend on methods they do not use.

Large interfaces often force implementations to provide methods that do not apply to them.

```python
class Worker:
    def work(self) -> None:
        pass

    def eat(self) -> None:
        pass

    def sleep(self) -> None:
        pass
```

This works for a human worker, but a robot cannot meaningfully implement `eat()` or `sleep()`.

Smaller interfaces describe the capabilities more accurately:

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

Each class implements only the behaviour that applies to it.

The same idea applies to API and service design. Contracts are easier to maintain when consumers depend only on the operations they need.

## Dependency Inversion Principle

> High-level modules should not depend directly on low-level implementation details. Both should depend on abstractions.

Business logic becomes harder to test and change when it creates infrastructure dependencies directly.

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

`UserService` now depends directly on MySQL. Changing databases requires changing the service, and testing it may require database infrastructure.

Depending on an abstraction removes that coupling:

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
```

Production code can use MySQL:

```python
service = UserService(database=MySQLDatabase())
```

Tests can use an in-memory implementation:

```python
service = UserService(database=InMemoryDatabase())
```

`UserService` depends on the `Database` contract rather than a specific database implementation. Infrastructure can change without rewriting the business logic.

This dependency direction is also central to architectures such as Clean Architecture and Hexagonal Architecture.

## SOLID at the system level

The same principles can be applied beyond individual classes.

A service responsible for authentication, order processing, and email delivery has several reasons to change. A platform that requires modifications to existing code whenever a new integration is added is difficult to extend safely. An application where business logic directly depends on database details is tightly coupled to its infrastructure.

These choices affect deployment risk, testing, maintenance, and how easily developers can understand a system.

## SOLID and AI-generated code

AI coding tools can produce functional code quickly, but they usually respond to the structure requested in the prompt.

A prompt such as:

```text
Build an order service.
```

leaves most architectural decisions unspecified.

A more deliberate request might say:

```text
Build an order service with separate validation, business logic,
persistence, and notification components. Depend on interfaces for
infrastructure dependencies.
```

The second prompt gives the tool architectural constraints as well as functional requirements.

SOLID terminology is useful when working with AI because it provides precise language for those constraints.

It is also useful during refactoring. A developer can ask an AI tool to identify unrelated responsibilities in a class, replace a growing conditional with an appropriate abstraction, or isolate infrastructure dependencies behind interfaces.

The developer still needs to decide whether those changes improve the codebase.

## Applying SOLID selectively

SOLID does not need to be applied to every piece of software.

A one-off script may not need dependency injection. A prototype may not benefit from several interfaces and abstractions. Code that is unlikely to vary does not automatically need an extension point.

Overusing the principles can make a small system harder to understand. Extra interfaces, inheritance hierarchies, and dependency-injection layers create their own maintenance cost.

Apply the principles when the code gives you a reason to. A class changing for unrelated requirements, a conditional that grows whenever a feature is added, or a business-logic test that requires a real database can all indicate that the current structure needs attention.

## Quick reference

| Principle             | Core idea                                                                       |
| --------------------- | ------------------------------------------------------------------------------- |
| Single Responsibility | One class should have one reason to change                                      |
| Open/Closed           | Extend behaviour without repeatedly modifying stable code                       |
| Liskov Substitution   | Subtypes must preserve the behaviour expected from their parent types           |
| Interface Segregation | Interfaces should contain only the behaviour their clients need                 |
| Dependency Inversion  | Business logic should depend on abstractions rather than infrastructure details |

## Further reading

* *Clean Code* by Robert C. Martin
* *Clean Architecture* by Robert C. Martin
* *Refactoring* by Martin Fowler
* *A Philosophy of Software Design* by John Ousterhout

Contributions are welcome. If you find an error or want to add an example in another language, open a pull request.
