# SOLID Principles: Study Notes (C# / .NET)

> SOLID is a set of five object-oriented design principles that keep code **easy to change, easy to test and easy to understand** as an application grows. They are guidelines, not laws: the goal is maintainable code, not following the rules for their own sake.

| Letter | Principle | One-line meaning |
|---|---|---|
| **S** | Single Responsibility | A class should have **one reason to change** |
| **O** | Open/Closed | **Open for extension, closed for modification** |
| **L** | Liskov Substitution | A subclass must be **usable wherever its base class is used**, without breaking anything |
| **I** | Interface Segregation | Don't force a class to implement methods **it doesn't use** |
| **D** | Dependency Inversion | **Depend on abstractions, not concrete classes** |

---

## 1. S: Single Responsibility Principle (SRP)

### Definition
A class should have **only one reason to change**. "Responsibility" means one job, owned by one actor or concern (validation, persistence, notification and so on).

### Why it matters
A class doing many jobs becomes:
- **Hard to read**: you must understand every concern at once.
- **Hard to test**: you can't test the email logic without also touching the database.
- **Fragile**: a change for one reason can break unrelated behavior.

### Violation

```csharp
public class OrderService
{
    public void PlaceOrder(Order order)
    {
        // 1. Validation
        if (order.Items.Count == 0)
            throw new InvalidOperationException("Order is empty.");

        // 2. Persistence
        using var connection = new SqlConnection("...");
        connection.Open();
        // ... INSERT order into the database ...

        // 3. Notification
        var smtp = new SmtpClient("smtp.company.com");
        smtp.Send("noreply@company.com", order.CustomerEmail, "Order placed", "Thanks!");
    }
}
```

This class changes if validation rules change, if the database changes, **or** if the email provider changes: three reasons to change.

### Fix: one class per job, one class to coordinate

```csharp
public class OrderValidator
{
    public void Validate(Order order)
    {
        if (order.Items.Count == 0)
            throw new InvalidOperationException("Order is empty.");
    }
}

public interface IOrderRepository
{
    Task SaveAsync(Order order);
}

public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body);
}

public class OrderService
{
    private readonly OrderValidator _validator;
    private readonly IOrderRepository _repository;
    private readonly IEmailSender _emailSender;

    public OrderService(OrderValidator validator, IOrderRepository repository, IEmailSender emailSender)
    {
        _validator = validator;
        _repository = repository;
        _emailSender = emailSender;
    }

    public async Task PlaceOrderAsync(Order order)
    {
        _validator.Validate(order);
        await _repository.SaveAsync(order);
        await _emailSender.SendAsync(order.CustomerEmail, "Order placed", "Thanks!");
    }
}
```

`OrderService` now only **coordinates** the steps. Each piece can be tested and changed independently.

### Quick check
Ask: *"Can I describe this class in one sentence without using 'and'?"* If not, it probably has more than one responsibility.

---

## 2. O: Open/Closed Principle (OCP)

### Definition
Software entities (classes, methods, modules) should be **open for extension but closed for modification**. You add new behavior by **adding new code**, not by editing existing, tested code.

### Why it matters
Every time you edit a class that already works and is used in many places, you risk breaking something. If new behavior can be added by writing a new class, existing code stays untouched.

### Violation

```csharp
public enum EmployeeType { Developer, Manager }

public class BonusCalculator
{
    public decimal Calculate(Employee employee)
    {
        switch (employee.Type)
        {
            case EmployeeType.Developer:
                return employee.Salary * 0.10m;
            case EmployeeType.Manager:
                return employee.Salary * 0.20m;
            default:
                throw new NotSupportedException();
        }
    }
}
```

Adding an `Intern` type means **editing** `BonusCalculator`, so every existing path is at risk, and the `switch` grows forever.

### Fix: abstraction plus polymorphism

```csharp
public interface IBonusPolicy
{
    decimal Calculate(Employee employee);
}

public class DeveloperBonusPolicy : IBonusPolicy
{
    public decimal Calculate(Employee employee) => employee.Salary * 0.10m;
}

public class ManagerBonusPolicy : IBonusPolicy
{
    public decimal Calculate(Employee employee) => employee.Salary * 0.20m;
}

// New requirement: add a class, change nothing else.
public class InternBonusPolicy : IBonusPolicy
{
    public decimal Calculate(Employee employee) => 1000m;
}

public class BonusCalculator
{
    private readonly IBonusPolicy _policy;

    public BonusCalculator(IBonusPolicy policy) => _policy = policy;

    public decimal Calculate(Employee employee) => _policy.Calculate(employee);
}
```

`BonusCalculator` is **closed** (never edited again) and the system is **open** (new policies are new classes). This is the **Strategy pattern**.

> Something still has to choose which policy to use. That selection lives in one place (a factory or the DI registration), which is where change is expected to happen.

### What about extension methods?
Extension methods let you **add helper methods** to a class without editing it, so they follow the spirit of OCP for *adding* functionality. But they can't override behavior or access private members. For **changing how something behaves**, the main OCP tools are **interfaces, abstract classes and polymorphism**.

### Warning
OCP does **not** mean "never edit a class". Fix bugs freely. It means you shouldn't have to edit working code just to add a new variant of behavior.

---

## 3. L: Liskov Substitution Principle (LSP)

### Definition
Objects of a subclass must be **usable anywhere the base class is used, without breaking correctness**. A subclass shouldn't just have the same methods; it must also **honor the base class's behavior and contract**.

### Why it matters
Code written against the base type should never need to ask "which subclass is this?" If it does, inheritance is being misused, and bugs follow.

### Violation

```csharp
public class Bird
{
    public virtual void Fly() => Console.WriteLine("Flying...");
}

public class Sparrow : Bird { }

public class Penguin : Bird
{
    public override void Fly() =>
        throw new NotSupportedException("Penguins can't fly!");
}

public void MakeBirdFly(Bird bird)
{
    bird.Fly();   // Crashes if bird is a Penguin
}
```

`Penguin` **can't substitute** for `Bird`, because code written for `Bird` breaks.

### Fix: model the hierarchy by real capabilities

```csharp
public abstract class Bird
{
    public abstract void Eat();
}

public interface IFlyingBird
{
    void Fly();
}

public class Sparrow : Bird, IFlyingBird
{
    public override void Eat() => Console.WriteLine("Sparrow eating");
    public void Fly() => Console.WriteLine("Sparrow flying");
}

public class Penguin : Bird
{
    public override void Eat() => Console.WriteLine("Penguin eating");
}

public void MakeBirdFly(IFlyingBird bird) => bird.Fly();   // Penguins can't even be passed in
```

The compiler now stops misuse, instead of a runtime exception doing it.

### Red flags for LSP violations
- An override that throws `NotImplementedException` or `NotSupportedException`
- An override that does nothing (empty body) where the base class does real work
- Calling code that checks `if (x is SomeSubclass)` before using a base type
- A subclass that tightens what inputs it accepts, or weakens what it promises to return

### Another classic: Rectangle and Square
A `Square` inheriting from `Rectangle` breaks code that sets `Width` and `Height` independently. Real-world "is-a" is not always the same as behavioral "is-a".

---

## 4. I: Interface Segregation Principle (ISP)

### Definition
**No class should be forced to implement methods it doesn't use.** Prefer several **small, focused interfaces** over one large "fat" interface.

### Why it matters
Fat interfaces force implementers to write meaningless methods (often throwing exceptions, which also violates LSP) and force consumers to depend on things they don't need.

### Violation

```csharp
public interface IWorker
{
    void Work();
    void Eat();
}

public class Human : IWorker
{
    public void Work() { /* works */ }
    public void Eat()  { /* eats */ }
}

public class Robot : IWorker
{
    public void Work() { /* works */ }
    public void Eat()  => throw new NotSupportedException();   // Robots don't eat
}
```

### Fix: split by role

```csharp
public interface IWorkable
{
    void Work();
}

public interface IFeedable
{
    void Eat();
}

public class Human : IWorkable, IFeedable
{
    public void Work() { /* works */ }
    public void Eat()  { /* eats */ }
}

public class Robot : IWorkable
{
    public void Work() { /* works */ }
}
```

### A realistic .NET example: repositories

```csharp
// Fat interface: a read-only report service is forced to depend on Add/Delete
public interface IProductRepository
{
    Product GetById(int id);
    IEnumerable<Product> GetAll();
    void Add(Product product);
    void Delete(int id);
}

// Segregated
public interface IProductReader
{
    Product GetById(int id);
    IEnumerable<Product> GetAll();
}

public interface IProductWriter
{
    void Add(Product product);
    void Delete(int id);
}

// A reporting service only gets what it needs:
public class ProductReportService
{
    public ProductReportService(IProductReader reader) { /* ... */ }
}
```

### Common misunderstanding
ISP is **not** "use interfaces everywhere". It is about keeping each interface **small and specific to its consumers**.

---

## 5. D: Dependency Inversion Principle (DIP)

### Definition
1. **High-level modules should not depend on low-level modules. Both should depend on abstractions.**
2. **Abstractions should not depend on details; details should depend on abstractions.**

High-level = business logic (for example `OrderService`). Low-level = implementation details (for example SMTP, SQL, file system).

### Violation

```csharp
public class OrderService
{
    private readonly SmtpEmailSender _emailSender = new SmtpEmailSender();   // Hard dependency

    public void Confirm(Order order)
    {
        _emailSender.Send(order.CustomerEmail, "Order confirmed");
    }
}
```

- `OrderService` is tied to `SmtpEmailSender`; switching to SendGrid means editing it.
- You can't unit test it without actually sending emails.

### Fix: depend on an abstraction

```csharp
public interface IEmailSender
{
    void Send(string to, string message);
}

public class SmtpEmailSender : IEmailSender
{
    public void Send(string to, string message) { /* SMTP logic */ }
}

public class OrderService
{
    private readonly IEmailSender _emailSender;

    public OrderService(IEmailSender emailSender)   // Abstraction injected
    {
        _emailSender = emailSender;
    }

    public void Confirm(Order order)
    {
        _emailSender.Send(order.CustomerEmail, "Order confirmed");
    }
}
```

Registered in ASP.NET Core's DI container:

```csharp
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<OrderService>();
```

Testing becomes easy with a fake:

```csharp
public class FakeEmailSender : IEmailSender
{
    public List<string> Sent = new();
    public void Send(string to, string message) => Sent.Add(to);
}
```

### DIP vs DI vs IoC: don't mix these up

| Term | What it is |
|---|---|
| **DIP** (Dependency Inversion **Principle**) | The design principle: depend on abstractions |
| **DI** (Dependency **Injection**) | A technique: pass dependencies in from outside (constructor, method, property) |
| **IoC** (Inversion of Control) | The broader idea: something else (a framework or container) controls object creation and flow |
| **IoC container** | The tool that does it, such as the built-in ASP.NET Core `IServiceProvider` |

DI is **how** you commonly achieve DIP. They are related but **not the same thing**.

---

## How the principles fit together

- **SRP** gives you small, focused classes.
- **ISP** gives you small, focused interfaces.
- **DIP** makes classes depend on those interfaces.
- **OCP** is the payoff: new behavior is a new class implementing an interface.
- **LSP** keeps those implementations trustworthy and interchangeable.

## Quick reference

| Principle | Smell (what it looks like when broken) | Typical fix |
|---|---|---|
| SRP | "God class"; class name with "And"/"Manager"/"Helper"; huge constructor | Split by responsibility |
| OCP | Long `if/else` or `switch` on type that grows with every feature | Interface + one class per variant (Strategy) |
| LSP | Overrides that throw or do nothing; `is` type checks | Rework the hierarchy; split interfaces |
| ISP | Methods that throw `NotSupportedException`; fat interfaces | Split into role-based interfaces |
| DIP | `new ConcreteClass()` inside business logic; untestable code | Inject an interface via the constructor |

## Where SOLID shows up in ASP.NET Core
- **DI container and `IServiceCollection`**: DIP in practice.
- **Middleware pipeline**: each middleware has one job (SRP) and new ones are added without editing others (OCP).
- **`ILogger<T>`, `IOptions<T>`, `IHttpClientFactory`**: abstractions injected into your classes (DIP).
- **Controllers calling services**: thin controllers, logic in services (SRP).

## Don't over-apply it
Splitting everything into tiny classes and interfaces "just in case" creates needless complexity. Apply SOLID when you feel a real pain: a class that's hard to test, a `switch` that keeps growing, a dependency you can't swap. For a small, stable piece of code, a simple class is fine.

---

## Interview answers (about 15 to 20 seconds each)

**S:** "A class should have one reason to change. For example, I don't mix validation, database access and emailing in one `OrderService`. I split them so each can be changed and tested alone."

**O:** "Classes should be open for extension and closed for modification. Instead of a `switch` on employee type that I edit for every new type, I define an `IBonusPolicy` and add a new class for each type, so existing code stays untouched."

**L:** "A subclass must be able to replace its base class without breaking the code that uses it. If `Penguin` overrides `Fly()` to throw an exception, it violates LSP, so I'd model flying as a separate interface."

**I:** "No class should be forced to implement methods it doesn't use. I prefer small interfaces, like `IProductReader` and `IProductWriter`, over one big repository interface."

**D:** "High-level modules shouldn't depend on low-level modules; both depend on abstractions. `OrderService` depends on `IEmailSender`, not `SmtpEmailSender`, and I register the implementation in the DI container. That also lets me swap in a fake for unit tests."

## Common mistakes to avoid saying
- ❌ "ISP means use interfaces everywhere." ✅ Keep interfaces small and specific.
- ❌ "DIP is dependency injection." ✅ DI is a technique that helps achieve DIP.
- ❌ "OCP means never modify a class." ✅ You shouldn't need to modify working code to add new behavior.
- ❌ "Open for modification, closed for extension." ✅ It's **open for extension, closed for modification**.

## Self-check questions
1. Why is a class with three reasons to change harder to maintain than three classes with one each?
2. How does a long `switch` on type violate OCP, and how would you refactor it?
3. Why does a `Penguin` that throws in `Fly()` violate LSP?
4. How can a violation of ISP lead to a violation of LSP?
5. What is the difference between DIP, DI and an IoC container?
6. Give a real example from your own project where one of these principles would have helped.