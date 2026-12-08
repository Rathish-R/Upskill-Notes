## Topic 4: Change Detection

### What it is
How Angular keeps the **DOM in sync with component state**. Two questions: **when** to check (the trigger) and **what** to check (the strategy).

### The trigger: Zone.js
- Zone.js **monkey-patches async browser APIs**: DOM events, `setTimeout`/`setInterval`, Promises, XHR/`fetch` (so `HttpClient`).
- Flow: async task finishes → Zone.js notifies `NgZone` → Angular runs change detection from the root (`ApplicationRef.tick()`).
- Zone.js knows **something may have changed**, NOT **what** changed. Angular then compares bindings.
- **Zoneless** (`provideZonelessChangeDetection()`): triggers come from signals, `markForCheck`, the `async` pipe, and template events instead. Modern direction, mention it as awareness.

### How the check works
- Component tree is checked **top-down, once per run**.
- Each binding's **current value is compared to its previous value** (`===` / `Object.is`). If different, the DOM part is updated.
- **Dev mode** runs a second verification pass. If a value changed between passes → `ExpressionChangedAfterItHasBeenCheckedError` (dev only). Typical cause: a child updates parent state during checking. Fix by restructuring, not by wrapping everything in `setTimeout`.

### Default vs OnPush
- **Default**: every component is checked on **every** run.
- **OnPush**: a component is checked only when:
  1. An `@Input` **reference** changes (not a mutation).
  2. An **event fires from the component or its template**.
  3. An **`async` pipe** receives a new value.
  4. A **signal** read in the template changes.
  5. `markForCheck()` / `detectChanges()` is called manually.
- Benefit: whole branches of the tree get skipped. Cost: needs **immutable data** and reactive flow.

```ts
@Component({ changeDetection: ChangeDetectionStrategy.OnPush, ... })
```

### The OnPush mutation trap
| Parent action | Child strategy | Child updates? |
|---|---|---|
| `order.name = 'x'` (mutation) | OnPush | **No** (same reference) |
| `order = { ...order, name: 'x' }` | OnPush | **Yes** |
| `order.name = 'x'` (mutation) | Default | **Yes** (re-checks everything) |

Default **hides** mutation bugs. They surface when someone adds OnPush later. Same reference rule as `ngOnChanges` and pure pipes.

### Plain field updated in a manual subscription (OnPush)
```ts
this.api.getOrders().subscribe(data => { this.orders = data; });  // view stays empty
```
Zone.js DID trigger a run, but the OnPush component was **skipped**: no input change, no template event, no `async`/signal, no `markForCheck`. A plain field assignment is invisible to Angular.

Fixes (best first):
1. **`async` pipe**: `orders$ = api.getOrders()` + `@for (o of orders$ | async; track o.id)`. Subscribes, marks for check, and unsubscribes automatically.
2. **Signals**: `orders = toSignal(api.getOrders(), { initialValue: [] })`, read `orders()` in the template.
3. **`markForCheck()`** after updating the field (manual fallback).
4. `detectChanges()` also works, but forces an immediate run. Don't lead with it.

### ChangeDetectorRef
| Method | What it does |
|---|---|
| `markForCheck()` | Marks this component **and its ancestors** dirty → checked in the **next normal run**. Schedules, doesn't run. Usual choice for OnPush. |
| `detectChanges()` | Runs change detection **immediately** on this component and its children. |
| `detach()` / `reattach()` | Remove/re-add from the checking tree. Rare. |

### Performance toolkit
- **`async` pipe** or signals with OnPush.
- **`NgZone.runOutsideAngular(() => ...)`** for scroll listeners, animations, and frequent timers.
- **`track`** in `@for`, **pure pipes**