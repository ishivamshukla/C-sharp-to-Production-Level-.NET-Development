# C# to Production-Level .NET Development --- Complete Learning Roadmap

> **Purpose:** A structured, practical guide that takes you from C#
> fundamentals to building, testing, securing, optimizing, and deploying
> production-ready .NET applications.
>
> **Audience:** Developers preparing for professional .NET development
> and Senior Software Engineer / SDE-3 interviews.
>
> **Technology direction:** Modern C#, .NET, ASP.NET Core Web API,
> Entity Framework Core, and SQL Server. Check the target framework and
> package versions used by your project because APIs and tooling can
> vary between releases.
>
> **Running project:** An e-commerce / order management API with
> Customers, Products, Orders, Payments, and Notifications. Each phase
> adds capabilities to the same application.

------------------------------------------------------------------------

# How to Use This Roadmap

This document is designed to be studied in sequence. For every topic:

1.  Understand the concept and the problem it solves.
2.  Write a small example without copying.
3.  Apply it to the running Order Management API.
4.  Test normal cases, edge cases, and failure cases.
5.  Explain the concept aloud as if answering an interview question.
6.  Review the code for readability, correctness, security, and
    performance.

## Expected learning outcomes

By completing the roadmap, you should be able to:

-   Write clean, type-safe C# code.
-   Model business concepts with classes, interfaces, records, and
    composition.
-   Apply OOP, SOLID, and suitable design patterns without
    over-engineering.
-   Understand memory, garbage collection, async execution, and
    concurrency.
-   Build REST APIs with ASP.NET Core.
-   Use Dependency Injection, configuration, logging, and middleware.
-   Query and persist data with EF Core, LINQ, and SQL Server.
-   Implement authentication, authorization, validation, and error
    handling.
-   Write unit and integration tests.
-   Diagnose performance problems and deploy a .NET application
    reliably.

## Suggested study sequence

  -----------------------------------------------------------------------
  Phase                   Main focus              Completion evidence
  ----------------------- ----------------------- -----------------------
  1                       C# Fundamentals         Small console
                                                  application

  2                       OOP                     Domain model with
                                                  protected invariants

  3                       Intermediate C#         Generic utilities, LINQ
                                                  queries, records and
                                                  nullable-safe code

  4                       Advanced C#             Async resource-safe
                                                  application with
                                                  concurrency tests

  5                       Design Principles and   Extensible, testable
                          Patterns                application design

  6                       Apply C# in .NET        Production-style Web
                                                  API deployed and
                                                  monitored
  -----------------------------------------------------------------------

Do not move on only because you have read a topic. Move on when you can
implement it, explain the trade-offs, and debug a realistic failure.

------------------------------------------------------------------------

# Phase 1 --- C# Fundamentals

## 1. Variables and Data Types

### What is a variable?

A variable is a named location used by a program to represent a value.
C# is statically typed: each variable has a compile-time type.

``` csharp
int quantity = 3;
string customerName = "Aman";
decimal unitPrice = 1499.99m;
bool isActive = true;
DateTime createdAt = DateTime.UtcNow;
```

### Common types

  Type         Category         Example / use
  ------------ ---------------- -------------------------------------------
  `int`        Value type       Counts and identifiers within range
  `long`       Value type       Larger integer values
  `decimal`    Value type       Money and exact decimal arithmetic
  `double`     Value type       Approximate floating-point calculations
  `float`      Value type       Smaller approximate floating-point values
  `bool`       Value type       True / false
  `char`       Value type       One UTF-16 code unit
  `string`     Reference type   Text
  `DateTime`   Value type       Date and time
  `Guid`       Value type       Globally unique identifier

### Value types and reference types --- first introduction

-   A value-type variable contains its value.
-   A reference-type variable contains a reference to an object.
-   Assignment copies a value for value types and copies the reference
    for reference types.
-   Actual storage depends on context. Do not memorize the inaccurate
    rule that every value type lives on the stack.

``` csharp
int first = 10;
int second = first;
second = 20;
// first is still 10

var firstList = new List<int> { 1, 2 };
var secondList = firstList;
secondList.Add(3);
// Both variables refer to the same list object.
```

### `var`, `dynamic`, and `object`

``` csharp
var count = 10;       // Inferred as int at compile time
object value = 10;    // Stored as object; may box the int
dynamic input = 10;   // Member binding is deferred to runtime
```

-   `var` does not mean dynamically typed.
-   `object` is the common base type for .NET types; value types may be
    boxed when converted to object.
-   `dynamic` defers many compile-time checks to runtime.

### Nullable values

``` csharp
int? discountPercent = null;
string? middleName = null;
```

Nullable value types use `Nullable<T>`. Nullable reference type
annotations help the compiler analyze possible null values when nullable
context is enabled. They do not add automatic runtime null checks.

### Practice

-   Create variables for an order: order ID, customer ID, total, status,
    and creation date.
-   Decide which values should be `decimal`, `int`, `Guid`, or an enum.
-   Enable nullable reference types and resolve warnings deliberately.

### Interview checks

-   Difference between value and reference types?
-   Is `string` a value type or reference type?
-   Difference between `var`, `object`, and `dynamic`?
-   Why should money generally use `decimal` instead of `double`?

------------------------------------------------------------------------

## 2. Operators and Control Flow

### Operator categories

-   Arithmetic: `+`, `-`, `*`, `/`, `%`
-   Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`
-   Logical: `&&`, `||`, `!`
-   Assignment: `=`, `+=`, `-=`
-   Null operators: `??`, `?.`, `??=`
-   Conditional: `condition ? a : b`

``` csharp
decimal total = 1000m;
decimal discount = total >= 500m ? 100m : 0m;
decimal finalAmount = total - discount;
```

### if / else

``` csharp
if (stockQuantity > 0)
{
    Console.WriteLine("Available");
}
else
{
    Console.WriteLine("Out of stock");
}
```

### switch expression

``` csharp
string message = orderStatus switch
{
    OrderStatus.Pending => "Awaiting confirmation",
    OrderStatus.Paid => "Payment received",
    OrderStatus.Cancelled => "Order cancelled",
    _ => "Unknown status"
};
```

### Loops

``` csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}

foreach (var item in orderItems)
{
    Console.WriteLine(item.ProductName);
}

while (hasMorePages)
{
    // Continue processing pages.
}
```

### Practice

-   Validate quantity and price.
-   Use a switch expression to map order status to display text.
-   Iterate over order items and calculate the total.
-   Handle empty collections and invalid values.

------------------------------------------------------------------------

## 3. Methods and Parameters

A method packages a behavior behind a name and parameter list.

``` csharp
public static decimal CalculateLineTotal(
    decimal unitPrice,
    int quantity)
{
    if (unitPrice < 0)
        throw new ArgumentOutOfRangeException(nameof(unitPrice));

    if (quantity <= 0)
        throw new ArgumentOutOfRangeException(nameof(quantity));

    return unitPrice * quantity;
}
```

### Return types

-   `void`: no result.
-   `T`: synchronous result of type T.
-   `Task`: asynchronous operation with no result.
-   `Task<T>`: asynchronous operation returning T.

### Overloading

Methods can share a name when their parameter lists differ.

``` csharp
public decimal Calculate(decimal price, int quantity)
    => price * quantity;

public decimal Calculate(
    decimal price,
    int quantity,
    decimal discount)
    => price * quantity - discount;
```

Return type alone cannot distinguish overloads.

### Optional and named parameters

``` csharp
public void SendReceipt(
    string email,
    string subject = "Your order receipt")
{
}

SendReceipt(email: "customer@example.com");
```

### `ref`, `out`, and `in`

-   `ref`: Caller initializes; method can read and modify.
-   `out`: Method must assign before it returns.
-   `in`: Read-only by-reference parameter.

``` csharp
if (int.TryParse("123", out int orderNumber))
{
    Console.WriteLine(orderNumber);
}
```

Use these modifiers when they clarify an API, not merely because they
exist.

### Practice

-   Create methods for calculating totals, applying discounts, and
    validating quantities.
-   Decide whether each method should return a value or communicate
    through a result type.
-   Keep methods cohesive and avoid mixing persistence, HTTP, and
    business rules.

------------------------------------------------------------------------

## 4. Arrays and Collections

### Array

An array stores a fixed number of elements of the same type.

``` csharp
int[] quantities = [2, 4, 1];
```

### List

A `List<T>` is a resizable ordered collection.

``` csharp
var names = new List<string> { "Laptop", "Phone" };
names.Add("Keyboard");
```

### Dictionary

A dictionary stores key-value pairs and is useful for lookup by key.

``` csharp
var prices = new Dictionary<int, decimal>
{
    [101] = 55000m,
    [102] = 25000m
};

if (prices.TryGetValue(101, out decimal price))
{
    Console.WriteLine(price);
}
```

### HashSet

A `HashSet<T>` stores unique values according to its equality comparer.

``` csharp
var productIds = new HashSet<int> { 1, 2, 2, 3 };
```

### Queue and Stack

-   `Queue<T>`: First in, first out.
-   `Stack<T>`: Last in, first out.

### Collection selection

  -------------------------------------------------------------------------
  Need                                Suitable collection
  ----------------------------------- -------------------------------------
  Fixed-size sequence                 Array

  Ordered resizable sequence          `List<T>`

  Lookup by key                       `Dictionary<TKey,TValue>`

  Unique membership                   `HashSet<T>`

  FIFO processing                     `Queue<T>`

  LIFO processing                     `Stack<T>`

  Concurrent key-value operations     `ConcurrentDictionary<TKey,TValue>`
  -------------------------------------------------------------------------

### Practice

-   Store order items in a list.
-   Build a dictionary of product ID to product price.
-   Use a hash set to remove duplicate product IDs from a request.
-   Explain the performance and ordering trade-offs of each collection.

------------------------------------------------------------------------

## 5. Exception Handling

Exceptions represent exceptional conditions that interrupt normal
execution.

``` csharp
try
{
    int quantity = int.Parse(input);
}
catch (FormatException ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    // Cleanup or final action.
}
```

### Throwing an exception

``` csharp
if (quantity <= 0)
{
    throw new ArgumentOutOfRangeException(nameof(quantity));
}
```

### Custom exception

``` csharp
public sealed class ProductNotFoundException : Exception
{
    public ProductNotFoundException(int productId)
        : base($"Product {productId} was not found.")
    {
    }
}
```

### Best practices

-   Catch only when you can handle the exception or add meaningful
    context.
-   Preserve the stack trace with `throw;` when rethrowing.
-   Do not use exceptions for ordinary validation branches.
-   Do not swallow exceptions silently.
-   Do not return stack traces or internal database details to API
    clients.
-   Log at an appropriate boundary to avoid duplicate logs.

### Practice

-   Handle invalid quantity.
-   Create a domain-specific exception for a missing product.
-   Decide which errors should become validation responses and which
    should be logged as unexpected failures.

------------------------------------------------------------------------

## 6. Classes and Objects

A class defines a type; an object is an instance of that type.

``` csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }

    public decimal CalculatePrice(int quantity)
        => Price * quantity;
}

var product = new Product
{
    Id = 1,
    Name = "Laptop",
    Price = 55000m
};
```

### Class responsibilities

A class may contain: - Fields - Properties - Constructors - Methods -
Events - Nested types

A good class should represent a cohesive concept and should not become a
container for unrelated functionality.

### Practice

Create `Customer`, `Product`, `Order`, and `OrderItem` classes. Give
each a clear responsibility.

------------------------------------------------------------------------

## 7. Properties and Constructors

### Auto-property

``` csharp
public string Name { get; set; } = "";
```

### Private setter

``` csharp
public decimal Balance { get; private set; }
```

### Init-only property

``` csharp
public string OrderNumber { get; init; } = "";
```

### Constructor

A constructor initializes an instance.

``` csharp
public class Customer
{
    public int Id { get; }
    public string Name { get; }

    public Customer(int id, string name)
    {
        Id = id;
        Name = name;
    }
}
```

### Constructor chaining

``` csharp
public Customer(string name)
    : this(0, name)
{
}
```

### Static constructor

A static constructor initializes static state once before the type is
first used. It has no parameters or access modifier.

### Practice

Create an `Order` constructor that requires a customer ID and a valid
order number. Prevent invalid initial state.

### Phase 1 completion project

Build a console-based Order Calculator:

-   Accept products and quantities.
-   Validate inputs.
-   Calculate line totals and order total.
-   Apply a discount.
-   Store items in collections.
-   Handle invalid input with meaningful errors.
-   Print a formatted receipt.

**You are ready for Phase 2 when:** You can create types, write methods,
select appropriate data types and collections, validate inputs, and
explain how your program flows.

------------------------------------------------------------------------

# Phase 2 --- Object-Oriented Programming (OOP)

## 8. Encapsulation

Encapsulation keeps state and the operations that protect that state
together. It restricts uncontrolled access.

### Weak design

``` csharp
public class BankAccount
{
    public decimal Balance;
}
```

Any caller can assign an invalid balance.

### Better design

``` csharp
public class BankAccount
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount));

        Balance += amount;
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount));

        if (amount > Balance)
            throw new InvalidOperationException("Insufficient balance.");

        Balance -= amount;
    }
}
```

### Apply to orders

An order should not allow arbitrary callers to set its total or move it
into an invalid state. Expose operations such as `AddItem`, `Confirm`,
and `Cancel` that enforce business rules.

**Interview answer:** Encapsulation protects an object's invariants by
controlling access to state through a deliberate public API.

------------------------------------------------------------------------

## 9. Abstraction

Abstraction exposes essential behavior while hiding implementation
details.

``` csharp
public interface IPaymentProcessor
{
    Task<PaymentResult> ProcessAsync(
        PaymentRequest request,
        CancellationToken cancellationToken);
}
```

The checkout workflow can depend on this contract without knowing the
provider's HTTP API, credentials, or protocol.

### Benefits

-   Reduces coupling.
-   Makes implementation replaceable.
-   Clarifies what a component offers.
-   Supports testing with alternative implementations.

### Abstraction vs encapsulation

-   Abstraction asks: what does the caller need to know?
-   Encapsulation asks: how do we protect internal state and
    implementation?

------------------------------------------------------------------------

## 10. Inheritance

Inheritance allows a derived class to reuse and extend a base class.

``` csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = "";

    public virtual string GetRole() => "User";
}

public class AdminUser : User
{
    public override string GetRole() => "Admin";
}
```

### Appropriate use

Use inheritance for a genuine **is-a** relationship where the derived
type can honor the base type's behavioral contract.

### Avoid

-   Deep inheritance trees.
-   Inheritance only to reuse a few methods.
-   Base classes with many unrelated responsibilities.
-   Derived types that throw for behavior promised by the base class.

C# classes have single class inheritance, while a class can implement
multiple interfaces.

------------------------------------------------------------------------

## 11. Polymorphism

Polymorphism allows different implementations to be used through a
shared base type or interface.

``` csharp
public interface INotificationSender
{
    Task SendAsync(string message);
}

public class EmailSender : INotificationSender
{
    public Task SendAsync(string message)
    {
        Console.WriteLine($"Email: {message}");
        return Task.CompletedTask;
    }
}

public class SmsSender : INotificationSender
{
    public Task SendAsync(string message)
    {
        Console.WriteLine($"SMS: {message}");
        return Task.CompletedTask;
    }
}
```

The consumer depends on `INotificationSender`, not on a specific sender.

### Overloading vs overriding

-   Overloading: Same method name, different parameter lists; generally
    resolved at compile time.
-   Overriding: Derived class provides an implementation for an
    overridable base member; runtime dispatch selects it.

### `virtual`, `override`, and `new`

-   `virtual`: Allows overriding.
-   `override`: Replaces inherited virtual/abstract behavior.
-   `new`: Hides an inherited member; it is not the same as overriding.

------------------------------------------------------------------------

## 12. Abstract Classes

An abstract class cannot be instantiated directly. It can contain shared
state and implementation, as well as abstract members.

``` csharp
public abstract class PaymentMethod
{
    public decimal Amount { get; protected set; }

    protected PaymentMethod(decimal amount)
    {
        Amount = amount;
    }

    public abstract Task ProcessAsync(
        CancellationToken cancellationToken);

    public void PrintAmount()
    {
        Console.WriteLine(Amount);
    }
}
```

Use an abstract class when derived types share a meaningful base concept
and common implementation.

------------------------------------------------------------------------

## 13. Interfaces

An interface defines a contract or capability.

``` csharp
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(
        int id,
        CancellationToken cancellationToken);

    Task AddAsync(
        Order order,
        CancellationToken cancellationToken);
}
```

A class can implement multiple interfaces. Modern C# interfaces can also
have default implementations and static members, so the older rule that
interfaces can contain only abstract methods is incomplete.

### Interface vs abstract class

  -----------------------------------------------------------------------
  Interface                           Abstract class
  ----------------------------------- -----------------------------------
  Expresses a contract/capability     Expresses a shared base type

  A class can implement multiple      A class can inherit one class

  No instance fields                  Can contain instance fields

  Useful for substitutable            Useful for shared state and
  dependencies                        behavior
  -----------------------------------------------------------------------

Do not create an interface for every class automatically. Create one
when it provides a meaningful boundary or substitution point.

------------------------------------------------------------------------

## 14. Access Modifiers

  Modifier               Meaning
  ---------------------- ---------------------------------------------------
  `public`               Accessible wherever containing type is accessible
  `private`              Containing type only
  `protected`            Containing type and derived types
  `internal`             Same assembly
  `protected internal`   Same assembly OR derived types
  `private protected`    Same assembly AND derived types

Prefer the smallest visibility that supports the required use cases.

------------------------------------------------------------------------

## 15. Composition

Composition builds behavior by combining collaborating objects.

``` csharp
public class CheckoutService
{
    private readonly IPaymentProcessor _paymentProcessor;
    private readonly INotificationSender _notificationSender;

    public CheckoutService(
        IPaymentProcessor paymentProcessor,
        INotificationSender notificationSender)
    {
        _paymentProcessor = paymentProcessor;
        _notificationSender = notificationSender;
    }
}
```

The checkout service **has a** payment processor and notification
sender. It does not need to inherit from either.

### Why composition?

-   Dependencies can be replaced.
-   Components remain focused.
-   Testing is easier.
-   Behavior can be combined without deep inheritance.

### Phase 2 completion project

Design an Order domain model:

-   `Order`, `OrderItem`, and `Customer`.
-   Protect order state with encapsulation.
-   Model payment and notification capabilities using interfaces.
-   Use inheritance only where a genuine subtype exists.
-   Demonstrate polymorphism with at least two payment or notification
    implementations.
-   Explain why composition is appropriate for service collaboration.

**You are ready for Phase 3 when:** You can explain the four OOP pillars
and choose between class, abstract class, interface, inheritance, and
composition with a clear reason.

------------------------------------------------------------------------

# Phase 3 --- Intermediate C

## 16. Generics

Generics allow reusable, type-safe types and methods.

``` csharp
public class Result<T>
{
    public bool Success { get; init; }
    public T? Data { get; init; }
    public string? Error { get; init; }
}
```

Usage:

``` csharp
Result<Product> productResult = new();
Result<Order> orderResult = new();
```

### Generic constraints

``` csharp
public class Repository<T>
    where T : class
{
}
```

Common constraints: - `class` - `struct` - `notnull` - `new()` - A base
class - An interface

### Why generics?

-   Compile-time type safety.
-   Reuse without repeated casts.
-   Better API contracts.
-   Avoids boxing for many value-type generic operations.

### Practice

Create a generic `PagedResult<T>` and a generic method that returns the
first matching item.

------------------------------------------------------------------------

## 17. Delegates and Events

### Delegate

A delegate is a type-safe reference to a method with a compatible
signature.

``` csharp
public delegate decimal DiscountCalculator(decimal amount);

public static decimal TenPercent(decimal amount)
    => amount * 0.10m;

DiscountCalculator calculator = TenPercent;
decimal discount = calculator(1000m);
```

### Built-in delegate types

-   `Action`: Method returning void.
-   `Func<T, TResult>`: Method returning a value.
-   `Predicate<T>`: Method returning bool for an input.

``` csharp
Func<decimal, decimal> addTax = amount => amount * 1.18m;
Action<string> log = message => Console.WriteLine(message);
Predicate<int> isEven = number => number % 2 == 0;
```

### Event

An event provides a publish/subscribe mechanism.

``` csharp
public class OrderNotifier
{
    public event EventHandler<int>? OrderCreated;

    public void Publish(int orderId)
    {
        OrderCreated?.Invoke(this, orderId);
    }
}
```

Subscribers:

``` csharp
notifier.OrderCreated += (_, id) =>
    Console.WriteLine($"Order {id} created");
```

Events are usually in-process notifications. They are not durable
distributed messaging.

### Practice

Publish an in-process `OrderCreated` event and subscribe a receipt
handler. Consider how subscriber exceptions should be handled.

------------------------------------------------------------------------

## 18. Lambda Expressions

A lambda is a concise anonymous function.

``` csharp
Func<int, int> square = number => number * number;
```

Common in LINQ:

``` csharp
var availableProducts = products
    .Where(product => product.StockQuantity > 0)
    .Select(product => product.Name)
    .ToList();
```

Lambdas can capture local variables (closures). Be careful when captured
state is mutable or has a longer lifetime than expected.

------------------------------------------------------------------------

## 19. LINQ

LINQ provides query operators for filtering, projection, sorting,
grouping, and joining data.

``` csharp
var summaries = products
    .Where(p => p.Price > 1000m)
    .OrderBy(p => p.Name)
    .Select(p => new
    {
        p.Id,
        p.Name,
        p.Price
    })
    .ToList();
```

### Important operators

-   `Where`: Filter.
-   `Select`: Transform/project.
-   `SelectMany`: Flatten nested sequences.
-   `OrderBy`, `ThenBy`: Sort.
-   `GroupBy`: Group.
-   `Join`: Join sequences.
-   `Any`, `All`: Boolean checks.
-   `First`, `FirstOrDefault`: First matching element.
-   `Single`, `SingleOrDefault`: Enforce at most/exactly one.
-   `Skip`, `Take`: Pagination.
-   `Count`, `Sum`, `Average`: Aggregates.

### IEnumerable vs IQueryable

-   `IEnumerable<T>` represents an enumerable sequence; LINQ-to-Objects
    commonly runs in memory.
-   `IQueryable<T>` represents a provider-backed expression that may be
    translated into SQL.
-   `ToList()` materializes the query and can move subsequent work into
    memory.

### Deferred execution

Many LINQ operators compose a query; execution occurs when the sequence
is enumerated or a terminal operator is invoked.

### Practice

Write product queries for: - Products above a price. - Products grouped
by category. - Total quantity sold per product. - Customer order
summaries. - Stable paginated results.

------------------------------------------------------------------------

## 20. Extension Methods

Extension methods add callable syntax to an existing type without
modifying or inheriting from it.

``` csharp
public static class StringExtensions
{
    public static bool HasValue(this string? value)
        => !string.IsNullOrWhiteSpace(value);
}
```

Usage:

``` csharp
bool hasName = customerName.HasValue();
```

They are static methods called using instance-style syntax. They do not
gain private access to the extended type.

Use them for cohesive, broadly useful operations rather than hiding
complex business workflows in generic extension classes.

------------------------------------------------------------------------

## 21. Records

Records are useful for data-centric types and provide value-based
equality by default.

``` csharp
public record ProductDto(
    int Id,
    string Name,
    decimal Price);
```

Two record instances with equal component values can compare equal.

``` csharp
var first = new ProductDto(1, "Laptop", 55000m);
var second = new ProductDto(1, "Laptop", 55000m);

Console.WriteLine(first == second);
```

### Record class vs record struct

-   `record` declares a reference-type record.
-   `record struct` declares a value-type record.

Records support non-destructive mutation with `with` expressions:

``` csharp
var discounted = first with { Price = 50000m };
```

A record is not automatically deeply immutable. Referenced objects
inside it can still be mutable.

### Practice

Create request and response DTOs as records. Decide whether each type
needs reference or value semantics.

------------------------------------------------------------------------

## 22. Nullable Reference Types

Nullable reference types help communicate nullability intent to the
compiler.

``` csharp
string customerName = "Aman";
string? middleName = null;
```

Use null-aware operators:

``` csharp
string displayName = middleName ?? customerName;
int? length = middleName?.Length;
```

### Best practices

-   Enable nullable context.
-   Treat warnings as useful signals.
-   Validate external input.
-   Avoid using null-forgiving `!` merely to silence warnings.
-   Use explicit result types when absence and failure have different
    meanings.

Nullable annotations do not automatically enforce non-null values at
runtime.

------------------------------------------------------------------------

## 23. Pattern Matching

Pattern matching tests a value's shape or characteristics and can make
branching clearer.

### Type pattern

``` csharp
if (payment is CardPayment cardPayment)
{
    cardPayment.Authorize();
}
```

### Property pattern

``` csharp
if (product is { StockQuantity: > 0, IsActive: true })
{
    Console.WriteLine("Available");
}
```

### Switch expression

``` csharp
string label = status switch
{
    OrderStatus.Pending => "Pending",
    OrderStatus.Paid => "Paid",
    OrderStatus.Cancelled => "Cancelled",
    _ => "Unknown"
};
```

### Practice

Use patterns to validate payment results and map order states without
deeply nested `if` statements.

### Phase 3 completion project

Create a reusable application utilities library:

-   Generic `Result<T>` and `PagedResult<T>`.
-   LINQ query helpers where they improve readability.
-   Record DTOs.
-   Nullable-safe APIs.
-   Delegates/events for in-process notifications.
-   Pattern matching for order state handling.

**You are ready for Phase 4 when:** You can write reusable generic code,
compose LINQ queries, reason about execution, and design null-aware data
contracts.

------------------------------------------------------------------------

# Phase 4 --- Advanced C

## 24. Value Types and Reference Types

### Value types

Examples: numeric primitives, `bool`, `char`, `struct`, `enum`, and
`DateTime`.

Assignment copies the value.

### Reference types

Examples: classes, arrays, delegates, and strings.

Assignment copies the reference; multiple variables may refer to the
same object.

### Important nuance

The statement "value types live on the stack and reference types live on
the heap" is not a reliable rule. A value type can be stored inline in a
heap object or array, and JIT/runtime optimizations affect actual
storage.

### Struct design

Use structs when value semantics are natural, the type is suitably
small/simple, and copying is appropriate. Immutable structs are often
easier to reason about.

``` csharp
public readonly struct Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }
}
```

------------------------------------------------------------------------

## 25. Boxing and Unboxing

Boxing converts a value type to `object` or an implemented interface
reference. Unboxing extracts the value type.

``` csharp
int number = 10;

object boxed = number;
int result = (int)boxed;
```

Boxing may allocate and add overhead. Generic collections such as
`List<int>` avoid ordinary boxing for storing integers.

### Interview focus

-   What causes boxing?
-   Why can boxing affect performance?
-   How do generics reduce boxing?
-   What is the difference between boxing and a normal reference
    assignment?

------------------------------------------------------------------------

## 26. Garbage Collection

The .NET Garbage Collector (GC) reclaims managed objects that are no
longer reachable.

### Simplified lifecycle

``` text
Object allocated
      |
      v
Object is reachable
      |
      v
References are removed
      |
      v
Object becomes unreachable
      |
      v
GC identifies reclaimable memory
      |
      v
Memory can be reused
```

### Generations

-   Generation 0: Commonly short-lived objects.
-   Generation 1: Intermediate survivors.
-   Generation 2: Longer-lived objects.
-   Large Object Heap: Large allocations, with a runtime-defined
    threshold commonly around 85,000 bytes.

Objects that survive collections may be promoted to older generations.

### Important concepts

-   Managed memory vs unmanaged resources.
-   Allocation rate.
-   Object lifetime and retention.
-   LOH allocation patterns.
-   Finalization.
-   GC pauses and throughput.
-   Memory leaks caused by objects remaining reachable.

### Best practices

-   Avoid unnecessary allocations in hot paths.
-   Do not call `GC.Collect()` routinely.
-   Avoid retaining large objects accidentally.
-   Use profiling tools to identify allocation and retention problems.
-   Dispose external resources deterministically.

------------------------------------------------------------------------

## 27. IDisposable and IAsyncDisposable

GC manages managed memory, but deterministic cleanup is required for
many external resources.

### IDisposable

``` csharp
using var stream = File.OpenRead("orders.json");
// Stream is disposed at the end of the scope.
```

A class that owns disposable resources may implement `IDisposable`.

### IAsyncDisposable

For resources requiring asynchronous cleanup:

``` csharp
await using var resource = new AsyncResource();
```

### Difference

-   `IDisposable.Dispose()` performs synchronous cleanup.
-   `IAsyncDisposable.DisposeAsync()` supports asynchronous cleanup.
-   `using` and `await using` ensure cleanup through scope exit,
    including exception paths.

Do not rely on finalizers as the normal cleanup mechanism.

------------------------------------------------------------------------

## 28. Async/Await and Task

Asynchronous programming is essential for I/O-bound work such as
database calls, HTTP requests, and file operations.

``` csharp
public async Task<Product?> GetProductAsync(
    int id,
    CancellationToken cancellationToken)
{
    return await dbContext.Products
        .FirstOrDefaultAsync(
            p => p.Id == id,
            cancellationToken);
}
```

### Task and Task`<T>`{=html}

-   `Task`: Represents an asynchronous operation.
-   `Task<T>`: Represents an asynchronous operation returning T.

### What await does

`await` asynchronously waits for an operation. While it is incomplete,
the current thread is not blocked just to wait. The compiler transforms
an async method into a state machine that resumes after the awaited
operation completes.

### I/O-bound vs CPU-bound

-   I/O-bound: Waiting for database, network, or file I/O. Use naturally
    asynchronous APIs.
-   CPU-bound: Heavy computation. Parallel execution or `Task.Run` may
    be appropriate depending on application type and workload.

`Task.Run` does not make an I/O API more asynchronous.

### Common mistakes

-   Blocking with `.Result` or `.Wait()`.
-   Forgetting to await tasks.
-   Using `async void` outside event-handler signatures.
-   Starting unbounded parallel database operations on one DbContext.
-   Ignoring cancellation.
-   Assuming `Task` always means a dedicated thread.

### CancellationToken

``` csharp
public async Task ProcessAsync(
    CancellationToken cancellationToken)
{
    await SomeIoOperationAsync(cancellationToken);
}
```

Pass cancellation through application layers when work should stop after
client disconnect, timeout, or application shutdown.

------------------------------------------------------------------------

## 29. ValueTask

`ValueTask<T>` is a value-type awaitable that can reduce allocations in
selected APIs where a result is often available synchronously.

Use `Task` by default. Use `ValueTask` only when measurements and API
semantics justify its additional usage constraints.

A `ValueTask` should generally be consumed once unless converted to a
`Task` or used according to its documented rules.

------------------------------------------------------------------------

## 30. Threading and Concurrency

### Process, thread, and task

-   Process: Running application with its own resources and address
    space.
-   Thread: Execution path within a process.
-   Task: Abstraction for work or asynchronous completion; not
    necessarily a dedicated thread.

### Concurrency vs parallelism

-   Concurrency: Multiple operations make progress in overlapping
    periods.
-   Parallelism: Multiple operations execute simultaneously.

### Race condition

A race condition occurs when results depend on unpredictable timing.

``` csharp
counter++;
```

This is not an atomic increment. Concurrent updates can be lost.

### Thread-safe state

Use synchronization or concurrency-safe primitives when shared mutable
state must be protected.

------------------------------------------------------------------------

## 31. Locks

`lock` protects a critical section from concurrent access by threads
using the same lock object.

``` csharp
private readonly object _gate = new();
private int _counter;

public void Increment()
{
    lock (_gate)
    {
        _counter++;
    }
}
```

### Best practices

-   Use a private lock object.
-   Keep the critical section short.
-   Do not `await` inside a traditional `lock`.
-   Avoid locking on `this`, strings, or publicly accessible objects.
-   Do not assume a lock protects state across multiple application
    processes or servers.

------------------------------------------------------------------------

## 32. SemaphoreSlim

`SemaphoreSlim` limits how many operations may enter a section
concurrently and supports asynchronous waiting.

``` csharp
private readonly SemaphoreSlim _semaphore = new(3);

public async Task ProcessAsync(
    CancellationToken cancellationToken)
{
    await _semaphore.WaitAsync(cancellationToken);

    try
    {
        await PerformWorkAsync(cancellationToken);
    }
    finally
    {
        _semaphore.Release();
    }
}
```

### Common use cases

-   Limit concurrent calls to an external API.
-   Bound parallel file processing.
-   Control access to a resource within one process.

A process-local semaphore does not coordinate multiple application
instances. Distributed coordination requires an appropriate shared
mechanism.

------------------------------------------------------------------------

## 33. Memory and Allocation Awareness

### Common allocation sources

-   Creating objects in hot loops.
-   Repeated string concatenation.
-   Boxing.
-   Large temporary collections.
-   Unnecessary LINQ materialization.
-   Captured closures and delegates in hot paths.
-   Repeated serialization/deserialization.

### StringBuilder

``` csharp
var builder = new StringBuilder();

foreach (var item in items)
{
    builder.Append(item.Name);
}

string result = builder.ToString();
```

Use it for repeated string construction when it provides a benefit.
Normal interpolation is clear and efficient for ordinary formatting.

### Span and Memory

-   `Span<T>` represents a contiguous region of memory and is stack-only
    (`ref struct`).
-   `ReadOnlySpan<T>` provides readonly access to a region.
-   `Memory<T>` can be stored and used in asynchronous scenarios where
    `Span<T>` cannot be retained across an await.

Use these types for measured allocation-sensitive work, not as a default
replacement for arrays and strings.

### Phase 4 completion project

Build a bounded background processing component:

-   Read jobs asynchronously.
-   Pass cancellation tokens.
-   Limit concurrency with `SemaphoreSlim`.
-   Dispose streams and other resources.
-   Protect shared state.
-   Measure allocations and throughput.
-   Test cancellation, failures, and concurrent requests.

**You are ready for Phase 5 when:** You can explain the difference
between async and parallel execution, protect shared state, manage
resources, and identify common allocation and lifetime problems.

------------------------------------------------------------------------

# Phase 5 --- Design Principles and Patterns

## 34. SOLID Overview

SOLID describes five object-oriented design principles:

-   S --- Single Responsibility Principle.
-   O --- Open/Closed Principle.
-   L --- Liskov Substitution Principle.
-   I --- Interface Segregation Principle.
-   D --- Dependency Inversion Principle.

They are design guidance, not a requirement to create an interface and
class for every operation.

------------------------------------------------------------------------

## 35. Single Responsibility Principle (SRP)

A class should have one cohesive responsibility and one main reason to
change.

### Poor design

An `OrderService` that validates orders, saves them, sends email,
generates PDFs, and calls payment providers has unrelated reasons to
change.

### Better separation

-   `OrderService`: Order business rules.
-   `IOrderRepository`: Persistence boundary.
-   `INotificationSender`: Notification capability.
-   `IInvoiceGenerator`: Invoice generation.

The goal is cohesion, not maximizing the number of classes.

------------------------------------------------------------------------

## 36. Open/Closed Principle (OCP)

Software should be open for extension but closed for unnecessary
modification of stable code.

Use interchangeable strategies when behavior varies.

``` csharp
public interface IDiscountStrategy
{
    decimal Calculate(decimal amount);
}

public class PremiumDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal amount)
        => amount * 0.10m;
}

public class VipDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal amount)
        => amount * 0.20m;
}
```

A new discount policy can be added without editing a large conditional
method.

------------------------------------------------------------------------

## 37. Liskov Substitution Principle (LSP)

A subtype should be usable wherever its base abstraction is expected
without breaking the caller's assumptions.

Do not derive a type that violates behavior promised by the base type.

For example, do not define a base `Bird.Fly()` method if some valid bird
subtypes cannot fly. Model the flying capability separately.

------------------------------------------------------------------------

## 38. Interface Segregation Principle (ISP)

Clients should not depend on methods they do not use.

Instead of one large worker interface with unrelated methods, create
focused capabilities such as `IWorkable`, `IMealConsumer`, or
`IReportReader`.

Use focused contracts where they reduce irrelevant dependencies.

------------------------------------------------------------------------

## 39. Dependency Inversion Principle (DIP)

High-level business policy should depend on abstractions rather than
directly depending on infrastructure details.

``` csharp
public interface IOrderRepository
{
    Task AddAsync(Order order, CancellationToken cancellationToken);
}

public class OrderService
{
    private readonly IOrderRepository _repository;

    public OrderService(IOrderRepository repository)
    {
        _repository = repository;
    }
}
```

### DIP vs Dependency Injection

-   DIP is a design principle about dependency direction.
-   Dependency Injection is a technique for supplying dependencies from
    outside.
-   DI is one way to implement DIP; they are not interchangeable terms.

------------------------------------------------------------------------

## 40. DRY, KISS, and YAGNI

### DRY --- Don't Repeat Yourself

Avoid duplicating the same knowledge or business rule in multiple
places.

### KISS --- Keep It Simple

Prefer the simplest design that correctly solves the actual problem.

### YAGNI --- You Aren't Gonna Need It

Do not build speculative features or abstraction layers before there is
a real requirement.

These principles work together with SOLID. Avoid turning them into rigid
rules that produce unnecessary abstractions.

------------------------------------------------------------------------

## 41. Composition over Inheritance

Use composition to combine collaborators and capabilities. Use
inheritance for genuine substitutable subtype relationships.

Example: `CheckoutService` has an `IPaymentProcessor`; it should not
inherit from a payment processor.

------------------------------------------------------------------------

## 42. Factory Pattern

A factory centralizes object creation or implementation selection.

``` csharp
public interface INotificationSender
{
    Task SendAsync(string message);
}

public class NotificationFactory
{
    public INotificationSender Create(string channel)
    {
        return channel switch
        {
            "Email" => new EmailSender(),
            "Sms" => new SmsSender(),
            _ => throw new ArgumentException("Unsupported channel")
        };
    }
}
```

This is illustrative. In ASP.NET Core, DI registration or keyed services
may be more appropriate depending on the use case.

------------------------------------------------------------------------

## 43. Strategy Pattern

Strategy encapsulates interchangeable algorithms behind a common
interface.

Use it for: - Discounts. - Shipping calculations. - Payment
processing. - Tax rules. - Export formats.

The caller depends on the strategy contract rather than embedding every
algorithm in a large conditional statement.

------------------------------------------------------------------------

## 44. Repository Pattern

Repository provides a focused data-access abstraction, often around
domain-specific queries or aggregates.

EF Core's `DbContext` and `DbSet` already provide unit-of-work and
repository-like capabilities. Add a custom repository when it adds a
meaningful domain boundary or query abstraction, not merely to forward
every EF method.

------------------------------------------------------------------------

## 45. Unit of Work Pattern

Unit of Work coordinates changes that should be committed together.

EF Core's `DbContext` already tracks changes and saves them through
`SaveChanges`. A second generic Unit of Work layer is not automatically
necessary.

------------------------------------------------------------------------

## 46. Decorator Pattern

Decorator wraps an object and adds behavior while preserving its
interface.

Common uses: - Logging. - Caching. - Metrics. - Retry policies. -
Authorization checks.

Decorators should preserve the underlying contract and be composed
carefully through DI.

------------------------------------------------------------------------

## 47. Adapter Pattern

Adapter translates one interface into another expected by the
application.

Example: Wrap an external payment provider SDK behind the application's
own `IPaymentProcessor` contract. The application then avoids spreading
provider-specific types throughout business logic.

------------------------------------------------------------------------

## 48. Observer Pattern

Observer allows subscribers to receive notifications from a publisher.

C# events support in-process observer behavior. For reliable
cross-process communication, use durable messaging and appropriate
delivery/retry strategies.

------------------------------------------------------------------------

## 49. State Pattern

State pattern models behavior that changes according to an object's
current state.

An order might transition:

``` text
Pending -> Confirmed -> Shipped -> Delivered
    |
    +------> Cancelled (when allowed)
```

For a small state machine, an enum with validated transition methods may
be sufficient. Use separate state objects when each state has
substantial distinct behavior.

### Phase 5 completion project

Refactor the Order Management application:

-   Separate business rules from persistence and external services.
-   Introduce interfaces only at meaningful boundaries.
-   Add discount and shipping strategies.
-   Adapt an external payment SDK behind an application interface.
-   Decorate a service with logging or caching.
-   Enforce valid order state transitions.
-   Explain which SOLID principle each design decision supports.

**You are ready for Phase 6 when:** You can explain why a pattern is
appropriate, when it adds unnecessary complexity, and how the design
remains testable.

------------------------------------------------------------------------

# Phase 6 --- Apply C# in .NET

## 50. Understand the .NET Platform

C# is the language; .NET is the development platform and runtime
ecosystem.

### Important components

-   C# compiler.
-   Intermediate Language (IL).
-   .NET runtime (CoreCLR in common deployments).
-   JIT or supported ahead-of-time compilation.
-   Base Class Library.
-   .NET SDK and CLI.
-   Application frameworks such as ASP.NET Core.
-   Data-access libraries such as EF Core.

### Application execution overview

``` text
C# source
   |
   v
Compiler
   |
   v
IL + metadata in assemblies
   |
   v
.NET runtime
   |
   v
JIT / AOT compilation as applicable
   |
   v
Native execution
```

------------------------------------------------------------------------

## 51. Dependency Injection (DI)

DI supplies a class's dependencies from outside instead of having the
class construct infrastructure dependencies itself.

### Constructor injection

``` csharp
public class OrderService
{
    private readonly IOrderRepository _repository;

    public OrderService(IOrderRepository repository)
    {
        _repository = repository;
    }
}
```

### Register services

``` csharp
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<OrderService>();
```

### Service lifetimes

  -----------------------------------------------------------------------
  Lifetime                Meaning                 Typical example
  ----------------------- ----------------------- -----------------------
  Transient               New instance each       Lightweight stateless
                          resolution              service

  Scoped                  One instance per scope  EF Core DbContext

  Singleton               One instance for        Thread-safe shared
                          container lifetime      service
  -----------------------------------------------------------------------

### Lifetime pitfalls

-   Do not inject a scoped dependency directly into a singleton.
-   Singletons must be safe for concurrent use.
-   Do not store request-specific mutable state in singleton services.
-   Keep service constructors focused and avoid huge dependency lists.

### Practice

Register repository, service, and notification implementations. Resolve
them through constructor injection.

------------------------------------------------------------------------

## 52. ASP.NET Core Web API

ASP.NET Core provides a framework for building HTTP services and web
applications.

### Request pipeline

``` text
HTTP Request
     |
     v
Exception handling
     |
     v
HTTPS / routing
     |
     v
Authentication
     |
     v
Authorization
     |
     v
Endpoint / Controller
     |
     v
Application service
     |
     v
Response
```

The exact middleware order matters. Authentication should run before
authorization. Middleware should be placed according to the behavior it
needs to observe.

### Minimal API example

``` csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();
```

### Controller example

``` csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    private readonly ProductService _service;

    public ProductsController(ProductService service)
    {
        _service = service;
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductDto>> Get(
        int id,
        CancellationToken cancellationToken)
    {
        var product = await _service.GetByIdAsync(
            id,
            cancellationToken);

        if (product is null)
            return NotFound();

        return Ok(product);
    }
}
```

### HTTP methods

-   GET: Retrieve a resource.
-   POST: Create or initiate an operation.
-   PUT: Replace a resource representation.
-   PATCH: Partially update a resource.
-   DELETE: Delete a resource.

Use status codes consistently: 200, 201, 204, 400, 401, 403, 404, 409,
and 500 have distinct meanings.

### API fundamentals to master

-   Routing and model binding.
-   Request validation.
-   DTOs and serialization.
-   HTTP status codes.
-   Middleware and filters.
-   Dependency Injection.
-   Cancellation.
-   Error handling and Problem Details.
-   Pagination, filtering, and sorting.
-   API versioning strategy.
-   OpenAPI documentation.

------------------------------------------------------------------------

## 53. Entity Framework Core

EF Core is an ORM that maps .NET entities and LINQ queries to relational
database operations.

### DbContext

``` csharp
public class ShoppingDbContext : DbContext
{
    public ShoppingDbContext(
        DbContextOptions<ShoppingDbContext> options)
        : base(options)
    {
    }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
}
```

### Registration

``` csharp
builder.Services.AddDbContext<ShoppingDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("ShoppingDb")));
```

### Core EF Core topics

-   Entity mapping and keys.
-   DbContext and DbSet.
-   CRUD operations.
-   Change tracking.
-   Tracking vs no-tracking.
-   LINQ translation.
-   Projection.
-   Relationships and navigation properties.
-   Eager, explicit, and lazy loading.
-   Migrations.
-   Transactions.
-   Optimistic concurrency and rowversion.
-   Raw SQL.
-   Global query filters.
-   Performance diagnostics.

### Production rules

-   DbContext is not thread-safe.
-   Keep context lifetime short.
-   Project only the data needed.
-   Avoid N+1 queries.
-   Inspect generated SQL.
-   Test relational behavior against a relational database.
-   Plan production migrations deliberately.

------------------------------------------------------------------------

## 54. SQL Server

SQL Server is a relational database management system.

### SQL fundamentals

-   Tables, rows, columns.
-   Primary keys and foreign keys.
-   Constraints.
-   SELECT, INSERT, UPDATE, DELETE.
-   Joins and aggregates.
-   Normalization.
-   Indexes.
-   Transactions and ACID.
-   Isolation levels and locks.
-   Stored procedures.
-   Execution plans.

### Performance topics

-   Clustered and nonclustered indexes.
-   Composite index order.
-   Sargable predicates.
-   Statistics and cardinality estimates.
-   Logical reads.
-   Blocking and deadlocks.
-   Query plan analysis.
-   Parameterized SQL.

### Practice

Create a Shopping database and implement customer, product, order, and
order-item tables. Use EF Core migrations to manage schema changes and
compare LINQ-generated SQL with manually written SQL.

------------------------------------------------------------------------

## 55. Logging and Configuration

### Configuration

ASP.NET Core configuration can come from: - `appsettings.json`. -
Environment-specific JSON files. - Environment variables. - Command-line
arguments. - Secret providers.

### Options pattern

``` csharp
public sealed class PaymentOptions
{
    public string BaseUrl { get; set; } = "";
    public int TimeoutSeconds { get; set; }
}
```

Register:

``` csharp
builder.Services.Configure<PaymentOptions>(
    builder.Configuration.GetSection("Payment"));
```

Use options validation and startup validation where configuration is
required.

### Structured logging

``` csharp
logger.LogInformation(
    "Order {OrderId} created for customer {CustomerId}",
    orderId,
    customerId);
```

Use structured properties rather than building every message through
string concatenation.

### Production logging principles

-   Include correlation/trace identifiers.
-   Avoid logging passwords, tokens, and sensitive personal data.
-   Use appropriate log levels.
-   Avoid duplicate exception logging.
-   Centralize logs where operationally appropriate.
-   Monitor errors, latency, and dependency failures.

------------------------------------------------------------------------

## 56. Authentication and Authorization

### Authentication

Authentication answers: **Who is the caller?**

### Authorization

Authorization answers: **What is the caller allowed to do?**

### Common approaches

-   Cookie authentication for suitable browser applications.
-   JWT bearer authentication for APIs and distributed clients.
-   OAuth 2.0 / OpenID Connect for delegated identity and sign-in flows.
-   Role-based authorization.
-   Claims-based authorization.
-   Policy-based authorization.

### Controller example

``` csharp
[Authorize]
[HttpGet("profile")]
public IActionResult GetProfile()
{
    return Ok();
}
```

Policy example:

``` csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanManageProducts",
        policy => policy.RequireClaim("permission", "products.manage"));
});
```

### Security rules

-   Validate issuer, audience, signature, and lifetime for bearer
    tokens.
-   Use HTTPS.
-   Store signing keys and secrets securely.
-   Apply least privilege.
-   Do not trust client-supplied user or tenant IDs.
-   Enforce authorization on sensitive resources, not only at the UI.
-   Use established identity libraries and flows rather than inventing
    authentication protocols.

------------------------------------------------------------------------

## 57. Testing

A production application needs multiple test levels.

### Unit tests

Test a focused unit of behavior, often with dependencies replaced by
test doubles.

Examples: - Discount calculation. - Order state transitions. - Quantity
validation. - Shipping strategy.

### Integration tests

Test components working together: - API endpoint and DI. - Database
persistence. - Authentication and authorization. - Serialization and
validation. - Transactions and concurrency.

### End-to-end tests

Test a complete user workflow through the application's public
interface.

### Test double terminology

-   Dummy: Passed but not used.
-   Stub: Returns predefined data.
-   Fake: Simplified working implementation.
-   Mock: Verifies expected interactions.
-   Spy: Records calls for assertions.

### Example xUnit test

``` csharp
[Fact]
public void CalculateTotal_ReturnsPriceTimesQuantity()
{
    decimal result = OrderCalculator.Calculate(100m, 3);

    Assert.Equal(300m, result);
}
```

### Testing rules

-   Test behavior, not private implementation details.
-   Include edge cases and failure paths.
-   Use a real relational test database for provider-specific behavior.
-   Do not assume EF Core InMemory behaves like SQL Server.
-   Make tests deterministic and independent.

------------------------------------------------------------------------

## 58. Performance and Deployment

### Application performance

Measure: - Request latency. - Throughput. - CPU and memory. - Allocation
rate and GC activity. - Database query duration. - External dependency
latency. - Error rate.

Optimize based on evidence, not assumptions.

### API performance practices

-   Use async I/O.
-   Add pagination.
-   Avoid unnecessary payload fields.
-   Cache suitable read-heavy data.
-   Use compression where appropriate.
-   Configure outbound HTTP clients correctly.
-   Apply rate limiting when needed.
-   Avoid unbounded parallel work.

### Database performance practices

-   Project only needed columns.
-   Use suitable indexes.
-   Avoid N+1 queries.
-   Inspect SQL and execution plans.
-   Keep transactions short.
-   Monitor connection pool pressure.

### Deployment concepts

-   Build and publish the application.
-   Configure environment-specific settings.
-   Store secrets outside source control.
-   Apply database migrations through a controlled process.
-   Configure health checks.
-   Use structured logs and metrics.
-   Monitor and alert on failures.
-   Have rollback and recovery procedures.

### Docker overview

A container packages the application and its runtime dependencies into a
deployable image. The database may run in a separate container or
managed database service.

Learn: - Dockerfile. - Image and container. - Ports and environment
variables. - Volumes. - Docker Compose for local multi-service
development. - Health checks. - Container logs. - Non-root execution and
image hardening.

### CI/CD overview

A typical pipeline:

``` text
Commit / Pull Request
        |
        v
Restore dependencies
        |
        v
Build
        |
        v
Run unit tests
        |
        v
Run integration / security checks
        |
        v
Publish artifact or image
        |
        v
Deploy to environment
        |
        v
Health verification
        |
        v
Monitor
```

### Phase 6 completion project

Build and deploy an Order Management Web API:

-   ASP.NET Core controllers or minimal APIs.
-   DI with clear service lifetimes.
-   EF Core and SQL Server.
-   DTOs, validation, and consistent error responses.
-   Authentication and policy-based authorization.
-   Structured logging and configuration.
-   Unit and integration tests.
-   Pagination and query optimization.
-   Dockerized deployment.
-   Health checks and operational monitoring.

**You are ready for production-level work when:** You can build the API,
secure it, test it, inspect its SQL, deploy it, monitor it, and explain
how it behaves under failure and load.

------------------------------------------------------------------------

# PART 7 --- CAPSTONE PROJECT: ORDER MANAGEMENT API

## 59. Functional Requirements

Build an API with these modules:

### Customers

-   Create customer.
-   Get customer details.
-   Update customer.
-   Deactivate customer.

### Products

-   Create product.
-   Search and filter products.
-   Update price and stock.
-   Manage categories.

### Orders

-   Create order.
-   Add order items.
-   Confirm or cancel order.
-   Retrieve order history.
-   View order details.

### Payments

-   Initiate payment through an abstraction.
-   Record payment outcome.
-   Handle failure and retry safely.
-   Avoid duplicate payment processing.

### Notifications

-   Send order confirmation.
-   Notify on payment result.
-   Record notification status.

## 60. Suggested Architecture

``` text
src/
  Shopping.Api/
    Controllers/
    Middleware/
    Contracts/

  Shopping.Application/
    Orders/
    Products/
    Customers/
    Abstractions/

  Shopping.Domain/
    Entities/
    Enums/
    ValueObjects/
    Exceptions/

  Shopping.Infrastructure/
    Persistence/
    Repositories/
    Payments/
    Notifications/

tests/
  Shopping.UnitTests/
  Shopping.IntegrationTests/
```

This is one possible organization. A smaller application may use fewer
projects and folders. Choose boundaries based on actual complexity and
team needs.

## 61. Important Production Scenarios

Implement and test:

1.  Two customers attempt to buy the last unit of stock.
2.  A client retries order creation after a network timeout.
3.  Payment succeeds but the API process fails before recording the
    result.
4.  A notification provider is unavailable.
5.  A user attempts to access another customer's order.
6.  A database migration fails during deployment.
7.  A slow query causes API latency.
8.  A client disconnects while a request is running.
9.  A background worker processes the same message twice.
10. A new application version is deployed while old instances are still
    serving requests.

For each scenario, document: - Expected behavior. - Failure mode. - Data
consistency requirement. - Retry or recovery strategy. - Logging and
monitoring signals. - Automated test.

------------------------------------------------------------------------

# PART 8 --- INTERVIEW PREPARATION CHECKLIST

## 62. C# Fundamentals

-   [ ] Value types vs reference types.
-   [ ] `var`, `object`, and `dynamic`.
-   [ ] Nullable value and reference types.
-   [ ] Methods, overloads, and parameter modifiers.
-   [ ] Arrays and collection selection.
-   [ ] Exception handling and custom exceptions.
-   [ ] Classes, properties, and constructors.

## 63. OOP

-   [ ] Encapsulation with a real business invariant.
-   [ ] Abstraction using an interface.
-   [ ] Inheritance and its limitations.
-   [ ] Runtime polymorphism.
-   [ ] Abstract class vs interface.
-   [ ] Access modifiers.
-   [ ] Composition vs inheritance.

## 64. Intermediate C

-   [ ] Generics and constraints.
-   [ ] Delegates, events, Action, and Func.
-   [ ] Lambda expressions and closures.
-   [ ] LINQ operators.
-   [ ] IEnumerable vs IQueryable.
-   [ ] Deferred execution.
-   [ ] Extension methods.
-   [ ] Records and value equality.
-   [ ] Nullable reference types.
-   [ ] Pattern matching.

## 65. Advanced C

-   [ ] Boxing and unboxing.
-   [ ] GC generations and LOH.
-   [ ] IDisposable and IAsyncDisposable.
-   [ ] Task and Task`<T>`{=html}.
-   [ ] Async state machine at a conceptual level.
-   [ ] CancellationToken.
-   [ ] ValueTask trade-offs.
-   [ ] Race conditions.
-   [ ] Lock and SemaphoreSlim.
-   [ ] Allocation and memory profiling.

## 66. Design

-   [ ] All five SOLID principles.
-   [ ] DRY, KISS, and YAGNI.
-   [ ] Composition over inheritance.
-   [ ] Factory and Strategy.
-   [ ] Repository and Unit of Work.
-   [ ] Decorator and Adapter.
-   [ ] Observer and State.
-   [ ] Explain when not to use a pattern.

## 67. .NET Production

-   [ ] DI lifetimes and captive dependency risk.
-   [ ] ASP.NET Core middleware order.
-   [ ] REST API design and status codes.
-   [ ] EF Core tracking and query translation.
-   [ ] SQL joins, indexes, and transactions.
-   [ ] Authentication and authorization.
-   [ ] Logging and configuration.
-   [ ] Unit and integration testing.
-   [ ] Performance profiling.
-   [ ] Docker, CI/CD, deployment, and monitoring.

------------------------------------------------------------------------

# PART 9 --- HOW TO EXPLAIN TOPICS IN SENIOR INTERVIEWS

For every topic, prepare an answer in this order:

1.  **Definition:** What is it?
2.  **Problem:** Why do we need it?
3.  **Internal behavior:** How does it work?
4.  **Example:** Show a small C# example.
5.  **Production use:** Where have you applied it?
6.  **Trade-offs:** What are its limitations?
7.  **Failure case:** What can go wrong?
8.  **Alternatives:** What else could solve the problem?

### Example: Dependency Injection

-   Definition: Supplying dependencies from outside a class.
-   Problem: Avoids classes constructing tightly coupled infrastructure
    dependencies.
-   Internal behavior: The DI container resolves registered services and
    manages configured lifetimes.
-   Example: Inject `IOrderRepository` into `OrderService`.
-   Production use: Replace SQL repository with a test implementation.
-   Trade-off: Incorrect lifetimes can cause disposed dependencies or
    shared mutable state.
-   Failure case: Injecting scoped DbContext directly into a singleton.
-   Alternative: Manual composition at the application composition root
    for very small systems.

### Example: EF Core AsNoTracking

-   Definition: Query entities without normal change tracking.
-   Problem: Reduces tracking overhead for suitable read-only queries.
-   Internal behavior: Returned entities are not registered for normal
    context change tracking.
-   Example: Product listing endpoint.
-   Production use: Read-heavy search and listing APIs.
-   Trade-off: Changes to those entities are not automatically persisted
    through tracked state.
-   Failure case: Expecting a no-tracking entity to be updated by
    SaveChanges without attaching or otherwise updating it.
-   Alternative: A tracking query when the loaded entity will be
    modified.

------------------------------------------------------------------------

# PART 10 --- FINAL REVISION SUMMARY

## Phase 1: C# Fundamentals

Understand the language building blocks: types, variables, methods,
control flow, collections, exceptions, classes, properties, and
constructors.

## Phase 2: OOP

Use encapsulation to protect state, abstraction to hide implementation
details, inheritance for valid subtype relationships, polymorphism for
interchangeable behavior, and composition for collaboration.

## Phase 3: Intermediate C

Use generics for type-safe reuse, delegates and events for callbacks and
notifications, lambdas and LINQ for queries, records for data-centric
types, nullable annotations for null intent, and pattern matching for
clear branching.

## Phase 4: Advanced C

Understand value/reference semantics, boxing, garbage collection,
deterministic resource cleanup, asynchronous execution, tasks,
concurrency, synchronization, and memory allocation.

## Phase 5: Design Principles and Patterns

Apply SOLID, DRY, KISS, and YAGNI. Use Factory, Strategy, Repository,
Unit of Work, Decorator, Adapter, Observer, and State only when they
solve a real design problem.

## Phase 6: Apply C# in .NET

Use DI, ASP.NET Core, EF Core, SQL Server, logging, configuration,
authentication, authorization, testing, performance engineering, and
deployment to build a complete production application.

## Final mental model

``` text
C# Language
    |
    +-- Fundamentals
    +-- OOP
    +-- Intermediate Features
    +-- Runtime, Memory and Concurrency
    +-- SOLID and Design Patterns
             |
             v
          .NET Platform
             |
             +-- Dependency Injection
             +-- ASP.NET Core Web API
             +-- Entity Framework Core
             +-- SQL Server
             +-- Security and Testing
             +-- Performance and Deployment
                       |
                       v
              Production Application
```

**The goal is not to memorize every API. The goal is to understand the
concepts, make sound design decisions, implement them correctly, test
failure cases, and explain the trade-offs.**

