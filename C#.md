# C# — Engineer's Wiki

> Derived from `references/platforms/csharp.md`, `references/anchors.md`,
> `references/core-language.md`, `references/security.md`, and `references/header-schema.md`.
> This page is for the software engineer writing blueprints; it is **not** loaded at translation time. If it
> conflicts with those references, the references win.

---

## 1. Overview — what targeting C# means

C# is one of the most **direct** UAB targets. The language already has native support for most
anchors — generics, records, tuples, `ref`/`out`/`in`, value-type structs, `char`/`byte`/`short`/
unsigned integers, nullable reference types, LINQ, `using`, pattern matching, `async`/`await`, and
even `unsafe` pointers. So most anchors map 1:1 to idiomatic C#, and the "no direct equivalent"
fallbacks that dominate the PHP page are rare here.

The translator emits idiomatic modern C# and **does not** scaffold a `.csproj`/solution, add
Entity Framework / Dapper / any ORM, or pull in NuGet packages unless the blueprint asks
(`references/core-language.md` → Scope Fidelity). Note: when the blueprint *does* request a
build-structured project (e.g. an Avalonia app with `*.csproj` + entry point), delivery is
upgraded to at least `both` (`references/header-schema.md`).

Two things shape most decisions:

- **Target framework / language version.** Default is **.NET 8 / C# 12**. Several constructs are
  version-gated (`record` C# 9+, file-scoped namespaces C# 10+, `required` C# 11+) — pin an older
  target and they fall back (see §3).
- **Platform.** GUI frameworks are platform-bound. C# has four: **WinForms** (Windows, the
  default), **WPF** (Windows), **.NET MAUI** (Windows / macOS / Android), and **Avalonia** (Linux —
  also cross-platform). The framework must match `TARGET_PLATFORM` and is never chosen silently.
  Win32 interop is Windows-only.

---

## 2. Header fields that matter for C#

| Field | Why it matters on C# |
|---|---|
| `TARGET_LANGUAGE: C#` | Required. |
| `TARGET_PLATFORM` | Required. Gates GUI frameworks and Win32 interop (no WinForms/WPF on Linux/macOS). |
| `TARGET_LANGUAGE_VERSION` | Defaults to **.NET 8 / C# 12**. Set `.NET 6`/`C# 10` (etc.) for enterprise compatibility; older targets lose `record`/`required`/file-scoped namespaces. |
| `DATABASE_PROVIDER` | Required for database code. Picks the ADO.NET provider. |
| `DATABASE_DRIVER` | Required when the provider needs a package (e.g. `Npgsql`); no EF/Dapper unless declared. |
| `TARGET_UI_FRAMEWORK` | GUI anchors require it: `WinForms` (Windows, default) / `WPF` (Windows) / `MAUI` (Windows·macOS·Android) / `Avalonia` (Linux + cross-platform). Must match `TARGET_PLATFORM`; never chosen silently. |
| `NAMING_CONVENTIONS` | C# idiom is `PascalCase` for types/members, `camelCase` locals; honored if set. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

The translator targets **.NET 8 / C# 12** by default. Pin an older target and these fall back
(the substitution is reported):

| Construct | C# 12 / .NET 8 (default) | Older target → fallback |
|---|---|---|
| `RECORD` | `record` (C# 9+) | class + constructor + equality members |
| file-scoped namespace | `namespace X;` (C# 10+) | block-scoped `namespace X { … }` |
| global usings | enabled (C# 10+) | per-file `using` directives |
| `required` members | `required` (C# 11+) | constructor-enforced initialization |
| collection expressions | `[a, b]` (C# 12) | `new List<T> { a, b }` |
| primary constructors | `class C(int x)` (C# 12) | explicit constructor |
| nullable reference types | enabled | annotations off / `#nullable` directives |
| JSON | `System.Text.Json` (modern .NET) | `Newtonsoft.Json` only if declared (older Framework) |

---

## 4. Anchor reference — mapping & usage

**Every** anchor in `references/anchors.md`, grouped by category. Each category has a per-anchor
**mapping table** (anchor → C#, with an inline `UAB → C#` snippet) followed by a full **Example**.
Because C# is a close fit, most rows are direct; where a fallback or version gate applies it is
called out. Interface anchors follow the C# `I`-prefix convention (`INTERFACE Shape` → `IShape`).
`…` marks elided body.

### 4.1 Organization & dependencies

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `MODULE` | a logical unit (a file / top-level type) | `MODULE "Billing"` → `// Billing.cs` |
| `NAMESPACE` | `namespace …;` (file-scoped, C# 10+) | `NAMESPACE App.Billing` → `namespace App.Billing;` |
| `USES` | `using …;` / `PackageReference` | `USES App.Mail` → `using App.Mail;` |
| `DEPENDS_ON` | constructor injection (DI-friendly) | `DEPENDS_ON Mailer mailer` → primary-ctor parameter |
| `START` | block-opening brace | `FUNCTION f START …` → `void f() { …` |
| `END` | block-closing brace | `… END` → `… }` |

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
```csharp
namespace App.Billing;          // NAMESPACE (file-scoped, C# 10+)

using App.Mail;                 // USES

// DEPENDS_ON -> primary constructor (C# 12); the parameter is captured for DI.
public sealed class InvoiceService(Mailer mailer)
{
    public void Send(Invoice invoice) => mailer.Deliver(invoice);
}
```

### 4.2 Types & members

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `CLASS` | `class` | `CLASS Circle` → `public sealed class Circle { … }` |
| `STRUCT` | `struct` (native value type) | `STRUCT Point` → `public struct Point { … }` |
| `INTERFACE` | `interface` (`I`-prefix) | `INTERFACE Shape` → `public interface IShape { … }` |
| `ENUM` | `enum` | `ENUM Suit { HEARTS }` → `public enum Suit { Hearts }` |
| `DELEGATE` | `delegate` / `Func<>` / `Action<>` | `DELEGATE Handler` → `Action<T> handler` |
| `RECORD` | `record` (C# 9+, value equality) | `RECORD Point {x,y}` → `public record Point(double X, double Y);` |
| `GENERIC` | native type parameter `<T>` | `GENERIC Box<T>` → `public sealed class Box<T> { … }` |
| `PROCEDURE` | `void` method | `PROCEDURE Save()` → `public void Save() { … }` |
| `FUNCTION` | value-returning method | `FUNCTION Area() -> DOUBLE` → `public double Area() { … }` |
| `PROPERTY` | auto-property | `PROPERTY Radius: DOUBLE` → `public double Radius { get; init; }` |
| `CONSTRUCTOR` | constructor / primary ctor | `CONSTRUCTOR(name)` → `public C(string name) { … }` |
| `DESTRUCTOR` | finalizer `~T()` + `IDisposable` | `DESTRUCTOR` → `~C() { … }` (prefer `Dispose`) |
| `EXTENDS` | `: Base` | `CLASS Dog EXTENDS Animal` → `class Dog : Animal { … }` |
| `IMPLEMENTS` | `: IShape` | `CLASS Circle IMPLEMENTS Shape` → `class Circle : IShape { … }` |
| `PUBLIC` | `public` modifier | `PUBLIC PROPERTY r` → `public double R { get; }` |
| `PRIVATE` | `private` modifier | `PRIVATE FIELD r` → `private double _r;` |
| `PROTECTED` | `protected` modifier | `PROTECTED FUNCTION F()` → `protected void F() { … }` |
| `INTERNAL` | `internal` modifier | `INTERNAL PROPERTY r` → `internal double R { get; }` |

**Example** — unlike PHP, `STRUCT`, `RECORD`, `GENERIC`, and `INTERNAL` are all native here.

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
```csharp
public interface IShape          // INTERFACE -> I-prefixed interface
{
    double Area();
}

public struct Point              // STRUCT -> native value type
{
    public double X { get; init; }
    public double Y { get; init; }
}

public record Money(int Amount, string Currency); // RECORD -> native (C# 9+), value equality built in

public sealed class Box<T>       // GENERIC -> native type parameter
{
    public required T Value { get; init; }        // required (C# 11+)
}

public sealed class Circle : IShape
{
    internal double Radius { get; init; }         // INTERNAL -> native access modifier

    public double Area() => Math.PI * Radius * Radius;
}
```

### 4.3 Modifiers, constants & metadata

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `CONSTANT` | `const` | `CONSTANT Table = "items"` → `const string Table = "items";` |
| `READONLY` | `readonly` field / `init` property | `READONLY PROPERTY Id` → `public int Id { get; init; }` |
| `STATIC` | `static` member | `STATIC FUNCTION Make()` → `public static T Make() { … }` |
| `ABSTRACT` | `abstract` class/member | `ABSTRACT FUNCTION Run()` → `public abstract void Run();` |
| `ATTRIBUTE` | native attribute `[Attr]` | `ATTRIBUTE Obsolete on f` → `[Obsolete] public void F() { … }` |
| `ANNOTATION` | native attribute `[Attr]` (equivalent metadata anchor) | `ANNOTATION Serializable on C` → `[Serializable] public class C { … }` |
| `DECORATOR` | native attribute `[Attr]` (equivalent metadata anchor) | `DECORATOR JsonIgnore on p` → `[JsonIgnore] public int P { get; }` |

**Example**

```text
ABSTRACT CLASS Repository
    CONSTANT TABLE = "items"
    READONLY PROPERTY Connection: IDbConnection
    STATIC FUNCTION Make(conn) -> Repository
    ABSTRACT FUNCTION All() -> LIST
    ATTRIBUTE Obsolete on FUNCTION LegacyAll
```
```csharp
public abstract class Repository
{
    public const string Table = "items";              // CONSTANT

    protected Repository(IDbConnection connection) => Connection = connection;
    public IDbConnection Connection { get; }          // READONLY -> get-only

    public static Repository Make(IDbConnection conn) => /* … */; // STATIC

    public abstract IReadOnlyList<Item> All();        // ABSTRACT

    [Obsolete]                                         // ATTRIBUTE -> native
    public IReadOnlyList<Item> LegacyAll() => /* … */;
}
```

### 4.4 Data types

Almost every primitive has a native C# type — including `char`, `byte`, `short`, unsigned ints,
`decimal` (exact), `Guid`, value tuples, and nullable reference types.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `INT` | `int` | `count: INT` → `int count` |
| `SHORT` | `short` | `s: SHORT` → `short s` |
| `LONG` | `long` | `l: LONG` → `long l` |
| `UNSIGNED` | `uint` / `ulong` | `u: UNSIGNED` → `uint u` |
| `BYTE` | `byte` | `b: BYTE` → `byte b` |
| `FLOAT` | `float` | `f: FLOAT` → `float f` |
| `DOUBLE` | `double` | `d: DOUBLE` → `double d` |
| `DECIMAL` | `decimal` (exact, native) | `amt: DECIMAL` → `decimal amt` |
| `CURRENCY` | `decimal` (never `double`) | `price: CURRENCY` → `decimal price` |
| `STRING` | `string` | `name: STRING` → `string name` |
| `CHAR` | `char` | `c: CHAR` → `char c` |
| `BOOLEAN` | `bool` | `ok: BOOLEAN` → `bool ok` |
| `DATE` | `DateOnly` | `d: DATE` → `DateOnly d` |
| `DATETIME` | `DateTimeOffset` | `ts: DATETIME` → `DateTimeOffset ts` |(`RECORD`, `CURRENCY`, `LOCALIZE`) map to native, version-aware C#.

```text
/*
 ============================================================
 TARGET_LANGUAGE         : C#
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : C# 12 / .NET 8
 NAMING_CONVENTIONS      : PascalCase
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

```csharp
using System.Globalization;

namespace Pricing;

// RECORD -> native record (C# 9+); CURRENCY -> decimal, never double. Value equality is built in.
public record LineItem(string Name, int Quantity, decimal UnitPrice);

public static class PricingCalculator
{
    public static string FormatTotal(IEnumerable<LineItem> items)
    {
        // Exact decimal math for money — no floating point.
        decimal total = items.Sum(i => i.Quantity * i.UnitPrice);

        // LOCALIZE -> CultureInfo currency formatting.
        return total.ToString("C", CultureInfo.GetCultureInfo("en-GB"));
    }
}
```

What the translator inferred without pausing: the `Sum` over the items, `decimal` for exact money,
and `CultureInfo` for `LOCALIZE`. What it would report: `RECORD` requires C# 9+ (satisfied by the
declared C# 12 target).

---

## 6. What makes C# pause (Step 3.3)

- **Target framework/version unclear** when it changes available syntax (`record`, `required`,
  file-scoped namespaces) or APIs (.NET Framework vs modern .NET).
- **GUI anchors with no `TARGET_UI_FRAMEWORK`** (one of WinForms/WPF/MAUI/Avalonia), or a
  **framework that doesn't match `TARGET_PLATFORM`** (WinForms/WPF on Linux/macOS; Avalonia is the
  Linux choice, MAUI for macOS/Android).
- **Database intent with no `DATABASE_PROVIDER`**, or a provider that needs a package
  (`Npgsql`, `Microsoft.Data.Sqlite`…) with no `DATABASE_DRIVER`. No EF/Dapper unless
  declared.
- **Security mechanism unspecified or unavailable** — e.g. `bcrypt` (needs a declared package),
  encryption with no algorithm/key policy, token signing.
- **A capability needs a NuGet package** that isn't declared and has no BCL equivalent.
- **Win32 / native interop** requested on a non-Windows target.

---
| `TIME` | `TimeOnly` | `t: TIME` → `TimeOnly t` |
| `GUID` | `Guid` (native) | `id: GUID` → `Guid id` |
| `UUID` | `Guid` (native) | `id: UUID` → `Guid id` |
| `POINTER` | `unsafe T*` (real, in `unsafe` context) | `p: POINTER` → `int* p` |
| `REFERENCE` | `ref` / `out` / `in` | `REFERENCE counter: INT` → `void Bump(ref int counter)` |
| `REF` | `ref` / `out` / `in` | `REF counter: INT` → `void Bump(ref int counter)` |
| `ARRAY` | `T[]` | `xs: ARRAY` → `int[] xs` |
| `LIST` | `List<T>` | `xs: LIST` → `List<int> xs` |
| `COLLECTION` | `HashSet<T>` (unordered) | `s: COLLECTION` → `HashSet<int> s` |
| `DICTIONARY` | `Dictionary<TKey,TValue>` | `m: DICTIONARY` → `Dictionary<string,int> m` |
| `TUPLE` | `(T1, T2)` value tuple (native) | `-> TUPLE(a, b)` → `(int a, string b)` |
| `NULLABLE` | `T?` (nullable reference/value type) | `last: NULLABLE STRING` → `string? last` |
| `TRUE` | `true` | `ok = TRUE` → `ok = true;` |
| `FALSE` | `false` | `ok = FALSE` → `ok = false;` |
| `NULL` | `null` | `x = NULL` → `x = null;` |
| `NIL` | `null` | `x = NIL` → `x = null;` |

**Example** — `DECIMAL`, `GUID`, `TUPLE`, and `NULLABLE` are all first-class in C#.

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
```csharp
public record Reading(
    Guid SensorId,             // UUID -> Guid (native)
    byte Raw,                  // BYTE -> byte (native, 0..255)
    decimal Temperature,       // DECIMAL -> decimal (exact, native)
    decimal Price,             // CURRENCY -> decimal, never double
    DateTimeOffset CapturedAt, // DATETIME
    string? Note);             // NULLABLE -> string? (nullable reference types)

// TUPLE -> native value tuple; deconstructed by the caller.
public static (string First, string? Last) Split(string full)
{
    var parts = full.Trim().Split(' ', 2);
    return (parts[0], parts.Length > 1 ? parts[1] : null);
}
// usage: var (first, last) = Split(name);
```

### 4.5 Operators

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `=` | `=` | `x = 1` → `x = 1;` |
| `ASSIGN` | `=` | `ASSIGN x 1` → `x = 1;` |
| `==` | `==` (value equality) | `IF a == b` → `if (a == b)` |
| `===` | `ReferenceEquals` (identity) | `IF a === b` → `if (ReferenceEquals(a, b))` |
| `!=` | `!=` | `IF a != b` → `if (a != b)` |
| `AND` | `&&` (or `&` bitwise) | `a AND b` → `a && b` |
| `OR` | `\|\|` (or `\|` bitwise) | `a OR b` → `a \|\| b` |
| `NOT` | `!` (or `~` bitwise) | `NOT a` → `!a` |
| `XOR` | `^` | `a XOR b` → `a ^ b` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `mask >> 2` |
| `MOD` | `%` | `n MOD 2` → `n % 2` |
| `EXP` | `Math.Pow` (no `**` operator) | `x EXP 2` → `Math.Pow(x, 2)` |
| `CAST` | cast / `Convert` / `TryParse` (guarded) | `CAST(s AS INT)` → `int.Parse(s)` / `int.TryParse(...)` |

Note: C# has no `**` power operator (`EXP` → `Math.Pow`), and `===` has no direct form (identity →
`ReferenceEquals`; value equality stays `==`).(`RECORD`, `CURRENCY`, `LOCALIZE`) map to native, version-aware C#.

```text
/*
 ============================================================
 TARGET_LANGUAGE         : C#
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : C# 12 / .NET 8
 NAMING_CONVENTIONS      : PascalCase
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

```csharp
using System.Globalization;

namespace Pricing;

// RECORD -> native record (C# 9+); CURRENCY -> decimal, never double. Value equality is built in.
public record LineItem(string Name, int Quantity, decimal UnitPrice);

public static class PricingCalculator
{
    public static string FormatTotal(IEnumerable<LineItem> items)
    {
        // Exact decimal math for money — no floating point.
        decimal total = items.Sum(i => i.Quantity * i.UnitPrice);

        // LOCALIZE -> CultureInfo currency formatting.
        return total.ToString("C", CultureInfo.GetCultureInfo("en-GB"));
    }
}
```

What the translator inferred without pausing: the `Sum` over the items, `decimal` for exact money,
and `CultureInfo` for `LOCALIZE`. What it would report: `RECORD` requires C# 9+ (satisfied by the
declared C# 12 target).

---

## 6. What makes C# pause (Step 3.3)

- **Target framework/version unclear** when it changes available syntax (`record`, `required`,
  file-scoped namespaces) or APIs (.NET Framework vs modern .NET).
- **GUI anchors with no `TARGET_UI_FRAMEWORK`** (one of WinForms/WPF/MAUI/Avalonia), or a
  **framework that doesn't match `TARGET_PLATFORM`** (WinForms/WPF on Linux/macOS; Avalonia is the
  Linux choice, MAUI for macOS/Android).
- **Database intent with no `DATABASE_PROVIDER`**, or a provider that needs a package
  (`Npgsql`, `Microsoft.Data.Sqlite`…) with no `DATABASE_DRIVER`. No EF/Dapper unless
  declared.
- **Security mechanism unspecified or unavailable** — e.g. `bcrypt` (needs a declared package),
  encryption with no algorithm/key policy, token signing.
- **A capability needs a NuGet package** that isn't declared and has no BCL equivalent.
- **Win32 / native interop** requested on a non-Windows target.

---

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
```csharp
public static bool LuhnOk(string digits)
{
    var sum = 0;
    for (int i = 0, len = digits.Length; i < len; i++)
    {
        var ch = digits[len - 1 - i];           // reversed
        if (!char.IsDigit(ch)) return false;    // CAST guard — fallible conversion not swallowed
        var n = ch - '0';                       // CAST AS INT
        if (i % 2 == 1) n *= 2;                 // MOD
        if (n > 9) n -= 9;
        sum += n;
    }
    return sum % 10 == 0 && digits.Length >= 13; // MOD, AND
}
```

### 4.6 Flow control

All flow anchors are native, including `using` and pattern-matching `switch` expressions.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if (a) { … }` |
| `ELSEIF` | `else if` | `ELSEIF b THEN …` → `else if (b) { … }` |
| `ELSE` | `else` | `ELSE …` → `else { … }` |
| `ENDIF` | closing `}` of the `if` | `… ENDIF` → `… }` |
| `SWITCH` | `switch` statement | `SWITCH x` → `switch (x) { … }` |
| `CASE` | `case` label | `CASE 1: …` → `case 1: …; break;` |
| `DEFAULT` | `default` label | `DEFAULT: …` → `default: …; break;` |
| `ENDCASE` | closing `}` of the `switch` | `… ENDCASE` → `… }` |
| `MATCH` | `switch` expression (pattern matching) | `MATCH s 200 -> "OK"` → `s switch { 200 => "OK", … }` |
| `PATTERN` | pattern arm in a `switch` expression | `PATTERN < 0 -> "neg"` → `< 0 => "neg"` |
| `FOR` | `for` / `foreach` | `FOR each x IN xs` → `foreach (var x in xs) { … }` |
| `ENDFOR` | closing `}` of the loop | `… ENDFOR` → `… }` |
| `WHILE` | `while` | `WHILE more` → `while (more) { … }` |
| `DO` | `do … while` body open | `DO … WHILE cond` → `do { … } while (cond);` |
| `REPEAT` | `do` (loop body open, paired with `UNTIL`) | `REPEAT … UNTIL done` → `do { … } while (!done);` |
| `UNTIL` | `while(!cond)` loop tail | `… UNTIL done` → `… } while (!done);` |
| `BREAK` | `break` | `BREAK` → `break;` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue;` |
| `RETURN` | `return` | `RETURN total` → `return total;` |
| `EXIT` | `return` / `Environment.Exit` | `EXIT 1` → `Environment.Exit(1);` |
| `CALL` | method call | `CALL Handle(item)` → `Handle(item);` |
| `YIELD` | `yield return` (native iterators) | `YIELD line` → `yield return line;` |
| `USING` | `using` statement/declaration (native) | `USING f = OPEN(...)` → `using var f = …;` |
| `TRY` | `try` block | `TRY …` → `try { … }` |
| `CATCH` | `catch` block | `CATCH e …` → `catch (Exception e) { … }` |
| `FINALLY` | `finally` block | `FINALLY …` → `finally { … }` |
| `THROW` | `throw` | `THROW err` → `throw err;` |

**Example** — `MATCH` is a native switch expression; `REPEAT/UNTIL` lowers to `do/while`.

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
```csharp
public static string Classify(int n) => n switch  // MATCH -> switch expression
{
    < 0 => "negative",
    0   => "zero",
    _   => "positive",
};

public static void Drain(Stack<Item> queue)
{
    do                                            // REPEAT/UNTIL -> do/while
    {
        var item = queue.Count > 0 ? queue.Pop() : null;
        if (item is null) break;                  // BREAK
        try
        {
            Handle(item);                         // CALL
        }
        catch (Exception)
        {
            continue;                             // CONTINUE
        }
        finally
        {
            Metrics.Tick();                       // FINALLY
        }
    } while (queue.Count > 0);
}
```

### 4.7 Memory & concurrency

C# is garbage-collected but exposes far more than PHP: real threads, `Mutex`, `SemaphoreSlim`,
`Barrier`, `Monitor`, native `async`/`await`, `stackalloc`, `Span<T>`, and `unsafe` pointers. The
only anchor with no native keyword is `COROUTINE`, which maps to an iterator or `async` method.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `NEW` | `new` | `NEW Circle(2)` → `new Circle(2)` |
| `DELETE` | `Dispose()` (`IDisposable`) / GC | `DELETE obj` → `obj.Dispose();` |
| `FREE` | `Dispose()` (`IDisposable`) / GC | `FREE handle` → `handle.Dispose();` |
| `ALLOCATE` | `new[]` / `stackalloc` | `ALLOCATE buf 1024` → `stackalloc byte[1024]` |
| `REALLOC` | `Array.Resize` | `REALLOC buf 2048` → `Array.Resize(ref buf, 2048);` |
| `SIZEOF` | `sizeof` / `Marshal.SizeOf` | `SIZEOF int` → `sizeof(int)` |
| `STACK` | `stackalloc` (stack memory) | `STACK alloc n` → `Span<byte> s = stackalloc byte[n];` |
| `HEAP` | heap `new` | `HEAP alloc n` → `var buf = new byte[n];` |
| `GARBAGECOLLECTION` | `GC.Collect()` | `GARBAGECOLLECTION` → `GC.Collect();` |
| `THREAD` | `Thread` | `THREAD w` → `new Thread(w).Start();` |
| `THREADPOOL` | `ThreadPool` / `Task` | `THREADPOOL w` → `ThreadPool.QueueUserWorkItem(_ => w());` |
| `MUTEX` | `Mutex` | `MUTEX m` → `new Mutex()` |
| `SEMAPHORE` | `SemaphoreSlim` | `SEMAPHORE s 4` → `new SemaphoreSlim(4)` |
| `LOCK` | `lock` statement (scoped) | `LOCK gate` → `lock (gate) { … }` |
| `UNLOCK` | end of `lock` scope | `UNLOCK gate` → end of `lock (gate) { … }` |
| `BARRIER` | `Barrier` (native) | `BARRIER b 3` → `new Barrier(3)` |
| `JOIN` | `Thread.Join` | `JOIN t` → `t.Join();` |
| `WAIT` | `Monitor.Wait` | `WAIT gate` → `Monitor.Wait(gate);` |
| `NOTIFY` | `Monitor.Pulse` | `NOTIFY gate` → `Monitor.Pulse(gate);` |
| `SLEEP` | `Thread.Sleep` / `Task.Delay` | `SLEEP 200 ms` → `await Task.Delay(200);` |
| `ASYNC` | `async Task` (native) | `ASYNC FUNCTION Fetch()` → `async Task FetchAsync() { … }` |
| `AWAIT` | `await` (native) | `AWAIT Fetch()` → `await FetchAsync();` |
| `COROUTINE` | iterator (`yield`) or `async Task` | `COROUTINE r` → `IEnumerable<T> R() { … yield return …; }` |
| `TIMER` | `PeriodicTimer` / `Timer` | `TIMER 1s` → `new PeriodicTimer(TimeSpan.FromSeconds(1))` |
| `STOP_TIMER` | `Dispose()` the timer | `STOP_TIMER t` → `t.Dispose();` |
| `CRON` | env-owned scheduler (not auto-added) | `CRON "0 * * * *"` → declared scheduler / hosted service |

**Example** — `COROUTINE` (no native keyword) becomes an iterator; `LOCK` and `AWAIT` are native.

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
```csharp
private readonly object _gate = new();

public async Task ProcessBatchAsync(IEnumerable<string> paths)
{
    foreach (var path in paths)
    {
        // COROUTINE -> C# has no coroutine keyword; the suspendable producer is an iterator.
        IEnumerable<string> Worker()
        {
            foreach (var line in File.ReadLines(path))
                yield return line;        // YIELD -> yield return
        }

        lock (_gate)                      // LOCK/UNLOCK -> scoped lock statement
        {
            foreach (var line in Worker())
                Handle(line);
        }

        await Task.Delay(50);             // AWAIT -> native
    }
}
```

### 4.8 Collections, math, caching

LINQ is C#'s home turf — the collection anchors map directly to LINQ operators.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `MAP` (transform) | `Select` | `MAP xs to x*2` → `xs.Select(x => x * 2)` |
| `FILTER` | `Where` | `FILTER xs where x>0` → `xs.Where(x => x > 0)` |
| `SORT` | `OrderBy` / `OrderByDescending` | `SORT xs descending` → `xs.OrderByDescending(x => x)` |
| `FIND` | `FirstOrDefault` | `FIND first x where x>0` → `xs.FirstOrDefault(x => x > 0)` |
| `GROUP` | `GroupBy` | `GROUP users by role` → `users.GroupBy(u => u.Role)` |
| `UNIQUE` | `Distinct` | `UNIQUE xs` → `xs.Distinct()` |
| `LINQ` | **native LINQ** | `LINQ select…where…` → `xs.Where(…).Select(…)` |
| `MATH` | `Math.*` | `MATH max of xs` → `xs.Max()` / `Math.Max(a, b)` |
| `RANDOM` | `Random` / `RandomNumberGenerator` (CSPRNG) | `RANDOM secure 16 bytes` → `RandomNumberGenerator.GetBytes(16)` |
| `CACHE` | `IMemoryCache` / `ConcurrentDictionary` | `CACHE get key` → `cache.TryGetValue(key, out var v)` |

**Example** — the whole pipeline is one LINQ query.

```text
FUNCTION TopSpenders(orders) -> LIST
START
    totals  = GROUP orders by CustomerId summing Amount
    big     = FILTER totals where Total > 10000
    ranked  = SORT big by Total descending
    RETURN MAP ranked to CustomerId
END
```
```csharp
public IReadOnlyList<string> TopSpenders(IEnumerable<Order> orders) =>
    orders
        .GroupBy(o => o.CustomerId)                              // GROUP
        .Select(g => new { Id = g.Key, Total = g.Sum(o => o.Amount) }) // sum
        .Where(x => x.Total > 10_000m)                          // FILTER
        .OrderByDescending(x => x.Total)                        // SORT desc
        .Select(x => x.Id)                                      // MAP -> id
        .ToList();
```

### 4.9 GUI → native framework (requires `TARGET_UI_FRAMEWORK`)

Unlike PHP (HTML+CSS), C# uses real UI toolkits. Control anchors map to the **selected framework's
control types**; styling anchors map to that framework's properties/XAML (not CSS); event anchors
map to event handlers or MVVM commands. The framework is never chosen silently, and it must match
`TARGET_PLATFORM`.

C# has **four** UI frameworks:

| Framework | Platform(s) | Notes |
|---|---|---|
| **WinForms** | Windows | **Default.** Imperative controls; simplest, designer-driven. |
| **WPF** | Windows | XAML + data binding / MVVM. |
| **.NET MAUI** | Windows · macOS · Android (+ iOS) | Cross-platform app model (successor to Xamarin.Forms). |
| **Avalonia** | Linux (+ Windows · macOS) | XAML-based; the cross-platform choice including Linux. |

Picking the framework follows `TARGET_PLATFORM`: Windows → WinForms (default) or WPF; Linux →
Avalonia; macOS/Android/multi-target → MAUI (or Avalonia). A Windows-only framework on a
non-Windows platform pauses at Step 3.3. The control mappings below apply across frameworks
(WinForms uses code-behind properties; WPF/MAUI/Avalonia use XAML + equivalent control types).

Every GUI anchor is listed below, mapped to its control type/property (shown as
**WPF / MAUI / Avalonia · WinForms**). For the full `UAB → C#` usage of each anchor — and per-framework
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
| `TRANSLATE` | `TranslateTransform` / MAUI `TranslationX,Y` · offset (*reported*) — GUI move, **not** localization `TRANSLATE` |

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
| `RAISE` | `RaiseEvent` / `event?.Invoke` · `event?.Invoke` |
| `EVENT` | routed event / `public event` · `public event` |

**Example** — a WPF window (Windows; the default WinForms would use `Form`/code-behind, while a
Linux target would use Avalonia and a macOS/Android target MAUI — the translator reports the
platform-driven framework choice).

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
```csharp
// TARGET_UI_FRAMEWORK : WPF   (Windows; WinForms is the default, Avalonia for Linux, MAUI for macOS/Android)
public sealed class ContactWindow : Window      // WINDOW "Contact"
{
    public ContactWindow()
    {
        var name = new TextBox { Width = 240 };     // INPUT + WIDTH 240
        var country = new ComboBox();               // DROPDOWN — items from "supported shipping countries"
        var save = new Button { Content = "Save" }; // BUTTON "Save"
        save.Click += (_, _) => Submit(name.Text, country.Text); // WHEN_CLICKED -> handler

        Content = new StackPanel                    // PANEL, "vertical stack"
        {
            Children =
            {
                new Label { Content = "Name" },     // LABEL "Name"
                name, country, save,
            }
        };
        Title = "Contact";
    }
}
```

### 4.10 Files, directories & network

All native to the BCL — including `Ping`, which PHP lacks.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `FILE` | `File` / `FileStream` | `FILE "a.txt"` → `new FileInfo("a.txt")` |
| `OPEN` | `StreamReader` / `File.Open` | `OPEN "a.txt" FOR READ` → `using var r = new StreamReader("a.txt");` |
| `CLOSE` | `Dispose` / `using` scope | `CLOSE f` → end of `using` |
| `READ` | `ReadToEnd` / `ReadLine` | `READ all of f` → `r.ReadToEnd()` |
| `WRITE` | `Write` / `WriteLine` | `WRITE line to f` → `w.WriteLine(line);` |
| `EOF` | `EndOfStream` | `WHILE NOT EOF f` → `while (!r.EndOfStream)` |
| `PRINT` | `Console.WriteLine` | `PRINT msg` → `Console.WriteLine(msg);` |
| `FILE.EXISTS` | `File.Exists` | `FILE.EXISTS "a.txt"` → `File.Exists("a.txt")` |
| `FILE.COPY` | `File.Copy` | `FILE.COPY a TO b` → `File.Copy(a, b);` |
| `FILE.MOVE` | `File.Move` | `FILE.MOVE a TO b` → `File.Move(a, b);` |
| `FILE.DELETE` | `File.Delete` | `FILE.DELETE "a.txt"` → `File.Delete("a.txt");` |
| `DIRECTORY.CREATE` | `Directory.CreateDirectory` | `DIRECTORY.CREATE "/d"` → `Directory.CreateDirectory("/d");` |
| `DIRECTORY.DELETE` | `Directory.Delete` | `DIRECTORY.DELETE "/d"` → `Directory.Delete("/d", recursive: true);` |
| `DIRECTORY.LIST` | `Directory.EnumerateFiles` | `DIRECTORY.LIST "/d"` → `Directory.EnumerateFiles("/d")` |
| `NETWORK.REQUEST` | `HttpClient` request | `NETWORK.REQUEST url` → `await http.GetAsync(url)` |
| `NETWORK.RESPONSE` | `HttpResponseMessage` | `NETWORK.RESPONSE body` → `await resp.Content.ReadAsStringAsync()` |
| `NETWORK.HEADERS` | `HttpRequest`/`HttpResponse` headers | `NETWORK.HEADERS set "X-Api" = k` → `req.Headers.Add("X-Api", k);` |
| `SOCKET.*` | `System.Net.Sockets.Socket`/`TcpClient` | `SOCKET.CONNECT host:port` → `new TcpClient(host, port)` |
| `PING` | `System.Net.NetworkInformation.Ping` (native) | `PING host` → `await new Ping().SendPingAsync(host)` |
| `URL` | `Uri` / `UriBuilder` | `URL parse u` → `new Uri(u)` |
| `CURL` | `HttpClient` | `CURL GET url` → `await http.GetStringAsync(url)` |

**Example** — `PING` is native here (no TCP-probe fallback needed, unlike PHP).

```text
PROCEDURE Backup(src)
START
    IF FILE.EXISTS src THEN FILE.COPY src TO src + ".bak"
    DIRECTORY.CREATE "/var/backups/today"
    IF PING "mirror.example.com" THEN
        CURL PUT "https://mirror.example.com/upload" with body READ of src
END
```
```csharp
public async Task BackupAsync(string src)
{
    if (File.Exists(src))                              // FILE.EXISTS
        File.Copy(src, src + ".bak", overwrite: true); // FILE.COPY
    Directory.CreateDirectory("/var/backups/today");   // DIRECTORY.CREATE

    using var ping = new Ping();                       // PING -> native
    var reply = await ping.SendPingAsync("mirror.example.com");
    if (reply.Status == IPStatus.Success)
    {
        using var http = new HttpClient();             // CURL -> HttpClient
        using var content = new StreamContent(File.OpenRead(src)); // READ of src
        await http.PutAsync("https://mirror.example.com/upload", content); // PUT
    }
}
```

### 4.11 Database (`DATABASE.*`)

Requires `DATABASE_PROVIDER`; provider packages (e.g. `Npgsql`) must be declared. PHP uses PDO —
C# uses ADO.NET with parameterized commands. No EF/Dapper unless declared.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `DATABASE.CONNECT` | provider `Connection` + `OpenAsync` | `DATABASE.CONNECT` → `await conn.OpenAsync();` |
| `DATABASE.DISCONNECT` | `Close` / `Dispose` the connection | `DATABASE.DISCONNECT` → `await conn.DisposeAsync();` |
| `DATABASE.QUERY` | parameterized `Command` + reader | `DATABASE.QUERY users WHERE email=e` → parameterized `SELECT` |
| `DATABASE.INSERT` | parameterized `INSERT` command | `DATABASE.INSERT into orders` → `INSERT INTO orders ( … ) VALUES (@…)` |
| `DATABASE.UPDATE` | parameterized `UPDATE` command | `DATABASE.UPDATE customers` → `UPDATE customers SET … WHERE id=@id` |
| `DATABASE.DELETE` | parameterized `DELETE` command | `DATABASE.DELETE user id` → `DELETE … WHERE id=@id` |
| `DATABASE.BEGIN` | `BeginTransaction` | `DATABASE.BEGIN` → `await conn.BeginTransactionAsync();` |
| `DATABASE.COMMIT` | `Commit` | `DATABASE.COMMIT` → `await tx.CommitAsync();` |
| `DATABASE.ROLLBACK` | `Rollback` | `DATABASE.ROLLBACK` → `await tx.RollbackAsync();` |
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
| `DATABASE.STOREDPROCEDURE` | `CommandType.StoredProcedure` | `…STOREDPROCEDURE p(x)` → `cmd.CommandType = StoredProcedure;` |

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
```csharp
// DATABASE_PROVIDER : postgresql  ->  Npgsql (declared)
public async Task PlaceOrderAsync(NpgsqlConnection db, int customerId, decimal amount)
{
    await db.OpenAsync();
    await using var tx = await db.BeginTransactionAsync();          // DATABASE.BEGIN
    try
    {
        await using (var cmd = new NpgsqlCommand(
            "INSERT INTO orders (customer_id, amount) VALUES (@c, @a)", db, tx))
        {
            cmd.Parameters.AddWithValue("c", customerId);
            cmd.Parameters.AddWithValue("a", amount);
            await cmd.ExecuteNonQueryAsync();                       // DATABASE.INSERT (parameterized)
        }
        await using (var cmd = new NpgsqlCommand(
            "UPDATE customers SET last_order_at = NOW() WHERE id = @id", db, tx))
        {
            cmd.Parameters.AddWithValue("id", customerId);
            await cmd.ExecuteNonQueryAsync();                       // DATABASE.UPDATE
        }
        await tx.CommitAsync();                                     // DATABASE.COMMIT
    }
    catch
    {
        await tx.RollbackAsync();                                   // DATABASE.ROLLBACK
        throw;
    }
}
```

### 4.12 Security & data operations (`references/security.md`)

Security is engineer-owned: the translator implements the named mechanism and **never invents**
auth, password, token, or session policy. One sharp edge: **bcrypt is not in the BCL** — it
requires a declared package (e.g. `BCrypt.Net-Next`) or ASP.NET Core's `PasswordHasher`; the
translator reports this rather than silently substituting.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `SANITIZE` | target-specific encoder/guard (the `FOR …` target picks the mechanism) | HTML → `WebUtility.HtmlEncode(s)`; SQL → parameter, never concat; FILENAME → `Path.GetFileName(n)` + allow-list |
| `VALIDATE` | rule guard (form named in prose) | `VALIDATE(e, "EMAIL")` → `MailAddress.TryCreate(e, out _)`; `VALIDATE the string strNumber as a telephone number` → `Regex`/rule guard |
| `HASH` | declared package / `PasswordHasher` (not BCL); algorithm named in prose | `HASH pw WITH bcrypt` → `BCrypt.Net.BCrypt.HashPassword(pw)` (declared); `HASH the file bytes with sha256` → `SHA256.HashData(bytes)` |
| `ENCRYPT` | `System.Security.Cryptography.Aes` (named algo) | `ENCRYPT d WITH AES` → `Aes.Create()` |
| `DECRYPT` | `Aes` decryptor (matching algo/key) | `DECRYPT d` → `aes.CreateDecryptor()` |
| `SIGN` | `HMACSHA256` / RSA (named algo) | `SIGN m` → `new HMACSHA256(key).ComputeHash(m)` |
| `VERIFY` | recompute + constant-time compare | `VERIFY m, sig` → `CryptographicOperations.FixedTimeEquals(...)` |
| `TOKEN` | `RandomNumberGenerator` (CSPRNG) | `TOKEN 32` → `RandomNumberGenerator.GetHexString(64)` |
| `SECRET` | retrieved, never logged | `SECRET "API_KEY"` → `Environment.GetEnvironmentVariable("API_KEY")` |
| `PRECONDITIONS` | entry guard clauses | `PRECONDITIONS x>0` → `ArgumentOutOfRangeException.ThrowIfNegativeOrZero(x);` |
| `POSTCONDITIONS` | checks immediately before return | `POSTCONDITIONS result != null` → guard before `return` |
| `INVARIANTS` | class consistency checks / `Debug.Assert` | `INVARIANTS balance >= 0` → assertion in a state-changing method |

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
```csharp
public string Register(string email, string password)
{
    ArgumentException.ThrowIfNullOrEmpty(email);          // PRECONDITIONS
    if (password.Length < 12)
        throw new ArgumentException("password too short");

    if (!MailAddress.TryCreate(email, out _))             // VALIDATE EMAIL
        throw new ArgumentException("bad email");

    // HASH ... WITH bcrypt -> not in the BCL; requires a declared package (BCrypt.Net-Next).
    // Reported, not silently swapped for a different algorithm.
    var hash = BCrypt.Net.BCrypt.HashPassword(password);

    var token = Convert.ToHexString(RandomNumberGenerator.GetBytes(32)); // TOKEN (CSPRNG)
    return token;
}
```

### 4.13 Diagnostics, serialization, environment & localization

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `LOG` | `ILogger` / `Console` / `Trace` | `LOG warn "retry"` → `logger.LogWarning("retry");` |
| `ERRORHANDLER` | `AppDomain.CurrentDomain.UnhandledException` | `ERRORHANDLER h` → `AppDomain.CurrentDomain.UnhandledException += h;` |
| `SERIALIZE` | `System.Text.Json.JsonSerializer.Serialize` | `SERIALIZE order AS JSON` → `JsonSerializer.Serialize(order)` |
| `DESERIALIZE` | `System.Text.Json.JsonSerializer.Deserialize` | `DESERIALIZE json AS Order` → `JsonSerializer.Deserialize<Order>(json)` |
| `ENV` | `Environment.GetEnvironmentVariable` | `ENV "APP_CONFIG"` → `Environment.GetEnvironmentVariable("APP_CONFIG")` |
| `TRANSLATE` | `ResourceManager` (localization, not GUI move) | `TRANSLATE "hello"` → `_resources.GetString("hello")` |
| `LOCALIZE` | `CultureInfo` formatting | `LOCALIZE total FOR "en-GB"` → `total.ToString("C", CultureInfo.GetCultureInfo("en-GB"))` |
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
```csharp
public void ExportReport(Order order)
{
    var locale  = Environment.GetEnvironmentVariable("APP_LOCALE") ?? "en-GB"; // ENV
    var payload = JsonSerializer.SerializeToUtf8Bytes(order);                  // SERIALIZE

    using (var fs = File.Create("report.json.gz"))
    using (var gz = new GZipStream(fs, CompressionMode.Compress))             // COMPRESS gzip
        gz.Write(payload);

    var label = order.Total.ToString("C", CultureInfo.GetCultureInfo(locale)); // LOCALIZE
    _logger.LogInformation("exported");                                        // LOG
}
```

### 4.14 Web application & services

Realized **only when explicitly present** — never auto-added — and need ASP.NET Core (or the named
mechanism) declared, or they pause at Step 3.3.

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `ENDPOINT` | minimal API / `[HttpGet]` controller | `ENDPOINT GET "/users/{id}"` → `[HttpGet("/users/{id}")]` |
| `ROUTE` | minimal API / `[HttpGet]` controller | `ROUTE GET "/users/{id}"` → `[HttpGet("/users/{id}")]` |
| `MIDDLEWARE` | `IMiddleware` / `app.Use(...)` | `MIDDLEWARE Auth` → `class AuthMiddleware : IMiddleware { … }` |
| `RPC` | gRPC (declared `.proto`) | `RPC call Orders.Get` → generated gRPC client |
| `EMAIL` | `SmtpClient` / declared transport | `EMAIL to user "Welcome"` → `await smtp.SendMailAsync(...)` |
| `SESSION` | ASP.NET Core session (declared) | `SESSION.set "userId" = id` → `HttpContext.Session.SetInt32("userId", id)` |

**Example**

```text
// ASP.NET Core declared
ENDPOINT GET "/users/{id}" -> Show
MIDDLEWARE Auth on ENDPOINT Show
FUNCTION Show(id) START RETURN repo.Find(id) END
```
```csharp
[ApiController]
public sealed class UsersController(IUserRepository repo) : ControllerBase
{
    [HttpGet("/users/{id}")]                  // ENDPOINT / ROUTE
    public ActionResult<User> Show(string id) => repo.Find(id);
}

public sealed class AuthMiddleware : IMiddleware   // MIDDLEWARE
{
    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        // authenticate, then hand off:
        await next(ctx);
    }
}
```

### 4.15 Metadata & comments

| Anchor | C# mapping | Usage — UAB → C# |
|---|---|---|
| `//` / `/* */` | preserved verbatim as comments | `// running total` → `// running total` |
| `LISTOFVARIABLES` | local variable declarations | `LISTOFVARIABLES { total: INT }` → `int total = 0;` |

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
```csharp
public void Summarize(IEnumerable<Item> items)
{
    // LISTOFVARIABLES -> local declarations
    int total = 0;
    string name = "";

    // total accumulates the running sum   (comment preserved verbatim)
    foreach (var item in items)
        total += item.Value;

    Console.WriteLine(total); // PRINT
}
```

---

## 5. Capstone example — anchors + natural language → C#

The **anchors** fix the skeleton; the **natural language** defines behavior; the newer anchors
(`RECORD`, `CURRENCY`, `LOCALIZE`) map to native, version-aware C#.

```text
/*
 ============================================================
 TARGET_LANGUAGE         : C#
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : C# 12 / .NET 8
 NAMING_CONVENTIONS      : PascalCase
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

```csharp
using System.Globalization;

namespace Pricing;

// RECORD -> native record (C# 9+); CURRENCY -> decimal, never double. Value equality is built in.
public record LineItem(string Name, int Quantity, decimal UnitPrice);

public static class PricingCalculator
{
    public static string FormatTotal(IEnumerable<LineItem> items)
    {
        // Exact decimal math for money — no floating point.
        decimal total = items.Sum(i => i.Quantity * i.UnitPrice);

        // LOCALIZE -> CultureInfo currency formatting.
        return total.ToString("C", CultureInfo.GetCultureInfo("en-GB"));
    }
}
```

What the translator inferred without pausing: the `Sum` over the items, `decimal` for exact money,
and `CultureInfo` for `LOCALIZE`. What it would report: `RECORD` requires C# 9+ (satisfied by the
declared C# 12 target).

---

## 6. What makes C# pause (Step 3.3)

- **Target framework/version unclear** when it changes available syntax (`record`, `required`,
  file-scoped namespaces) or APIs (.NET Framework vs modern .NET).
- **GUI anchors with no `TARGET_UI_FRAMEWORK`** (one of WinForms/WPF/MAUI/Avalonia), or a
  **framework that doesn't match `TARGET_PLATFORM`** (WinForms/WPF on Linux/macOS; Avalonia is the
  Linux choice, MAUI for macOS/Android).
- **Database intent with no `DATABASE_PROVIDER`**, or a provider that needs a package
  (`Npgsql`, `Microsoft.Data.Sqlite`…) with no `DATABASE_DRIVER`. No EF/Dapper unless
  declared.
- **Security mechanism unspecified or unavailable** — e.g. `bcrypt` (needs a declared package),
  encryption with no algorithm/key policy, token signing.
- **A capability needs a NuGet package** that isn't declared and has no BCL equivalent.
- **Win32 / native interop** requested on a non-Windows target.

---