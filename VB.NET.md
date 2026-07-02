# VB.NET — Engineer's Wiki

> Derived from `references/anchors.md`, `references/core-language.md`, `references/security.md`,
> and `references/header-schema.md`. This page is for software engineers writing blueprints; it is **not** loaded
> at translation time. If it conflicts with those references, the references win.

---

## 1. Overview — what targeting VB.NET means

VB.NET is a **direct** UAB target that shares the entire .NET BCL with C#. It targets **.NET 8**,
uses `PascalCase` for types/members and `camelCase` for locals, and reaches the same libraries C#
does — LINQ, `async`/`await`, ADO.NET, `System.Text.Json`, generics, tuples, `IDisposable`, and the
concurrency primitives. So most anchors map to idiomatic VB.NET, and the "no direct equivalent"
fallbacks that dominate the PHP page are rare here.

There are, however, a handful of **VB-specific gaps** where the language diverges from C#: VB.NET
has **no `record` keyword**, **no block-comment syntax**, **no unsafe/pointer support**, **no
`stackalloc`**, **no switch-*expression*** (only `Select Case`), and **no nullable-reference-type
annotations**. Each of these keeps its anchor row below with a "not supported" note and the fallback
that handles it instead.

The translator emits idiomatic modern VB.NET and **does not** scaffold a `.vbproj`/solution, add
Entity Framework / Dapper / any ORM, or pull in NuGet packages unless the blueprint asks
(`references/core-language.md` → Scope Fidelity). Note: when the blueprint *does* request a
build-structured project (e.g. an Avalonia app with `*.vbproj` + entry point), delivery is upgraded
to at least `both` (`references/header-schema.md`).

Two things shape most decisions:

- **Target framework / language version.** Default is **.NET 8**. VB.NET's language surface is
  stable; the version-sensitive constructs are BCL-driven (modern date types, `System.Text.Json`),
  not keyword-gated the way C#'s `record`/`required` are (see §3).
- **Platform.** GUI frameworks are platform-bound. VB.NET has three: **WinForms** (Windows, the
  default), **WPF** (Windows), and **Avalonia** (Linux — also cross-platform). **.NET MAUI is not a
  supported VB.NET host** (Microsoft excludes VB from MAUI), so a MAUI target rules VB.NET out. The
  framework must match `TARGET_PLATFORM` and is never chosen silently. Win32 interop is Windows-only.

---

## 2. Header fields that matter for VB.NET

| Field | Why it matters on VB.NET |
|---|---|
| `TARGET_LANGUAGE: VB.NET` | Required. |
| `TARGET_PLATFORM` | Required. Gates GUI frameworks and Win32 interop (no WinForms/WPF on Linux/macOS). |
| `TARGET_LANGUAGE_VERSION` | Defaults to **.NET 8**. Set `.NET 6`/`.NET Framework 4.8` (etc.) for enterprise compatibility; older Framework targets lose modern date types and `System.Text.Json` (fall back to `Newtonsoft.Json` only if declared). |
| `DATABASE_PROVIDER` | Required for database code. Picks the ADO.NET provider. |
| `DATABASE_DRIVER` | Required when the provider needs a package (e.g. `Npgsql`); no EF/Dapper unless declared. |
| `TARGET_UI_FRAMEWORK` | GUI anchors require it: `WinForms` (Windows, default) / `WPF` (Windows) / `Avalonia` (Linux + cross-platform). Must match `TARGET_PLATFORM`; never chosen silently. **`MAUI` is not available for VB.NET** — a MAUI target rules VB.NET out. |
| `NAMING_CONVENTIONS` | VB.NET idiom is `PascalCase` for types/members, `camelCase` locals; honored if set. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

The translator targets **.NET 8** by default. Unlike C#, VB.NET's gaps are language-permanent
(features Microsoft never added to VB), not version gates — those are noted as "not supported"
throughout §4. The genuinely version-sensitive items are BCL/runtime-driven; pin an older target and
these fall back (the substitution is reported):

| Construct | .NET 8 (default) | Older target → fallback |
|---|---|---|
| `RECORD` | **not supported in VB** → class + explicit equality / `IEquatable(Of T)` | same (no VB version has `record`) |
| block comment `/* */` | **not supported in VB** → consecutive `'` lines | same (VB has no block comment) |
| modern date types | `DateOnly` / `TimeOnly` / `DateTimeOffset` (modern .NET) | `Date` (`DateTime`) only, on .NET Framework |
| JSON | `System.Text.Json` (modern .NET) | `Newtonsoft.Json` only if declared (older Framework) |
| nullable value types | `Integer?` / `Nullable(Of Integer)` | same (always available) |
| nullable **reference** types | **not supported in VB** (C#-only annotation) | reference nullability is not annotated |
| `POINTER` / `stackalloc` | **not supported in VB** (no unsafe context) | safe handles / heap arrays |

---

## 4. Anchor reference — mapping & usage

**Every** anchor in `references/anchors.md`, grouped by category. Each category has a per-anchor
**mapping table** (anchor → VB.NET, with an inline `UAB → VB.NET` snippet) followed by a full
**Example**. Because VB.NET shares the .NET BCL, most rows are direct; where a fallback or a VB-only
gap applies it is called out. Interface anchors follow the .NET `I`-prefix convention
(`INTERFACE Shape` → `IShape`). `…` marks elided body.

### 4.1 Organization & dependencies

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `MODULE` | a logical unit (a file / top-level type) | `MODULE "Billing"` → `' Billing.vb` |
| `NAMESPACE` | `Namespace … End Namespace` (no file-scoped form) | `NAMESPACE App.Billing` → `Namespace App.Billing … End Namespace` |
| `USES` | `Imports …` / `PackageReference` | `USES App.Mail` → `Imports App.Mail` |
| `DEPENDS_ON` | constructor injection (DI-friendly) | `DEPENDS_ON Mailer mailer` → `Sub New(mailer As Mailer)` field capture |
| `START` | block-opening keyword (`Sub`/`Function`/`Class` header) | `FUNCTION f START …` → `Sub f() …` |
| `END` | matching `End …` keyword | `… END` → `End Sub` |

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
```vbnet
Imports App.Mail                    ' USES

Namespace App.Billing               ' NAMESPACE (block form; VB has no file-scoped namespace)

    ' DEPENDS_ON -> constructor injection; the parameter is captured in a field for DI.
    Public NotInheritable Class InvoiceService
        Private ReadOnly _mailer As Mailer

        Public Sub New(mailer As Mailer)   ' no primary constructors in VB
            _mailer = mailer
        End Sub

        Public Sub Send(invoice As Invoice)
            _mailer.Deliver(invoice)
        End Sub
    End Class

End Namespace
```

### 4.2 Types & members

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `CLASS` | `Class … End Class` | `CLASS Circle` → `Public NotInheritable Class Circle … End Class` |
| `STRUCT` | `Structure … End Structure` (native value type) | `STRUCT Point` → `Public Structure Point … End Structure` |
| `INTERFACE` | `Interface … End Interface` (`I`-prefix) | `INTERFACE Shape` → `Public Interface IShape … End Interface` |
| `ENUM` | `Enum … End Enum` | `ENUM Suit { HEARTS }` → `Public Enum Suit : Hearts … End Enum` |
| `DELEGATE` | `Delegate` / `Func(Of …)` / `Action(Of …)` | `DELEGATE Handler` → `Dim handler As Action(Of T)` |
| `RECORD` | **not supported** — VB has no `record` keyword; falls back to a class with explicit equality / `IEquatable(Of T)` | `RECORD Point {x,y}` → `Public Class Point : Implements IEquatable(Of Point) …` |
| `GENERIC` | native type parameter `(Of T)` | `GENERIC Box<T>` → `Public NotInheritable Class Box(Of T) … End Class` |
| `PROCEDURE` | `Sub … End Sub` (void procedure) | `PROCEDURE Save()` → `Public Sub Save() … End Sub` |
| `FUNCTION` | `Function … As … End Function` | `FUNCTION Area() -> DOUBLE` → `Public Function Area() As Double … End Function` |
| `PROPERTY` | auto-property `Public Property …` | `PROPERTY Radius: DOUBLE` → `Public Property Radius As Double` |
| `CONSTRUCTOR` | `Sub New(…)` (no primary constructors in VB) | `CONSTRUCTOR(name)` → `Public Sub New(name As String) … End Sub` |
| `DESTRUCTOR` | `Protected Overrides Sub Finalize()` + `IDisposable` | `DESTRUCTOR` → `Protected Overrides Sub Finalize() …` (prefer `Dispose`) |
| `EXTENDS` | `Inherits Base` | `CLASS Dog EXTENDS Animal` → `Class Dog : Inherits Animal …` |
| `IMPLEMENTS` | `Implements IShape` (each member needs an `Implements` clause) | `CLASS Circle IMPLEMENTS Shape` → `Class Circle : Implements IShape …` |
| `PUBLIC` | `Public` modifier | `PUBLIC PROPERTY r` → `Public Property R As Double` |
| `PRIVATE` | `Private` modifier | `PRIVATE FIELD r` → `Private _r As Double` |
| `PROTECTED` | `Protected` modifier | `PROTECTED FUNCTION F()` → `Protected Sub F() … End Sub` |
| `INTERNAL` | `Friend` modifier (= C# `internal`) | `INTERNAL PROPERTY r` → `Friend Property R As Double` |

**Example** — `STRUCT`, `GENERIC`, and `Friend` (internal) are native; `RECORD` is the one gap.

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
```vbnet
Public Interface IShape              ' INTERFACE -> I-prefixed interface
    Function Area() As Double
End Interface

Public Structure Point               ' STRUCT -> native value type
    Public Property X As Double
    Public Property Y As Double
End Structure

' RECORD -> not supported in VB; class with explicit value equality (IEquatable(Of T)).
Public NotInheritable Class Money
    Implements IEquatable(Of Money)

    Public ReadOnly Property Amount As Integer
    Public ReadOnly Property Currency As String

    Public Sub New(amount As Integer, currency As String)
        Me.Amount = amount
        Me.Currency = currency
    End Sub

    Public Overloads Function Equals(other As Money) As Boolean Implements IEquatable(Of Money).Equals
        Return other IsNot Nothing AndAlso Amount = other.Amount AndAlso Currency = other.Currency
    End Function

    Public Overrides Function Equals(obj As Object) As Boolean
        Return Equals(TryCast(obj, Money))
    End Function

    Public Overrides Function GetHashCode() As Integer
        Return HashCode.Combine(Amount, Currency)
    End Function
End Class

Public NotInheritable Class Box(Of T)   ' GENERIC -> native type parameter
    Public Property Value As T
End Class

Public NotInheritable Class Circle
    Implements IShape

    Friend Property Radius As Double     ' INTERNAL -> Friend (native access modifier)

    Public Function Area() As Double Implements IShape.Area
        Return Math.PI * Radius * Radius
    End Function
End Class
```

### 4.3 Modifiers, constants & metadata

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `CONSTANT` | `Const` | `CONSTANT Table = "items"` → `Const Table As String = "items"` |
| `READONLY` | `ReadOnly` field / `ReadOnly` property | `READONLY PROPERTY Id` → `Public ReadOnly Property Id As Integer` |
| `STATIC` | `Shared` member (= C# `static`) | `STATIC FUNCTION Make()` → `Public Shared Function Make() As T …` |
| `ABSTRACT` | `MustInherit` class / `MustOverride` member | `ABSTRACT FUNCTION Run()` → `Public MustOverride Sub Run()` |
| `ATTRIBUTE` | native attribute `<Attr>` (angle brackets) | `ATTRIBUTE Obsolete on f` → `<Obsolete> Public Sub F() …` |
| `ANNOTATION` | native attribute `<Attr>` (equivalent metadata anchor) | `ANNOTATION Serializable on C` → `<Serializable> Public Class C …` |
| `DECORATOR` | native attribute `<Attr>` (equivalent metadata anchor) | `DECORATOR JsonIgnore on p` → `<JsonIgnore> Public Property P As Integer` |

**Example**

```text
ABSTRACT CLASS Repository
    CONSTANT TABLE = "items"
    READONLY PROPERTY Connection: IDbConnection
    STATIC FUNCTION Make(conn) -> Repository
    ABSTRACT FUNCTION All() -> LIST
    ATTRIBUTE Obsolete on FUNCTION LegacyAll
```
```vbnet
Public MustInherit Class Repository        ' ABSTRACT class -> MustInherit
    Public Const Table As String = "items" ' CONSTANT

    Public ReadOnly Property Connection As IDbConnection ' READONLY -> get-only

    Protected Sub New(connection As IDbConnection)
        Me.Connection = connection
    End Sub

    Public Shared Function Make(conn As IDbConnection) As Repository ' STATIC -> Shared
        ' …
    End Function

    Public MustOverride Function All() As IReadOnlyList(Of Item)     ' ABSTRACT member

    <Obsolete>                              ' ATTRIBUTE -> native <Attr>
    Public Function LegacyAll() As IReadOnlyList(Of Item)
        ' …
    End Function
End Class
```

### 4.4 Data types

Almost every primitive has a native VB.NET type — including `Char`, `Byte`, `Short`, unsigned ints,
`Decimal` (exact), `Guid`, value tuples, and nullable **value** types. The gaps are `POINTER` (no
unsafe context in VB) and nullable **reference** types (a C#-only annotation).

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `INT` | `Integer` (Int32) | `count: INT` → `count As Integer` |
| `SHORT` | `Short` | `s: SHORT` → `s As Short` |
| `LONG` | `Long` | `l: LONG` → `l As Long` |
| `UNSIGNED` | `UInteger` / `ULong` | `u: UNSIGNED` → `u As UInteger` |
| `BYTE` | `Byte` | `b: BYTE` → `b As Byte` |
| `FLOAT` | `Single` (= C# `float`) | `f: FLOAT` → `f As Single` |
| `DOUBLE` | `Double` | `d: DOUBLE` → `d As Double` |
| `DECIMAL` | `Decimal` (exact, native) | `amt: DECIMAL` → `amt As Decimal` |
| `CURRENCY` | `Decimal` (never `Double`) | `price: CURRENCY` → `price As Decimal` |
| `STRING` | `String` | `name: STRING` → `name As String` |
| `CHAR` | `Char` | `c: CHAR` → `c As Char` |
| `BOOLEAN` | `Boolean` | `ok: BOOLEAN` → `ok As Boolean` |
| `DATE` | `DateOnly` (`Date` on old Framework) | `d: DATE` → `d As DateOnly` |
| `DATETIME` | `DateTimeOffset` | `ts: DATETIME` → `ts As DateTimeOffset` |
| `TIME` | `TimeOnly` | `t: TIME` → `t As TimeOnly` |
| `GUID` | `Guid` (native) | `id: GUID` → `id As Guid` |
| `UUID` | `Guid` (native) | `id: UUID` → `id As Guid` |
| `POINTER` | **not supported** — VB has no unsafe/pointer context; reported. Use safe handles / arrays instead | `p: POINTER` → reported; `Dim buf(n - 1) As Integer` or `SafeHandle` |
| `REFERENCE` | `ByRef` | `REFERENCE counter: INT` → `Sub Bump(ByRef counter As Integer)` |
| `REF` | `ByRef` | `REF counter: INT` → `Sub Bump(ByRef counter As Integer)` |
| `ARRAY` | `T()` | `xs: ARRAY` → `xs As Integer()` |
| `LIST` | `List(Of T)` | `xs: LIST` → `xs As List(Of Integer)` |
| `COLLECTION` | `HashSet(Of T)` (unordered) | `s: COLLECTION` → `s As HashSet(Of Integer)` |
| `DICTIONARY` | `Dictionary(Of TKey, TValue)` | `m: DICTIONARY` → `m As Dictionary(Of String, Integer)` |
| `TUPLE` | `(T1, T2)` value tuple (native) | `-> TUPLE(a, b)` → `As (a As Integer, b As String)` |
| `NULLABLE` | value types `Integer?` / `Nullable(Of Integer)`; **reference-type nullability is not annotated in VB** (C#-only feature) | `last: NULLABLE STRING` → `last As String` (no `?` annotation; nullability not tracked) |
| `TRUE` | `True` | `ok = TRUE` → `ok = True` |
| `FALSE` | `False` | `ok = FALSE` → `ok = False` |
| `NULL` | `Nothing` | `x = NULL` → `x = Nothing` |
| `NIL` | `Nothing` | `x = NIL` → `x = Nothing` |

**Example** — `DECIMAL`, `GUID`, and `TUPLE` are first-class; nullable-reference `Note` cannot carry
a `?` annotation, so its nullability is a comment, not a type mark. (`RECORD` here becomes a class —
see §4.2.)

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
```vbnet
' RECORD -> class (VB has no record); nullable-reference Note is not annotated (C#-only feature).
Public NotInheritable Class Reading
    Public ReadOnly Property SensorId As Guid           ' UUID -> Guid (native)
    Public ReadOnly Property Raw As Byte                ' BYTE -> Byte (native, 0..255)
    Public ReadOnly Property Temperature As Decimal     ' DECIMAL -> Decimal (exact, native)
    Public ReadOnly Property Price As Decimal           ' CURRENCY -> Decimal, never Double
    Public ReadOnly Property CapturedAt As DateTimeOffset ' DATETIME
    Public ReadOnly Property Note As String             ' NULLABLE STRING -> may be Nothing (no ? annotation in VB)

    Public Sub New(sensorId As Guid, raw As Byte, temperature As Decimal,
                   price As Decimal, capturedAt As DateTimeOffset, note As String)
        Me.SensorId = sensorId
        Me.Raw = raw
        Me.Temperature = temperature
        Me.Price = price
        Me.CapturedAt = capturedAt
        Me.Note = note
    End Sub
End Class

' TUPLE -> native value tuple; deconstructed by the caller.
Public Shared Function Split(full As String) As (First As String, Last As String)
    Dim parts = full.Trim().Split(" "c, 2)
    Return (parts(0), If(parts.Length > 1, parts(1), Nothing))
End Function
' usage: Dim result = Split(name) : Dim first = result.First : Dim last = result.Last
```

### 4.5 Operators

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `=` | `=` (both assignment and equality — context decides) | `x = 1` → `x = 1` |
| `ASSIGN` | `=` | `ASSIGN x 1` → `x = 1` |
| `==` | `=` (value equality; context makes it a comparison) | `IF a == b` → `If a = b Then` |
| `===` | `Is` (identity; `IsNot` for negation) | `IF a === b` → `If a Is b Then` |
| `!=` | `<>` | `IF a != b` → `If a <> b Then` |
| `AND` | `And` / `AndAlso` (short-circuit) | `a AND b` → `a AndAlso b` |
| `OR` | `Or` / `OrElse` (short-circuit) | `a OR b` → `a OrElse b` |
| `NOT` | `Not` | `NOT a` → `Not a` |
| `XOR` | `Xor` | `a XOR b` → `a Xor b` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `mask >> 2` |
| `MOD` | `Mod` | `n MOD 2` → `n Mod 2` |
| `EXP` | `^` (VB has a native power operator) | `x EXP 2` → `x ^ 2` |
| `CAST` | `CType` / `DirectCast` / `TryCast` / `CInt` / `Convert` / `Integer.TryParse` (guarded) | `CAST(s AS INT)` → `Integer.Parse(s)` / `Integer.TryParse(...)` |

Note: unlike C#, VB **has** a native `^` power operator (`EXP` → `^`, not `Math.Pow`). `=` serves as
both assignment and equality (the parser decides by position); identity (`===`) is `Is`/`IsNot`.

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
```vbnet
Public Shared Function LuhnOk(digits As String) As Boolean
    Dim sum = 0
    Dim len = digits.Length
    For i = 0 To len - 1
        Dim ch = digits(len - 1 - i)                ' reversed
        If Not Char.IsDigit(ch) Then Return False   ' CAST guard — fallible conversion not swallowed
        Dim n = AscW(ch) - AscW("0"c)               ' CAST AS INT
        If i Mod 2 = 1 Then n *= 2                   ' MOD
        If n > 9 Then n -= 9
        sum += n
    Next
    Return sum Mod 10 = 0 AndAlso digits.Length >= 13 ' MOD, AND
End Function
```

### 4.6 Flow control

All flow anchors are native. The one gap is `MATCH`: VB has no switch-*expression*, so it lowers to
`Select Case` (with pattern arms as `Case Is < 0` / `Case 1 To 9`).

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `IF` | `If … Then` | `IF a THEN …` → `If a Then … End If` |
| `ELSEIF` | `ElseIf … Then` | `ELSEIF b THEN …` → `ElseIf b Then …` |
| `ELSE` | `Else` | `ELSE …` → `Else …` |
| `ENDIF` | `End If` | `… ENDIF` → `End If` |
| `SWITCH` | `Select Case` statement | `SWITCH x` → `Select Case x … End Select` |
| `CASE` | `Case` label | `CASE 1: …` → `Case 1 : …` |
| `DEFAULT` | `Case Else` label | `DEFAULT: …` → `Case Else : …` |
| `ENDCASE` | `End Select` | `… ENDCASE` → `End Select` |
| `MATCH` | **not supported as an expression** — VB has no switch-expression; falls back to `Select Case` (a statement) | `MATCH s 200 -> "OK"` → `Select Case s : Case 200 : result = "OK" …` |
| `PATTERN` | pattern arm inside `Select Case` (`Case Is < 0`, `Case 1 To 9`) | `PATTERN < 0 -> "neg"` → `Case Is < 0 : result = "neg"` |
| `FOR` | `For … Next` / `For Each … In … Next` | `FOR each x IN xs` → `For Each x In xs … Next` |
| `ENDFOR` | `Next` | `… ENDFOR` → `Next` |
| `WHILE` | `While … End While` | `WHILE more` → `While more … End While` |
| `DO` | `Do … Loop While` | `DO … WHILE cond` → `Do … Loop While cond` |
| `REPEAT` | `Do … Loop Until` (loop body open, paired with `UNTIL`) | `REPEAT … UNTIL done` → `Do … Loop Until done` |
| `UNTIL` | `Loop Until cond` tail | `… UNTIL done` → `Loop Until done` |
| `BREAK` | `Exit For` / `Exit While` / `Exit Do` | `BREAK` → `Exit For` |
| `CONTINUE` | `Continue For` / `Continue While` / `Continue Do` | `CONTINUE` → `Continue For` |
| `RETURN` | `Return` | `RETURN total` → `Return total` |
| `EXIT` | `Exit Sub` / `Return` / `Environment.Exit` | `EXIT 1` → `Environment.Exit(1)` |
| `CALL` | method call (`Handle(item)`) | `CALL Handle(item)` → `Handle(item)` |
| `YIELD` | `Yield` (needs `Iterator Function`) | `YIELD line` → `Yield line` |
| `USING` | `Using … End Using` | `USING f = OPEN(...)` → `Using f = … : … : End Using` |
| `TRY` | `Try …` block | `TRY …` → `Try …` |
| `CATCH` | `Catch … ` block | `CATCH e …` → `Catch e As Exception …` |
| `FINALLY` | `Finally …` block | `FINALLY …` → `Finally …` |
| `THROW` | `Throw` | `THROW err` → `Throw err` |

**Example** — `MATCH` becomes a `Select Case` (VB has no switch-expression); `REPEAT/UNTIL` lowers
to `Do … Loop Until`.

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
```vbnet
Public Shared Function Classify(n As Integer) As String  ' MATCH -> Select Case (no switch-expression)
    Select Case n
        Case Is < 0 : Return "negative"                  ' PATTERN arm -> Case Is < 0
        Case 0      : Return "zero"
        Case Else   : Return "positive"                  ' DEFAULT -> Case Else
    End Select
End Function

Public Shared Sub Drain(queue As Stack(Of Item))
    Do                                                   ' REPEAT/UNTIL -> Do ... Loop Until
        Dim item = If(queue.Count > 0, queue.Pop(), Nothing)
        If item Is Nothing Then Exit Do                  ' BREAK -> Exit Do
        Try
            Handle(item)                                 ' CALL
        Catch ex As Exception
            Continue Do                                  ' CONTINUE -> Continue Do
        Finally
            Metrics.Tick()                               ' FINALLY
        End Try
    Loop Until queue.Count = 0
End Sub
```

### 4.7 Memory & concurrency

VB.NET is garbage-collected and shares the full concurrency surface: real threads, `Mutex`,
`SemaphoreSlim`, `Barrier`, `Monitor`, native `Async`/`Await`. The gaps are `STACK`/`ALLOCATE` via
`stackalloc` (not available in VB) and `COROUTINE` (no keyword — maps to an `Iterator Function` or an
async method).

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `NEW` | `New` | `NEW Circle(2)` → `New Circle(2)` |
| `DELETE` | `Dispose()` (`IDisposable`) / GC | `DELETE obj` → `obj.Dispose()` |
| `FREE` | `Dispose()` (`IDisposable`) / GC | `FREE handle` → `handle.Dispose()` |
| `ALLOCATE` | `New T() {}` heap array — **`stackalloc` not supported in VB** (reported) | `ALLOCATE buf 1024` → `Dim buf(1023) As Byte` (heap; stack request reported) |
| `REALLOC` | `Array.Resize` | `REALLOC buf 2048` → `Array.Resize(buf, 2048)` |
| `SIZEOF` | `Marshal.SizeOf` (no `sizeof` operator for arbitrary types in VB; `Len` is legacy) | `SIZEOF int` → `Marshal.SizeOf(GetType(Integer))` |
| `STACK` | **not supported** — `stackalloc` unavailable in VB; falls back to a heap array (`New T() {}`), stack request reported | `STACK alloc n` → `Dim s(n - 1) As Byte` (heap; reported) |
| `HEAP` | heap `New` | `HEAP alloc n` → `Dim buf(n - 1) As Byte` |
| `GARBAGECOLLECTION` | `GC.Collect()` | `GARBAGECOLLECTION` → `GC.Collect()` |
| `THREAD` | `Thread` | `THREAD w` → `Call New Thread(AddressOf w).Start()` |
| `THREADPOOL` | `ThreadPool` / `Task` | `THREADPOOL w` → `ThreadPool.QueueUserWorkItem(Sub() w())` |
| `MUTEX` | `Mutex` | `MUTEX m` → `New Mutex()` |
| `SEMAPHORE` | `SemaphoreSlim` | `SEMAPHORE s 4` → `New SemaphoreSlim(4)` |
| `LOCK` | `SyncLock … End SyncLock` (scoped) | `LOCK gate` → `SyncLock gate … End SyncLock` |
| `UNLOCK` | end of `SyncLock` scope | `UNLOCK gate` → `End SyncLock` |
| `BARRIER` | `Barrier` (native) | `BARRIER b 3` → `New Barrier(3)` |
| `JOIN` | `Thread.Join` | `JOIN t` → `t.Join()` |
| `WAIT` | `Monitor.Wait` | `WAIT gate` → `Monitor.Wait(gate)` |
| `NOTIFY` | `Monitor.Pulse` | `NOTIFY gate` → `Monitor.Pulse(gate)` |
| `SLEEP` | `Thread.Sleep` / `Task.Delay` | `SLEEP 200 ms` → `Await Task.Delay(200)` |
| `ASYNC` | `Async Function … As Task` (native) | `ASYNC FUNCTION Fetch()` → `Async Function FetchAsync() As Task …` |
| `AWAIT` | `Await` (native) | `AWAIT Fetch()` → `Await FetchAsync()` |
| `COROUTINE` | `Iterator Function` (`Yield`) or async `Task` | `COROUTINE r` → `Iterator Function R() As IEnumerable(Of T) … Yield …` |
| `TIMER` | `PeriodicTimer` / `Timer` | `TIMER 1s` → `New PeriodicTimer(TimeSpan.FromSeconds(1))` |
| `STOP_TIMER` | `Dispose()` the timer | `STOP_TIMER t` → `t.Dispose()` |
| `CRON` | env-owned scheduler (not auto-added) | `CRON "0 * * * *"` → declared scheduler / hosted service |

**Example** — `COROUTINE` (no native keyword) becomes an `Iterator Function`; `LOCK` is `SyncLock`
and `AWAIT` is native.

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
```vbnet
Private ReadOnly _gate As New Object()

Public Async Function ProcessBatchAsync(paths As IEnumerable(Of String)) As Task
    For Each path In paths
        ' COROUTINE -> VB has no coroutine keyword; the suspendable producer is an Iterator Function.
        Dim worker As Iterator Function() As IEnumerable(Of String) =
            Iterator Function()
                For Each line In File.ReadLines(path)
                    Yield line                       ' YIELD -> Yield
                Next
            End Function

        SyncLock _gate                               ' LOCK/UNLOCK -> scoped SyncLock
            For Each line In worker()
                Handle(line)
            Next
        End SyncLock

        Await Task.Delay(50)                         ' AWAIT -> native
    Next
End Function
```

### 4.8 Collections, math, caching

LINQ is native to VB — via method syntax (`xs.Where(Function(x) …)`) and native query syntax
(`From x In xs Where … Select …`). The collection anchors map directly to LINQ operators.

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `MAP` (transform) | `Select` | `MAP xs to x*2` → `xs.Select(Function(x) x * 2)` |
| `FILTER` | `Where` | `FILTER xs where x>0` → `xs.Where(Function(x) x > 0)` |
| `SORT` | `OrderBy` / `OrderByDescending` | `SORT xs descending` → `xs.OrderByDescending(Function(x) x)` |
| `FIND` | `FirstOrDefault` | `FIND first x where x>0` → `xs.FirstOrDefault(Function(x) x > 0)` |
| `GROUP` | `GroupBy` / `Group … By` | `GROUP users by role` → `users.GroupBy(Function(u) u.Role)` |
| `UNIQUE` | `Distinct` | `UNIQUE xs` → `xs.Distinct()` |
| `LINQ` | **native LINQ** (query + method syntax) | `LINQ select…where…` → `From x In xs Where … Select …` |
| `MATH` | `Math.*` | `MATH max of xs` → `xs.Max()` / `Math.Max(a, b)` |
| `RANDOM` | `Random` / `RandomNumberGenerator` (CSPRNG) | `RANDOM secure 16 bytes` → `RandomNumberGenerator.GetBytes(16)` |
| `CACHE` | `IMemoryCache` / `ConcurrentDictionary` | `CACHE get key` → `cache.TryGetValue(key, v)` |

**Example** — the whole pipeline is one LINQ chain (method syntax).

```text
FUNCTION TopSpenders(orders) -> LIST
START
    totals  = GROUP orders by CustomerId summing Amount
    big     = FILTER totals where Total > 10000
    ranked  = SORT big by Total descending
    RETURN MAP ranked to CustomerId
END
```
```vbnet
Public Function TopSpenders(orders As IEnumerable(Of Order)) As IReadOnlyList(Of String)
    Return orders _
        .GroupBy(Function(o) o.CustomerId) _                                          ' GROUP
        .Select(Function(g) New With {.Id = g.Key, .Total = g.Sum(Function(o) o.Amount)}) _ ' sum
        .Where(Function(x) x.Total > 10000D) _                                        ' FILTER
        .OrderByDescending(Function(x) x.Total) _                                     ' SORT desc
        .Select(Function(x) x.Id) _                                                   ' MAP -> id
        .ToList()
End Function
```

### 4.9 GUI → native framework (requires `TARGET_UI_FRAMEWORK`)

Like C#, VB.NET uses real UI toolkits. Control anchors map to the **selected framework's control
types**; styling anchors map to that framework's properties/XAML (not CSS); event anchors map to
event handlers or MVVM commands. The framework is never chosen silently, and it must match
`TARGET_PLATFORM`.

VB.NET has **three** UI frameworks:

| Framework | Platform(s) | Notes |
|---|---|---|
| **WinForms** | Windows | **Default.** Imperative controls; simplest, designer-driven. |
| **WPF** | Windows | XAML + data binding / MVVM; `x:Class` partial-class code-behind. |
| **Avalonia** | Linux (+ Windows · macOS) | XAML-based; the cross-platform choice including Linux; `x:Class` partial-class code-behind. |

> **.NET MAUI is NOT a supported VB.NET host.** Microsoft excludes VB from MAUI, so a MAUI target
> rules VB.NET out — do not present MAUI as a VB option. If a blueprint asks for MAUI with
> `TARGET_LANGUAGE: VB.NET`, that is a Step 3.3 pause (pick C#, or a VB-supported framework).

Picking the framework follows `TARGET_PLATFORM`: Windows → WinForms (default) or WPF; Linux →
Avalonia. A Windows-only framework on a non-Windows platform pauses at Step 3.3. The control mappings
below apply across frameworks (WinForms uses code-behind properties; WPF/Avalonia use XAML +
equivalent control types with the `x:Class` partial-class model).

Every GUI anchor is listed below, mapped to its control type/property (shown as
**WPF / MAUI / Avalonia · WinForms** — the MAUI column is retained for parity with the shared
mapping table, but **MAUI is not a VB.NET target**). For the full `UAB → VB.NET` usage of each anchor
— and per-framework worked code — see the framework pages: [WinForms](../frameworks/winforms.md),
[WPF](../frameworks/wpf.md), [Avalonia](../frameworks/avalonia.md).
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
| `SCROLLAREA` | `ScrollViewer` · `Panel { AutoScroll = True }` |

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
| `RAISE` | `RaiseEvent` / `RaiseEvent`/event invoke · event invoke |
| `EVENT` | routed event / `Public Event` · `Public Event` |

**Example** — a WPF window in VB.NET (Windows; the default WinForms would use `Form`/code-behind,
while a Linux target would use Avalonia — MAUI is not a VB option, so the translator reports the
platform-driven framework choice). WPF/Avalonia in VB use the `x:Class` partial-class code-behind
model.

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
```vbnet
' TARGET_UI_FRAMEWORK : WPF   (Windows; WinForms is the default, Avalonia for Linux — MAUI is NOT a VB.NET host)
Partial Public Class ContactWindow      ' WINDOW "Contact" (x:Class partial-class code-behind)
    Inherits Window

    Public Sub New()
        Dim nameBox As New TextBox With {.Width = 240}       ' INPUT + WIDTH 240
        Dim country As New ComboBox()                        ' DROPDOWN — items from "supported shipping countries"
        Dim save As New Button With {.Content = "Save"}      ' BUTTON "Save"
        AddHandler save.Click, Sub(sender, e) Submit(nameBox.Text, country.Text) ' WHEN_CLICKED -> handler

        Dim stack As New StackPanel                          ' PANEL, "vertical stack"
        stack.Children.Add(New Label With {.Content = "Name"}) ' LABEL "Name"
        stack.Children.Add(nameBox)
        stack.Children.Add(country)
        stack.Children.Add(save)

        Content = stack
        Title = "Contact"
    End Sub
End Class
```

### 4.10 Files, directories & network

All native to the BCL — identical to C#, including `Ping`.

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `FILE` | `File` / `FileStream` | `FILE "a.txt"` → `New FileInfo("a.txt")` |
| `OPEN` | `StreamReader` / `File.Open` | `OPEN "a.txt" FOR READ` → `Using r = New StreamReader("a.txt")` |
| `CLOSE` | `Dispose` / `Using` scope | `CLOSE f` → `End Using` |
| `READ` | `ReadToEnd` / `ReadLine` | `READ all of f` → `r.ReadToEnd()` |
| `WRITE` | `Write` / `WriteLine` | `WRITE line to f` → `w.WriteLine(line)` |
| `EOF` | `EndOfStream` | `WHILE NOT EOF f` → `While Not r.EndOfStream` |
| `PRINT` | `Console.WriteLine` | `PRINT msg` → `Console.WriteLine(msg)` |
| `FILE.EXISTS` | `File.Exists` | `FILE.EXISTS "a.txt"` → `File.Exists("a.txt")` |
| `FILE.COPY` | `File.Copy` | `FILE.COPY a TO b` → `File.Copy(a, b)` |
| `FILE.MOVE` | `File.Move` | `FILE.MOVE a TO b` → `File.Move(a, b)` |
| `FILE.DELETE` | `File.Delete` | `FILE.DELETE "a.txt"` → `File.Delete("a.txt")` |
| `DIRECTORY.CREATE` | `Directory.CreateDirectory` | `DIRECTORY.CREATE "/d"` → `Directory.CreateDirectory("/d")` |
| `DIRECTORY.DELETE` | `Directory.Delete` | `DIRECTORY.DELETE "/d"` → `Directory.Delete("/d", recursive:=True)` |
| `DIRECTORY.LIST` | `Directory.EnumerateFiles` | `DIRECTORY.LIST "/d"` → `Directory.EnumerateFiles("/d")` |
| `NETWORK.REQUEST` | `HttpClient` request | `NETWORK.REQUEST url` → `Await http.GetAsync(url)` |
| `NETWORK.RESPONSE` | `HttpResponseMessage` | `NETWORK.RESPONSE body` → `Await resp.Content.ReadAsStringAsync()` |
| `NETWORK.HEADERS` | `HttpRequest`/`HttpResponse` headers | `NETWORK.HEADERS set "X-Api" = k` → `req.Headers.Add("X-Api", k)` |
| `SOCKET.*` | `System.Net.Sockets.Socket`/`TcpClient` | `SOCKET.CONNECT host:port` → `New TcpClient(host, port)` |
| `PING` | `System.Net.NetworkInformation.Ping` (native) | `PING host` → `Await New Ping().SendPingAsync(host)` |
| `URL` | `Uri` / `UriBuilder` | `URL parse u` → `New Uri(u)` |
| `CURL` | `HttpClient` | `CURL GET url` → `Await http.GetStringAsync(url)` |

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
```vbnet
Public Async Function BackupAsync(src As String) As Task
    If File.Exists(src) Then                             ' FILE.EXISTS
        File.Copy(src, src & ".bak", overwrite:=True)    ' FILE.COPY
    End If
    Directory.CreateDirectory("/var/backups/today")      ' DIRECTORY.CREATE

    Using ping As New Ping()                             ' PING -> native
        Dim reply = Await ping.SendPingAsync("mirror.example.com")
        If reply.Status = IPStatus.Success Then
            Using http As New HttpClient()               ' CURL -> HttpClient
                Using content As New StreamContent(File.OpenRead(src)) ' READ of src
                    Await http.PutAsync("https://mirror.example.com/upload", content) ' PUT
                End Using
            End Using
        End If
    End Using
End Function
```

### 4.11 Database (`DATABASE.*`)

Requires `DATABASE_PROVIDER`; provider packages (e.g. `Npgsql`) must be declared. VB.NET uses ADO.NET
with parameterized commands, identical to C#. No EF/Dapper unless declared.

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `DATABASE.CONNECT` | provider `Connection` + `OpenAsync` | `DATABASE.CONNECT` → `Await conn.OpenAsync()` |
| `DATABASE.DISCONNECT` | `Close` / `Dispose` the connection | `DATABASE.DISCONNECT` → `Await conn.DisposeAsync()` |
| `DATABASE.QUERY` | parameterized `Command` + reader | `DATABASE.QUERY users WHERE email=e` → parameterized `SELECT` |
| `DATABASE.INSERT` | parameterized `INSERT` command | `DATABASE.INSERT into orders` → `INSERT INTO orders ( … ) VALUES (@…)` |
| `DATABASE.UPDATE` | parameterized `UPDATE` command | `DATABASE.UPDATE customers` → `UPDATE customers SET … WHERE id=@id` |
| `DATABASE.DELETE` | parameterized `DELETE` command | `DATABASE.DELETE user id` → `DELETE … WHERE id=@id` |
| `DATABASE.BEGIN` | `BeginTransaction` | `DATABASE.BEGIN` → `Await conn.BeginTransactionAsync()` |
| `DATABASE.COMMIT` | `Commit` | `DATABASE.COMMIT` → `Await tx.CommitAsync()` |
| `DATABASE.ROLLBACK` | `Rollback` | `DATABASE.ROLLBACK` → `Await tx.RollbackAsync()` |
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
| `DATABASE.STOREDPROCEDURE` | `CommandType.StoredProcedure` | `…STOREDPROCEDURE p(x)` → `cmd.CommandType = CommandType.StoredProcedure` |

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
```vbnet
' DATABASE_PROVIDER : postgresql  ->  Npgsql (declared)
Public Async Function PlaceOrderAsync(db As NpgsqlConnection, customerId As Integer, amount As Decimal) As Task
    Await db.OpenAsync()
    Dim tx = Await db.BeginTransactionAsync()                       ' DATABASE.BEGIN
    Try
        Using cmd As New NpgsqlCommand(
            "INSERT INTO orders (customer_id, amount) VALUES (@c, @a)", db, tx)
            cmd.Parameters.AddWithValue("c", customerId)
            cmd.Parameters.AddWithValue("a", amount)
            Await cmd.ExecuteNonQueryAsync()                       ' DATABASE.INSERT (parameterized)
        End Using
        Using cmd As New NpgsqlCommand(
            "UPDATE customers SET last_order_at = NOW() WHERE id = @id", db, tx)
            cmd.Parameters.AddWithValue("id", customerId)
            Await cmd.ExecuteNonQueryAsync()                       ' DATABASE.UPDATE
        End Using
        Await tx.CommitAsync()                                     ' DATABASE.COMMIT
    Catch
        Await tx.RollbackAsync()                                   ' DATABASE.ROLLBACK
        Throw
    End Try
End Function
```

### 4.12 Security & data operations (`references/security.md`)

Security is engineer-owned: the translator implements the named mechanism and **never invents** auth,
password, token, or session policy. One sharp edge, identical to C#: **bcrypt is not in the BCL** — it
requires a declared package (e.g. `BCrypt.Net-Next`) or ASP.NET Core's `PasswordHasher`; the
translator reports this rather than silently substituting.

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `SANITIZE` | target-specific encoder/guard (the `FOR …` target picks the mechanism) | HTML → `WebUtility.HtmlEncode(s)`; SQL → parameter, never concat; FILENAME → `Path.GetFileName(n)` + allow-list |
| `VALIDATE` | rule guard (form named in prose) | `VALIDATE(e, "EMAIL")` → `MailAddress.TryCreate(e, Nothing)`; `VALIDATE the string strNumber as a telephone number` → `Regex`/rule guard |
| `HASH` | declared package / `PasswordHasher` (not BCL); algorithm named in prose | `HASH pw WITH bcrypt` → `BCrypt.Net.BCrypt.HashPassword(pw)` (declared); `HASH the file bytes with sha256` → `SHA256.HashData(bytes)` |
| `ENCRYPT` | `System.Security.Cryptography.Aes` (named algo) | `ENCRYPT d WITH AES` → `Aes.Create()` |
| `DECRYPT` | `Aes` decryptor (matching algo/key) | `DECRYPT d` → `aes.CreateDecryptor()` |
| `SIGN` | `HMACSHA256` / RSA (named algo) | `SIGN m` → `New HMACSHA256(key).ComputeHash(m)` |
| `VERIFY` | recompute + constant-time compare | `VERIFY m, sig` → `CryptographicOperations.FixedTimeEquals(...)` |
| `TOKEN` | `RandomNumberGenerator` (CSPRNG) | `TOKEN 32` → `RandomNumberGenerator.GetHexString(64)` |
| `SECRET` | retrieved, never logged | `SECRET "API_KEY"` → `Environment.GetEnvironmentVariable("API_KEY")` |
| `PRECONDITIONS` | entry guard clauses | `PRECONDITIONS x>0` → `ArgumentOutOfRangeException.ThrowIfNegativeOrZero(x)` |
| `POSTCONDITIONS` | checks immediately before return | `POSTCONDITIONS result != null` → guard before `Return` |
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
```vbnet
Public Function Register(email As String, password As String) As String
    ArgumentException.ThrowIfNullOrEmpty(email)          ' PRECONDITIONS
    If password.Length < 12 Then
        Throw New ArgumentException("password too short")
    End If

    If Not MailAddress.TryCreate(email, Nothing) Then    ' VALIDATE EMAIL
        Throw New ArgumentException("bad email")
    End If

    ' HASH ... WITH bcrypt -> not in the BCL; requires a declared package (BCrypt.Net-Next).
    ' Reported, not silently swapped for a different algorithm.
    Dim hash = BCrypt.Net.BCrypt.HashPassword(password)

    Dim token = Convert.ToHexString(RandomNumberGenerator.GetBytes(32)) ' TOKEN (CSPRNG)
    Return token
End Function
```

### 4.13 Diagnostics, serialization, environment & localization

Identical BCL to C# (`ILogger`, `System.Text.Json`, `Environment.GetEnvironmentVariable`,
`ResourceManager`, `CultureInfo`, `GZipStream`, `ZipFile`).

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `LOG` | `ILogger` / `Console` / `Trace` | `LOG warn "retry"` → `logger.LogWarning("retry")` |
| `ERRORHANDLER` | `AppDomain.CurrentDomain.UnhandledException` | `ERRORHANDLER h` → `AddHandler AppDomain.CurrentDomain.UnhandledException, h` |
| `SERIALIZE` | `System.Text.Json.JsonSerializer.Serialize` | `SERIALIZE order AS JSON` → `JsonSerializer.Serialize(order)` |
| `DESERIALIZE` | `System.Text.Json.JsonSerializer.Deserialize` | `DESERIALIZE json AS Order` → `JsonSerializer.Deserialize(Of Order)(json)` |
| `ENV` | `Environment.GetEnvironmentVariable` | `ENV "APP_CONFIG"` → `Environment.GetEnvironmentVariable("APP_CONFIG")` |
| `TRANSLATE` | `ResourceManager` (localization, not GUI move) | `TRANSLATE "hello"` → `_resources.GetString("hello")` |
| `LOCALIZE` | `CultureInfo` formatting | `LOCALIZE total FOR "en-GB"` → `total.ToString("C", CultureInfo.GetCultureInfo("en-GB"))` |
| `COMPRESS` | `GZipStream` / `BrotliStream` (compress) | `COMPRESS data gzip` → `New GZipStream(fs, CompressionMode.Compress)` |
| `DECOMPRESS` | `GZipStream` / `BrotliStream` (decompress) | `DECOMPRESS data gzip` → `New GZipStream(fs, CompressionMode.Decompress)` |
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
```vbnet
Public Sub ExportReport(order As Order)
    Dim locale = If(Environment.GetEnvironmentVariable("APP_LOCALE"), "en-GB") ' ENV
    Dim payload = JsonSerializer.SerializeToUtf8Bytes(order)                  ' SERIALIZE

    Using fs = File.Create("report.json.gz")
        Using gz As New GZipStream(fs, CompressionMode.Compress)             ' COMPRESS gzip
            gz.Write(payload)
        End Using
    End Using

    Dim label = order.Total.ToString("C", CultureInfo.GetCultureInfo(locale)) ' LOCALIZE
    _logger.LogInformation("exported")                                        ' LOG
End Sub
```

### 4.14 Web application & services

Realized **only when explicitly present** — never auto-added — and need ASP.NET Core (or the named
mechanism) declared, or they pause at Step 3.3. ASP.NET Core is usable from VB, but its
tooling/templates are C#-centric, so endpoints/middleware/etc. must be explicitly present and
declared, exactly as for C#.

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `ENDPOINT` | minimal API / `<HttpGet>` controller | `ENDPOINT GET "/users/{id}"` → `<HttpGet("/users/{id}")>` |
| `ROUTE` | minimal API / `<HttpGet>` controller | `ROUTE GET "/users/{id}"` → `<HttpGet("/users/{id}")>` |
| `MIDDLEWARE` | `IMiddleware` / `app.Use(...)` | `MIDDLEWARE Auth` → `Class AuthMiddleware : Implements IMiddleware …` |
| `RPC` | gRPC (declared `.proto`) | `RPC call Orders.Get` → generated gRPC client |
| `EMAIL` | `SmtpClient` / declared transport | `EMAIL to user "Welcome"` → `Await smtp.SendMailAsync(...)` |
| `SESSION` | ASP.NET Core session (declared) | `SESSION.set "userId" = id` → `HttpContext.Session.SetInt32("userId", id)` |

**Example**

```text
// ASP.NET Core declared
ENDPOINT GET "/users/{id}" -> Show
MIDDLEWARE Auth on ENDPOINT Show
FUNCTION Show(id) START RETURN repo.Find(id) END
```
```vbnet
<ApiController>
Public NotInheritable Class UsersController
    Inherits ControllerBase

    Private ReadOnly _repo As IUserRepository

    Public Sub New(repo As IUserRepository)
        _repo = repo
    End Sub

    <HttpGet("/users/{id}")>                  ' ENDPOINT / ROUTE
    Public Function Show(id As String) As ActionResult(Of User)
        Return _repo.Find(id)
    End Function
End Class

Public NotInheritable Class AuthMiddleware    ' MIDDLEWARE
    Implements IMiddleware

    Public Async Function InvokeAsync(ctx As HttpContext, [next] As RequestDelegate) As Task Implements IMiddleware.InvokeAsync
        ' authenticate, then hand off:
        Await [next](ctx)
    End Function
End Class
```

### 4.15 Metadata & comments

| Anchor | VB.NET mapping | Usage — UAB → VB.NET |
|---|---|---|
| `//` / `/* */` | line comment `//` → `'` (or `REM`); **`/* */` not supported** — VB has no block comment; falls back to consecutive `'` lines (XML doc is `'''`) | `// running total` → `' running total`; `/* … */` → `' …` per line |
| `LISTOFVARIABLES` | local variable declarations (`Dim`) | `LISTOFVARIABLES { total: INT }` → `Dim total As Integer = 0` |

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
```vbnet
Public Sub Summarize(items As IEnumerable(Of Item))
    ' LISTOFVARIABLES -> local declarations
    Dim total As Integer = 0
    Dim name As String = ""

    ' total accumulates the running sum   (comment preserved; // becomes ', /* */ has no VB form)
    For Each item In items
        total += item.Value
    Next

    Console.WriteLine(total) ' PRINT
End Sub
```

---

## 5. Capstone example — anchors + natural language → VB.NET

```text
/*
 ============================================================
 TARGET_LANGUAGE         : VB.NET
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : .NET 8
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

```vbnet
Imports System.Globalization

Namespace Pricing

    ' RECORD LineItem -> VB has no record; class with explicit value equality (IEquatable(Of T)) is the fallback.
    Public NotInheritable Class LineItem
        Implements IEquatable(Of LineItem)

        Public ReadOnly Property Name As String
        Public ReadOnly Property Quantity As Integer
        Public ReadOnly Property UnitPrice As Decimal   ' CURRENCY -> Decimal, never Double

        Public Sub New(name As String, quantity As Integer, unitPrice As Decimal)
            Me.Name = name
            Me.Quantity = quantity
            Me.UnitPrice = unitPrice
        End Sub

        Public Overloads Function Equals(other As LineItem) As Boolean Implements IEquatable(Of LineItem).Equals
            Return other IsNot Nothing AndAlso Name = other.Name _
                AndAlso Quantity = other.Quantity AndAlso UnitPrice = other.UnitPrice
        End Function

        Public Overrides Function Equals(obj As Object) As Boolean
            Return Equals(TryCast(obj, LineItem))
        End Function

        Public Overrides Function GetHashCode() As Integer
            Return HashCode.Combine(Name, Quantity, UnitPrice)
        End Function
    End Class

    Public NotInheritable Class PricingCalculator
        Public Shared Function FormatTotal(items As IEnumerable(Of LineItem)) As String
            Dim total As Decimal = items.Sum(Function(i) i.Quantity * i.UnitPrice)
            Return total.ToString("C", CultureInfo.GetCultureInfo("en-GB"))
        End Function
    End Class

End Namespace
```

---

## 6. What makes VB.NET pause (Step 3.3)

- **Target framework/version unclear** when it changes available APIs (.NET Framework vs modern .NET
  — e.g. modern date types, `System.Text.Json` vs declared `Newtonsoft.Json`).
- **GUI anchors with no `TARGET_UI_FRAMEWORK`** (one of WinForms/WPF/Avalonia), or a **framework that
  doesn't match `TARGET_PLATFORM`** (WinForms/WPF on Linux/macOS; Avalonia is the Linux choice).
- **A MAUI target with `TARGET_LANGUAGE: VB.NET`** — .NET MAUI does not support VB, so the request
  must be redirected (choose C#, or a VB-supported framework).
- **A blueprint that needs a VB-unavailable construct** — `record`, block comments, unsafe/pointers,
  `stackalloc`, a switch-*expression*, or nullable-reference-type annotations — where the reported
  fallback (class-with-equality, `'` lines, safe handles, heap array, `Select Case`, un-annotated
  reference) is not acceptable.
- **Database intent with no `DATABASE_PROVIDER`**, or a provider that needs a package (`Npgsql`,
  `Microsoft.Data.Sqlite`…) with no `DATABASE_DRIVER`. No EF/Dapper unless declared.
- **Security mechanism unspecified or unavailable** — e.g. `bcrypt` (needs a declared package),
  encryption with no algorithm/key policy, token signing.
- **A capability needs a NuGet package** that isn't declared and has no BCL equivalent.
- **Win32 / native interop** requested on a non-Windows target.

---