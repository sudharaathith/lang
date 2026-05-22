# Lang — A Language That Compiles to JavaScript

## Overview

**Lang** is a statically typed, expression-oriented language that compiles to readable JavaScript. Its syntax draws from modern systems languages while integrating cleanly with the JS runtime.

### Goals

- Pattern matching, enums, structs, and traits
- Compile to clean, idiomatic JS
- Zero-cost abstractions where possible
- Interop with existing JS/TS ecosystems

### Key Features

- **Expression-Oriented** — all blocks, control structures, and loops yield values
- **Algebraic Data Types** — enums with variants, structs
- **Pattern Matching** — exhaustive, with destructuring
- **Empty-Slot Inference** — `Result<T,>` and `Result<,E>` auto-infer missing types
- **Inline Enums** — enums are structural: `enum { A, B(C) }` ≡ union type `A | B(C)`
- **Type Inference** — full Hindley-Milner style
- **No null** — `Option<T>` and `Result<T, E>` instead
- **Traits** — three kinds: Pure (vTable), Heavy (data + mixin), Duck (structural)
- **Trinity Loop System** — `for..in`, `while`, `loop` as expressions with `break` values
- **Unified Memory** — explicit shallow copy, `&` / `&mut` references, `*` deep copy
- **Macro System** — `macro` functions with `derive!`, `grammar!`, `function_syn!` ingestors and a `code!` template engine

---

## 1. Syntax Foundations

Lang is entirely expression-oriented. Except for top-level struct and enum declarations, every block, control structure, and loop yields a value.

### Variables

```
let x: number = 42;    // immutable, explicit type
let mut y = 10;         // mutable, type inferred
let mut z: number = 5;  // mutable, explicit type
```

### Functions

```
fn add(a: number, b: number) -> number {
    a + b  // implicit return (no trailing semicolon)
}
```

### Structs

```
struct Point {
    x: number,
    y: number,
}
```

### Expressions Yield Values

```
struct User { id: number, role: string }

fn check(id: number) -> string {
    let access = match id {
        0 => "Root",
        _ => "Standard"
    };

    if access == "Root" {
        "Overlord"
    } else {
        "User"
    }
}
```

### Pattern Matching

```
match value {
    Some(x) => x,
    None    => 0,
}
```

---

## 2. Type System

### Type Inference

Lang uses full Hindley-Milner-style type inference. Inference is strongest for local variables, expression chains, and function bodies. Explicit annotations are preferred at public APIs, trait boundaries, and complex structural unions.

### Inference Complexity Limits

Lang uses bounded inference rather than unlimited global inference. The compiler maintains an internal complexity budget covering recursive type expansion, union growth, trait resolution depth, and structural nesting depth. If inference exceeds the budget, compilation fails with a diagnostic requesting an explicit annotation.

```
let result: Result<User, ApiError> = complex_pipeline();
```

```
Type inference exceeded complexity budget.
Please provide an explicit type annotation.
```

### Enums and Algebraic Data Types

Enums are structural. `enum { A, B(C) }` is synonymous with the inline union type `A | B(C)`. Named enums are nominally typed; anonymous enums are structurally typed.

### Inline Enums

Inline enums let you express union types directly without declaring a named enum. The compiler normalizes variant ordering so these two are equivalent:

```
enum { A(int), B(string) }
enum { B(string), A(int) }
```

### Anonymous Enum Inference

Functions may infer anonymous structural enums automatically from their return branches:

```
fn x() {
    if cond {
        A(5)
    } else {
        B("hi")
    }
}
// Infers: enum { A(int), B(string) }
```

This applies to return values, expression branches, and propagated `Result` errors.

### Empty-Slot Inference

When returning unions where one or both type slots should be auto-inferred, use the **Empty-Slot Syntax** (`Result<T,>` or `Result<,E>`). The LSP displays the computed union as a virtual type overlay.

```
// Trait constraints catch typos; the empty slot infers the error union
fn process(id: number) -> Result<User, > {
    if id < 0 {
        return Err(InvalidId); // Inline unit variant → emits scalar string
    }
    let data = db.fetch(id)?; // '?' auto-aggregates incoming error variants

    Ok(User { id, role: "Guest" })
}

// LSP renders overlay: Result<User, InvalidId | DbTimeout | ConnectionLost>
```

The compiler collects all returned variants from a function to form the inferred enum:

```
// Error type is inferred as NetworkError | DbError | UnknownError
fn my_fun() -> Result<(), > {
    if !connected {
        return Err(NetworkError);
    }
    let data = db.query()?;  // auto-propagates DbError
    validate(data)?;          // auto-propagates UnknownError
    Ok(())
}
```

This works for any enum — the compiler unifies all variant usage into an inferred enum type.

### Compile-Time Type Guards

Trait bounds on variant allocations catch typos at compile time instead of inferring them into open unions.

```
enum Result<T, E> where E: Error {
    Ok(T),
    Err(E)
}

fn fetch() -> Result<(), _> {
    if failed {
        return Err(NetwrkError); // Compile-time error: 'NetwrkError' does not implement 'Error'
    }
    Ok(())
}
```

### Built-in Types

| Lang Type    | JS Output                         |
|--------------|-----------------------------------|
| `int`        | `number` (with truncation)        |
| `float`      | `number`                          |
| `number`     | `number`                          |
| `string`     | `string`                          |
| `bool`       | `boolean`                         |
| `void`       | `undefined`                       |
| `Array<T>`   | `Array`                           |
| `Json`       | `any` (typed enum)                |
| `Option<T>`  | `T \| undefined` with guards      |
| `Result<T,E>`| `{ok: T} \| {err: E}`            |

### Numeric Primitives: int and float

Lang splits numbers into two distinct compile-time types for precise data intent.

- **`float`** — maps directly to the native JavaScript 64-bit float (`number`).
- **`int`** — a compile-time semantic constraint. The compiler auto-injects zero-cost bitwise truncation after arithmetic operations.

```
let mut count: int = 5;
count /= 2; // Evaluates to 2 (decimal truncated)
```

Emitted JS:
```js
let count = 5;
count = (count / 2) | 0; // Bitwise OR 0 forces V8 integer optimization
```

### The Native Json Algebraic Data Type

Lang provides a core-library, strongly typed structural `Json` enum to eliminate the need for an untyped `any` or open object layer when parsing external inputs.

```
pub enum Json {
    Null,
    Bool(bool),
    Int(int),
    Float(float),
    Str(string),
    Array(Array<Json>),
    Object(Map<string, Json>),
}
```

---

## 3. Value & Memory Semantics

### Assignment and Isolation

`let a = b` creates a new isolated structural value rather than sharing mutable state. This prevents accidental mutation propagation between variables.

```
struct App {
    config: Config
}

let a = app;
a.config.theme = "dark"; // Mutating a does NOT mutate app
```

Assignment is **safe by default**: accidental shared mutation is prevented, mutable sharing must be explicit, and APIs remain predictable.

The semantic model is intentionally simple:

| Operation   | Mental Model     |
|-------------|------------------|
| `let a = b` | Isolated value   |
| `&b`        | Shared alias     |
| `*b`        | Deep clone       |

### Pass Semantics

Since JS has garbage collection, ownership isn't needed — but pass semantics matter.

| Kind                              | Behavior                                             |
|-----------------------------------|------------------------------------------------------|
| **Primitives** (`number`, `string`, `bool`) | Always copy (by value)                     |
| **Structs**                       | Shallow copy by default. `Copy` trait for implicit, `Clone` trait for deep copy via `.clone()` |
| **Reference** `&T`                | Pass by reference — shared access                    |
| **Mutable reference** `&mut T`    | Pass by mutable reference — exclusive access         |

```
let p = Point { x: 1, y: 2 };
let q = p;          // shallow copy (implicit Copy)
let r = p.clone();  // deep copy (Clone trait)

fn read(p: &Point)     { }
fn write(p: &mut Point){ }
```

The core pass and allocation operators:

| Operator      | Action           | Semantics                                          | Emitted JS                          |
|---------------|------------------|----------------------------------------------------|-------------------------------------|
| `let b = a;`  | Shallow copy     | Fields copied one layer deep                       | `Object.assign({}, a)` or inline clone |
| `&` / `&mut`  | Shared reference | Creates a managed reference layer (`&T` / `Ref<T>`) | Passes unified box wrapper: `{ value: T }` |
| `*`           | Deep copy        | Recursively duplicates all nested properties       | `lang_runtime.deep_clone(a)`        |

### References (`&` and `&mut`)

The referencing operator `&` maps directly onto the built-in `Reference` trait, making `&T` and `Ref<T>` completely synonymous.

```
trait Reference {
    type Output;
}

impl Reference for number {
    type Output = Ref<number>;
}
```

`&mut` does **not** implement exclusive borrows. Lang does not use ownership or lifetime tracking because the runtime target is garbage-collected JavaScript.

Instead, `&mut` acts as:
- a mutation-intent marker
- an API contract
- an optimization hint for the compiler

```
fn update(data: &mut State) {
    data.count += 1;
}
```

This communicates that the function mutates the provided value and that mutation is intentional and observable. Multiple mutable references may exist simultaneously. The goal is API clarity without borrow-checker complexity.

### Explicit Sharing

Shared mutable state is opt-in via references.

| Syntax          | Meaning                       |
|-----------------|-------------------------------|
| `let a = b`     | Isolated structural copy      |
| `&b`            | Shared reference              |
| `&mut b`        | Shared mutable reference      |
| `*b` / `b.clone()` | Explicit deep copy         |

### Invisible Dereferencing

Developers manipulate reference variables directly without pointer syntax. The compiler auto-injects property accessors.

```
let mut x = 5;
let y: &mut number = &mut x;

y += 1;      // No asterisk needed
println(x);  // Outputs: 6
```

Emitted JS:
```js
let x = { value: 5 };
let y = x;
y.value += 1;
console.log(x.value);
```

### The Reference Flattening Law

Nested references are structurally collapsed to prevent multi-layer object-jump chains:

$$\text{Ref}\langle\text{Ref}\langle T\rangle\rangle \implies \text{Ref}\langle T\rangle$$

```
let mut x = 10;
let y: &mut number = &mut x;      // Ref<number>
let z: &mut Ref<number> = &mut y; // Flattens to Ref<number>

z += 5; // Compiler emits: x.value += 5 (single property access)
```

### References via Escape Analysis

Lang tracks borrows through static analysis — paying the container allocation cost only when references escape scope boundaries.

```
fn increment(num: &mut number) { *num += 1; }

let mut active = 10;
increment(&mut active); // Escapes frame → needs boxing ({ value: 10 })

let mut local = 5;
local += 2; // Remains local → optimized out, no allocation
```

### Deep Copy Semantics

Deep copies are always explicit:

```
let cloned = *value;        // deep copy via * operator
let cloned = value.clone(); // deep copy via Clone trait
```

This recursively duplicates nested structures. The design goal is to prevent hidden expensive operations during normal assignment.

### Copy Optimization and Compiler Warnings

The compiler may emit warnings for unnecessary copies:

```
let temp = value;
consume(temp); // Warning if value is never reused
```

```
Warning: Value copied unnecessarily.
Consider using `value` directly.
```

The compiler may also warn about unnecessary deep copies, avoidable allocations, and unused references — providing performance guidance without ownership complexity.

### Unified Line-of-Use Closure Captures

Instead of global function-level flags, variable capture modifiers are declared explicitly on the exact execution line inside the closure. The compiler hoists initialization into a setup phase to eliminate race conditions.

```
let mut counter = 0;
let mut stats = Stats { hits: 10, errors: 0 };

scheduler.queue(fn() {
    &mut counter += 1;       // Shared reference: live access to parent box
    let mut local = *stats;  // Deep copy: recursive isolated snapshot
    let mut shallow = stats; // Shallow copy: single-layer snapshot
});
```

Compiler translation pipeline:
```js
// --- Parent Scope ---
let counter = { value: 0 };
let stats = { hits: 10, errors: 0 };

// --- Setup Phase (at closure creation) ---
let captured_deep    = lang_runtime.deep_clone(stats);
let captured_shallow = Object.assign({}, stats);

scheduler.queue(function() {
    counter.value += 1;
    let local   = captured_deep;
    let shallow = captured_shallow;
    local.hits += 1;
});
```

Parentheses dictate parsing precedence for immediate operations on captured values:

```
(&mut counter).count();
```

---

## 4. The Trinity Loop System

Iteration is driven by three expression-based loop constructs. Custom collection loops use the `Iter` trait via structural variants, while primitive `Array` targets are compiler-optimized down to zero-cost raw index loops.

```
trait Iter {
    type Item;
    fn next(&mut self) -> Option<Self::Item>; // Option is Some(T) | None
}
```

All three loop forms are expressions. A `break` value short-circuits the loop and becomes the loop's result; the `else` branch executes when the loop completes without a `break`.

```
let matched_item = for item in collection {
    if item.is_valid() {
        break Some(item); // Short-circuits loop and assigns value
    }
} else {
    None // Executes if loop completes without breaking
};
```

---

## 5. Traits and Polymorphism

Polymorphism maps user intent to three distinct runtime optimization strategies, generating clean JavaScript objects that maximize engine inline caches.

### Pure Trait — Dictionary-Passing vTable

```
trait Drawable {
    fn draw(&self);
}

struct Circle { radius: number }
impl Drawable for Circle {
    fn draw(&self) { /* ... */ }
}
```

→ Emitted JS: `Drawable_Circle = { draw(self) { ... } }`

### Heavy Trait — Data Fields + Mixin Injection

```
trait Named {
    name: string,
}

struct User impl Named {
    id: number,
}
```

→ Emitted JS: `name` injected into instance — `class User { constructor(id, name) { this.id = id; this.name = name; } }`

### Duck Trait — Structural Subtyping

Any struct with matching fields automatically satisfies a Duck trait. No explicit `impl` is needed.

```
duck Person {
    name: string,
    age: number,
    fn data(self) { println(self.name); }
}
```

→ Emitted JS: Extension function namespace — `Person_Trait = { data(self) { ... } }`

### Method Resolution and UFCS

Local struct methods take priority over Duck traits. Universal Function Call Syntax (UFCS) resolves collisions.

```
struct User { name: string }
impl User { fn data(self) { println("User"); } }

let u = User { name: "Alice" };
u.data();        // Prioritizes local struct method
Person::data(u); // UFCS: explicitly invokes Duck trait method
```

### The Strict Orphan Rule

To guarantee compilation determinism and prevent open namespace pollution, Lang enforces the **Orphan Rule**:

> An `impl` block is valid only if **either** the trait **or** the target type is local to the current module. Implementing an external trait for an external or primitive type is a compile-time error.

**Conflict resolution patterns:**

- **Newtype Pattern** — Wrap external types in a local structural tuple struct. The compiler's escape analysis optimizes out the wrapper where possible.
- **Duck Traits** — Use structural duck typing to inject functionality across types dynamically without explicit conflicting `impl` declarations.

---

## 6. Data Transformation: From and Into

Implementing `From` automatically provides a blanket implementation for `Into` via compiler macro synthesis:

$$\text{impl } From\langle T\rangle \text{ for } U \implies \text{impl } Into\langle U\rangle \text{ for } T$$

```
struct UserProfile {
    id: int,
    username: string,
}

impl From<Json> for Result<UserProfile, string> {
    fn from(json: Json) -> Self {
        match json {
            Json::Object(map) => {
                let id = match map.get("id")?.into::<int>() {
                    Some(i) => i,
                    None => return Err("Missing or invalid ID"),
                };
                let username = match map.get("username")?.into::<string>() {
                    Some(s) => s,
                    None => return Err("Missing or invalid username"),
                };
                Ok(UserProfile { id, username })
            }
            _ => Err("Expected a JSON Object"),
        }
    }
}
```

---

## 7. Macro System and Compile-Time Code Generation

Every macro in Lang shares an identical functional footprint: it accepts a unified compiler context object (`ctx`) and must explicitly evaluate to a strongly-typed `Result` containing either raw token arrays or an explicit compiler diagnostic error.

$$\text{Macro Signature: } f(\text{ctx}) \rightarrow \text{Result}\langle\text{Tokens}, \text{MacroError}\rangle$$

```
pub enum MacroError {
    SyntaxError({ message: string, line: int, column: int }),
    ValidationError({ message: string }),
    GrammarMismatch({ expected: string, found: string }),
}
```

### 7.1 The Three Structural Compiler Ingestors

Developers pass the standard macro `ctx` into one of three native compiler macros to infer clean, local, anonymous structural metadata shapes.

#### `grammar!(ctx, { ... })` — For Custom Blocks and DSLs

Parses custom code block interiors directly into a single anonymous root structural object. Uses native assignment syntax (`=`) and pipes (`|`) for local inline structural unions.

```
let stylesheet = grammar!(ctx, {
    root     = rules:css_rule*
    css_rule = selector:ident "{" properties:prop* "}"
    prop     = key:ident ":" value:css_val ";"
    css_val  = Hex(r"#([A-Fa-f0-9]{6})") | Unit(r"[0-9]+px")
});
// Resulting type: a single anonymous object containing a vector sequence: stylesheet.rules
```

#### `derive!(ctx)` — For Type Attributes

Parses a target struct or enum layout directly into a pre-defined, compile-time algebraic enum named `Implable`. Attributes can be stacked on a single line via commas.

```
// Usage: @debug, copy, clone
// Parses target layouts into:
enum Implable {
    Struct({ name: string, fields: Vec<{ name: string, data_type: string }> }),
    Enum({ name: string, variants: Vec<{ name: string, has_payload: bool }> }),
}
```

#### `function_syn!(ctx, { ... })` — For Call-Site Utilities

Parses comma-separated arguments inside linear expression sequences `(...)` directly into an accessible, validated parameter object.

```
let args = function_syn!(ctx, {
    root = path:string_literal "," component:ident
});
```

### 7.2 The `code!({ ... })` Templating Engine

The `code!` macro evaluates directly to `Ok(Tokens)` and enforces a strict **Literal vs. Control Boundary Law** using Svelte/JSX-style structural brackets (`{#...}`):

> **The Literal Boundary Law**: Everything written nakedly inside `code!({ ... })` is treated as literal, high-level, native Lang code to be emitted directly into the user's file. Any directive interacting with compile-time metadata must be explicitly wrapped inside compile-time block brackets (`{# directive }` ... `{/directive}`).

**Core structural directives:**

- `{#match ...} {#case Pattern} ... {/case} {/match}` — Routes compile-time generation branches based on metadata variants.
- `{#each vector as item, index} ... {/each}` — Unrolls structural token blocks at compile time.
- `{#if condition} ... {:else} ... {/if}` — Conditionally trims or injects output tokens.
- `{#if let Pattern = optional} ... {/if}` — Destructures optional compile-time properties inside the generation frame.
- `#variable` — Splices a local macro variable's identifier or value directly into output.

### 7.3 Complete Paradigm Demonstration

This production-ready `@debug` derive macro exhibits all components working together, outputting clean, type-safe, cross-platform native Lang logging primitives.

```
macro debug(ctx) -> Result<Tokens, MacroError> {
    // 1. Ingest target type layout metadata
    let target = derive!(ctx);

    // 2. Declaratively unroll the code block via the code! template engine
    return code!({
        {#match target}
            {#case Struct(s)}
                impl #s.name {
                    pub fn log(&self) {
                        log!("[Struct #s.name] " +
                            {#each s.fields as field, index}
                                {#if index > 0} + ", " + {/if}
                                "#field.name: " + this.#field.name
                            {/each}
                        );
                    }
                }
            {/case}

            {#case Enum(e)}
                impl #e.name {
                    pub fn log(&self) {
                        match self {
                            {#each e.variants as variant}
                                {#if let Some(payload) = variant.payload}
                                    #variant.name(val) => log!("[Variant #variant.name]:", val),
                                {:else}
                                    #variant.name => log!("[Variant #variant.name]"),
                                {/if}
                            {/each}
                        }
                    }
                }
            {/case}
        {/match}
    });
}
```

> **Note:** Macros will be introduced incrementally. Initial implementations will behave as compiler-driven AST transforms. Advanced helper systems (`derive!`, `grammar!`, `function_syn!`, `code!`) will follow after the core compiler stabilizes.

---

## 8. Inline JavaScript Blocks

The `js { ... }` block acts as an expression boundary allowing developers to drop into raw ECMAScript for browser APIs, performance hot-paths, or npm integration.

```
fn get_local_storage(key: string) -> Result<string, string> {
    js {
        try {
            const item = localStorage.getItem(key);
            if (item === null) throw new Error("Key not found");
            return item;
        } catch (e) {
            return { type: "Err", payload: e.message };
        }
    }
}
```

**Safety and inference rules:**

- **No unsafe keyword required** — pragmatic syntax for rapid web prototyping.
- **Exception interception** — Lang uses explicit `Result<T, E>`. Any JS runtime errors must be isolated inside the `js` block using native `try/catch` and translated to structural variants.
- **Hindley-Milner type unification** — the compiler does not parse code inside the `js` block. It reads the entering types and infers the output type from how the block's value unifies within the outer Lang context.
- **Value layout uniformity** — values returned from a `js` block map directly to Lang's optimized enum representations: flat string → unit variant, `{ type: "Err", payload: x }` → complex variant.

---

## 9. Emitted JavaScript

### Compilation Target

- Output: ES6+ JavaScript modules
- Source maps generated
- Optional TypeScript declaration files (`.d.ts`)

### Value-Based Enum Optimization

The value-based optimization pipeline keeps JS output lean, transforming variant matches into primitive evaluations:

- **Unit variants** → scalar strings
- **Simple payloads** → passed directly
- **Complex variants** → `{ type, payload }` objects

```
// Source
fn process_transaction(id: number) -> Result<User, > {
    if id < 0 { return Err(InvalidId); }
    let data = db.fetch(id)?;
    Ok(User { id, role: "Guest" })
}
```

```js
// Emitted JS
function process_transaction(id) {
    if (id < 0) return "InvalidId"; // Unit variant → scalar string

    const _res1 = db.fetch(id);
    if (_res1 && _res1.type === "Err") return _res1; // Forward complex payload

    const data = _res1;
    return { id: id, role: "Guest" }; // Direct payload
}
```

Another example:

```
fn check(score: number) {
    if score == 0 { return Timeout; }
    if score < 50 { return Err("Fail"); }
    Ok(score)
}
```

```js
function check(score) {
    if (score === 0) return "Timeout";                        // unit → scalar
    if (score < 50) return { type: "Err", payload: "Fail" }; // complex variant
    return score;                                              // simple → direct
}
```

---

## 10. Compiler Philosophy

Lang prioritizes predictable semantics, explicit sharing, safe-by-default value behavior, and JS-runtime-aware optimization.

The optimizer may internally remove unnecessary copies, flatten references, reuse allocations, perform escape analysis, and apply structural sharing — as long as observable behavior remains unchanged.
