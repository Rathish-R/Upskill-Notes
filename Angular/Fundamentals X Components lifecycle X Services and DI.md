# 📘 Angular Study Notes: Phase 1 & 2
> Topics: 1) Fundamentals & Architecture · 2) Component Communication & Lifecycle · 3) Services & DI
> Goal: Interview-ready Angular (3+ YOE)

---

## Topic 1: Fundamentals & Architecture

### Building blocks
- **Component**: class + template + styles + metadata. The only directive with a template.
- **Directive**: behavior without a template. *Structural* changes DOM layout, *attribute* changes an existing element.
- **Pipe**: transforms a value in a template.
- **Service**: plain injectable class for logic/state.

### Standalone vs NgModules
NgModule problems:
1. **Indirection**: a component's dependencies live in a separate module file.
2. **Scope errors/boilerplate**: must declare in exactly one module; sharing needs `exports` + `imports` by hand ("'app-x' is not a known element"); bloated SharedModules.
3. **Coarse granularity**: tree-shaking and lazy loading at module level.

Standalone fix: each component lists its dependencies in its own `imports: []`.

### Bootstrap flow
`index.html` (`<app-root>` is an unknown tag) → `main.ts` runs `bootstrapApplication(AppComponent, appConfig)` → `appConfig.providers` register services/features with the **root injector** → Angular finds `<app-root>`, creates the root component (injector resolves its deps) and renders into it → child components and router render.

`appConfig.providers` **registers** how to create things. **Injection** happens later when something asks (`inject()` / constructor). Don't say "provide" when you mean "inject".

### Data binding
| Type | Syntax | Direction |
|---|---|---|
| Interpolation | `{{ x }}` | class → view |
| Property | `[disabled]="x"` | class → view |
| Event | `(click)="fn()"` | view → class |
| Two-way | `[(ngModel)]="x"` | both (`[ngModel]` + `(ngModelChange)`) |

**Property vs attribute:** attribute = markup string, initial value. Property = live DOM state. `[value]` sets the property. `[attr.value]` is an Angular binding that **re-writes the attribute** on every change, but doesn't alter what the user typed. Use `[attr.x]` only when no property exists (`aria-*`, `colspan`). The browser doesn't update the `value` attribute on user input, but code (incl. Angular) can.

### Control flow
```html
@for (item of items; track item.id) { ... }
@if (x) { ... } @else { ... }
```
- `track` is mandatory in `@for`.
- `$index` as key = identity is **position**: after sort/filter, Angular reuses component instances and only swaps inputs, so local state (open dropdown, typed text) stays on the slot, not the item.
- Unique stable key (`item.id`) = Angular **moves** existing views, so state follows the item.
- Bad keys: duplicates (wrong reuse), `Math.random()` (destroys everything), object reference (breaks on fresh API objects).

### Structural directives
- `*ngIf="x"` is sugar for `<ng-template [ngIf]="x">`. **`*` desugars to `ng-template`, NOT `ng-container`.**
- `ng-template` = blueprint, not rendered unless stamped out. `ng-container` = grouping element, no DOM node.
- Two structural directives can't share one element (each wraps the host in its own `ng-template`, no defined order).
- Fix: nest with `ng-container`, **directive that creates the variable goes outside** (`ngFor` outside, `ngIf` inside), or use `@for` + `@if`. Better: filter in the component / `computed`.
- `ngIf` outside the loop only when its condition doesn't depend on the loop variable.

### Pure vs impure pipes
- **Pure**: re-runs only when the input **reference** changes.
- **Impure** (`pure: false`): runs on **every** change detection cycle.
- `array.push()` on a pure pipe's input = same reference, no update.
- Fix 1 (preferred): immutable update `this.users = [...this.users, u]`. Fix 2: `pure: false` (costly on large lists).
- Best: `computed()` or filter in the component.

### AOT vs JIT
| | AOT | JIT |
|---|---|---|
| Compiles | At **build time** (`ng build`) | In the **browser**, at runtime |
| Compiler shipped in bundle | No | Yes |
| Template typo | **Build fails** (reads template + class together) | Runtime problem (blank value/error) |
| Default | Yes (dev and prod) | No |

AOT = errors caught early, smaller bundle, faster startup.

---

## Topic 2: Component Communication & Lifecycle

### Rule: data down via `@Input`, events up via `@Output`
```ts
@Input() user!: User;                       // modern: user = input.required<User>()
@Output() deleted = new EventEmitter<number>();  // modern: deleted = output<number>()
onDelete() { this.deleted.emit(this.item.id); }
```
```html
<app-row [item]="item" (deleted)="remove($event)" />   <!-- binding goes on the child's TAG -->
```
- `$event` = whatever was passed to `.emit()`.
- Child must **not** mutate `@Input` objects (same reference as parent's). Emit an event, parent owns state.
- `[(x)]` = `@Input x` + `@Output xChange`. Modern shortcut: `model()`.

### Lifecycle order
`constructor` → `ngOnChanges` → `ngOnInit` → `ngDoCheck` → `ngAfterContentInit` → `ngAfterViewInit` → `ngOnDestroy`

- **constructor**: DI + simple field setup only. **Inputs aren't bound yet** (`undefined`). Plain fields like `count = 0` ARE initialised.
- **ngOnChanges**: before `ngOnInit`, and on every bound-input **reference** change. Skipped if the component has no bound inputs. Gets `SimpleChanges` (previous/current).
- **ngOnInit**: once, after first inputs. Initial setup, API calls.
- **ngAfterContentInit**: once, projected content ready (`ContentChild` safe).
- **ngAfterViewInit**: once, own view and children ready (`ViewChild` safe).
- **ngOnDestroy**: cleanup subscriptions, timers, listeners (memory leaks).

### ngOnChanges trap
| Action | Reference changed? | Fires? |
|---|---|---|
| `user.name = 'x'` (mutation) | No | **No** |
| `user = { name: 'x' }` | Yes | **Yes** |
| `user = user` | No | **No** |

Strict `===` check, no deep compare. The template may still show the new value (Default change detection re-checks bindings), but `ngOnChanges` stays silent. Treat inputs as immutable: `{ ...user, name: 'x' }`. OnPush components break on mutation.

### ViewChild vs ContentChild
- **ViewChild**: elements/components in the component's **own template**. Safe in `ngAfterViewInit`.
- **ContentChild**: content a **parent projects in** via `<ng-content>`. Safe in `ngAfterContentInit`. Content hooks run before view hooks.
- Without an `<ng-content>` slot, projected content is never rendered and `ContentChild` stays `undefined`.
- Using `ViewChild` in `ngOnInit` = `undefined` (view not built yet). Exception: `{ static: true }` for elements that are always present (not inside `@if`/`@for`). `ngAfterViewInit` is the safe default.
- Modern: `viewChild()`, `contentChild()` signal queries.

---

## Topic 3: Services & Dependency Injection

### What DI is
Class **asks** for dependencies, framework supplies them. Principle = **Inversion of Control**, DI = the implementation. Benefits: loose coupling, testability (swap mocks), shared instances. `@Injectable` is just a marker; a service is a plain class.

### Injecting
```ts
private api = inject(OrderApiService);                // modern
constructor(private api: OrderApiService) {}          // classic: name: Type
```
`inject()` only works in an **injection context**: constructor, field initialisers, factory functions. Not in `ngOnInit` (runs after construction, no active injector) → **NG0203**. Escape hatch: `runInInjectionContext(injector, fn)`.

### Where providers live
| Where provided | Instances |
|---|---|
| `providedIn: 'root'` | One for the whole app, lazily created, tree-shakable |
| Component `providers: []` | One **per component instance**, destroyed with it |
| Lazy route `providers` | One per lazy route scope |
| `appConfig.providers` | Root injector, explicit registration |

### Hierarchical injectors
Lookup starts at the nearest injector and **walks up**: component → route → root. First match wins; throws `NullInjectorError` if none.

### Provider forms
| Form | Meaning | New instance? |
|---|---|---|
| `useValue` | exact constant | No |
| `useClass` | build this class instead (swap in tests) | **Yes** |
| `useFactory` | run function, use result (computed values) | Whatever it returns |
| `useExisting` | alias to existing token | **No** (same instance) |

`useClass` vs `useExisting`: `useClass` makes a second instance with separate state, `useExisting` shares one. `InjectionToken` for non-class dependencies (strings, config, interfaces vanish at runtime).

### Resolution modifiers
- `optional: true`: `null` instead of throwing.
- `self: true`: only this element's injector.
- `skipSelf: true`: start at the parent, ignore my own.
- `host: true`: stop at the host component.
- Combinable: `{ self: true, optional: true }`.

### Traps
1. Root service **also** listed in a component's `providers` → that component gets its own copy, singleton silently broken.
2. Service provided in a lazy route's `providers` → separate instance from root.
3. `new Service()` bypasses DI (no deps, no sharing).
4. `inject()` outside an injection context → NG0203.
5. Circular dependency (A ↔ B) → redesign, don't hack.
6. Root services live for the app's lifetime, so manual subscriptions inside never clean up on their own.

### Debugging "state not shared"
First question: **how many instances exist?** Check component `providers`, lazy route providers, `new`. Only then suspect change detection or non-reactive state.

---

## ⚠️ My weak spots (revise before interviews)
- `*` desugars to **ng-template**, not ng-container.
- `ngOnChanges` fires on **reference** changes only; mutation doesn't fire it.
- Hook order: don't forget `ngAfterViewInit`.
- Pure = reference check, impure = every cycle (don't flip them).
- "Provide" (register) vs "inject" (request).
- `useFactory` computes, `useExisting` aliases.
- Predict-the-output questions: trace line by line with the real numbers.
- Wording polish: "inputs are **bound**" (not "properties initialised"); "`ngAfterViewInit` is called **when** the view is ready" (not after).
- TypeScript syntax: `constructor(private api: ApiService)`.

---

## ❓ Quick-fire Q&A
- **Why standalone?** Removes indirection, scope errors, and coarse tree-shaking/lazy loading of NgModules.
- **Property vs attribute?** Property = live DOM state, attribute = initial markup string; `[attr.x]` only when no property exists.
- **Why `track` in `@for`?** Identity matching, so state follows the item and DOM nodes get moved, not recreated.
- **Pure pipe didn't update after `push`?** Same reference. Use immutable update; `pure: false` is the costly fallback.
- **Constructor vs ngOnInit?** Constructor = DI only, inputs unbound. ngOnInit = after first inputs.
- **ViewChild vs ContentChild?** Own template vs projected content; `ngAfterViewInit` vs `ngAfterContentInit`.
- **Root singleton vs component provider?** One lazy instance app-wide vs one per component instance.
- **`useClass` vs `useExisting`?** New instance vs alias to the same instance.
- **`inject()` in ngOnInit fails?** No injection context after construction (NG0203).

---

## 🔁 Quiz History
| Topic | Weak points | Status |
|---|---|---|
| 1. Fundamentals | ng-template vs ng-container, attr binding re-writes, pure/impure flip | Done, revise |
| 2. Comm & Lifecycle | ngOnChanges reference rule, missed ngAfterViewInit in order | Done, revise |
| 3. Services & DI | predict-output tracing, useFactory vs useExisting | Done, revise |