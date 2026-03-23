# Doorlang — Language Design

> *Simple as a door.*

A door is not clever, not smart, not magic. It does not surprise you.
You always know exactly what it does, and it does it every time.
That is the standard Doorlang holds itself to.

---

## Design Goals

### 1. Manual memory, maximum control
No garbage collector. No borrow checker. Memory is managed manually.
Behavior on memory errors (use-after-free, double-free) is defined by the language
specification — not left as pure undefined behavior.

### 2. Safety through types, not through the compiler fighting you
Null safety and error handling are enforced by the type system.
The programmer takes responsibility for memory; the type system handles the rest.

### 3. Expressive, bounded type system
Algebraic data types, bounded generics, interfaces, and type inference.
No C++ template duck-typing — constraints are explicit and checked at definition site.

### 4. Explicit over implicit
No hidden allocations. No hidden metadata. No implicit numeric conversions.
No exceptions. No function overloading. Errors are values. Nullable types are opt-in.
If two functions do different things, they have different names.

### 5. Consistent, minimal syntax
`fn`, `let`, `var`. `.` for all member access. `::` for module paths only.
No ceremony, no redundancy.

---

## Non-Goals

- Garbage collection
- Borrow checker / lifetime annotations
- Class inheritance (interfaces only)
- Exceptions
- Implicit numeric coercion
- Function overloading
- Anonymous / positional tuples

---

## Memory Model

No GC. No borrow checker. Manual allocation and deallocation.
Structs have value semantics — stack-allocated. Copy types are copied on assignment.
Non-Copy types require an explicit `.move()` call to transfer ownership — the source is
reset to a defined safe state afterward. Temporaries (function returns, literals,
expressions) are exempt and can be assigned directly.
Heap allocation is explicit via `alloc` / `alloc_buf`.
No hidden allocator metadata — sizes are always explicit in the type.
Behavior on misuse is defined per specification, not pure UB.

---

## Primitive Types

**Signed integers**

| Type  | Description                          |
|-------|--------------------------------------|
| `I8`  | 8-bit signed integer                 |
| `I16` | 16-bit signed integer                |
| `I32` | 32-bit signed integer                |
| `I64` | 64-bit signed integer                |
| `Int` | platform-sized signed integer (isize)|

**Unsigned integers**

| Type   | Description                           |
|--------|---------------------------------------|
| `U8`   | 8-bit unsigned integer                |
| `U16`  | 16-bit unsigned integer               |
| `U32`  | 32-bit unsigned integer               |
| `U64`  | 64-bit unsigned integer               |
| `UInt` | platform-sized unsigned integer (usize)|
| `Byte` | alias for `U8`                        |

**Floats**

| Type  | Description       |
|-------|-------------------|
| `F32` | 32-bit IEEE 754   |
| `F64` | 64-bit IEEE 754   |

**Other**

| Type         | Description                                        | Literals        |
|--------------|----------------------------------------------------|-----------------|
| `Bool`       | boolean                                            | `true`, `false` |
| `Char`       | Unicode scalar value                               | `'a'`, `'\n'`   |
| `StringView` | UTF-8 string view — immutable fat pointer to bytes | `"hello"`       |
| `String`     | UTF-8 string — heap-allocated, owned               | —               |
| `Unit`       | no value                                           | `()`            |
| `Never`      | diverging type                                     | —               |

Numeric literals have no suffixes. The type is inferred from context.
When ambiguous, integer literals default to `I64` and float literals to `F64`.

---

## Pointer Types

Two pointer kinds, orthogonal to binding mutability:

| Type   | Meaning                            |
|--------|------------------------------------|
| `*T`   | mutable pointer — read and write   |
| `&T`   | immutable pointer — read only      |
| `*?T`  | nullable mutable pointer           |
| `&?T`  | nullable immutable pointer         |

**Taking a pointer:** `&x` for both — the declared type determines mutability.
**Dereferencing:** prefix `*ptr`.

Binding mutability (`let`/`var`) and pointer mutability (`*T`/`&T`) are independent:

```
let p: *Int = &x   // binding fixed, can mutate through: *p = 10
var p: *Int = &x   // binding reseatable, can mutate through
let p: &Int = &x   // binding fixed, cannot mutate through
var p: &Int = &x   // binding reseatable, cannot mutate through
```

Taking a `*T` to a `let` binding is allowed — `let` controls the binding, not the memory.
`*T` can be passed where `&T` is expected (implicit narrowing). Reverse requires explicit cast.

---

## Array and Slice Types

| Type      | Meaning                                            |
|-----------|----------------------------------------------------|
| `[T]`     | unsized slice — must be behind a pointer           |
| `[T; N]`  | fixed-size array, N is compile-time const          |
| `*[T]`    | mutable fat pointer — ptr + len, writable          |
| `&[T]`    | immutable fat pointer — ptr + len, read only       |
| `*?[T]`   | nullable mutable fat pointer                       |
| `&?[T]`   | nullable immutable fat pointer                     |

`[T]` is unsized — it cannot be used as a value type directly, only behind `&[T]` or `*[T]`.

`*[T]` and `&[T]` are compiler-known fat pointer types (pointer + length bundled).
The length is readable via `.len` but not assignable — no desync possible.
No hidden allocator metadata — the fat pointer itself carries the length,
so `free_buf` knows exactly how much to release without secret headers.

`[T; N]` has value semantics (stack-allocated). `N` must be a compile-time constant.

Array literals produce a `[T; N]` with `N` inferred from the element count.
A `[T; N]` can be used where `&[T]` or `*[T]` is expected.

```
let arr: [Int; 4] = [1, 2, 3, 4]
let s: *[Int] = &arr                      // mutable slice over stack array
let v: &[Int] = &arr                      // immutable view over stack array
println(s.len)                            // readable
// s.len = 99                             // compile error: len is not assignable
```

---

## Allocation

Global allocator available by default. Custom allocators can be passed explicitly
and coexist with the global one — same function names as methods on the allocator object.

### Single object

```
fn alloc<T>(init: T? = null) -> *T
fn free(ptr: *T)
```

```
let p: *Point = alloc<Point>(Point { x = 1.0, y = 2.0 })
let p: *Point = alloc<Point>()          // uninitialized
free(p)
```

`free(ptr: *T)` — size is `sizeof(T)`, known at compile time. No hidden metadata.

### Runtime-sized array

```
fn alloc_buf<T>(n: Int, fill: T? = null) -> *[T]
fn free_buf(s: *[T])
```

```
let buf: *[Int] = alloc_buf<Int>(100, 0)    // 100 ints, all zero
free_buf(buf)                                // len known from fat pointer
```

`free_buf` knows the size from the fat pointer's bundled length — no hidden allocator header.

### Fixed-size heap array

```
let arr: *[Int; 10] = alloc<[Int; 10]>()
free(arr)
```

### Custom allocator

```
let p   = arena.alloc<Point>(Point { x = 1.0, y = 2.0 })
let buf = arena.alloc_buf<Int>(100)
arena.free(p)
arena.free_buf(buf)
```

Custom allocators implement the `Allocator` system interface.

---

## Variables

```
let x = 42          // immutable binding, inferred as Int
let y: Int = 10     // immutable binding, explicit type
var z = 0           // mutable binding
z = z + 1           // ok
// x = 5            // compile error: let binding is not reseatable
```

---

## Type Inference

Doorlang supports type inference — explicit type annotations are optional in most positions.
The compiler infers types from context: initializer expressions, function arguments, and return values.

```
let x = 42          // inferred: Int (default for integer literals)
let pi = 3.14159    // inferred: F64 (default for float literals)
let name = "Door"   // inferred: StringView
```

Inference interacts with generics, interfaces, and nullability.
The exact algorithm, scope, and limitations are to be determined.

---

## Statements and Expression Semantics

Doorlang has no semicolons at line endings. Statements are newline-terminated.
A line continues onto the next when it ends with an operator, comma, or open bracket.

```
let x = a + b           // statement ends here
let y = a +
    b                   // continues — ends with operator
let z = foo(a,
    b)                  // continues — ends with comma inside open bracket
```

**No implicit block return value.** A block `{ ... }` does not return the value of its
last expression. Function bodies require an explicit `return` statement, or the
single-expression `= expr` form.

```
fn double(n: Int) -> Int = n * 2          // single-expression — = expr form

fn clamp(n: Int, lo: Int, hi: Int) -> Int {
    if n < lo { return lo }
    if n > hi { return hi }
    return n
}
```

**`if` and `loop` produce values** and can appear on the right-hand side of a binding
or as a function argument.

```
let label = if score >= 90 { "A" } else { "B" }
```

**`match` is a statement** — it does not produce a value. To capture a result from a
match, declare a `var` binding before it and assign inside each arm.

```
var area: F64 = 0.0
match shape {
    Shape.Circle(d)    => area = 3.14159 * d.radius * d.radius
    Shape.Rectangle(d) => area = d.width * d.height
    Shape.Dot          => area = 0.0
}
```

Arbitrary blocks (`{ ... }`) are not expressions — only `if` and `loop` produce values.

---

## Move Semantics and Value Lifecycle

### Copy types

Opt-in via `Copy` system interface marker. Only valid for POD types — no `Drop` fields
anywhere in the field hierarchy. Assignment = pure bitwise copy, source unchanged.

```
struct Point {
    let x: F64
    let y: F64
}
impl Copy for Point {}    // explicit opt-in

let p1 = Point { x = 1.0, y = 2.0 }
let p2 = p1               // bitwise copy — both p1 and p2 are valid
```

`impl Copy for T` is a compile error if `T` contains any field with `Drop`.

### Non-Copy types (default)

All structs not marked `Copy` require an explicit `.move()` call to transfer ownership.
`.move()` copies the value to the destination then calls `reset` on the source.
Non-Copy types must implement `Move` (and therefore `Reset`) — compile error otherwise.

**Temporaries are exempt.** A value produced by a function call, struct/union literal,
or control-flow expression has no persistent address and can be assigned directly.
The rule: an expression is a temporary if and only if its root is a fresh value.
Field access and indexing propagate temporary status when the root is a temporary;
they require `.move()` when the root is a named binding.

```
// Temporary roots — no .move() needed
let b1 = makeBuffer()                           // function return
let b2 = Buffer { data = alloc_buf<Int>(100) }  // struct literal
let b3 = makeBuffers()[0]                       // index of a temporary
let b4 = makeWrapper().inner                    // field of a temporary

// Named bindings — .move() required
let b5 = b1.move()           // b1 is reset after this — b1.data is now null
let d  = b2.data.move()      // field of a named binding
let b6 = buffers[0].move()   // index into a named binding
```

### System interfaces for lifecycle

```
system interface Copy {}       // marker — enables implicit bitwise copy on assignment

system interface Default {
    fn default() -> Self       // construct a canonical empty/zero value
}

system interface Reset {
    fn reset(*self)            // put self into a safe moved-from state
}

system interface Move: Reset {
    fn move(*self) -> Self     // transfer value out, reset source
}

system interface Drop {
    fn drop(*self)             // cleanup raw resources — called at scope exit or free(p)
}
```

Blanket implementations — automatic derivation for common cases:

```
// Any type with Default gets Reset for free
default impl Reset for T where T: Default {
    fn reset(*self) { *self = T.default() }
}

// Any type with Reset gets Move for free
default impl Move for T where T: Reset {
    fn move(*self) -> Self {
        let value = *self    // bitwise copy
        self.reset()
        value
    }
}
```

Types with `Drop` that lack `Default` must implement `Reset` (and thereby `Move`) explicitly:

```
impl Reset for Platform {
    fn reset(*self) { self.handle = null }    // defines the moved-from state
}

impl Drop for Platform {
    fn drop(*self) {
        if self.handle != null { os.platform_shutdown(self.handle) }
    }
}
```

### Compiler-generated destructor chain

Every struct has a compiler-generated destructor that recursively calls `drop` on
any fields implementing `Drop`. Explicit `Drop` impl is only needed for structs that
directly own raw resources (heap pointers, OS handles, etc.).

```
struct App {
    var platform: Platform    // Platform has Drop
    var buffer:   Buffer      // Buffer has Drop
    var name:     String      // String has no Drop
}
// App goes out of scope:
// → platform.drop() called
// → buffer.drop() called
// → name: nothing
// No explicit Drop impl needed on App
```

### Assignment and destruction rules summary

| Type | From named binding | From temporary | Scope exit |
|---|---|---|---|
| `Copy` | implicit copy, source unchanged | implicit copy | nothing (no `Drop` fields) |
| non-Copy, no `Drop` fields | `.move()` required — copy + reset | direct assignment | nothing |
| non-Copy, has `Drop` fields | `.move()` required — copy + reset | direct assignment | destructor chain called |
| explicit `Drop` | `.move()` required — copy + reset | direct assignment | `drop` called |

---

## Structs

Value types — stack-allocated. Copy types are copied on assignment; non-Copy types use move semantics.
Fields declared with `let` are immutable after construction, `var` fields are mutable.

```
struct Point {
    let x: F64
    let y: F64
}

struct Counter {
    var count: Int
}

let p = Point { x = 1.0, y = 2.0 }
// p.x = 5.0    // compile error: let field

// Destructuring
let Point { x, y } = p
```

Methods are defined in `impl` blocks. Receiver syntax:
- `(&self)` — immutable receiver, cannot mutate self
- `(*self)` — mutable receiver, can mutate self

```
impl Counter {
    fn increment(*self) {
        self.count += 1
    }

    fn value(&self) -> Int = self.count
}
```

---

## Enums

Named constants, no associated data. Optionally explicit integer values.

```
enum Direction { North, South, East, West }

enum Status { Ok = 0, Err = 1, Pending = 2 }

let d = Direction.North
let s = Status.Pending
```

Variants accessed via `.` on the enum name.

### Implicit member syntax

When the expected type is statically known from context, enum variants can be written
with a leading `.` instead of the full `EnumName.Variant`:

```
fn move_player(dir: Direction) { ... }
move_player(.North)                   // equivalent to Direction.North

let d: Direction = .South             // type known from annotation

struct Config { var mode: Status }
let c = Config { mode = .Pending }    // type known from field type
```

Also valid in match arm patterns:

```
fn describe(d: Direction) -> StringView {
    var result: StringView = ""
    match d {
        .North => result = "up"
        .South => result = "down"
        .East  => result = "right"
        .West  => result = "left"
    }
    return result
}
```

Compile error if the type cannot be statically determined from context.

---

## Unions

Tagged unions — each variant is backed by a named enum used as the discriminant.
The backing enum must be defined separately. Variant payloads must reference
externally defined types — no inline struct definitions. This is intentional:
forcing named types prevents architectural decay from accumulating anonymous fields.

```
struct CircleData {
    let radius: F64
}
struct RectangleData {
    let width:  F64
    let height: F64
}

enum ShapeKind { Circle, Rectangle, Point }

union Shape: ShapeKind {
    Circle(CircleData)       // external type as payload
    Rectangle(RectangleData) // external type as payload
    Point                    // void variant
}

let s = Shape.Circle(CircleData { radius = 3.0 })
let s: Shape = .Circle(CircleData { radius = 3.0 })   // implicit member syntax
```

A union where all variants are void is a warning — use a plain `enum` instead.
The backing enum (`ShapeKind`) is a first-class type and can be used independently,
e.g. passing just the tag without the associated data.

---

## Pattern Matching

Exhaustive — compiler enforces all variants are covered.

```
fn area(shape: Shape) -> F64 {
    var result: F64 = 0.0
    match shape {
        Shape.Circle(data)    => result = 3.14159 * data.radius * data.radius
        Shape.Rectangle(data) => result = data.width * data.height
        Shape.Point           => result = 0.0
    }
    return result
}

// Guards
fn classify(n: Int) -> StringView {
    var result: StringView = ""
    match n {
        0           => result = "zero"
        x if x < 0 => result = "negative"
        x           => result = "positive"
    }
    return result
}

// Enum matching
fn describe_dir(d: Direction) -> StringView {
    var result: StringView = ""
    match d {
        Direction.North => result = "up"
        Direction.South => result = "down"
        Direction.East  => result = "right"
        Direction.West  => result = "left"
    }
    return result
}

// Nullable pattern
fn describe(opt: Int?) -> StringView {
    var result: StringView = ""
    match opt {
        null => result = "nothing"
        0    => result = "zero"
        x    => result = "some value"
    }
    return result
}
```

---

## Functions

```
// Full form
fn add(a: Int, b: Int) -> Int {
    return a + b
}

// Single-expression body
fn square(n: Int) -> Int = n * n

// Named return struct — anonymous struct, accessed by field name, not position
fn min_max(a: Int, b: Int) -> (min: Int, max: Int) {
    if a <= b { return (min = a, max = b) }
    else      { return (min = b, max = a) }
}

let r = min_max(7, 3)
let lo = r.min

// Named and default arguments
fn connect(host: String, port: Int = 8080, tls: Bool = false) -> String

let c = connect(host = "localhost", tls = true)

// Pointer parameters
fn increment(p: *Int) { *p = *p + 1 }
fn read_val(p: &Int) -> Int = *p

// Generic with bound
fn largest<T: Comparable>(a: T, b: T) -> T =
    if a > b { a } else { b }
```

No anonymous/positional tuples. Named return structs are the idiomatic multi-value return.
No function overloading — different behavior means different names.

---

## Interfaces

Declared with `interface`. Implemented with `impl Interface for Type`.

### Associated types

Interfaces can declare associated types — abstract type members that implementing types define concretely.

```
interface View {
    type Output
    fn view(&self) -> Output
}

impl View for String {
    type Output = StringView
    fn view(&self) -> StringView = ...
}

impl<T> View for List<T> {
    type Output = &[T]
    fn view(&self) -> &[T] = ...
}
```

Associated types can be constrained in bounds:

```
fn print_str<T: View<Output = StringView>>(item: T) {
    println(item.view())
}
```

### Method name rules

- **Intrinsic method + interface method same name** → compile error, always forbidden
- **InterfaceA + InterfaceB same method name on one type** → direct call hidden, disambiguate:

```
instance::InterfaceA.method()
```

### Declaration and implementation

```
interface Display {
    fn display() -> String
}

interface Measurable {
    fn area() -> F64
    fn is_empty() -> Bool = self.area() == 0.0    // default implementation
}

impl Display for Point {
    fn display() -> String = "(${self.x}, ${self.y})"
}
```

### Interface bounds

```
fn print_all<T: Display>(items: &[T]) {
    for item in items { println(item.display()) }
}

fn process<T: Display + Measurable>(item: T) {
    println("${item.display()} — area: ${item.area()}")
}
```

### Dynamic dispatch

```
fn show(item: dyn Display) { println(item.display()) }

let shapes: *[dyn Display] = alloc_buf<dyn Display>(n)
```

### Specialization — `default impl`

A blanket impl marked `default` can be overridden by a more specific impl.
Without `default`, overlapping impls are always a compile error.

```
// overridable fallback
default impl Reset for T where T: Default {
    fn reset(*self) { *self = T.default() }
}

// more specific — wins over the default blanket impl
impl Reset for Platform {
    fn reset(*self) { self.handle = null }
}
```

Priority rules:
- Concrete type impl > blanket impl
- More constrained blanket > less constrained blanket (`T: A + B` beats `T: A`)
- Equal specificity overlap = compile error
- Only `default impl` blanket impls can be overridden

### System interfaces

Built-in interfaces that back language operators and core behavior.
Declared with `system interface` in stdlib. Implemented like any regular interface.

```
system interface Add {
    fn add(&self, other: &Self) -> Self
}

impl Add for Vec2 {
    fn add(&self, other: &Vec2) -> Vec2 =
        Vec2 { x = self.x + other.x, y = self.y + other.y }
}

let v3 = v1 + v2    // desugars to Add.add(v1, v2)
```

---

## Generics

Bounded — constraints required, errors at definition site.

```
struct Pair<A, B> {
    let first:  A
    let second: B
}

fn identity<T>(value: T) -> T = value

fn max<T: Comparable>(a: T, b: T) -> T =
    if a > b { a } else { b }

fn process<T: Display + Measurable>(item: T) { ... }
```

---

## Extension Functions

Add methods to existing types without modifying them.

```
fn Int.isPrime() -> Bool {
    if self < 2 { return false }
    var i = 2
    while i * i <= self {
        if self % i == 0 { return false }
        i += 1
    }
    return true
}

fn String.truncate(max: Int) -> String =
    if self.length <= max { self }
    else { self.take(max) + "..." }
```

---

## Nullability

All types are non-null by default. `T?` is the nullable variant.

```
let name: StringView? = find_user(id)
let display = name ?: "unknown"         // Elvis: both StringView — no allocation
let upper: String? = name?.toUpper()   // safe call: toUpper allocates → String?
```

---

## Result and Error Handling

No exceptions. Errors are `Result<T, E>` values.

```
fn divide(a: Int, b: Int) -> Result<Int, String> {
    if b == 0 { return Err(String.from("division by zero")) }
    return Ok(a / b)
}

fn compute(x: Int, y: Int) -> Result<Int, String> {
    let v = divide(x, y)?    // ? propagates Err, unwraps Ok
    return Ok(v * 2)
}

match compute(10, 2) {
    Ok(v)    => println("result: ${v}")
    Err(msg) => println("error: ${msg}")
}
```

Use `union` types for structured errors, `String` for simple ad-hoc errors.
Type-erased anyhow-style errors: deferred (see TBD section).

---

## Control Flow

```
let label = if score >= 90 { "A" } else { "B" }   // if as expression

var i = 0
while i < 10 { i += 1 }

for i in 0..10  { println(i) }     // exclusive
for i in 0..=10 { println(i) }     // inclusive
for item in items { println(item) }

let result = loop {
    let input = readLine()
    if input == "quit" { break -1 }
    if input.isNotEmpty() { break input.len }
}
```

---

## String Interpolation

Interpolated strings produce a heap-allocated `String`.

```
let name = "Doorlang"
println("Hello, ${name}!")
println("2 + 2 = ${2 + 2}")
```

---

## Member Access and Module Paths

`.` — all member access: methods, fields, enum variants, constants, static functions.
`::` — module path resolution only.

```
shape.area()                                             // instance method
Shape.Circle(CircleData { radius = 3.0 })               // union variant
Direction.North                                          // enum variant
F64.PI                                                   // constant
math::geometry::Shape.Circle(CircleData { radius = 3.0 }) // module path + member access
```

---

## Modules

```
module math::vector

pub struct Vec2 {
    pub let x: F64
    pub let y: F64
}

pub fn dot(a: Vec2, b: Vec2) -> F64 = a.x * b.x + a.y * b.y
```

```
import math::vector::{ Vec2, dot }
```

---

## Strings

Two string types:

| Type         | Description                                              |
|--------------|----------------------------------------------------------|
| `StringView` | Immutable fat pointer into UTF-8 bytes (ptr + len). Value type. String literals are `StringView`. |
| `String`     | Heap-allocated, owned UTF-8 string. Created explicitly.  |

```
let view: StringView = "hello"          // literal — no allocation
let owned: String = String.from("hello") // explicit heap allocation
```

`StringView` is essentially a `&[Byte]` with UTF-8 semantics guaranteed.
It can point into a `String`, a static literal, or any UTF-8 byte buffer.

**Safety:** a `StringView` derived from a `String` becomes invalid if the `String` is freed.
There is no compiler enforcement — this is the programmer's responsibility, consistent with
the rest of the memory model.

`String` implements the `View` interface (see Interfaces — Associated Types):

```
impl View for String {
    type Output = StringView
    fn view(&self) -> StringView = ...
}
```

String interpolation always produces a `String` (heap-allocated).

---

## Const Generics

Follow Rust's model for now — may evolve into a more unified feature later.

```
const MAX_SIZE: Int = 1024    // compile-time constant

struct RingBuffer<T, const N: Int> {
    var data: [T; N]
    var head: Int
    var tail: Int
}

let rb: RingBuffer<Int, 64> = ...
let rb: RingBuffer<Byte, MAX_SIZE> = ...

let arr: [Int; 10] = ...
let arr: [Int; MAX_SIZE] = ...
```

Const parameters are declared with `const` keyword in the type parameter list.
Valid const arguments: literals, named `const` values, simple expressions.
Const functions and complex const evaluation: deferred.

---

## TBD / Deferred

- Attribute system — general `@attr` or similar beyond `system interface`
- `dyn Interface` — needs cleaner design than Rust's object safety rules
- Async / concurrency model
- Error handling — anyhow-style type-erased errors (current `Result` + `union` sufficient for now)
- Const generics — deeper design, currently follows Rust's approach as a starting point
- **Lambdas / closures** — syntax and capture semantics to be designed; needed for higher-order
  functions and any `Mappable`-style interface. Near-term priority. Syntax ideas under consideration:
  - Two-group functions: `fn(factor)(x) = x * factor` — captures are first group, call args second;
    omit first group when no captures. Partial application of named functions falls out naturally.
  - Kotlin-style blocks: `{ it + 1 }` / `{ x -> x + 1 }` with implicit `it` for single param.
    Capture syntax unresolved — candidates: `[offset]{ x -> x + offset }` (C++ prefix) or
    `{ offset | x -> x + offset }` (pipe separator inside brace).
  - Two ideas can potentially be combined: two-group for named functions, brace syntax for inline.
- **`Mappable` interface (Functor)** — transform the inner value of a wrapper type (`Option<T>`,
  `Result<T,E>`, `List<T>`, etc.) via a function, without unwrapping. Requires higher-kinded types
  (HKT) to be expressed as a proper interface — `Self<U>` is not valid without HKT support.
  Rust lacks this entirely. Stretch goal; depends on lambda design.
