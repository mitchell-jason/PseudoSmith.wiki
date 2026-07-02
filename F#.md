# F# — Engineer's Wiki

> Derived from `references/anchors.md`,
> `references/core-language.md`, `references/security.md`, and `references/header-schema.md`.
> This page is for the software engineers writing blueprints; it is **not** loaded at translation time. If it
> conflicts with those references, the references win.

---

## 1. Overview — what targeting F# means

F# is a **functional-first**, expression-oriented, immutable-by-default .NET language. It runs on
**.NET 8**, shares the entire .NET BCL with C#, and can consume every BCL type C# does — but its
idioms invert most OO defaults. Values are immutable unless you say `mutable`; `=` is *equality*,
not assignment; there is no `return` keyword in ordinary code (the last expression is the result);
control flow leans on pattern matching, recursion, and pipelines rather than `break`/`continue`
and mutable loops.

Because of this, some anchors that map 1:1 to idiomatic C# have **no idiomatic functional F# form**
and are reported as fallbacks: `PROTECTED` accessibility (F# has none), `BREAK`/`CONTINUE` (no such
keywords), and do-while / `REPEAT`/`UNTIL` loops (F# has only `for` and `while`). Conversely, some
anchors are *more* first-class in F# than in C#: `RECORD` (native structural-equality records),
`TUPLE` (native `int * string`), `MATCH`/pattern matching (native), and `NULLABLE` (idiomatic
`'T option`, not `null`).

The translator emits idiomatic F# and **does not** scaffold an `.fsproj`/solution, add Entity
Framework / Dapper / any ORM, or pull in NuGet packages unless the blueprint asks
(`references/core-language.md` → Scope Fidelity). When the blueprint *does* request a
build-structured project (e.g. an Avalonia app with `*.fsproj` + entry point), delivery is upgraded
to at least `both` (`references/header-schema.md`).

Two things shape most decisions:

- **Target framework / language version.** Default is **.NET 8 / F# 8**. A few constructs are
  version-gated (nullable reference types are F# 9+; some `task { }` ergonomics improved over
  versions) — pin an older target and they fall back (see §3).
- **Platform.** GUI frameworks are platform-bound. F# has four: **WinForms** (Windows), **WPF**
  (Windows), **.NET MAUI** (Windows / macOS / Android, code-first), and **Avalonia** (Linux — also
  cross-platform). The framework must match `TARGET_PLATFORM` and is never chosen silently. Win32
  interop is Windows-only.

Naming: **camelCase for `let`-bound values and functions, PascalCase for types, modules, and .NET
members.**

---

## 2. Header fields that matter for F#

| Field | Why it matters on F# |
|---|---|
| `TARGET_LANGUAGE: F#` | Required. |
| `TARGET_PLATFORM` | Required. Gates GUI frameworks and Win32 interop (no WinForms/WPF on Linux/macOS). |
| `TARGET_LANGUAGE_VERSION` | Defaults to **.NET 8 / F# 8**. Set `.NET 6`/`F# 6` (etc.) for enterprise compatibility; older targets lose F# 9 nullable reference types and newer `task`/CE ergonomics. |
| `DATABASE_PROVIDER` | Required for database code. Picks the ADO.NET provider. |
| `DATABASE_DRIVER` | Required when the provider needs a package (e.g. `Npgsql`); no EF/Dapper/type-provider unless declared. |
| `TARGET_UI_FRAMEWORK` | GUI anchors require it: `WinForms` (Windows) / `WPF` (Windows) / `MAUI` (Windows·macOS·Android, code-first) / `Avalonia` (Linux + cross-platform). Must match `TARGET_PLATFORM`; never chosen silently. |
| `NAMING_CONVENTIONS` | F# idiom is `camelCase` for `let`-bound values/functions, `PascalCase` for types/modules/.NET members; honored if set. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

The translator targets **.NET 8 / F# 8** by default. Pin an older target and these fall back
(the substitution is reported):

| Construct | F# 8 / .NET 8 (default) | Older target → fallback |
|---|---|---|
| nullable reference types | `string \| null` (F# 9+) | `'T option` only; `null` for interop |
| `task { }` CE | native (`FSharp.Core` 6+) | `async { }` + `Async.StartAsTask` |
| interpolated strings | `$"total {x}"` (F# 5+) | `sprintf "total %d" x` |
| `[<Struct>]` records/DU ergonomics | native | plain record/class fallback |
| collection literals | `[ a; b ]` list / `[| a; b |]` array | same (stable, but note `list` vs `array`) |
| JSON | `System.Text.Json` (modern .NET) | `Newtonsoft.Json` only if declared (older Framework) |
| `DateOnly` / `TimeOnly` | native (.NET 6+) | `DateTime` fallback on older Framework |

---

## 4. Anchor reference — mapping & usage

**Every** anchor in `references/anchors.md`, grouped by category. Each category has a per-anchor
**mapping table** (anchor → F#, with an inline `UAB → F#` snippet) followed by a full **Example**.
F# is a close .NET fit, so most rows are direct; where a functional idiom differs, a fallback, or a
"not supported" gap applies, it is called out. Interface anchors follow the F# `I`-prefix convention
(`INTERFACE Shape` → `IShape`). F# blocks are delimited by **significant indentation and `=`**, not
braces — `START`/`END` do not emit brace tokens. `…` marks elided body.

### 4.1 Organization & dependencies

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `MODULE` | `module …` (a logical unit / file) | `MODULE "Billing"` → `module App.Billing` |
| `NAMESPACE` | `namespace …` | `NAMESPACE App.Billing` → `namespace App.Billing` |
| `USES` | `open …` / `PackageReference` | `USES App.Mail` → `open App.Mail` |
| `DEPENDS_ON` | ctor parameter on a type, or a passed function value (DI-friendly) | `DEPENDS_ON Mailer mailer` → primary-ctor parameter `type InvoiceService(mailer: Mailer)` |
| `START` | block opened by indentation / `=` (no brace token) | `FUNCTION f START …` → `let f () = …` |
| `END` | block closed by dedent (no brace token) | `… END` → dedent ends the block |

**Example**

```text
MODULE "Billing"
    NAMESPACE App.Billing
    USES PRIVATE App.Mail
    CLASS InvoiceService
        DEPENDS_ON Mailer mailer
        PROCEDURE Send(invoice) START CALL mailer.Deliver(invoice) END
END MODULE
```
```fsharp
namespace App.Billing          // NAMESPACE

open App.Mail                  // USES

// DEPENDS_ON -> primary constructor parameter; captured for DI.
// START/END -> block delimited by indentation and '=', no braces.
type InvoiceService(mailer: Mailer) =
    member _.Send(invoice: Invoice) =
        mailer.Deliver(invoice)   // CALL
```

### 4.2 Types & members

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `CLASS` | `type C(…) = …` (primary ctor in header); `[<Sealed>]` to seal | `CLASS Circle` → `type Circle(radius: float) = …` |
| `STRUCT` | `[<Struct>]` type (native value type) | `STRUCT Point` → `[<Struct>] type Point = …` |
| `INTERFACE` | `type IShape = abstract …` (`I`-prefix kept) | `INTERFACE Shape` → `type IShape = abstract Area: unit -> float` |
| `ENUM` | `type … = \| Case = n` | `ENUM Suit { HEARTS }` → `type Suit = \| Hearts = 0` |
| `DELEGATE` | `type H = delegate of …` **or** idiomatic function value `int -> unit` | `DELEGATE Handler` → `type Handler = delegate of int -> unit` (or `int -> unit`) |
| `RECORD` | **native `type M = { … }`, structural equality built in** | `RECORD Money {Amount, Currency}` → `type Money = { Amount: int; Currency: string }` |
| `GENERIC` | native type parameter `<'T>` (tick-T) | `GENERIC Box<T>` → `type Box<'T> = …` |
| `PROCEDURE` | `let`/`member` returning `unit` | `PROCEDURE Save()` → `let save () = …` / `member this.Save() = …` |
| `FUNCTION` | value-returning `let`/`member` | `FUNCTION Area() -> DOUBLE` → `let area () : float = …` / `member this.Area() = …` |
| `PROPERTY` | `member val … with get, set` or read-only `member this.X = …` | `PROPERTY Radius: DOUBLE` → `member val Radius = 0.0 with get, set` |
| `CONSTRUCTOR` | primary ctor in type header + additional `new(…) = …` | `CONSTRUCTOR(name)` → `type C(name: string) = …` / `new(…) = …` |
| `DESTRUCTOR` | `override this.Finalize()` (prefer `interface IDisposable with member this.Dispose() = …`) | `DESTRUCTOR` → `override this.Finalize() = …` (prefer `Dispose`) |
| `EXTENDS` | `inherit Base(…)` | `CLASS Dog EXTENDS Animal` → `type Dog() = inherit Animal()` |
| `IMPLEMENTS` | `interface IShape with member this.Area() = …` | `CLASS Circle IMPLEMENTS Shape` → `interface IShape with member this.Area() = …` |
| `PUBLIC` | `public` (the default access) | `PUBLIC PROPERTY r` → `member this.R = …` |
| `PRIVATE` | `private` modifier | `PRIVATE FIELD r` → `let mutable private r = 0.0` / `member private this.R = …` |
| `PROTECTED` | **not supported** — F# has no `protected`; report and fall back to `internal`/`public` or redesign | `PROTECTED FUNCTION F()` → *Reported*: fall back to `member internal this.F() = …` |
| `INTERNAL` | `internal` modifier | `INTERNAL PROPERTY r` → `member internal this.R = …` |

**Example** — `RECORD`, `STRUCT`, `GENERIC`, and `INTERNAL` are native; `PROTECTED` is reported.

```text
INTERFACE Shape
    FUNCTION Area() -> DOUBLE
STRUCT Point { X: DOUBLE, Y: DOUBLE }
RECORD Money { Amount: INT, Currency: STRING }
GENERIC CLASS Box<T>
    PROPERTY Value: T
CLASS Circle IMPLEMENTS Shape
    INTERNAL PROPERTY Radius: DOUBLE
    FUNCTION Area() -> DOUBLE START return pi * radius squared END
```
```fsharp
type IShape =                              // INTERFACE -> I-prefixed
    abstract Area: unit -> float

[<Struct>]                                 // STRUCT -> native value type
type Point = { X: float; Y: float }

// RECORD -> native record; structural equality built in (an F# strength).
type Money = { Amount: int; Currency: string }

type Box<'T> =                             // GENERIC -> native tick-T parameter
    { Value: 'T }

type Circle(radius: float) =               // CLASS with primary constructor
    member internal _.Radius = radius      // INTERNAL -> native access modifier

    interface IShape with                  // IMPLEMENTS
        member _.Area() = System.Math.PI * radius * radius
```

### 4.3 Modifiers, constants & metadata

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `CONSTANT` | `[<Literal>]` binding | `CONSTANT Table = "items"` → `[<Literal>] let Table = "items"` |
| `READONLY` | immutable `let` — the **default** (immutability-by-default) | `READONLY PROPERTY Id` → `member this.Id = id` (no setter) |
| `STATIC` | `static member` | `STATIC FUNCTION Make()` → `static member Make() = …` |
| `ABSTRACT` | `[<AbstractClass>]` + `abstract member` | `ABSTRACT FUNCTION Run()` → `abstract member Run: unit -> unit` |
| `ATTRIBUTE` | native attribute `[<Attr>]` | `ATTRIBUTE Obsolete on f` → `[<Obsolete>] member this.F() = …` |
| `ANNOTATION` | native attribute `[<Attr>]` (equivalent metadata anchor) | `ANNOTATION Serializable on C` → `[<Serializable>] type C() = …` |
| `DECORATOR` | native attribute `[<Attr>]` (equivalent metadata anchor) | `DECORATOR JsonIgnore on p` → `[<JsonIgnore>] member this.P = …` |

**Example**

```text
ABSTRACT CLASS Repository
    CONSTANT TABLE = "items"
    READONLY PROPERTY Connection: IDbConnection
    STATIC FUNCTION Make(conn) -> Repository
    ABSTRACT FUNCTION All() -> LIST
    ATTRIBUTE Obsolete on FUNCTION LegacyAll
```
```fsharp
[<AbstractClass>]                                   // ABSTRACT class
type Repository(connection: IDbConnection) =
    [<Literal>]
    static let Table = "items"                       // CONSTANT

    member _.Connection = connection                 // READONLY -> get-only (immutable default)

    static member Make(conn: IDbConnection) : Repository = // STATIC
        …

    abstract member All: unit -> IReadOnlyList<Item> // ABSTRACT member

    [<Obsolete>]                                      // ATTRIBUTE -> native [<Attr>]
    member _.LegacyAll() : IReadOnlyList<Item> = …
```

### 4.4 Data types

Almost every primitive has a native F#/BCL type. Two F# specifics dominate: **`NULLABLE` is
idiomatic `'T option` (`Some`/`None`), not `null`**, and **`LIST` maps to the .NET `ResizeArray<'T>`
(i.e. `List<T>`)** — F#'s own `'T list` is a *different* structure (an immutable singly-linked list),
so both are called out below.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `INT` | `int` | `count: INT` → `count: int` |
| `SHORT` | `int16` | `s: SHORT` → `s: int16` |
| `LONG` | `int64` | `l: LONG` → `l: int64` |
| `UNSIGNED` | `uint` / `uint64` | `u: UNSIGNED` → `u: uint` |
| `BYTE` | `byte` | `b: BYTE` → `b: byte` |
| `FLOAT` | `float32` | `f: FLOAT` → `f: float32` |
| `DOUBLE` | `float` (F# `float` is 64-bit) | `d: DOUBLE` → `d: float` |
| `DECIMAL` | `decimal` (exact, native) | `amt: DECIMAL` → `amt: decimal` |
| `CURRENCY` | `decimal` (never `float`) | `price: CURRENCY` → `price: decimal` |
| `STRING` | `string` | `name: STRING` → `name: string` |
| `CHAR` | `char` | `c: CHAR` → `c: char` |
| `BOOLEAN` | `bool` | `ok: BOOLEAN` → `ok: bool` |
| `DATE` | `System.DateOnly` | `d: DATE` → `d: System.DateOnly` |
| `DATETIME` | `System.DateTimeOffset` | `ts: DATETIME` → `ts: System.DateTimeOffset` |
| `TIME` | `System.TimeOnly` | `t: TIME` → `t: System.TimeOnly` |
| `GUID` | `System.Guid` (native) | `id: GUID` → `id: System.Guid` |
| `UUID` | `System.Guid` (native) | `id: UUID` → `id: System.Guid` |
| `POINTER` | `nativeptr<'T>` via `NativeInterop` — niche/unsafe, effectively **reported** (F# discourages pointers) | `p: POINTER` → *Reported*: `nativeptr<int>` (unsafe) |
| `REFERENCE` | `byref<'T>` / `outref<'T>` / `inref<'T>` (distinct from F# `ref` cells) | `REFERENCE counter: INT` → `bump (counter: byref<int>)` |
| `REF` | `byref<'T>` / `outref<'T>` / `inref<'T>` (note: **not** the F# `ref` cell type) | `REF counter: INT` → `bump (counter: byref<int>)` |
| `ARRAY` | `int[]` / `int array` | `xs: ARRAY` → `xs: int[]` |
| `LIST` | `ResizeArray<'T>` (the .NET `List<T>`); F#'s own `int list` is a different immutable linked list | `xs: LIST` → `xs: ResizeArray<int>` (not `int list`) |
| `COLLECTION` | `HashSet<'T>` (unordered) — or F# `Set` | `s: COLLECTION` → `s: HashSet<int>` |
| `DICTIONARY` | `Dictionary<'K,'V>` — or F# `Map` | `m: DICTIONARY` → `m: Dictionary<string,int>` |
| `TUPLE` | native `(int * string)` | `-> TUPLE(a, b)` → `int * string` |
| `NULLABLE` | **idiomatic `'T option` (`Some`/`None`)**; `System.Nullable<_>` for value-type interop; F# 9 nullable reference types optional | `last: NULLABLE STRING` → `last: string option` |
| `TRUE` | `true` | `ok = TRUE` → `ok <- true` |
| `FALSE` | `false` | `ok = FALSE` → `ok <- false` |
| `NULL` | F# avoids `null`; idiom is `None`; `null` only for .NET interop | `x = NULL` → `x = None` (interop: `null`) |
| `NIL` | F# avoids `null`; idiom is `None`; `null` only for .NET interop | `x = NIL` → `x = None` (interop: `null`) |

**Example** — `DECIMAL`, `GUID`, `TUPLE` are native; `NULLABLE` becomes `option`.

```text
RECORD Reading {
    SensorId: UUID,
    Raw: BYTE,
    Temperature: DECIMAL,
    Price: CURRENCY,
    CapturedAt: DATETIME,
    Note: NULLABLE STRING
}
FUNCTION Split(full: STRING) -> TUPLE(first: STRING, last: NULLABLE STRING)
```
```fsharp
type Reading =
    { SensorId: System.Guid            // UUID -> System.Guid (native)
      Raw: byte                        // BYTE -> byte (native, 0..255)
      Temperature: decimal             // DECIMAL -> decimal (exact, native)
      Price: decimal                   // CURRENCY -> decimal, never float
      CapturedAt: System.DateTimeOffset // DATETIME
      Note: string option }            // NULLABLE -> string option (Some/None, not null)

// TUPLE -> native (string * string option); deconstructed by the caller.
let split (full: string) : string * string option =
    match full.Trim().Split(' ', 2) with
    | [| first |]        -> first, None
    | [| first; last |]  -> first, Some last
    | _                  -> "", None
// usage: let first, last = split name
```

### 4.5 Operators

**Critical F# difference: `=` is equality (structural), not assignment.** Mutation uses `<-` on a
`mutable` binding. Present these two rows carefully.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `=` | `=` **is structural equality** in F#, not assignment | `IF x = 1` → `if x = 1 then …` |
| `ASSIGN` | `<-` (mutation of a `mutable` binding); initial bind is `let` | `ASSIGN x 1` → `x <- 1` (after `let mutable x = 0`) |
| `==` | `=` (structural value equality) | `IF a == b` → `if a = b then …` |
| `===` | `System.Object.ReferenceEquals` / `LanguagePrimitives.PhysicalEquality` (identity) | `IF a === b` → `if System.Object.ReferenceEquals(a, b) then …` |
| `!=` | `<>` | `IF a != b` → `if a <> b then …` |
| `AND` | `&&` (bitwise `&&&`) | `a AND b` → `a && b` |
| `OR` | `\|\|` (bitwise `\|\|\|`) | `a OR b` → `a \|\| b` |
| `NOT` | `not` (bitwise `~~~`) | `NOT a` → `not a` |
| `XOR` | `<>` on bools / bitwise `^^^` | `a XOR b` → `a <> b` (bools) / `a ^^^ b` (bits) |
| `SHIFTLEFT` | `<<<` | `mask SHIFTLEFT 2` → `mask <<< 2` |
| `SHIFTRIGHT` | `>>>` | `mask SHIFTRIGHT 2` → `mask >>> 2` |
| `MOD` | `%` | `n MOD 2` → `n % 2` |
| `EXP` | `**` (native float power operator; float-only — ints use `pown`) | `x EXP 2` → `x ** 2.0` (ints: `pown x 2`) |
| `CAST` | `int s` / `string x` / upcast `:>` / downcast `:?>` / `System.Int32.Parse` | `CAST(s AS INT)` → `int s` / `System.Int32.Parse s` |

Note: F# **has** a native `**` power operator (unlike C#'s `Math.Pow`), but it is float-only — use
`pown` for integer exponentiation. `=` is equality; assignment/mutation is `<-`.

**Example**

```text
FUNCTION LuhnOk(digits: STRING) -> BOOLEAN
START
    sum = 0
    FOR each d AT index i IN digits reversed
        n = CAST(d AS INT)
        IF i MOD 2 == 1 THEN n = n * 2
        IF n > 9 THEN n = n - 9
        sum = sum + n
    RETURN sum MOD 10 == 0 AND length of digits >= 13
END
```
```fsharp
let luhnOk (digits: string) : bool =
    let mutable sum = 0                       // ASSIGN target -> mutable binding
    let len = digits.Length
    for i in 0 .. len - 1 do
        let ch = digits.[len - 1 - i]         // reversed
        if System.Char.IsDigit ch then
            let mutable n = int ch - int '0'   // CAST AS INT (guarded by IsDigit)
            if i % 2 = 1 then n <- n * 2       // MOD; '=' is equality, '<-' mutates
            if n > 9 then n <- n - 9
            sum <- sum + n
    sum % 10 = 0 && digits.Length >= 13       // MOD, '=' equality, AND
```

### 4.6 Flow control

Pattern matching is native and idiomatic — **`SWITCH` statements and `MATCH` expressions both map to
`match … with`** (an F# strength). F# has no `break`/`continue` and no do-while/`REPEAT`/`UNTIL`
loop; those are reported with a functional fallback. F# returns the **last expression** — there is no
`return` keyword outside computation expressions.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `IF` | `if … then …` | `IF a THEN …` → `if a then …` |
| `ELSEIF` | `elif` | `ELSEIF b THEN …` → `elif b then …` |
| `ELSE` | `else` | `ELSE …` → `else …` |
| `ENDIF` | dedent (no token) | `… ENDIF` → indentation ends the branch |
| `SWITCH` | `match … with` (pattern matching — native) | `SWITCH x` → `match x with …` |
| `CASE` | `\| pattern -> …` arm | `CASE 1: …` → `\| 1 -> …` |
| `DEFAULT` | `\| _ -> …` wildcard arm | `DEFAULT: …` → `\| _ -> …` |
| `ENDCASE` | dedent ends the `match` (no token) | `… ENDCASE` → indentation ends the match |
| `MATCH` | `match … with` (native pattern matching) | `MATCH s 200 -> "OK"` → `match s with \| 200 -> "OK" \| …` |
| `PATTERN` | pattern arm `\| pattern -> …` | `PATTERN < 0 -> "neg"` → `\| n when n < 0 -> "neg"` |
| `FOR` | `for x in xs do …` | `FOR each x IN xs` → `for x in xs do …` |
| `ENDFOR` | dedent ends the loop (no token) | `… ENDFOR` → indentation ends the loop |
| `WHILE` | `while cond do …` | `WHILE more` → `while more do …` |
| `DO` | **no do-while** — *Reported*; fallback to `while` + `mutable` flag or recursion | `DO … WHILE cond` → `while true do … ; if not cond then …` (flag-driven) |
| `REPEAT` | **no repeat-until** — *Reported*; fallback to a recursive loop or `while` + flag | `REPEAT … UNTIL done` → recursive `loop ()` or `while not done do …` |
| `UNTIL` | **no until** — *Reported*; realized as the negated condition of the fallback `while`/recursion | `… UNTIL done` → `while not done do …` |
| `BREAK` | **not supported** — *Reported*; fallback to recursion, `Seq.takeWhile`/filtering, or a mutable flag | `BREAK` → *Reported*: exit via a `mutable` flag or restructure to recursion |
| `CONTINUE` | **not supported** — *Reported*; fallback to filtering / `if` skip / recursion | `CONTINUE` → *Reported*: guard the body with `if`, or filter the sequence |
| `RETURN` | the **last expression** (no `return` keyword in ordinary code) | `RETURN total` → `total` (last expression) |
| `EXIT` | `exit 1` / `System.Environment.Exit` | `EXIT 1` → `exit 1` |
| `CALL` | function application | `CALL Handle(item)` → `handle item` |
| `YIELD` | `yield` inside `seq { }` | `YIELD line` → `yield line` |
| `USING` | `use` binding (auto-dispose) | `USING f = OPEN(...)` → `use f = …` |
| `TRY` | `try … with` (catch) / `try … finally` (separate forms) | `TRY …` → `try … with …` |
| `CATCH` | `with \| :? ExnType as e -> …` | `CATCH e …` → `with \| :? System.Exception as e -> …` |
| `FINALLY` | `try … finally` | `FINALLY …` → `try … finally …` |
| `THROW` | `raise` (and `reraise()`), `failwith` | `THROW err` → `raise err` |

Note: `return`/`return!` exist only inside computation expressions (`async`/`task`/`seq`). F#'s
`try … with` and `try … finally` are **separate** forms; combining catch and finally needs nesting.

**Example** — `MATCH` is native; `REPEAT/UNTIL`, `BREAK`, `CONTINUE` are restructured (reported).

```text
FUNCTION Classify(n: INT) -> STRING
START
    RETURN MATCH n
        n < 0  -> "negative"
        0      -> "zero"
        DEFAULT -> "positive"
END

PROCEDURE Drain(queue)
START
    REPEAT
        item = queue.Pop()
        IF item is NULL THEN BREAK
        TRY
            CALL Handle(item)
        CATCH e
            CONTINUE
        FINALLY
            CALL Metrics.Tick()
        END TRY
    UNTIL queue is empty
END
```
```fsharp
let classify (n: int) : string =              // RETURN = last expression
    match n with                              // MATCH -> native match
    | n when n < 0 -> "negative"
    | 0            -> "zero"
    | _            -> "positive"              // DEFAULT -> wildcard arm

let drain (queue: Stack<Item>) =
    // REPEAT/UNTIL, BREAK, CONTINUE have NO F# keyword form.
    // Reported: restructured as a recursive loop; BREAK -> stop recursing,
    // CONTINUE -> skip the body via the exception handler / guard.
    let rec loop () =
        if queue.Count > 0 then               // UNTIL queue empty -> negated while/recursion guard
            let item = queue.Pop()
            match item with
            | null -> ()                      // BREAK -> stop recursing (do not loop again)
            | _ ->
                try
                    try handle item           // CALL
                    with :? System.Exception -> () // CATCH + CONTINUE -> swallow, loop continues
                finally
                    Metrics.Tick()            // FINALLY (nested try/finally)
                loop ()                       // recurse instead of looping
    loop ()
```

### 4.7 Memory & concurrency

F# is garbage-collected and exposes the full .NET concurrency surface: real threads, `Mutex`,
`SemaphoreSlim`, `Barrier`, `Monitor`, native `async { }` / `task { }`, and unsafe stack allocation
(niche/reported). `LOCK` idiomatically uses the `lock` function `lock obj (fun () -> …)` rather than
a statement.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `NEW` | constructor application `Circle(2.0)` (or `new` for `IDisposable`) | `NEW Circle(2)` → `Circle(2.0)` |
| `DELETE` | `Dispose()` (`IDisposable`) / `use` / GC | `DELETE obj` → `obj.Dispose()` |
| `FREE` | `Dispose()` (`IDisposable`) / `use` / GC | `FREE handle` → `handle.Dispose()` |
| `ALLOCATE` | array / `Span` / `NativePtr.stackalloc` (niche) | `ALLOCATE buf 1024` → `Array.zeroCreate<byte> 1024` |
| `REALLOC` | `Array.Resize` | `REALLOC buf 2048` → `System.Array.Resize(&buf, 2048)` |
| `SIZEOF` | `sizeof<'T>` | `SIZEOF int` → `sizeof<int>` |
| `STACK` | `NativePtr.stackalloc` — unsafe, effectively **reported** | `STACK alloc n` → *Reported*: `NativePtr.stackalloc<byte> n` (unsafe) |
| `HEAP` | heap `Array.zeroCreate` / `new` | `HEAP alloc n` → `let buf = Array.zeroCreate<byte> n` |
| `GARBAGECOLLECTION` | `System.GC.Collect()` | `GARBAGECOLLECTION` → `System.GC.Collect()` |
| `THREAD` | `System.Threading.Thread` | `THREAD w` → `Thread(ThreadStart w).Start()` |
| `THREADPOOL` | `ThreadPool` / `Task` | `THREADPOOL w` → `ThreadPool.QueueUserWorkItem(fun _ -> w ())` |
| `MUTEX` | `System.Threading.Mutex` | `MUTEX m` → `new Mutex()` |
| `SEMAPHORE` | `SemaphoreSlim` | `SEMAPHORE s 4` → `new SemaphoreSlim(4)` |
| `LOCK` | `lock obj (fun () -> …)` (function, scoped) | `LOCK gate` → `lock gate (fun () -> …)` |
| `UNLOCK` | end of the `lock` callback | `UNLOCK gate` → end of the `lock gate (fun () -> …)` lambda |
| `BARRIER` | `System.Threading.Barrier` (native) | `BARRIER b 3` → `new Barrier(3)` |
| `JOIN` | `Thread.Join` | `JOIN t` → `t.Join()` |
| `WAIT` | `Monitor.Wait` | `WAIT gate` → `System.Threading.Monitor.Wait(gate)` |
| `NOTIFY` | `Monitor.Pulse` | `NOTIFY gate` → `System.Threading.Monitor.Pulse(gate)` |
| `SLEEP` | `Thread.Sleep` / `Async.Sleep` / `Task.Delay` | `SLEEP 200 ms` → `do! Async.Sleep 200` |
| `ASYNC` | `async { }` CE **or** `task { }` CE (native) | `ASYNC FUNCTION Fetch()` → `let fetch () = async { … }` |
| `AWAIT` | `let!` / `do!` (in async/task CE), or `Async.AwaitTask` | `AWAIT Fetch()` → `let! r = fetch ()` |
| `COROUTINE` | `seq { }` (iterator) or `async { }` | `COROUTINE r` → `seq { … yield … }` |
| `TIMER` | `PeriodicTimer` / `System.Threading.Timer` | `TIMER 1s` → `new PeriodicTimer(TimeSpan.FromSeconds 1.0)` |
| `STOP_TIMER` | `Dispose()` the timer | `STOP_TIMER t` → `t.Dispose()` |
| `CRON` | env-owned scheduler (not auto-added) | `CRON "0 * * * *"` → declared scheduler / hosted service |

**Example** — `COROUTINE` becomes a `seq { }`; `LOCK` is the `lock` function; `AWAIT` is `let!`/`do!`.

```text
PROCEDURE ProcessBatch(paths)
START
    LOCK gate
    FOR each path IN paths
        worker = COROUTINE that reads path and YIELDs each line
        FOR each line IN worker
            CALL Handle(line)
        AWAIT Task.Delay 50 ms
    UNLOCK gate
END
```
```fsharp
let gate = obj ()

let processBatch (paths: seq<string>) =
    async {
        for path in paths do
            // COROUTINE -> F# uses a seq { } iterator as the suspendable producer.
            let worker =
                seq { for line in System.IO.File.ReadLines path -> line }  // YIELD -> yield/->

            // LOCK/UNLOCK -> the lock function; the callback scope is the critical section.
            lock gate (fun () ->
                for line in worker do
                    handle line)               // CALL

            do! Async.Sleep 50                 // AWAIT -> do! in the async CE
    }
```

### 4.8 Collections, math, caching

Idiomatic F# uses **pipelines with the `Seq`/`List`/`Array` modules** (`xs |> Seq.map …`) or
`query { }` expressions — not method-chained LINQ. `FIND` returns an `option` (`Seq.tryFind`).

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `MAP` (transform) | `Seq.map` | `MAP xs to x*2` → `xs \|> Seq.map (fun x -> x * 2)` |
| `FILTER` | `Seq.filter` | `FILTER xs where x>0` → `xs \|> Seq.filter (fun x -> x > 0)` |
| `SORT` | `Seq.sortBy` / `Seq.sortByDescending` | `SORT xs descending` → `xs \|> Seq.sortByDescending id` |
| `FIND` | `Seq.tryFind` (returns `option`) | `FIND first x where x>0` → `xs \|> Seq.tryFind (fun x -> x > 0)` |
| `GROUP` | `Seq.groupBy` | `GROUP users by role` → `users \|> Seq.groupBy (fun u -> u.Role)` |
| `UNIQUE` | `Seq.distinct` | `UNIQUE xs` → `xs \|> Seq.distinct` |
| `LINQ` | module pipeline or `query { }` | `LINQ select…where…` → `xs \|> Seq.filter … \|> Seq.map …` |
| `MATH` | `System.Math.*` / operators / `Seq.max` | `MATH max of xs` → `xs \|> Seq.max` / `System.Math.Max(a, b)` |
| `RANDOM` | `System.Random` / `RandomNumberGenerator` (CSPRNG) | `RANDOM secure 16 bytes` → `RandomNumberGenerator.GetBytes 16` |
| `CACHE` | `IMemoryCache` / `ConcurrentDictionary` | `CACHE get key` → `cache.TryGetValue(key)` |

**Example** — the whole pipeline is one `|>` chain.

```text
FUNCTION TopSpenders(orders) -> LIST
START
    totals  = GROUP orders by CustomerId summing Amount
    big     = FILTER totals where Total > 10000
    ranked  = SORT big by Total descending
    RETURN MAP ranked to CustomerId
END
```
```fsharp
let topSpenders (orders: seq<Order>) : IReadOnlyList<string> =
    orders
    |> Seq.groupBy (fun o -> o.CustomerId)                       // GROUP
    |> Seq.map (fun (id, g) -> id, g |> Seq.sumBy (fun o -> o.Amount)) // sum
    |> Seq.filter (fun (_, total) -> total > 10_000m)            // FILTER
    |> Seq.sortByDescending snd                                  // SORT desc
    |> Seq.map fst                                               // MAP -> id
    |> Seq.toList
    :> IReadOnlyList<string>
```

### 4.9 GUI → native framework (requires `TARGET_UI_FRAMEWORK`)

Like C#, F# uses real UI toolkits. Control anchors map to the **selected framework's control types**;
styling anchors map to that framework's properties/XAML (not CSS); event anchors map to event
handlers or MVVM commands. The framework is never chosen silently, and it must match
`TARGET_PLATFORM`.

F# has **four** UI frameworks:

| Framework | Platform(s) | Notes |
|---|---|---|
| **WinForms** | Windows | Imperative controls; simplest, code-first from F#. |
| **WPF** | Windows | XAML + data binding / MVVM. |
| **.NET MAUI** | Windows · macOS · Android (+ iOS) | Cross-platform app model; from F# built **code-first** (no XAML). |
| **Avalonia** | Linux (+ Windows · macOS) | XAML-based; the cross-platform choice including Linux. |

Picking the framework follows `TARGET_PLATFORM`: Windows → WinForms or WPF; Linux → Avalonia;
macOS/Android/multi-target → MAUI (or Avalonia). A Windows-only framework on a non-Windows platform
pauses at Step 3.3. The control mappings below apply across frameworks (WinForms uses code-behind
properties; WPF/MAUI/Avalonia use XAML + equivalent control types).

**F# and XAML:** F# has **no `x:Class` partial-class model**, so wiring XAML differs from C#: WPF
loads XAML via `Application.LoadComponent` + `FindName`; Avalonia via `AvaloniaXamlLoader.Load(this)`
+ `FindControl`; **MAUI is built code-first (no XAML)**. Building the window entirely in F# code
(as below) sidesteps this and is the common F# approach.

Every GUI anchor is listed below, mapped to its control type/property (shown as
**WPF / MAUI / Avalonia · WinForms**). For the full `UAB → F#` usage of each anchor — and per-framework
worked code — see the framework pages: [WinForms](../frameworks/winforms.md),
[WPF](../frameworks/wpf.md), [.NET MAUI](../frameworks/maui.md), [Avalonia](../frameworks/avalonia.md).
*Reported* = no native control; needs a declared package or interop.

**Containers**

| Anchor | Mapping (WPF/MAUI/Avalonia · WinForms) |
|---|---|
| `WINDOW` | `Window` · `Form` |
| `DIALOG` | `Window` + `ShowDialog()` · `Form.ShowDialog()` |
| `PANEL` | `Grid`/`StackPanel` · `Panel`/`TableLayoutPanel` |
| `TAB` | `TabItem` · `TabPage` |
| `TABCONTROL` | `TabControl` · `TabControl` |
| `SPLITTER` | `GridSplitter` · `SplitContainer` |
| `GROUPBOX` | `GroupBox` (Avalonia: `HeaderedContentControl`/`Expander`) · `GroupBox` |
| `SCROLLAREA` | `ScrollViewer` · `Panel { AutoScroll = true }` |

**Controls**

| Anchor | Mapping (WPF/MAUI/Avalonia · WinForms) |
|---|---|
| `BUTTON` | `Button` · `Button` |
| `SWITCH` | `ToggleSwitch` (MAUI `Switch`) · `CheckBox { Appearance = Button }` |
| `TOGGLE` | `ToggleButton` / `ToggleSwitch` · `CheckBox { Appearance = Button }` |
| `LABEL` | `Label`/`TextBlock` · `Label` |
| `TEXTBOX` | `TextBox` (MAUI `Entry`) · `TextBox` |
| `INPUT` | `TextBox`/`Entry` · `TextBox` (synonym of `TEXTBOX`) |
| `TEXTAREA` | `TextBox { AcceptsReturn }` (MAUI `Editor`) · `TextBox { Multiline }` |
| `DROPDOWN` | `ComboBox` (MAUI `Picker`) · `ComboBox` |
| `COMBOBOX` | `ComboBox` · `ComboBox` (synonym of `DROPDOWN`) |
| `LISTBOX` | `ListBox` · `ListBox` |
| `LISTVIEW` | `ListView`/`CollectionView` · `ListView` |
| `CHECKBOX` | `CheckBox` · `CheckBox` |
| `RADIOGROUP` | `RadioButton`s sharing `GroupName` · `RadioButton`s in a `GroupBox` |
| `SLIDER` | `Slider` · `TrackBar` |
| `SPINNER` | `NumericUpDown` (WPF: toolkit) · `NumericUpDown` |
| `NUMERIC` | `NumericUpDown`/`Entry` numeric · `NumericUpDown` |
| `DATEPICKER` | `DatePicker` · `DateTimePicker` |
| `TABLE` | `DataGrid` · `DataGridView` |
| `DATAGRID` | `DataGrid` (Avalonia: `Avalonia.Controls.DataGrid` package) · `DataGridView` |
| `TREE` | `TreeView` · `TreeView` |
| `TREEVIEW` | `TreeView` · `TreeView` (synonym of `TREE`) |
| `IMAGE` | `Image` · `PictureBox` |
| `PICTURE` | `Image` · `PictureBox` (synonym of `IMAGE`) |
| `PROGRESSBAR` | `ProgressBar` · `ProgressBar` |
| `RICHTEXT` | `RichTextBox` (Avalonia: AvaloniaEdit, *reported*) · `RichTextBox` |
| `VIDEOPLAYER` | `MediaElement` (MAUI/Avalonia: package, *reported*) · WMP/library (*reported*) |
| `SOUNDPLAYER` | `MediaElement` · `System.Media.SoundPlayer` |
| `MAP` | maps control / `WebView2` (*reported*) · `WebView2`/library (*reported*) |
| `CANVAS` | `Canvas` (MAUI `GraphicsView`) · `Panel` + GDI+ paint |
| `WEBBROWSER` | `WebView`/`WebView2` (Avalonia: library, *reported*) · `WebView2` |
| `TOOLTIP` | `ToolTip` · `ToolTip` component |
| `MENU` | `Menu` · `MenuStrip` |
| `MENUBAR` | `Menu` / MAUI `MenuBarItem` · `MenuStrip` |
| `MENUITEM` | `MenuItem` / `MenuFlyoutItem` · `ToolStripMenuItem` |
| `CONTEXTMENU` | `ContextMenu` / `MenuFlyout` · `ContextMenuStrip` |
| `TOOLBAR` | `ToolBar` (Avalonia: panel, *reported*) · `ToolStrip` |
| `STATUSBAR` | `StatusBar` (MAUI/Avalonia: custom, *reported*) · `StatusStrip` |
| `TRAYICON` | Avalonia `TrayIcon` / WPF `NotifyIcon` interop (*reported*) · `NotifyIcon` |

**Styling**

| Anchor | Mapping (WPF/MAUI/Avalonia · WinForms) |
|---|---|
| `COLOUR` | `Foreground` · `ForeColor` |
| `FORECOLOUR` | `Foreground` · `ForeColor` |
| `BACKCOLOUR` | `Background` · `BackColor` |
| `BACKIMAGE` | `ImageBrush` background · `BackgroundImage` |
| `FONT` | `FontFamily`/`FontSize`/`FontWeight` · `Font` |
| `ALIGN` | `HorizontalAlignment`/`TextAlignment` · `TextAlign` |
| `BORDER` | `Border` wrapper (`BorderBrush`/`BorderThickness`) · `BorderStyle` |
| `PADDING` | `Padding` · `Padding` |
| `MARGIN` | `Margin` · `Margin` |
| `WIDTH` | `Width` · `Width` |
| `HEIGHT` | `Height` · `Height` |
| `VISIBILITY` | `Visibility` (Hidden/Collapsed) / `IsVisible` · `Visible` |
| `DIRECTION` | `FlowDirection` · `RightToLeft` |
| `CURSOR` | `Cursor` · `Cursor` |
| `PARENT` | element nesting / `Children.Add` · `Controls.Add` |

**Transforms**

| Anchor | Mapping (WPF/MAUI/Avalonia · WinForms) |
|---|---|
| `ROTATE` | `RotateTransform` / MAUI `Rotation` · GDI+ transform (*reported*) |
| `MOVE` | `TranslateTransform` / MAUI `TranslationX,Y` · offset (*reported*) — GUI move, **not** localization `TRANSLATE` |

**Layering**

| Anchor | Mapping (WPF/MAUI/Avalonia · WinForms) |
|---|---|
| `BRINGTOFRONT` | `Panel.SetZIndex` (high) · `Control.BringToFront()` |
| `SENDTOBACK` | `Panel.SetZIndex` (low) · `Control.SendToBack()` |

**Events**

| Anchor | Mapping (WPF/MAUI/Avalonia · WinForms) |
|---|---|
| `WHEN_CLICKED` | `Click` (defaults to left) · `Click` |
| `LEFTCLICK` | `Click` / left `PointerPressed` · `MouseClick` (left) |
| `RIGHTCLICK` | `MouseRightButtonUp` / `PointerPressed` (right) · `MouseClick` (right) |
| `DOUBLECLICK` | `MouseDoubleClick` / `DoubleTapped` · `DoubleClick` |
| `MOUSEMOVE` | `MouseMove` / `PointerMoved` · `MouseMove` |
| `MOUSEENTER` | `MouseEnter` / `PointerEntered` · `MouseEnter` |
| `MOUSEEXIT` | `MouseLeave` / `PointerExited` · `MouseLeave` |
| `KEYPRESS` | `KeyDown` · `KeyPress` |
| `WHENSCROLL` | `ScrollChanged` · `Scroll` |
| `WHENRESIZE` | `SizeChanged` / `Resized` · `Resize` |
| `WHENDRAG` | `DragEnter` / drag gesture · `DragEnter` |
| `WHENDROP` | `Drop` / drop gesture · `DragDrop` |
| `WHENLOADED` | `Loaded` / `Appearing` · `Load` |
| `WHENCLOSED` | `Closed` / `Disappearing` · `FormClosed` |
| `WHENCHANGED` | `TextChanged` / `*Changed` · `TextChanged` |
| `WHENSELECTED` | `SelectionChanged` · `SelectedIndexChanged` |
| `RAISE` | `RaiseEvent` / `event.Trigger` · `event.Trigger` |
| `EVENT` | routed event / `Event<_>` · `Event<_>` |

**Example** — a WPF window built in F# **code** (Windows; WinForms would use `Form`, a Linux target
would use Avalonia, a macOS/Android target MAUI — the translator reports the platform-driven
framework choice). F# has no `x:Class`, so the window is a `type … as this = inherit Window()`.

The **anchors** fix the window/panel/control skeleton; the **natural language** inside them supplies
the specifics (the field width, the dropdown's contents, the button caption).

```text
WINDOW "Contact"
    PANEL laid out as a vertical stack
        LABEL "Name"
        INPUT name WIDTH: 240
        DROPDOWN country listing the supported shipping countries
        BUTTON "Save" WHEN_CLICKED Save CALL Submit(name, country)
END
```
```fsharp
// TARGET_UI_FRAMEWORK : WPF   (Windows; WinForms is code-first, Avalonia for Linux, MAUI for macOS/Android)
open System.Windows
open System.Windows.Controls

type ContactWindow() as this =                 // WINDOW "Contact" (no x:Class; built in code)
    inherit Window()

    do
        let name = TextBox(Width = 240.0)          // INPUT + WIDTH 240
        let country = ComboBox()                   // DROPDOWN — items from "supported shipping countries"
        let save = Button(Content = "Save")        // BUTTON "Save"
        save.Click.Add(fun _ ->                    // WHEN_CLICKED -> handler
            this.Submit(name.Text, string country.SelectedItem))

        let panel = StackPanel()                   // PANEL, "vertical stack"
        panel.Children.Add(Label(Content = "Name")) |> ignore  // LABEL "Name"
        panel.Children.Add(name)    |> ignore
        panel.Children.Add(country) |> ignore
        panel.Children.Add(save)    |> ignore

        this.Content <- panel
        this.Title <- "Contact"

    member _.Submit(name: string, country: string) = …
```

### 4.10 Files, directories & network

All native to the BCL — including `Ping`. F# uses `use` bindings and `task { }`/`async { }`.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `FILE` | `System.IO.File` / `FileStream` | `FILE "a.txt"` → `System.IO.FileInfo("a.txt")` |
| `OPEN` | `StreamReader` / `File.Open` (via `use`) | `OPEN "a.txt" FOR READ` → `use r = new System.IO.StreamReader("a.txt")` |
| `CLOSE` | `Dispose` / end of `use` scope | `CLOSE f` → end of the `use` binding |
| `READ` | `ReadToEnd` / `ReadLine` | `READ all of f` → `r.ReadToEnd()` |
| `WRITE` | `Write` / `WriteLine` | `WRITE line to f` → `w.WriteLine(line)` |
| `EOF` | `EndOfStream` | `WHILE NOT EOF f` → `while not r.EndOfStream do …` |
| `PRINT` | `printfn` / `System.Console.WriteLine` | `PRINT msg` → `printfn "%s" msg` |
| `FILE.EXISTS` | `File.Exists` | `FILE.EXISTS "a.txt"` → `System.IO.File.Exists "a.txt"` |
| `FILE.COPY` | `File.Copy` | `FILE.COPY a TO b` → `System.IO.File.Copy(a, b)` |
| `FILE.MOVE` | `File.Move` | `FILE.MOVE a TO b` → `System.IO.File.Move(a, b)` |
| `FILE.DELETE` | `File.Delete` | `FILE.DELETE "a.txt"` → `System.IO.File.Delete "a.txt"` |
| `DIRECTORY.CREATE` | `Directory.CreateDirectory` | `DIRECTORY.CREATE "/d"` → `System.IO.Directory.CreateDirectory "/d"` |
| `DIRECTORY.DELETE` | `Directory.Delete` | `DIRECTORY.DELETE "/d"` → `System.IO.Directory.Delete("/d", true)` |
| `DIRECTORY.LIST` | `Directory.EnumerateFiles` | `DIRECTORY.LIST "/d"` → `System.IO.Directory.EnumerateFiles "/d"` |
| `NETWORK.REQUEST` | `HttpClient` request | `NETWORK.REQUEST url` → `http.GetAsync url` |
| `NETWORK.RESPONSE` | `HttpResponseMessage` | `NETWORK.RESPONSE body` → `resp.Content.ReadAsStringAsync()` |
| `NETWORK.HEADERS` | `HttpRequest`/`HttpResponse` headers | `NETWORK.HEADERS set "X-Api" = k` → `req.Headers.Add("X-Api", k)` |
| `SOCKET.*` | `System.Net.Sockets.Socket`/`TcpClient` | `SOCKET.CONNECT host:port` → `new TcpClient(host, port)` |
| `PING` | `System.Net.NetworkInformation.Ping` (native) | `PING host` → `ping.SendPingAsync host` |
| `URL` | `System.Uri` / `UriBuilder` | `URL parse u` → `System.Uri u` |
| `CURL` | `HttpClient` | `CURL GET url` → `http.GetStringAsync url` |

**Example** — `PING` is native here (no TCP-probe fallback needed).

```text
PROCEDURE Backup(src)
START
    IF FILE.EXISTS src THEN FILE.COPY src TO src + ".bak"
    DIRECTORY.CREATE "/var/backups/today"
    IF PING "mirror.example.com" THEN
        CURL PUT "https://mirror.example.com/upload" with body READ of src
END
```
```fsharp
open System.IO
open System.Net.Http
open System.Net.NetworkInformation

let backup (src: string) =
    task {
        if File.Exists src then                          // FILE.EXISTS
            File.Copy(src, src + ".bak", true)           // FILE.COPY
        Directory.CreateDirectory "/var/backups/today" |> ignore  // DIRECTORY.CREATE

        use ping = new Ping()                            // PING -> native
        let! reply = ping.SendPingAsync "mirror.example.com"
        if reply.Status = IPStatus.Success then
            use http = new HttpClient()                  // CURL -> HttpClient
            use content = new StreamContent(File.OpenRead src) // READ of src
            let! _ = http.PutAsync("https://mirror.example.com/upload", content) // PUT
            ()
    }
```

### 4.11 Database (`DATABASE.*`)

Requires `DATABASE_PROVIDER`; provider packages (e.g. `Npgsql`) must be declared. F# uses ADO.NET
with parameterized commands, `use` bindings and `task { }`. No EF/Dapper/type-provider unless
declared.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `DATABASE.CONNECT` | provider `Connection` + `OpenAsync` | `DATABASE.CONNECT` → `do! conn.OpenAsync()` |
| `DATABASE.DISCONNECT` | `Close` / `Dispose` the connection | `DATABASE.DISCONNECT` → `do! conn.DisposeAsync()` |
| `DATABASE.QUERY` | parameterized `Command` + reader | `DATABASE.QUERY users WHERE email=e` → parameterized `SELECT` |
| `DATABASE.INSERT` | parameterized `INSERT` command | `DATABASE.INSERT into orders` → `INSERT INTO orders ( … ) VALUES (@…)` |
| `DATABASE.UPDATE` | parameterized `UPDATE` command | `DATABASE.UPDATE customers` → `UPDATE customers SET … WHERE id=@id` |
| `DATABASE.DELETE` | parameterized `DELETE` command | `DATABASE.DELETE user id` → `DELETE … WHERE id=@id` |
| `DATABASE.BEGIN` | `BeginTransaction` | `DATABASE.BEGIN` → `do! conn.BeginTransactionAsync()` |
| `DATABASE.COMMIT` | `Commit` | `DATABASE.COMMIT` → `do! tx.CommitAsync()` |
| `DATABASE.ROLLBACK` | `Rollback` | `DATABASE.ROLLBACK` → `do! tx.RollbackAsync()` |
| `DATABASE.CREATE` | dialect `CREATE DATABASE` DDL | `DATABASE.CREATE shop` → `CREATE DATABASE shop;` |
| `DATABASE.DROP` | dialect `DROP DATABASE` DDL | `DATABASE.DROP shop` → `DROP DATABASE shop;` |
| `DATABASE.TABLE.CREATE` | dialect `CREATE TABLE` DDL | `DATABASE.TABLE.CREATE users` → `CREATE TABLE users ( … )` |
| `DATABASE.TABLE.DROP` | dialect `DROP TABLE` DDL | `DATABASE.TABLE.DROP users` → `DROP TABLE users;` |
| `DATABASE.TABLE.KEY` | `PRIMARY KEY` clause/constraint | `DATABASE.TABLE.KEY id` → `PRIMARY KEY (id)` |
| `DATABASE.TABLE.FOREIGNKEY` | `FOREIGN KEY … REFERENCES` constraint | `DATABASE.TABLE.FOREIGNKEY customerId -> customers(id)` → `FOREIGN KEY (customer_id) REFERENCES customers(id)` |
| `DATABASE.TABLE.UNIQUE` | `UNIQUE` constraint | `DATABASE.TABLE.UNIQUE email` → `UNIQUE (email)` |
| `DATABASE.TABLE.CHECK` | `CHECK` constraint | `DATABASE.TABLE.CHECK amount > 0` → `CHECK (amount > 0)` |
| `DATABASE.TABLE.DEFAULT` | column `DEFAULT` clause | `DATABASE.TABLE.DEFAULT status = 'new'` → `status TEXT DEFAULT 'new'` |
| `DATABASE.TABLE.INDEX` | `CREATE INDEX` DDL | `DATABASE.TABLE.INDEX users(email)` → `CREATE INDEX ix_users_email ON users(email);` |
| `DATABASE.VIEW.CREATE` | dialect `CREATE VIEW` DDL | `DATABASE.VIEW.CREATE active_users` → `CREATE VIEW active_users AS SELECT …` |
| `DATABASE.VIEW.DROP` | dialect `DROP VIEW` DDL | `DATABASE.VIEW.DROP active_users` → `DROP VIEW active_users;` |
| `DATABASE.STOREDPROCEDURE` | `CommandType.StoredProcedure` | `…STOREDPROCEDURE p(x)` → `cmd.CommandType <- CommandType.StoredProcedure` |

**Example**

```text
// DATABASE_PROVIDER : postgresql   (USES Npgsql)
PROCEDURE PlaceOrder(customerId, amount)
START
    DATABASE.BEGIN
    TRY
        DATABASE.INSERT into orders (customerId, amount)
        DATABASE.UPDATE customers SET LastOrderAt = now WHERE id = customerId
        DATABASE.COMMIT
    CATCH e
        DATABASE.ROLLBACK
        THROW e
    END TRY
END
```
```fsharp
// DATABASE_PROVIDER : postgresql  ->  Npgsql (declared)
open Npgsql

let placeOrder (db: NpgsqlConnection) (customerId: int) (amount: decimal) =
    task {
        do! db.OpenAsync()
        use! tx = db.BeginTransactionAsync()                     // DATABASE.BEGIN
        try
            use cmd1 =
                new NpgsqlCommand(
                    "INSERT INTO orders (customer_id, amount) VALUES (@c, @a)", db, tx)
            cmd1.Parameters.AddWithValue("c", customerId) |> ignore
            cmd1.Parameters.AddWithValue("a", amount) |> ignore
            let! _ = cmd1.ExecuteNonQueryAsync()                 // DATABASE.INSERT (parameterized)

            use cmd2 =
                new NpgsqlCommand(
                    "UPDATE customers SET last_order_at = NOW() WHERE id = @id", db, tx)
            cmd2.Parameters.AddWithValue("id", customerId) |> ignore
            let! _ = cmd2.ExecuteNonQueryAsync()                 // DATABASE.UPDATE

            do! tx.CommitAsync()                                 // DATABASE.COMMIT
        with _ ->
            do! tx.RollbackAsync()                               // DATABASE.ROLLBACK
            reraise ()                                           // THROW
    }
```

### 4.12 Security & data operations (`references/security.md`)

Security is engineer-owned: the translator implements the named mechanism and **never invents**
auth, password, token, or session policy. One sharp edge: **bcrypt is not in the BCL** — it requires
a declared package (e.g. `BCrypt.Net-Next`) or ASP.NET Core's `PasswordHasher`; the translator
reports this rather than silently substituting.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `SANITIZE` | target-specific encoder/guard (the `FOR …` target picks the mechanism) | HTML → `System.Net.WebUtility.HtmlEncode s`; SQL → parameter, never concat; FILENAME → `Path.GetFileName n` + allow-list |
| `VALIDATE` | rule guard (form named in prose) | `VALIDATE(e, "EMAIL")` → `MailAddress.TryCreate(e)`; `VALIDATE the string strNumber as a telephone number` → `Regex`/rule guard |
| `HASH` | declared package / `PasswordHasher` (not BCL); algorithm named in prose | `HASH pw WITH bcrypt` → `BCrypt.Net.BCrypt.HashPassword pw` (declared); `HASH the file bytes with sha256` → `SHA256.HashData bytes` |
| `ENCRYPT` | `System.Security.Cryptography.Aes` (named algo) | `ENCRYPT d WITH AES` → `Aes.Create()` |
| `DECRYPT` | `Aes` decryptor (matching algo/key) | `DECRYPT d` → `aes.CreateDecryptor()` |
| `SIGN` | `HMACSHA256` / RSA (named algo) | `SIGN m` → `new HMACSHA256(key).ComputeHash m` |
| `VERIFY` | recompute + constant-time compare | `VERIFY m, sig` → `CryptographicOperations.FixedTimeEquals(…)` |
| `TOKEN` | `RandomNumberGenerator` (CSPRNG) | `TOKEN 32` → `RandomNumberGenerator.GetHexString 64` |
| `SECRET` | retrieved, never logged | `SECRET "API_KEY"` → `System.Environment.GetEnvironmentVariable "API_KEY"` |
| `PRECONDITIONS` | entry guard clauses | `PRECONDITIONS x>0` → `if x <= 0 then invalidArg "x" "must be positive"` |
| `POSTCONDITIONS` | checks immediately before return | `POSTCONDITIONS result != null` → guard before the final expression |
| `INVARIANTS` | consistency checks / `Debug.Assert` | `INVARIANTS balance >= 0` → assertion in a state-changing member |

**Example**

```text
FUNCTION Register(email: STRING, password: STRING) -> STRING
PRECONDITIONS email is not empty, password length >= 12
START
    IF NOT VALIDATE(email, "EMAIL") THEN THROW "bad email"
    hash  = HASH password WITH bcrypt
    token = TOKEN 32
    // store hash + token ...
    RETURN token
END
```
```fsharp
open System.Net.Mail
open System.Security.Cryptography

let register (email: string) (password: string) : string =
    if System.String.IsNullOrEmpty email then            // PRECONDITIONS
        invalidArg "email" "required"
    if password.Length < 12 then
        invalidArg "password" "too short"

    if not (MailAddress.TryCreate(email) |> fst) then     // VALIDATE EMAIL
        failwith "bad email"                              // THROW

    // HASH ... WITH bcrypt -> not in the BCL; requires a declared package (BCrypt.Net-Next).
    // Reported, not silently swapped for a different algorithm.
    let hash = BCrypt.Net.BCrypt.HashPassword password

    let token = System.Convert.ToHexString(RandomNumberGenerator.GetBytes 32) // TOKEN (CSPRNG)
    token                                                 // RETURN = last expression
```

### 4.13 Diagnostics, serialization, environment & localization

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `LOG` | `ILogger` / `printfn` / `Trace` | `LOG warn "retry"` → `logger.LogWarning "retry"` |
| `ERRORHANDLER` | `AppDomain.CurrentDomain.UnhandledException` | `ERRORHANDLER h` → `System.AppDomain.CurrentDomain.UnhandledException.Add h` |
| `SERIALIZE` | `System.Text.Json.JsonSerializer.Serialize` | `SERIALIZE order AS JSON` → `JsonSerializer.Serialize order` |
| `DESERIALIZE` | `System.Text.Json.JsonSerializer.Deserialize` | `DESERIALIZE json AS Order` → `JsonSerializer.Deserialize<Order> json` |
| `ENV` | `Environment.GetEnvironmentVariable` | `ENV "APP_CONFIG"` → `System.Environment.GetEnvironmentVariable "APP_CONFIG"` |
| `TRANSLATE` | `ResourceManager` (localization, not GUI move) | `TRANSLATE "hello"` → `resources.GetString "hello"` |
| `LOCALIZE` | `CultureInfo` formatting | `LOCALIZE total FOR "en-GB"` → `total.ToString("C", CultureInfo.GetCultureInfo "en-GB")` |
| `COMPRESS` | `GZipStream` / `BrotliStream` (compress) | `COMPRESS data gzip` → `new GZipStream(fs, CompressionMode.Compress)` |
| `DECOMPRESS` | `GZipStream` / `BrotliStream` (decompress) | `DECOMPRESS data gzip` → `new GZipStream(fs, CompressionMode.Decompress)` |
| `ARCHIVE` | `ZipFile` / `ZipArchive` | `ARCHIVE files INTO "out.zip"` → `ZipFile.CreateFromDirectory(src, "out.zip")` |

**Example**

```text
PROCEDURE ExportReport(order)
START
    locale  = ENV "APP_LOCALE"
    payload = SERIALIZE order AS JSON
    COMPRESS payload gzip INTO "report.json.gz"
    label   = LOCALIZE order.Total AS CURRENCY FOR locale
    LOG info "exported"
END
```
```fsharp
open System.Globalization
open System.IO
open System.IO.Compression
open System.Text.Json

let exportReport (order: Order) =
    let locale =
        match System.Environment.GetEnvironmentVariable "APP_LOCALE" with  // ENV
        | null -> "en-GB"
        | v -> v
    let payload = JsonSerializer.SerializeToUtf8Bytes order                // SERIALIZE

    use fs = File.Create "report.json.gz"
    use gz = new GZipStream(fs, CompressionMode.Compress)                  // COMPRESS gzip
    gz.Write(payload, 0, payload.Length)

    let label = order.Total.ToString("C", CultureInfo.GetCultureInfo locale) // LOCALIZE
    printfn "exported"                                                     // LOG
```

### 4.14 Web application & services

Realized **only when explicitly present** — never auto-added — and need ASP.NET Core (or the named
mechanism) declared, or they pause at Step 3.3. ASP.NET Core works with F#; common idiomatic F# web
frameworks are **Giraffe** and **Falco** (mention them when declared).

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `ENDPOINT` | minimal API / Giraffe/Falco handler / `[<HttpGet>]` controller | `ENDPOINT GET "/users/{id}"` → `GET >=> route "/users/%s" show` (Giraffe) |
| `ROUTE` | minimal API / Giraffe/Falco route / `[<HttpGet>]` controller | `ROUTE GET "/users/{id}"` → `routef "/users/%s" show` |
| `MIDDLEWARE` | `IMiddleware` / `app.Use(...)` / Giraffe pipeline combinator | `MIDDLEWARE Auth` → `type AuthMiddleware() = interface IMiddleware with …` |
| `RPC` | gRPC (declared `.proto`) | `RPC call Orders.Get` → generated gRPC client |
| `EMAIL` | `SmtpClient` / declared transport | `EMAIL to user "Welcome"` → `smtp.SendMailAsync(…)` |
| `SESSION` | ASP.NET Core session (declared) | `SESSION.set "userId" = id` → `ctx.Session.SetInt32("userId", id)` |

**Example**

```text
// ASP.NET Core declared
ENDPOINT GET "/users/{id}" -> Show
MIDDLEWARE Auth on ENDPOINT Show
FUNCTION Show(id) START RETURN repo.Find(id) END
```
```fsharp
open Microsoft.AspNetCore.Http
open Microsoft.AspNetCore.Mvc

[<ApiController>]
type UsersController(repo: IUserRepository) =
    inherit ControllerBase()

    [<HttpGet("/users/{id}")>]                    // ENDPOINT / ROUTE
    member _.Show(id: string) : ActionResult<User> =
        ActionResult<User>(repo.Find id)          // RETURN = last expression

type AuthMiddleware() =                            // MIDDLEWARE
    interface IMiddleware with
        member _.InvokeAsync(ctx: HttpContext, next: RequestDelegate) =
            // authenticate, then hand off:
            next.Invoke ctx
```

### 4.15 Metadata & comments

F# uses `//` line comments and `(* … *)` block comments — so the `/* */` anchor maps to `(* … *)`.

| Anchor | F# mapping | Usage — UAB → F# |
|---|---|---|
| `//` / `/* */` | `//` line comments; `(* … *)` block comments — preserved verbatim | `// running total` → `// running total`; `/* … */` → `(* … *)` |
| `LISTOFVARIABLES` | local `let`/`let mutable` bindings | `LISTOFVARIABLES { total: INT }` → `let mutable total = 0` |

**Example**

```text
PROCEDURE Summarize(items)
START
    LISTOFVARIABLES { total: INT, name: STRING }
    // total accumulates the running sum
    FOR each item IN items
        total = total + item.Value
    PRINT total
END
```
```fsharp
let summarize (items: seq<Item>) =
    // LISTOFVARIABLES -> local bindings (mutable where reassigned)
    let mutable total = 0
    let mutable name = ""

    // total accumulates the running sum   (comment preserved verbatim)
    for item in items do
        total <- total + item.Value        // '<-' mutates; '=' would be equality

    printfn "%d" total                     // PRINT
```

---

## 5. Capstone example — anchors + natural language → F#

F# records shine here: `RECORD LineItem` becomes a native record with structural equality, and
`FormatTotal` is an idiomatic `Seq.sumBy` pipeline over immutable data.

```text
/*
 ============================================================
 TARGET_LANGUAGE         : F#
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : F# 8 / .NET 8
 NAMING_CONVENTIONS      : camelCase values, PascalCase types
 ============================================================
*/

MODULE "Pricing"

    RECORD LineItem { Name: STRING, Quantity: INT, UnitPrice: CURRENCY }

    FUNCTION FormatTotal(items)
    START
        Sum Quantity * UnitPrice across all items.
        Keep the money exact — use decimal, never double.
        LOCALIZE the total as a currency string for the "en-GB" culture and return it.
    END

END MODULE
```

```fsharp
module Pricing

open System.Globalization

// RECORD -> native F# record; structural equality built in.
type LineItem =
    { Name: string
      Quantity: int
      UnitPrice: decimal }        // CURRENCY -> decimal, never float

let formatTotal (items: seq<LineItem>) : string =
    // Sum Quantity * UnitPrice across all items, exact (decimal).
    let total = items |> Seq.sumBy (fun i -> decimal i.Quantity * i.UnitPrice)
    // LOCALIZE the total as a currency string for "en-GB", and return it (last expression).
    total.ToString("C", CultureInfo.GetCultureInfo "en-GB")
```

---

## 6. What makes F# pause (Step 3.3)

- **Imperative `BREAK` / `CONTINUE` / do-while (`REPEAT`/`UNTIL`) intent with no clean functional
  form** — these have no F# keyword; realizing them faithfully needs restructuring to recursion,
  sequence filtering (`Seq.takeWhile`), or a `mutable` flag. If the intended semantics are ambiguous,
  it pauses.
- **`PROTECTED` accessibility requested** — F# has no `protected`; the translator cannot honor it
  and pauses to confirm the fallback (`internal`/`public`, or a redesign).
- **Heavy pointer / unsafe requests** — `POINTER` (`nativeptr<'T>`) and `STACK`
  (`NativePtr.stackalloc`) are unsafe and idiomatically discouraged in F#; substantial unsafe intent
  is reported and pauses.
- **Target framework/version unclear** when it changes available syntax/APIs (F# 9 nullable
  reference types; `task { }` ergonomics; .NET Framework vs modern .NET).
- **GUI anchors with no `TARGET_UI_FRAMEWORK`** (one of WinForms/WPF/MAUI/Avalonia), or a
  **framework that doesn't match `TARGET_PLATFORM`** (WinForms/WPF on Linux/macOS; Avalonia is the
  Linux choice, MAUI for macOS/Android). Note MAUI from F# is code-first.
- **Database intent with no `DATABASE_PROVIDER`**, or a provider that needs a package
  (`Npgsql`, `Microsoft.Data.Sqlite`…) with no `DATABASE_DRIVER`. No EF/Dapper/type-provider unless
  declared.
- **Security mechanism unspecified or unavailable** — e.g. `bcrypt` (needs a declared package),
  encryption with no algorithm/key policy, token signing.
- **A capability needs a NuGet package** that isn't declared and has no BCL equivalent.
- **Win32 / native interop** requested on a non-Windows target.

---