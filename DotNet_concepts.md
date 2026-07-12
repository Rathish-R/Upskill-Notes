# 📘 C# — Interview Concepts Checklist

---
## Middleware Pipeline

- The middleware pipeline is a chain of components every HTTP request and response passes through in ASP.NET Core
- Middleware is **part of the application** — not a gate before it. The endpoint (controller/minimal API handler) sits at the very end of the chain
- Request flows in registration order (mw1 → mw2 → mw3), response flows in reverse (mw3 → mw2 → mw1)
- The reverse flow is not magic — each middleware has code waiting **after** `await _next(context)` that runs when the inner middlewares complete

**The `_next` dividing line:**
``````csharp
public async Task InvokeAsync(HttpContext context)
{
    // REQUEST side — runs in registration order (mw1 → mw2 → mw3)
    Console.WriteLine("Before");

    await _next(context); // hands off to the next middleware

    // RESPONSE side — runs in reverse order (mw3 → mw2 → mw1)
    Console.WriteLine("After");
}
\```

**Three registration methods:**
| Method | Behaviour |
|---|---|
| `Use()` | Passes control to next middleware via `await next(context)`. If `next` is not called, pipeline short-circuits — behaves like `Run()` |
| `Run()` | Terminal middleware — never calls next. Always placed at the end of the pipeline |
| `Map()` | Branches the pipeline based on request path. Matching requests go into a separate branch, others continue the main pipeline |

**Custom middleware — two requirements (convention-based, no base class or interface needed):**
1. Constructor must accept `RequestDelegate` — ASP.NET Core injects the next middleware via this
2. Must have a public `InvokeAsync(HttpContext context)` method returning `Task`

`````csharp
public class MyMiddleware
{
    private readonly RequestDelegate _next;

    public MyMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // request side logic
        await _next(context);
        // response side logic
    }
}

// Registration:
app.UseMiddleware();
\```

**Short-circuiting:**
- Intentionally not calling `_next` to stop the pipeline early
- The middleware writes a response directly and returns
- Common use case: auth middleware returns `401 Unauthorized` if no valid token — request never reaches the controller

````csharp
public async Task InvokeAsync(HttpContext context)
{
    if (!context.Request.Headers.ContainsKey("Authorization"))
    {
        context.Response.StatusCode = 401;
        await context.Response.WriteAsync("Unauthorized");
        return; // pipeline stops here
    }

    await _next(context);
}
\```

**Authentication vs Authorization order — strictly enforced:**
```csharp
app.UseAuthentication(); // first — establishes WHO the user is (validates JWT, populates HttpContext.User)
app.UseAuthorization();  // second — checks WHAT the user can do (needs identity from above)
\```
- Swapping them means Authorization runs with no identity context — will fail or behave incorrectly
- Common interview trap — many candidates get this backwards

---

## Filters vs Middleware

**Core difference:**
- Middleware operates at the **HTTP pipeline level** — it sees every request and only has access to raw `HttpContext`. No awareness of controllers, actions, or model state
- Filters operate within the **MVC layer** — they only run for requests that reach a controller action and have access to MVC-specific context like action arguments, model state, and action results

| | Middleware | Filters |
|---|---|---|
| Level | HTTP pipeline | MVC layer |
| Runs on | Every request | Only requests reaching a controller |
| Context available | Raw `HttpContext` only | Action args, model state, action result, controller info |
| Scope | Global only | Global / per controller / per action |
| Use for | Logging, auth, CORS, compression | Validation, action-specific logic, exception handling |

**Key filter types to know:**
- **Authorization Filter** — runs first, handles auth checks
- **Action Filter** — runs before/after action method execution
- **Exception Filter** — handles unhandled exceptions thrown inside actions

**When to use which — interview scenarios:**

*"Log every HTTP request including path and timestamp"*
→ **Middleware** — intercepts all requests, including those that never reach a controller (failed auth, static files, 404s). A filter would miss these.

*"Handle exceptions thrown inside controller actions and return a structured error response"*
→ **Exception Filter** — middleware can catch exceptions via try/catch around `_next`, but it only sees raw `HttpContext`. A filter has the full action context — controller name, action name, arguments — giving richer error information.

---

## Minimal APIs vs Controllers

**Core difference:**
- Minimal APIs define endpoints directly using `app.MapGet()`, `app.MapPost()` etc. — no MVC layer, no controller classes, minimal boilerplate
- Controllers use the full MVC pipeline — structured classes inheriting `ControllerBase`, with built-in MVC features

| | Minimal APIs | Controllers |
|---|---|---|
| MVC layer | No | Yes |
| Boilerplate | Minimal | More structured |
| Auto model validation | ❌ Must handle manually | ✅ `[ApiController]` auto-returns `400` on invalid model state |
| Filter pipeline | ❌ Not available by default | ✅ Full Action/Exception/Authorization filter support |
| Organization | Can get messy at scale | Better structure for large apps |
| Best for | Microservices, lightweight/simple APIs | Large apps with complex business logic and many endpoints |

**Are Controllers outdated?**
- No — Microsoft recommends choosing based on complexity
- Minimal APIs introduced in .NET 6 for performance and simplicity, not to replace controllers
- For complex APIs: Controllers remain the standard — automatic model validation and full filter pipeline are significant advantages that Minimal APIs don't provide out of the box
```
## Dependency Injection (DI) Lifetimes

### What is Dependency Injection?
Dependency Injection is a design pattern where an object's dependencies are provided to it externally rather than the object creating them itself. In ASP.NET Core, the built-in DI container manages the creation and lifetime of services. You register services at startup and the framework automatically injects them wherever needed.

Instead of doing this:
`````````````csharp
public class OrderService
{
    private readonly EmailService _emailService = new EmailService(); // tightly coupled, hard to test
}
\```

You do this:
````````````csharp
public class OrderService
{
    private readonly IEmailService _emailService;

    public OrderService(IEmailService emailService) // injected by the container
    {
        _emailService = emailService;
    }
}
\```

---

### The Three DI Lifetimes

#### 1. Singleton — `builder.Services.AddSingleton<IMyService, MyService>()`
- One instance is created for the **entire application lifetime**
- Created the first time it is requested, then reused for every subsequent request by every user
- Lives from app start to app shutdown
- Use for: stateless services, configuration, caching, logging

```````````csharp
builder.Services.AddSingleton<IMyService, MyService>();
\```

> ⚠️ **Interview trap:** Singleton services must be thread-safe since they are shared across all concurrent requests.

---

#### 2. Scoped — `builder.Services.AddScoped<IMyService, MyService>()`
- One instance is created **per HTTP request**
- If two classes within the same request both need the same Scoped service, they get the **same instance**
- The instance is disposed when the HTTP request ends
- Use for: DbContext, unit of work, anything that should be consistent within a single request

``````````csharp
builder.Services.AddScoped<IMyService, MyService>();
\```

> ✅ **DbContext should always be Scoped** — all operations within a request share the same context and can participate in the same transaction.

---

#### 3. Transient — `builder.Services.AddTransient<IMyService, MyService>()`
- A **new instance is created every time** the service is resolved from the container
- Even within the same HTTP request, each resolution gets a fresh instance
- Use for: lightweight, stateless services where shared state is not needed

`````````csharp
builder.Services.AddTransient<IMyService, MyService>();
\```

> ⚠️ Avoid Transient for DbContext — multiple instances in one request means lost change tracking and unnecessary overhead.

---

### Lifetime Comparison Table

| Lifetime | Instance Created | Shared Within Request | Shared Across Requests |
|---|---|---|---|
| Singleton | Once, at first resolution | ✅ Yes | ✅ Yes |
| Scoped | Once per HTTP request | ✅ Yes | ❌ No |
| Transient | Every resolution | ❌ No | ❌ No |

---

### Captive Dependency

A captive dependency occurs when a **longer-lived service holds a reference to a shorter-lived service**.

**Most common mistake:** Injecting a Scoped service into a Singleton.

**Why it's dangerous:**
- The Singleton is created once and never replaced
- The Scoped service it captured at creation is also never replaced — it becomes stale
- That stale Scoped service is now shared across all requests and all users
- Can cause data leaks between users, stale data, and synchronisation issues

**ASP.NET Core protection:** In development mode, ASP.NET Core throws an `InvalidOperationException` at startup when it detects a captive dependency.

**Safe injection rules — easy to remember:**

| Injecting → into ↓ | Singleton | Scoped | Transient |
|---|---|---|---|
| **Singleton** | ✅ Safe | ❌ Captive | ❌ Captive |
| **Scoped** | ✅ Safe | ✅ Safe | ❌ Captive |
| **Transient** | ✅ Safe | ✅ Safe | ✅ Safe |

> 🔑 **Rule of thumb:** Never inject a shorter-lived service into a longer-lived one.

---

### DbContext Lifetime

Always register DbContext as **Scoped**:

````````csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));
// AddDbContext registers as Scoped by default
\```

| Lifetime | Why it's wrong |
|---|---|
| Singleton | DbContext is not thread-safe — concurrent requests cause race conditions and corrupted state |
| Transient | New instance every resolution — loses change tracking within a request, unnecessary performance overhead |
| **Scoped** ✅ | One instance per request — consistent change tracking, safe from concurrency issues |

---

### Method-Level Injection

Besides constructor injection, ASP.NET Core supports injecting services directly at the method level.

**In Minimal APIs — add as a lambda parameter:**
```````csharp
app.MapGet("/orders", (IMyService myService) =>
{
    return myService.GetOrders();
});
// ASP.NET Core automatically resolves it from the DI container
\```

**In Controllers — use `[FromServices]`:**
``````csharp
[HttpGet]
public IActionResult GetOrders([FromServices] IMyService myService)
{
    return Ok(myService.GetOrders());
}
\```

> Use method-level injection when a dependency is only needed in one action and you don't want to add it to the constructor for the entire controller.

---

### IServiceProvider — Manual Service Resolution

`IServiceProvider` is the core DI container interface in ASP.NET Core. It allows you to resolve services manually at runtime.

**When to use it directly:**

**1. Singleton needing a Scoped service (most common)**
You cannot inject a Scoped service into a Singleton directly (captive dependency). Instead inject `IServiceProvider` and create a scope manually:

`````csharp
public class MySingletonService
{
    private readonly IServiceProvider _serviceProvider;

    public MySingletonService(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public void DoWork()
    {
        using var scope = _serviceProvider.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // use dbContext safely here — it lives only within this scope
    }
}
\```

**2. Factory scenarios**
When which service to resolve is determined at runtime based on a condition:
````csharp
var service = _serviceProvider.GetRequiredService<IMyService>();
\```

**3. Background services**
`IHostedService` runs as Singleton. Use `IServiceProvider` to create a fresh scope per job execution to safely access Scoped services like DbContext.

> ⚠️ **Anti-pattern warning:** Using `IServiceProvider` as a general-purpose service locator throughout your codebase is an anti-pattern — it hides dependencies and makes code harder to test. Use it only in the scenarios above.

---

### Additional Interview Questions on DI

**Q: What is the difference between `GetService<T>()` and `GetRequiredService<T>()`?**
- `GetService<T>()` returns `null` if the service is not registered
- `GetRequiredService<T>()` throws an `InvalidOperationException` if not registered
- Always prefer `GetRequiredService<T>()` — fail fast is better than a null reference exception later

**Q: Can you register multiple implementations for the same interface?**
Yes — you can register multiple implementations and inject `IEnumerable<IMyService>` to get all of them. Useful for patterns like a chain of handlers or multiple validators.

```csharp
builder.Services.AddScoped<IMyService, ServiceA>();
builder.Services.AddScoped<IMyService, ServiceB>();

// Inject all implementations:
public MyClass(IEnumerable<IMyService> services) { }
\```

**Q: What happens if you forget to register a service?**
ASP.NET Core throws an `InvalidOperationException` at runtime when it tries to resolve the unregistered service — typically on the first request that needs it. This is why integration tests and startup validation are important.

---

### Useful Resources
- Microsoft Docs — DI in ASP.NET Core: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection
- DI lifetimes explained visually: https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#service-lifetimes
```
## JWT Auth End-to-End

### What is JWT?
JSON Web Token (JWT) is a compact, self-contained token format used for stateless authentication. It allows the server to verify a user's identity without storing session data.

A JWT looks like this: `header.payload.signature`

### The Three Parts

**1. Header**
Contains the token type and signing algorithm:
```````````````json
{
  "alg": "HS256",
  "typ": "JWT"
}
\```

**2. Payload**
Contains claims — data about the user:
``````````````json
{
  "sub": "user123",
  "role": "admin",
  "exp": 1718000000
}
\```
> ⚠️ Payload is **Base64 encoded, not encrypted** — anyone with the token can decode and read it. Never store passwords or sensitive data here.

**3. Signature**
Created by hashing `encodedHeader + encodedPayload + secretKey`. Used to verify the token hasn't been tampered with.

---

### JWT Auth Flow — End to End

1. User submits credentials (username/password) to the server
2. Server validates credentials, generates a JWT — builds header + payload, signs with secret key
3. JWT is sent back to the client
4. Client stores the token:
   - **localStorage** — simple but vulnerable to XSS attacks
   - **httpOnly cookie** — safer, JS can't access it, but needs CSRF protection
5. On every subsequent request, client attaches token in the Authorization header:
``````````````
   Authorization: Bearer <token>
   \```
6. Server receives the token, re-hashes header + payload using its own secret key, compares result to the signature
7. If they match — token is valid, server extracts claims and proceeds. If not — returns `401 Unauthorized`

---

### Why JWT is Stateless
The server stores **no session data**. All information needed to authenticate the user is inside the token itself. The server only verifies the signature — no database lookup needed for auth.

**Major downside of statelessness:**
You **cannot revoke a JWT before it expires**. Since there's no session store, there's no way to invalidate a specific token early — even after logout or a security event.

---

### Refresh Tokens — Solving Revocation

| Token | Lifetime | Purpose |
|---|---|---|
| Access Token | Short (minutes) | Sent with every API request |
| Refresh Token | Long (days/weeks) | Used only to obtain a new access token |

**Refresh flow:**
1. On login, server issues both an access token and a refresh token
2. Client uses access token for normal API requests
3. When access token expires, client sends refresh token to `/refresh` endpoint
4. Server validates refresh token against its database record
5. If valid, issues a new access token (and optionally a new refresh token — "rotation")
6. When refresh token expires, user must log in again

**How revocation works:**
Refresh tokens ARE stored server-side. On logout, the server deletes the refresh token record. The user can no longer get new access tokens — effectively logged out within minutes (the remaining access token lifetime).

---

### JWT Secret Key Security

- Never hardcode the secret key in source code
- Never commit it to version control
- Store in environment variables (`.env` with proper `.gitignore`) or a secrets manager (Azure Key Vault, AWS Secrets Manager) in production

**If the secret key leaks:**
The attacker can forge valid JWTs for **any user with any claims** — including admin. The server cannot distinguish forged tokens from legitimate ones. This is a total authentication bypass. Immediate action: rotate the secret key (invalidates all currently issued tokens).

---

### Additional Interview Questions

**Q: Why is JWT stateless and what's the tradeoff?**
A: Stateless means the server stores no session data — all auth info is in the token. Tradeoff: tokens cannot be revoked before expiry, which is why refresh tokens with short-lived access tokens are the standard solution.

**Q: What happens if the JWT payload is tampered with?**
A: The signature won't match when the server re-hashes the modified header + payload — the token is rejected with 401.

**Q: Why use short-lived access tokens?**
A: Limits the damage window if a token is stolen. Even if an attacker gets the access token, it expires in minutes.

---

## IOptions Pattern & Configuration

### The Problem with IConfiguration
Accessing config directly via `IConfiguration` uses raw string keys:
``````````````csharp
var timeout = _config["MySettings:Timeout"]; // string, no type safety, typos fail silently
\```

No compile-time checking, no IntelliSense, typos cause silent runtime failures.

---

### IOptions — Strongly Typed Configuration

**1. Define a settings class:**
`````````````csharp
public class MySettings
{
    public int Timeout { get; set; }
    public int RetryCount { get; set; }
}
\```

**2. Add to appsettings.json:**
````````````json
{
  "MySettings": {
    "Timeout": 30,
    "RetryCount": 3
  }
}
\```

**3. Register in program.cs:**
```````````csharp
builder.Services.Configure<MySettings>(
    builder.Configuration.GetSection("MySettings"));
\```

**4. Inject and use:**
``````````csharp
public class MyService
{
    private readonly MySettings _settings;

    public MyService(IOptions<MySettings> options)
    {
        _settings = options.Value;
    }
}
\```

---

### The Three IOptions Variants

| Variant | Lifetime | Reacts to Config Changes | Use When |
|---|---|---|---|
| `IOptions<T>` | Singleton | ❌ No — reads once at startup | Config is static, never changes at runtime |
| `IOptionsSnapshot<T>` | Scoped | ✅ Yes — re-reads per request | Need fresh config per request in Scoped services |
| `IOptionsMonitor<T>` | Singleton | ✅ Yes — always current value | Singleton needs live config, supports `OnChange()` callback |

> ⚠️ `IOptionsSnapshot<T>` cannot be injected into Singletons — scoped lifetime restriction applies.

**IOptionsMonitor OnChange example:**
`````````csharp
public class MyService
{
    public MyService(IOptionsMonitor<MySettings> monitor)
    {
        monitor.OnChange(settings =>
        {
            // react to config changes in real time
        });
    }
}
\```

---

### Options Validation

Prevents silent failures from bad config values — validates at startup before the app serves any requests.

**Approach 1 — Data Annotations (simple):**
````````csharp
public class MySettings
{
    [Required]
    public string ConnectionString { get; set; }

    [Range(1, 100)]
    public int RetryCount { get; set; }
}

builder.Services.AddOptions<MySettings>()
    .BindConfiguration("MySettings")
    .ValidateDataAnnotations()
    .ValidateOnStart(); // validates at startup, not on first use
\```

**Approach 2 — IValidateOptions (complex rules):**
```````csharp
public class MySettingsValidator : IValidateOptions<MySettings>
{
    public ValidateOptionsResult Validate(string name, MySettings options)
    {
        if (options.RetryCount > options.Timeout)
            return ValidateOptionsResult.Fail("RetryCount cannot exceed Timeout");

        return ValidateOptionsResult.Success;
    }
}
\```

> ⚠️ Always use `.ValidateOnStart()` — without it, validation only runs on first use, not at startup.

---

## Global Error Handling & ProblemDetails

### Why Global Error Handling?

Local try/catch in every controller action causes:
- **Code duplication** — same error handling logic repeated across every endpoint, violates DRY
- **Inconsistency** — different developers handle errors differently, irregular response formats
- **Security risk** — unhandled exceptions can leak stack traces and internal details to the client

Global error handling solves all three — one central place, consistent responses, no sensitive data exposure.

---

### ProblemDetails — Standardised Error Responses

`ProblemDetails` is a standardised error format defined in **RFC 7807**, built into ASP.NET Core. Gives APIs a consistent, machine-readable error structure.

``````json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Bad Request",
  "status": 400,
  "detail": "The RetryCount field is required",
  "instance": "/api/orders"
}
\```

| Field | Purpose |
|---|---|
| `type` | URI identifying the error type |
| `title` | Short human-readable summary |
| `status` | HTTP status code |
| `detail` | Specific explanation of this error occurrence |
| `instance` | The endpoint path where the error occurred |

Register ProblemDetails support:
`````csharp
builder.Services.AddProblemDetails();
\```

---

### Two Main Approaches

**1. UseExceptionHandler Middleware (all .NET versions)**
````csharp
app.UseExceptionHandler(appError =>
{
    appError.Run(async context =>
    {
        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/json";

        var error = context.Features.Get<IExceptionHandlerFeature>();
        if (error != null)
        {
            await context.Response.WriteAsJsonAsync(new ProblemDetails
            {
                Status = 500,
                Title = "An unexpected error occurred",
                Detail = error.Error.Message
            });
        }
    });
});
\```

**2. IExceptionHandler (preferred — .NET 8+)**
Cleaner, structured, testable, supports chaining multiple handlers:
```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context,
        Exception exception,
        CancellationToken cancellationToken)
    {
        var (status, title) = exception switch
        {
            NotFoundException => (404, "Resource not found"),
            ValidationException => (400, "Validation error"),
            UnauthorizedAccessException => (401, "Unauthorized"),
            _ => (500, "An unexpected error occurred")
        };

        context.Response.StatusCode = status;
        await context.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = status,
            Title = title,
            Detail = exception.Message
        });

        return true; // true = handled, stop propagation
    }
}

// Register:
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
\```

> ✅ `IExceptionHandler` is preferred in .NET 8+ — controllers just throw domain exceptions like `NotFoundException`, no HTTP status codes in business logic.

---

### Handling Different Exception Types

Map exception types to HTTP status codes in one central place:

| Exception | Status Code |
|---|---|
| `NotFoundException` | 404 Not Found |
| `ValidationException` | 400 Bad Request |
| `UnauthorizedAccessException` | 401 Unauthorized |
| Any other | 500 Internal Server Error |

In larger apps, chain multiple `IExceptionHandler` implementations — one per exception category — registered in order. Each returns `true` if handled, `false` to pass to the next handler.

---

### Additional Interview Questions

**Q: What is the difference between UseExceptionHandler and IExceptionHandler?**
A: `UseExceptionHandler` is middleware available in all .NET versions. `IExceptionHandler` is a cleaner interface-based approach introduced in .NET 8, supports chaining multiple handlers and is easier to test.

**Q: Why should controllers not contain try/catch blocks?**
A: Controllers should only handle HTTP concerns — routing, model binding, returning responses. Error handling is a cross-cutting concern that belongs in a global handler, keeping controllers clean and focused.

**Q: What does returning `true` from `TryHandleAsync` mean?**
A: It signals the exception has been handled and should not propagate to other handlers. Returning `false` passes it to the next registered handler in the chain.
```

That covers all three topics in full. See you next session!
