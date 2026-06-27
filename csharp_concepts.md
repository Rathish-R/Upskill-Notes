
# 📘 C# — Upskill 

## Concepts Covered

-  async and await

- Task and Task<T>

-  ConfigureAwait

- CancellationToken

-  LINQ — deferred execution

- LINQ — common pitfalls and traps
-  IEnumerable
-  IQueryable
-  Value types
-  Reference types
-  ref keyword
- out keyword
- in keyword
- Generics
- Generic constraints
- Delegates
-  Func and Action
- Events
- Garbage Collector (GC)
-  IDisposable
- Finalizers
- using statement and using declaration
  
-  Covariance
-  Contravariance
-  Records
-  Readonly structs
-  Immutability patterns
- Pattern matching
- Switch expressions
- Property patterns
-  Span<T>
-  Memory<T>
- Nullable reference types
- Exception handling best practices
- String interning and string pooling
- Structs vs Classe
-  Expression trees
- Reflection
- Dynamic types
-  Unsafe code and pointers
-  Iterators and yield return
-  Extension methods
- Anonymous types
-  Tuples and ValueTuple

---
## 📝 Notes


### async and await

  

- Synchronous code **blocks** the thread until the operation completes.

- Asynchronous code using async/await **frees the thread** to handle other work while waiting — it does NOT create a new thread.

-  `async` keyword marks a method as asynchronous.

-  `await` suspends the method at that point and returns control to the caller until the awaited task completes.

- Best used for **I/O-bound operations** (DB calls, API calls, file reads).

  

**Common interview trap:** async/await does NOT create new threads. It releases the current thread back to the thread pool while waiting.

  

---

  

### Task and Task\<T\>

  

-  `Task` represents an asynchronous operation with no return value (equivalent to async void, but safer).

-  `Task<T>` represents an asynchronous operation that returns a value of type T.

- Every async method should return `Task` or `Task<T>`.

-  `async void` exists but should **only** be used for event handlers — exceptions from it cannot be caught by the caller and it cannot be awaited.

  

---

  

### ConfigureAwait

  

-  `ConfigureAwait(true)` (default) — after the await completes, resumes on the **same synchronization context** (e.g. UI thread in WPF, request context in older ASP.NET).

-  `ConfigureAwait(false)` — after the await completes, resumes on **any available thread pool thread**. Does not capture the synchronization context.

- Use `ConfigureAwait(false)` in **library code and ASP.NET Core** for better performance.

- Use `ConfigureAwait(true)` in **UI apps** where you need to update UI elements on the UI thread.

  

**Common interview trap:** ConfigureAwait does NOT create new threads. It controls which thread resumes execution after the await.

  

---

  

### CancellationToken

  

- A mechanism to **cooperatively cancel** an asynchronous operation safely.

- Created from `CancellationTokenSource` — call `.Cancel()` or `.CancelAfter()` on the source to trigger cancellation.

-  `CancellationToken` is the read-only signal passed around to methods.

- Cancellation is **cooperative** — the method must check the token and stop itself. It is not forceful.

- Two ways to check inside a method:

-  `token.ThrowIfCancellationRequested()` — throws `OperationCanceledException`

-  `token.IsCancellationRequested` — returns true/false, handle manually

- Built-in methods like `Task.Delay(ms, token)` and EF Core's `ToListAsync(token)` check the token internally.

- In ASP.NET Core, the framework automatically cancels the token when a client disconnects — prevents wasted DB or API calls.

- Catch `OperationCanceledException`  **separately** from general exceptions — cancellation is expected flow, not an error.

- In ASP.NET Core controller actions, you typically don't need to catch it — the framework handles it.

  

```csharp

var  cts = new  CancellationTokenSource();

cts.CancelAfter(TimeSpan.FromSeconds(3));

public  async  Task  DoWorkAsync(CancellationToken  cancellationToken)
{
	for (int  i = 0; i < 100; i++)
	{
		cancellationToken.ThrowIfCancellationRequested();
		await  Task.Delay(100, cancellationToken);
	}
}
	
```

  

---

  

### LINQ — Deferred Execution

  

- A LINQ query is **not executed when declared** — it's just a set of instructions.

- Execution is triggered by:

- Iterating with `foreach`

- Calling `ToList()`, `ToArray()`, `ToDictionary()`

- Calling `Count()`, `First()`, `Single()`, `Any()`, `Max()`, `Min()`

- Before execution, the query is an **expression tree or iterator** — no data, no DB call.

- If the underlying data changes between declaration and execution, the query reflects the **new data**.

  

```csharp

var  numbers = new  List<int> { 1, 2, 3 };
var  query = numbers.Where(n => n > 1); // not executed yet
numbers.Add(10);
foreach (var  n  in  query) // executes NOW — includes 10
Console.WriteLine(n); // prints 2, 3, 10

```

  

---

  

### LINQ — Common Pitfalls and Traps

  

**1. Multiple Enumeration**

- Iterating an `IEnumerable` more than once re-executes the entire query each time.

- If backed by a DB, each enumeration = a separate DB call.

- Fix: call `ToList()` once and reuse the result.

  

```csharp

// ❌ Bad — two DB calls

var  users = dbContext.Users.Where(u => u.IsActive);
var  count = users.Count();
var  list = users.ToList();
// ✅ Good — one DB call
var  users = dbContext.Users.Where(u => u.IsActive).ToList();
var  count = users.Count;

```

  

**2. Modifying a collection during iteration**

- Throws `InvalidOperationException` — collections track a version counter.

- Fix: iterate over a copy with `ToList()` or use `RemoveAll()`.

  

```csharp

// ❌ Bad

foreach (var  user  in  users)
if (user == "Bob") users.Remove(user);
// ✅ Good
foreach (var  user  in  users.ToList())
if (user == "Bob") users.Remove(user);

```

  

**3. Select() vs SelectMany()**

-  `Select()` on nested collections returns `IEnumerable<IEnumerable<T>>` — a list of lists.

-  `SelectMany()` projects and flattens into a single `IEnumerable<T>`.

  

```csharp

var  withSelect = orders.Select(o => o.Items); // list of lists
var  withSelectMany = orders.SelectMany(o => o.Items); // flat list

```

  

**4. FirstOrDefault() vs SingleOrDefault()**

-  `FirstOrDefault()` — returns first match or default. Use when multiple matches expected.

-  `SingleOrDefault()` — throws if more than one match. Use when exactly one result expected (e.g. find by ID).

-  `First()` / `Single()` — throw if no match found.

-  `FirstOrDefault()` / `SingleOrDefault()` — return default (null / 0) if no match.

  

---

  

### IEnumerable and IQueryable

  

**IEnumerable\<T\>**

- Interface that enables forward-only iteration over an **in-memory** collection.

- Exposes a single method — `GetEnumerator()`.

- LINQ operators applied to `IEnumerable` filter **in memory** — all data is loaded first.

- Use for in-memory collections like List, Array, Dictionary.

- Inefficient for DB queries on large datasets.

  

**IQueryable\<T\>**

- Extends `IEnumerable<T>` — designed for querying **external data sources** like databases.

- Builds an **expression tree** that the query provider (EF Core) translates into SQL.

- Filtering, ordering, and paging happen **at the database** — only required data is returned.

- Use when querying a database.

  

**Key difference — where filtering happens:**

```csharp

// IEnumerable — loads ALL rows, filters in memory
IEnumerable<User> users = dbContext.Users;
var  result = users.Where(u => u.IsActive).ToList();
// SQL: SELECT * FROM Users
// IQueryable — filters at DB level
IQueryable<User> users = dbContext.Users;
var  result = users.Where(u => u.IsActive).ToList();

// SQL: SELECT * FROM Users WHERE IsActive = 1

```

  

**Repository trap — returning IEnumerable breaks caller filters:**

```csharp

// ❌ Bad — caller's Where() runs in memory

public  IEnumerable<User> GetUsers() => dbContext.Users;
// ✅ Good — caller's Where() translates to SQL
public  IQueryable<User> GetUsers() => dbContext.Users;

```

  

**Paging is also broken with IEnumerable:**

```csharp

// ❌ IEnumerable — loads all rows, then skips/takes in memory

GetUsers().Skip(0).Take(10).ToList();
// ✅ IQueryable — paging happens in DB

GetUsers().Skip(0).Take(10).ToList();

// SQL: SELECT * FROM Users OFFSET 0 ROWS FETCH NEXT 10 ROWS

```

### Value Types and Reference Types

  

-  **Value types** stored directly on the **stack**, passed by value.

- Changes inside a method don't affect the original variable.

- Examples: `int`, `bool`, `char`, `double`, `struct`, `enum`, `DateTime`, `Guid`

-  **Reference types** store the object on the **heap**, reference (pointer) on the stack.

- Changes inside a method affect the original variable.

- Examples: `string`, arrays, classes, delegates, collections

-  `string` is a reference type but behaves like a value type due to **immutability** — every modification creates a new string.

- Value types can't be null by default — use `int?`, `bool?` (`Nullable<T>`) to make them nullable.

  

---

  

### ref, out, in Keywords

  

| Keyword | Must initialize before? | Method can modify? | Passed by |

|---|---|---|---|

| `ref` | ✅ Yes | ✅ Yes | Reference |

| `out` | ❌ No | ✅ Yes (must assign) | Reference |

| `in` | ✅ Yes | ❌ No (read-only) | Reference |

  

**ref:**

- Passes argument by reference regardless of type.

- Variable must be initialized before passing.

- Both caller and method must use the `ref` keyword explicitly.

- With reference types, `ref` also allows reassigning the variable to point to a new object.

  

**out:**

- Passes by reference, variable doesn't need to be initialized before passing.

- Method MUST assign the `out` parameter before returning — compiler enforces this.

- Most common use: `int.TryParse(input, out int result)`

  

**in:**

- Passes by reference but read-only — method cannot modify the value.

- Main use case: **performance with large structs** — avoids copying on every method call.

  

```csharp

// ref

int  number = 10;

void  Double(ref  int  value) { value = value * 2; }

Double(ref  number); // number is now 20

// out

if (int.TryParse("123", out  int  result))

Console.WriteLine(result); // 123
// in
void  Process(in  LargeStruct  s) { } // no copy, read-only

```

### Generics

  

- Allow defining classes, methods, interfaces, and delegates with a type placeholder `<T>`.

- Type is specified and resolved at **compile time** — no runtime performance cost.

- Provide **type safety** without boxing or casting.

- Before generics, `ArrayList` stored everything as `object` — required boxing (value type → object) and unsafe casting back. Both expensive and error-prone.

-  `T` is a convention — can use `TKey`, `TValue`, `TEntity` etc. for clarity.

  

```csharp

// ❌ Before generics — boxing, unsafe casting

ArrayList  list = new  ArrayList();

list.Add(1); // boxing

int  val = (int)list[0]; // unboxing + cast — can throw at runtime

// ✅ With generics — type safe, no boxing

List<int> list = new  List<int>();

list.Add(1);

int  val = list[0]; // no cast needed

```

  

---

  

### Generic Constraints

  

- Restrict which types can be used as a type argument.

- Allow the compiler to know more about T — enabling you to call specific methods or use specific features.

  

| Constraint | Meaning |

|---|---|

| `where T : class` | T must be a reference type |

| `where T : struct` | T must be a value type |

| `where T : new()` | T must have a parameterless constructor |

| `where T : BaseClass` | T must inherit from BaseClass |

| `where T : IInterface` | T must implement the interface |

| `where T : U` | T must be or derive from another type parameter U |

  

Multiple constraints can be combined:

```csharp

where  T : class, IComparable, new()

```

  

**Why constraints matter:**

```csharp

// Without constraint — can't access .Name, compiler doesn't know what T is

public  void  Print<T>(T  obj) { Console.WriteLine(obj.Name); } // ❌

// With constraint — compiler knows T has .Name

public  void  Print<T>(T  obj) where  T : IHasName

{ Console.WriteLine(obj.Name); } // ✅

// new() constraint — allows instantiation inside method

public  T  Create<T>() where  T : new()

{ return  new  T(); } // ✅

```

  

### Predicates, IDisposable & the `using` statement

  

**Predicates:**

-  `Predicate<T>` takes exactly one argument and returns `bool`

-  `Func<T, bool>` is functionally identical — both take one arg, return bool

-  `Predicate<T>` is a legacy type from early .NET, found in older APIs like `List.Find()` and `List.RemoveAll()`

- Modern code prefers `Func<T, bool>` because LINQ uses `Func` throughout

- It's `Func` that supports up to 16 parameters, not `Predicate`

  

**IDisposable:**

- Use when your class directly holds unmanaged resources — file handles, DB connections, streams, sockets

- Use when your class owns another `IDisposable` as a field

- Don't add it everywhere — it's a contract that tells consumers they must dispose the object

- GC won't reliably clean up unmanaged resources — finalisers are non-deterministic and slow

  

**The `using` statement:**

- Both `using` block and `using` declaration dispose even if an exception is thrown

-  `using` block — disposes at the closing brace, gives precise narrow scope

-  `using` declaration — disposes at the end of the enclosing method scope, cleaner syntax but wider scope

- Prefer `using` block when you want to release resources as early as possible

  

**The full Dispose pattern:**

```csharp

public  class  MyResource : IDisposable
{
private  bool  _disposed = false;

protected  virtual  void  Dispose(bool  disposing)
{
if (_disposed) return;
if (disposing)
{
// free managed resources
}
// free unmanaged resources

_disposed = true;
}

public  void  Dispose()
{
Dispose(true);
GC.SuppressFinalize(this);
}

~MyResource()
{
Dispose(false); // safety net
}
}

```

 
**Key points:**

-  `_disposed` flag — guards against double disposal

-  `protected virtual Dispose(bool)` — allows subclasses to hook into disposal safely

-  `GC.SuppressFinalize(this)` — skips the finaliser once disposal is done, avoids wasted GC cycle

- Finaliser `~MyResource()` — safety net if someone forgets to call `Dispose()`, non-deterministic and slow

  

**Real-world consequences of not disposing:**

-  `SqlConnection` — connection pool exhaustion, app stops talking to DB under load

- Connections only return to pool when `Dispose()` is called

- Finaliser will eventually clean up but non-deterministically — not safe to rely on

  

---

### Iterators and `yield return`

  

**Core concepts:**

-  `yield return` produces elements one at a time lazily

- Method pauses at each `yield return` and resumes only when the next element is requested

-  `List<T>` builds entire collection in memory before returning

-  `yield return` is memory efficient — ideal for large or infinite sequences

- Compiler generates a state machine behind the scenes to track pause position and local variables

  

**How resumption works:**

-  `foreach` calls `MoveNext()` on the enumerator — signals "give me next element"

- Method runs until next `yield return` — pauses and saves state

- Consumer reads `Current` to get the yielded value

- Repeats until method ends — `MoveNext()` returns false

  

**Common interview trap:**

- "yield return returns at end of iteration" — wrong, it pauses and resumes one element at a time

  

---

  

### Extension Methods

  

**Core concepts:**

- Add methods to existing types without modifying them

- Defined as static methods in a static class with `this` as first parameter

- LINQ is built entirely on extension methods

```csharp

public  static  class  StringExtensions

{
public  static  bool  IsNullOrEmpty(this  string  s) => string.IsNullOrEmpty(s);
}
"hello".IsNullOrEmpty(); // false

```

  

---

  

### Tuples and ValueTuple

  

**Core concepts:**

-  `ValueTuple` — value type, stored on stack, can be returned from methods

- Old `Tuple` class — reference type, stored on heap, avoid in modern code

- Named properties supported

```csharp

(string  Name, int  Age) GetPerson() => ("Rathish", 25);
var  person = GetPerson();
Console.WriteLine(person.Name); // Rathish

```

  

---

  

### Anonymous Types

  

**Core concepts:**

- Compiler-generated reference type — stored on heap

- Read-only — properties cannot be changed after creation

- Cannot be returned from methods

- Commonly used in LINQ `select` projections

```csharp

var  person = new { Name = "Rathish", Age = 25 };

Console.WriteLine(person.Name);

```

  

**Anonymous type vs ValueTuple:**

| | Anonymous Type | ValueTuple |

|---|---|---|

| Type | Reference type | Value type |

| Mutability | Read-only | Read-only by default |

| Return from method | ❌ No | ✅ Yes |

| Use case | LINQ projections within a method | Returning multiple values from methods |

  

---

  

### Expression Trees

  

**Core concepts:**

- Stores a lambda as a data structure (tree) instead of executing it

-  `Func<int, bool>` — compiled delegate, executed directly in memory

-  `Expression<Func<int, bool>>` — stored as tree, inspected and translated at runtime

- EF Core uses expression trees to translate LINQ to SQL

- If you pass `Func` to EF Core instead of `Expression` — falls back to client-side evaluation, loads all records into memory first

  

```csharp

Func  func = x => x > 5; // executed directly
Expression<Func> expr = x => x > 5; // stored as tree

```

  

---

  

### Reflection

  

**Core concepts:**

- Inspect and manipulate types, methods, and properties at runtime

- Used by: EF Core (class → DB entity mapping), DI containers (dependency resolution), JSON serializers

- Downsides: slow, errors surface at runtime not compile time, bypasses type safety

- Avoid in hot paths — use source generators or compiled expressions instead

  

**Modern alternative:**

- Source generators — generate code at compile time instead of inspecting at runtime

-  `System.Text.Json` AOT mode is a good example

  

---

  

## ❓ Q&A Bank

 

  

**Q: What is the difference between synchronous and asynchronous programming, and why do we need async/await in C#?**

  

> Synchronous code blocks the thread until the operation completes. Asynchronous code using async/await allows the thread to be released back to the thread pool while waiting for an I/O-bound operation, making the application more scalable. Importantly, async/await does not create new threads — it's about freeing existing threads, not spawning new ones.

  

---

  

**Q: What is a Task and Task\<T\> in C#? What does a method return when it is marked as async?**

  

>  `Task` represents an asynchronous operation with no return value, similar to void. `Task<T>` represents an asynchronous operation that returns a value of type T. Every async method should return `Task` or `Task<T>`. `async void` exists but should only be used for event handlers because exceptions from it cannot be caught and it cannot be awaited.

  

---

  

**Q: What is ConfigureAwait(false) and when would you use it?**

  

>  `ConfigureAwait(false)` tells the awaiter not to capture and resume on the original synchronization context. By default, `ConfigureAwait(true)` resumes on the same context — important in UI apps where you need to update UI elements on the UI thread. In library code or ASP.NET Core, `ConfigureAwait(false)` is preferred as there's no synchronization context needed, making it slightly more efficient.

  

---

  

**Q: What is a CancellationToken and why do we need it?**

  

> A `CancellationToken` is a mechanism to cooperatively cancel an asynchronous operation. It is created from a `CancellationTokenSource` — when `.Cancel()` is called on the source, the token is signalled. The running method checks the token and exits gracefully, freeing resources. In ASP.NET Core, cancellation tokens are automatically triggered when a client disconnects, preventing wasted DB or API calls.

  

---

  

**Q: How do you use a CancellationToken in a method?**

  

> Create a `CancellationTokenSource`, get the token from it, and pass it to async methods. Inside the method, call `token.ThrowIfCancellationRequested()` at checkpoints or pass the token to built-in async methods like `Task.Delay(ms, token)` or `ToListAsync(token)`. Call `.Cancel()` or `.CancelAfter()` on the source to trigger cancellation.

  

---

  

**Q: What exception is thrown when a CancellationToken is cancelled and how should you handle it?**

  

>  `OperationCanceledException` is thrown. It should be caught separately from general exceptions because cancellation is an expected, normal flow — not an error. In ASP.NET Core controller actions, the framework handles it automatically when a client disconnects, so you typically don't need to catch it explicitly.

  

---

  

**Q: What is deferred execution in LINQ?**

  

> Deferred execution means a LINQ query is not executed when declared — only when results are iterated or a terminal operator like `ToList()`, `Count()`, or `First()` is called. Until then it's just a set of instructions. If the underlying data changes between declaration and execution, the query reflects the updated data.

  

---

  

**Q: What is multiple enumeration in LINQ and why is it a problem?**

  

> Multiple enumeration happens when an `IEnumerable` is iterated more than once. Due to deferred execution, each iteration re-executes the entire query. If backed by a database, this means multiple DB calls. Fix by calling `ToList()` once to materialise results into memory and reuse that.

  

---

  

**Q: What happens when you modify a collection while iterating over it?**

  

> It throws `InvalidOperationException`. Collections like `List<T>` track a version counter — any modification increments it, and the iterator detects the change and throws. Fix by iterating over a copy using `ToList()` or using `RemoveAll()`.

  

---

  

**Q: What is the difference between Select() and SelectMany()?**

  

>  `Select()` projects each element into a new form — on nested collections it returns a list of lists. `SelectMany()` projects and flattens in one step, returning a single flat sequence. Useful when you have a collection of collections and want to work with all inner items together.

  

---

  

**Q: What is the difference between FirstOrDefault() and SingleOrDefault()?**

  

>  `FirstOrDefault()` returns the first matching element or default if none found. `SingleOrDefault()` returns the match only if exactly one exists — throws `InvalidOperationException` if multiple matches found. Use `FirstOrDefault()` when multiple matches are expected. Use `SingleOrDefault()` when exactly one result is expected, like finding by ID.

  

---

  

**Q: What is IEnumerable\<T\> and where does it execute its query?**

  

>  `IEnumerable<T>` is an interface that enables forward-only iteration over an in-memory collection. It exposes a single method — `GetEnumerator()`. When LINQ operators are applied, filtering happens in memory — all data is pulled first and then filtered in the application. Inefficient for database queries on large datasets.

  

---

  

**Q: What is IQueryable\<T\> and how is it different from IEnumerable\<T\>?**

  

>  `IQueryable<T>` extends `IEnumerable<T>` and is designed for querying external data sources like databases. It builds an expression tree that the query provider (e.g. EF Core) translates into SQL. Filtering, ordering, and paging happen at the database level — only the required data is returned. With `IEnumerable`, all data is loaded into memory first.

  

---

  

**Q: If a repository returns IEnumerable\<T\> instead of IQueryable\<T\>, what is the impact?**

  

> Returning `IEnumerable<T>` from a repository means all data is loaded into memory before any filtering. Any LINQ operators the caller adds run in memory, not in the database — a hidden performance bug. With `IQueryable<T>`, additional filters, ordering, and paging are all translated to SQL. This is especially critical for large tables and pagination scenarios.

  

---

  

**Q: What is the difference between value types and reference types in C#?**

  

> Value types are stored directly on the stack and passed by value — changes inside a method don't affect the original. Examples: `int`, `bool`, `struct`, `DateTime`. Reference types store the object on the heap with a reference on the stack — changes inside a method affect the original. Examples: classes, arrays, delegates. String is a special reference type that behaves like a value type due to immutability.

  

---

  

**Q: What does the ref keyword do?**

  

>  `ref` passes an argument by reference regardless of its type. Value types behave like reference types — changes inside the method reflect on the original. The variable must be initialized before passing and both caller and method must use the `ref` keyword explicitly. With reference types, `ref` also allows reassigning the variable to point to a completely new object.

  

---

  

**Q: What does the out keyword do and how is it different from ref?**

  

>  `out` also passes by reference but the variable doesn't need to be initialized before passing. The method must assign it before returning — compiler enforced. With `ref`, the variable must be initialized before passing and the method may or may not modify it. Most common use: `int.TryParse(input, out int result)`.

  

---

  

**Q: What does the in keyword do and when would you use it?**

  

>  `in` passes an argument by reference but makes it read-only inside the method — the method cannot modify it. The main use case is performance with large value types like structs — instead of copying the entire struct on every call, `in` passes a reference with no copy overhead while guaranteeing the original is not modified.

  

**Q: What are Generics in C# and why do we use them?**

  

> Generics allow you to define classes, methods, interfaces, and delegates with a type placeholder `<T>` that is specified at compile time. They provide type safety without sacrificing performance — before generics, collections like `ArrayList` stored everything as `object`, requiring boxing and unsafe casting. With generics like `List<T>`, the type is enforced at compile time, boxing is eliminated, and no casting is needed.

  

---

  

**Q: What are Generic Constraints and why do we need them?**

  

> Generic constraints restrict which types can be used as a type argument. They allow the compiler to know more about T and enable calling methods specific to that type. Common constraints: `where T : class` (reference types only), `where T : struct` (value types only), `where T : new()` (must have parameterless constructor), `where T : SomeBaseClass` (must inherit from a class), `where T : ISomeInterface` (must implement an interface). Multiple constraints can be combined.

  

---

**Q: What's the difference between `Predicate<T>` and `Func<T, bool>`?**

> Functionally identical — both take one argument and return bool. `Predicate<T>` is a legacy type found in older APIs. Modern code uses `Func<T, bool>` because LINQ is built around `Func`.

  

**Q: What happens if you don't call `Dispose()` on a `SqlConnection`?**

> The finaliser will eventually clean it up but non-deterministically. The real danger is connection pool exhaustion — connections only return to the pool when `Dispose()` is called. Under load, you'll run out of connections and start getting exceptions.

  

**Q: What's the difference between `using` block and `using` declaration?**

> Both guarantee disposal even on exceptions. The `using` block disposes at the closing brace giving precise scope control. The `using` declaration disposes at the end of the enclosing method scope. Use the block when you want to release resources as early as possible.

  

**Q: What are the two problems with a basic `IDisposable` implementation?**

> No `_disposed` guard means double disposal can throw. No `virtual Dispose(bool)` means subclasses can't hook into disposal safely. Also missing `GC.SuppressFinalize(this)` which skips the finaliser after manual disposal.

  

**Q: When should you implement `IDisposable`?**

> Only when your class directly holds unmanaged resources like file handles, DB connections, or streams — or when it owns another `IDisposable` as a field. Adding it everywhere is misleading as it signals to consumers that disposal is required.

---

**Q: What is `yield return` and how is it different from returning a `List<T>`?**

>`yield return` produces elements lazily one at a time — the method pauses at each yield and resumes when the next element is requested via `MoveNext()`. `List<T>` builds the entire collection in memory upfront. Use `yield return` for large or infinite sequences to save memory.

  

**Q: What's the difference between `Func<int, bool>` and `Expression<Func<int, bool>>`?**

> `Func<int, bool>` is a compiled delegate that executes directly. `Expression<Func<int, bool>>` stores the lambda as a data structure that can be inspected and translated at runtime. EF Core uses expressions to convert LINQ to SQL — using `Func` instead causes client-side evaluation and loads all records into memory.

  

**Q: What is the difference between an anonymous type and a ValueTuple?**

> Anonymous types are compiler-generated reference types stored on the heap — read-only and cannot be returned from methods. ValueTuple is a value type stored on the stack that can be returned from methods. Use anonymous types for LINQ projections within a method, tuples for returning multiple values across method boundaries.

  

**Q: What is Reflection and what are its downsides?**

> Reflection lets you inspect and manipulate types at runtime. Used by EF Core, DI containers, and serializers. Downsides: slow, errors surface at runtime, bypasses compile-time type safety. Avoid in hot paths — prefer source generators instead.

  

**Q: What's the difference between `new { Name = "Rathish" }` and `(Name: "Rathish")`?**

> First is an anonymous type — reference type, heap, cannot be returned from methods. Second is a ValueTuple — value type, stack, can be returned from methods.

---