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