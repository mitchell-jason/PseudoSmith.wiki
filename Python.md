# Python — Engineer's Wiki

> Derived from `references/platforms/python.md`, `references/anchors.md`,
> `references/core-language.md`, `references/security.md`, and `references/header-schema.md`.
> This page is for humans writing blueprints; it is **not** loaded at translation time. If it
> conflicts with those references, the references win.

---

## 1. Overview — what targeting Python means

Python is a high-level UAB target. Most anchors map cleanly to idiomatic Python; the low-level ones —
raw pointers, `ref`/`out` params, `new`/`delete`, stack allocation, fixed-width integers — have **no
direct equivalent** and fall back to the nearest Python (see §4).

The translator emits idiomatic, type-hinted modern Python and **does not** scaffold `pyproject.toml`,
a virtualenv, a web framework, or a project skeleton unless the blueprint asks
(`references/core-language.md` → Scope Fidelity). Naming follows Python idiom: `snake_case` for
functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants.

Two things shape most decisions:

- **Language version.** Python's syntax surface changed across 3.8 → 3.10 → 3.12. The translator
  defaults to **Python 3.11**; several anchors map to version-gated constructs (`match` needs 3.10+,
  `X | Y` unions 3.10+, PEP 695 generics 3.12+). If enterprise compatibility is implied, it falls
  back to **3.8-compatible** syntax and reports it (see §3).
- **GUI framework.** GUI anchors **default to Tkinter** (stdlib, no declared dependency) when
  `TARGET_UI_FRAMEWORK` (or an explicit framework in `USES`) is absent; any other toolkit must be
  declared, and a non-default framework is never chosen silently (see §4.9).

---

## 2. Header fields that matter for Python

| Field | Why it matters on Python |
|---|---|
| `TARGET_LANGUAGE: Python` | Required. |
| `TARGET_PLATFORM` | Required. `embedded_rtos` (or a MicroPython blueprint) swaps stdlib for MicroPython equivalents (see §3). |
| `TARGET_LANGUAGE_VERSION` | Defaults to **Python 3.11**. Set an older target (e.g. `3.8`) for enterprise compatibility; older targets lose `match`, `X \| Y` unions, and PEP 695 generics. |
| `DATABASE_PROVIDER` | Required for database code beyond SQLite. Picks the DB-API driver + dialect. `sqlite3` is stdlib; everything else needs a declared driver. |
| `DATABASE_DRIVER` | Required when the provider needs a package (`psycopg`, `PyMySQL`, `pyodbc`…). No ORM (SQLAlchemy/Django ORM) unless declared. |
| `TARGET_UI_FRAMEWORK` | Selects the GUI toolkit: `Tkinter` (stdlib, desktop) / `PyQt` / `PySide` / `Qt` / `Kivy` / `Textual` / `custom:<name>`. **Defaults to Tkinter** when absent; any other toolkit must be declared. |
| `NAMING_CONVENTIONS` | Python idiom is `snake_case` functions/variables, `PascalCase` classes, `UPPER_CASE` constants; honored if set. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

The translator targets **Python 3.11** by default. When you pin an older version, these anchors fall
back and the substitution is reported. If enterprise compatibility is implied, the translator targets
**3.8-compatible** syntax without being asked and reports the fallback.

| Construct | Python 3.11 (default) | Older target → fallback |
|---|---|---|
| `MATCH` / `PATTERN` | `match`/`case` (3.10+) | lowered to `if`/`elif`/`else` chain |
| union types (`X \| Y`) | `X \| Y` (3.10+) | `typing.Union[X, Y]` / `typing.Optional[X]` |
| PEP 695 generics (`class Box[T]:`) | `class Box[T]:` (3.12+) | `typing.Generic[T]` + `TypeVar` |
| `tomllib` | `tomllib` (3.11+) | declared `tomli` only if requested |
| `zoneinfo` | `zoneinfo` (3.9+) | no `pytz` unless declared |
| exception groups / `except*` | `except*` (3.11+) | single `except` handling |
| Python 2 generation | not supported | reported as end-of-life; refused |

**MicroPython / `embedded_rtos`.** When `TARGET_PLATFORM = embedded_rtos` or the blueprint indicates
MicroPython, CPython stdlib is swapped for MicroPython equivalents and the substitution is reported:
`decimal.Decimal` → fixed-point integer arithmetic; `datetime` → `utime`; `threading` → cooperative
scheduling / limited `uasyncio`; `os.path` → `uos`; `re` → limited `ure` or explicit loops; `json` →
`ujson`; arbitrary filesystem → board-specific APIs. Heap-heavy structures are avoided unless
explicitly requested.

---

## 4. Anchor reference — mapping & usage

**Every** anchor in `references/anchors.md`, grouped by category. Each category has a per-anchor
**mapping table** (anchor → Python, with an inline `UAB → Python` snippet) followed by a full
**Example** showing the anchors working together. Where Python has *no direct equivalent*, the example
shows the reasonable interpretation the translator would emit — never a blank. Capitalized anchors set
the structure; the natural language inside them supplies the intent, and routine helpers are inferred
without pausing (`references/core-language.md` → Inference Rule). Python has **no braces**: blocks are
**indentation**, and `…` marks elided body. Python has **no I-prefix convention** for interfaces.

### 4.1 Organization & dependencies

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `MODULE` | a `.py` module / file | `MODULE "Billing"` → `# billing.py` |
| `NAMESPACE` | module / package (no `namespace` keyword) | `NAMESPACE App.Billing` → `app/billing/__init__.py` package |
| `USES` | `import …` / `from … import …` | `USES App.Mail` → `from app.mail import Mailer` |
| `DEPENDS_ON` | constructor parameter (DI-friendly) | `DEPENDS_ON Mailer mailer` → `def __init__(self, mailer): …` |
| `START` | indentation (no brace/keyword) | `FUNCTION f START …` → `def f():` + indented body |
| `END` | dedent / end of indented block (no token) | `… END` → return to outer indentation |

**Example** — Python has no `namespace` keyword; packages/modules provide namespacing.

```text
MODULE "Billing"
    NAMESPACE App.Billing
    USES PRIVATE App.Mail
    CLASS InvoiceService
        DEPENDS_ON Mailer mailer
        PROCEDURE Send(invoice) START CALL mailer.Deliver(invoice) END
END MODULE
```
```python
# app/billing/invoice_service.py
# NAMESPACE -> Python has no `namespace` keyword; the package path (app/billing) namespaces it.

from app.mail import Mailer          # USES -> import


class InvoiceService:
    # DEPENDS_ON -> constructor parameter; captured for DI. No `new`, no braces — indentation only.
    def __init__(self, mailer: Mailer) -> None:
        self._mailer = mailer

    def send(self, invoice: "Invoice") -> None:
        self._mailer.deliver(invoice)     # START/END -> indentation, not tokens
```

### 4.2 Types & members

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `CLASS` | `class C:` | `CLASS Circle` → `class Circle: …` |
| `STRUCT` | `@dataclass` (no value-type struct) | `STRUCT Point` → `@dataclass class Point: …` |
| `INTERFACE` | `abc.ABC` + `@abstractmethod`, or `typing.Protocol` (no `interface` keyword, no I-prefix) | `INTERFACE Shape` → `class Shape(ABC): …` |
| `ENUM` | `enum.Enum` | `ENUM Suit { HEARTS }` → `class Suit(Enum): HEARTS = auto()` |
| `DELEGATE` | first-class function / `Callable[...]` | `DELEGATE Handler` → `handler: Callable[[T], None]` |
| `RECORD` | `@dataclass(frozen=True)` (value equality — a good fit) | `RECORD Point {x,y}` → `@dataclass(frozen=True) class Point: …` |
| `GENERIC` | `Generic[T]` / `TypeVar`, or PEP 695 `class Box[T]:` (3.12+) | `GENERIC Box<T>` → `class Box(Generic[T]): …` |
| `PROCEDURE` | `def` returning `None` | `PROCEDURE Save()` → `def save(self) -> None: …` |
| `FUNCTION` | `def` returning a value | `FUNCTION Area() -> DOUBLE` → `def area(self) -> float: …` |
| `PROPERTY` | `@property` | `PROPERTY Radius: DOUBLE` → `@property def radius(self) -> float: …` |
| `CONSTRUCTOR` | `__init__` | `CONSTRUCTOR(name)` → `def __init__(self, name): …` |
| `DESTRUCTOR` | `__del__` (prefer context manager) | `DESTRUCTOR` → `def __del__(self): …` (prefer `__enter__`/`__exit__`) |
| `EXTENDS` | subclass base | `CLASS Dog EXTENDS Animal` → `class Dog(Animal): …` |
| `IMPLEMENTS` | ABC / Protocol base | `CLASS Circle IMPLEMENTS Shape` → `class Circle(Shape): …` |
| `PUBLIC` | default (no enforced modifier) | `PUBLIC PROPERTY r` → `self.r` (public by default) |
| `PRIVATE` | name-mangled `__x` / `_x` convention (not enforced) | `PRIVATE FIELD r` → `self.__r` |
| `PROTECTED` | `_x` convention (not enforced) | `PROTECTED FUNCTION F()` → `def _f(self): …` |
| `INTERNAL` | module-level / `_`-prefix convention (not enforced) | `INTERNAL PROPERTY r` → `self._r` |

**Example** — Python has **no native `interface`, no value-type `struct`, and no enforced access
modifiers**. `RECORD` is a good fit for `@dataclass(frozen=True)`.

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
```python
import math
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Generic, TypeVar

T = TypeVar("T")


class Shape(ABC):                          # INTERFACE -> abc.ABC (no `interface` keyword, no I-prefix)
    @abstractmethod
    def area(self) -> float: ...


@dataclass                                 # STRUCT -> dataclass (no value-type struct in Python)
class Point:
    x: float
    y: float


@dataclass(frozen=True)                    # RECORD -> frozen dataclass; value equality built in
class Money:
    amount: int
    currency: str


class Box(Generic[T]):                      # GENERIC -> Generic[T]/TypeVar (PEP 695 `class Box[T]:` on 3.12+)
    def __init__(self, value: T) -> None:
        self.value = value


class Circle(Shape):                        # IMPLEMENTS -> ABC base
    # INTERNAL -> Python has no enforced access level; `_`-prefix is a convention only.
    def __init__(self, radius: float) -> None:
        self._radius = radius

    def area(self) -> float:
        return math.pi * self._radius ** 2
```

### 4.3 Modifiers, constants & metadata

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `CONSTANT` | `UPPER_CASE` convention / `typing.Final` (not enforced) | `CONSTANT Table = "items"` → `TABLE: Final = "items"` |
| `READONLY` | `@property` getter / frozen dataclass / `Final` | `READONLY PROPERTY Id` → `@property def id(self): …` |
| `STATIC` | `@staticmethod` / `@classmethod` | `STATIC FUNCTION Make()` → `@staticmethod def make(): …` |
| `ABSTRACT` | `abc.abstractmethod` (+ `abc.ABC`) | `ABSTRACT FUNCTION Run()` → `@abstractmethod def run(self): ...` |
| `ATTRIBUTE` | native decorator `@decorator` (first-class Python concept) | `ATTRIBUTE Deprecated on f` → `@deprecated def f(): …` |
| `ANNOTATION` | native decorator `@decorator` (equivalent metadata anchor) | `ANNOTATION Route("/x") on f` → `@route("/x") def f(): …` |
| `DECORATOR` | native decorator `@decorator` (decorators are a first-class Python concept) | `DECORATOR Cached on f` → `@cached def f(): …` |

**Example** — Python **decorators are native and first-class**; `ATTRIBUTE`/`ANNOTATION`/`DECORATOR`
all map straight to `@decorator`.

```text
ABSTRACT CLASS Repository
    CONSTANT TABLE = "items"
    READONLY PROPERTY Connection
    STATIC FUNCTION Make(conn) -> Repository
    ABSTRACT FUNCTION All() -> LIST
    ATTRIBUTE Deprecated on FUNCTION LegacyAll
```
```python
from abc import ABC, abstractmethod
from typing import Final
from warnings import deprecated          # 3.13+; a plain `# deprecated` decorator otherwise


class Repository(ABC):
    TABLE: Final = "items"               # CONSTANT -> UPPER_CASE + Final (convention, not enforced)

    def __init__(self, connection: "Connection") -> None:
        self._connection = connection

    @property                            # READONLY -> getter-only property
    def connection(self) -> "Connection":
        return self._connection

    @staticmethod                        # STATIC -> @staticmethod
    def make(conn: "Connection") -> "Repository": ...

    @abstractmethod                      # ABSTRACT -> abc.abstractmethod
    def all(self) -> list: ...

    @deprecated("use all()")             # ATTRIBUTE -> native decorator
    def legacy_all(self) -> list: ...
```

### 4.4 Data types

Python has **no fixed-width integer types** (`int` is arbitrary precision), **no unsigned type**, and
**no `char` type**. `float` **is** a C double, so `FLOAT` and `DOUBLE` both map to `float`. Monetary
values always use `decimal.Decimal`, never `float`.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `INT` | `int` (arbitrary precision — no fixed width) | `count: INT` → `count: int` |
| `SHORT` | `int` (no distinct sizes) | `s: SHORT` → `s: int  # no short type` |
| `LONG` | `int` (no distinct sizes) | `l: LONG` → `l: int  # no long type` |
| `UNSIGNED` | `int` (no unsigned type) | `u: UNSIGNED` → `u: int  # >= 0 by contract` |
| `BYTE` | `int` / `bytes`·`bytearray` for buffers | `b: BYTE` → `b: int  # 0..255` |
| `FLOAT` | `float` | `f: FLOAT` → `f: float` |
| `DOUBLE` | `float` (Python `float` IS a C double) | `d: DOUBLE` → `d: float` |
| `DECIMAL` | `decimal.Decimal` (exact) | `amt: DECIMAL` → `amt: Decimal` |
| `CURRENCY` | `decimal.Decimal` (never `float`) | `price: CURRENCY` → `price: Decimal` |
| `STRING` | `str` | `name: STRING` → `name: str` |
| `CHAR` | `str` (no char type — a length-1 `str`) | `c: CHAR` → `c: str  # single char` |
| `BOOLEAN` | `bool` | `ok: BOOLEAN` → `ok: bool` |
| `DATE` | `datetime.date` | `d: DATE` → `d: date` |
| `DATETIME` | `datetime.datetime` | `ts: DATETIME` → `ts: datetime` |
| `TIME` | `datetime.time` | `t: TIME` → `t: time` |
| `GUID` | `uuid.UUID` | `id: GUID` → `id: UUID` |
| `UUID` | `uuid.UUID` | `id: UUID` → `id: UUID` |
| `POINTER` | **not supported** (no pointers; `ctypes` for C interop only) — reported | `p: POINTER` → `# POINTER not supported (reported)` |
| `REFERENCE` | no ref/out params; rebinding not visible to caller → return values / mutable container | `REFERENCE counter` → return the new value or use a `list` box |
| `REF` | no ref/out params (same as `REFERENCE`) → return values / mutable container | `REF counter` → `def bump(counter: list[int]): counter[0] += 1` |
| `ARRAY` | `list` (or `array.array`/`numpy` for typed) | `xs: ARRAY` → `xs: list[int]` |
| `LIST` | `list` | `xs: LIST` → `xs: list` |
| `COLLECTION` | `set` (unordered) | `s: COLLECTION` → `s: set[int]` |
| `DICTIONARY` | `dict` | `m: DICTIONARY` → `m: dict[str, int]` |
| `TUPLE` | `tuple` (native) | `-> TUPLE(a, b)` → `-> tuple[int, str]` |
| `NULLABLE` | `Optional[T]` / `T \| None` (3.10+ union) | `last: NULLABLE STRING` → `last: str \| None` |
| `TRUE` | `True` | `ok = TRUE` → `ok = True` |
| `FALSE` | `False` | `ok = FALSE` → `ok = False` |
| `NULL` | `None` | `x = NULL` → `x = None` |
| `NIL` | `None` | `x = NIL` → `x = None` |

**Example** — `POINTER` is not supported (reported); `BYTE`/`UNSIGNED`/`CHAR` collapse to `int`/`str`
with a contract; `DECIMAL`/`UUID`/`TUPLE`/`NULLABLE` map cleanly.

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
```python
from dataclasses import dataclass
from datetime import datetime
from decimal import Decimal
from uuid import UUID


@dataclass(frozen=True)
class Reading:
    sensor_id: UUID                       # UUID -> uuid.UUID
    raw: int                              # BYTE -> int, constrained 0..255 by contract (no byte type)
    temperature: Decimal                  # DECIMAL -> decimal.Decimal (exact)
    price: Decimal                        # CURRENCY -> Decimal, never float
    captured_at: datetime                 # DATETIME -> datetime.datetime
    note: str | None = None               # NULLABLE -> `str | None` (3.10+); Optional[str] on 3.8/3.9


# TUPLE -> native tuple; unpacked by the caller.
def split(full: str) -> tuple[str, str | None]:
    parts = full.strip().split(" ", 1)
    return parts[0], (parts[1] if len(parts) > 1 else None)


# usage: first, last = split(name)
```

### 4.5 Operators

Python **has** a native power operator `**` (unlike C#), uses `is` for identity (`===`), and `and`/
`or`/`not` keywords for boolean logic.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `=` | `=` | `x = 1` → `x = 1` |
| `ASSIGN` | `=` | `ASSIGN x 1` → `x = 1` |
| `==` | `==` (value equality) | `IF a == b` → `if a == b:` |
| `===` | `is` (identity) | `IF a === b` → `if a is b:` |
| `!=` | `!=` | `IF a != b` → `if a != b:` |
| `AND` | `and` | `a AND b` → `a and b` |
| `OR` | `or` | `a OR b` → `a or b` |
| `NOT` | `not` | `NOT a` → `not a` |
| `XOR` | `^` (bitwise) / `!=` on bools | `a XOR b` → `a ^ b` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `mask >> 2` |
| `MOD` | `%` | `n MOD 2` → `n % 2` |
| `EXP` | `**` (native power operator) | `x EXP 2` → `x ** 2` |
| `CAST` | constructor call (`int(s)`/`float(s)`/`str(x)`) with `try/except ValueError` for fallible parses | `CAST(s AS INT)` → `int(s)` (guarded) |

Note: Python **has** `**` (`EXP`), and `===` maps to `is` (identity; value equality stays `==`).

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
```python
def luhn_ok(digits: str) -> bool:
    total = 0
    for i, ch in enumerate(reversed(digits)):   # reversed + index
        if not ch.isdigit():                    # CAST guard — fallible conversion not swallowed
            return False
        n = int(ch)                             # CAST AS INT
        if i % 2 == 1:                          # MOD
            n *= 2
        if n > 9:
            n -= 9
        total += n
    return total % 10 == 0 and len(digits) >= 13  # MOD, AND
```

### 4.6 Flow control

Blocks are **indentation**, not tokens, so `ENDIF`/`ENDFOR`/`ENDCASE` are dedents. Python has **no
`do`/`while` or `repeat`/`until`** — those lower to `while True: … if cond: break`. `MATCH` needs 3.10+.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if a:` |
| `ELSEIF` | `elif` | `ELSEIF b THEN …` → `elif b:` |
| `ELSE` | `else` | `ELSE …` → `else:` |
| `ENDIF` | dedent (no token) | `… ENDIF` → return to outer indentation |
| `SWITCH` | `match` (3.10+) else `if`/`elif`/`else` | `SWITCH x` → `match x:` |
| `CASE` | `case` label (3.10+) | `CASE 1: …` → `case 1: …` |
| `DEFAULT` | `case _:` (3.10+) | `DEFAULT: …` → `case _: …` |
| `ENDCASE` | dedent (no token) | `… ENDCASE` → return to outer indentation |
| `MATCH` | `match` statement (3.10+ structural pattern matching) | `MATCH s 200 -> "OK"` → `match s: case 200: …` |
| `PATTERN` | `case` pattern (3.10+) | `PATTERN < 0 -> "neg"` → `case n if n < 0: …` |
| `FOR` | `for x in xs:` | `FOR each x IN xs` → `for x in xs:` |
| `ENDFOR` | dedent (no token) | `… ENDFOR` → return to outer indentation |
| `WHILE` | `while` | `WHILE more` → `while more:` |
| `DO` | **no do-while** → `while True: … if not cond: break` (fallback) | `DO … WHILE cond` → `while True: … if not cond: break` |
| `REPEAT` | **no repeat/until** → `while True:` body open (fallback) | `REPEAT … UNTIL done` → `while True: … if done: break` |
| `UNTIL` | **no repeat/until** → `if cond: break` at loop tail (fallback) | `… UNTIL done` → `if done: break` |
| `BREAK` | `break` | `BREAK` → `break` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue` |
| `RETURN` | `return` | `RETURN total` → `return total` |
| `EXIT` | `sys.exit()` / `raise SystemExit` | `EXIT 1` → `sys.exit(1)` |
| `CALL` | function call | `CALL Handle(item)` → `handle(item)` |
| `YIELD` | `yield` (native generators — a strength) | `YIELD line` → `yield line` |
| `USING` | `with` statement (context manager) | `USING f = OPEN(...)` → `with open(...) as f:` |
| `TRY` | `try` | `TRY …` → `try:` |
| `CATCH` | `except` | `CATCH e …` → `except Exception as e:` |
| `FINALLY` | `finally` | `FINALLY …` → `finally:` |
| `THROW` | `raise` | `THROW err` → `raise err` |

**Example** — `MATCH` is native pattern matching (3.10+); `REPEAT`/`UNTIL` has no native form and
lowers to `while True: … break`.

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
```python
def classify(n: int) -> str:
    match n:                              # MATCH -> match/case (3.10+); if/elif/else on older targets
        case _ if n < 0:
            return "negative"
        case 0:
            return "zero"
        case _:                           # DEFAULT -> case _
            return "positive"


def drain(queue: list) -> None:
    while True:                           # REPEAT/UNTIL -> Python has no repeat/until; while True + break
        item = queue.pop() if queue else None
        if item is None:
            break                         # BREAK
        try:
            handle(item)                  # CALL
        except Exception:
            continue                      # CONTINUE
        finally:
            metrics_tick()                # FINALLY
        if not queue:                     # UNTIL queue is empty
            break
```

### 4.7 Memory & concurrency

Python is garbage-collected, so most low-level memory anchors have no direct equivalent (**no `new`
keyword, no manual `delete`/`free`, no stack allocation — all objects live on the heap**). It **does**
have real threads (subject to the GIL), `asyncio`, and native coroutines/generators.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `NEW` | **no `new` keyword** — just call the class | `NEW Circle(2)` → `Circle(2)` |
| `DELETE` | `del` / GC | `DELETE obj` → `del obj` |
| `FREE` | GC / `del` / context manager | `FREE handle` → `del handle` (or `with` scope) |
| `ALLOCATE` | `bytearray(n)` / preallocated list (no manual alloc) | `ALLOCATE buf 1024` → `buf = bytearray(1024)` |
| `REALLOC` | n/a → resize list / new `bytearray` | `REALLOC buf 2048` → `buf = bytearray(2048)` (note) |
| `SIZEOF` | `sys.getsizeof` | `SIZEOF x` → `sys.getsizeof(x)` |
| `STACK` | **no stack allocation — all heap** (note) | `STACK alloc n` → `# Python has no stack alloc; all objects are heap (reported)` |
| `HEAP` | default (all objects heap-allocated) | `HEAP alloc n` → `buf = bytearray(n)` |
| `GARBAGECOLLECTION` | `gc.collect()` | `GARBAGECOLLECTION` → `gc.collect()` |
| `THREAD` | `threading.Thread` (GIL: CPU-bound needs `multiprocessing`) | `THREAD w` → `threading.Thread(target=w).start()` |
| `THREADPOOL` | `concurrent.futures.ThreadPoolExecutor` | `THREADPOOL w` → `ThreadPoolExecutor()` |
| `MUTEX` | `threading.Lock` | `MUTEX m` → `m = threading.Lock()` |
| `SEMAPHORE` | `threading.Semaphore` | `SEMAPHORE s 4` → `threading.Semaphore(4)` |
| `LOCK` | `with lock:` (scoped) | `LOCK gate` → `with gate:` |
| `UNLOCK` | end of `with` block | `UNLOCK gate` → end of `with gate:` |
| `BARRIER` | `threading.Barrier` | `BARRIER b 3` → `threading.Barrier(3)` |
| `JOIN` | `thread.join()` | `JOIN t` → `t.join()` |
| `WAIT` | `threading.Condition.wait` | `WAIT gate` → `cond.wait()` |
| `NOTIFY` | `threading.Condition.notify` | `NOTIFY gate` → `cond.notify()` |
| `SLEEP` | `time.sleep` / `asyncio.sleep` | `SLEEP 200 ms` → `time.sleep(0.2)` |
| `ASYNC` | `async def` | `ASYNC FUNCTION Fetch()` → `async def fetch(): …` |
| `AWAIT` | `await` | `AWAIT Fetch()` → `await fetch()` |
| `COROUTINE` | `async def` coroutine or generator (native) | `COROUTINE r` → generator `def r(): … yield …` |
| `TIMER` | `threading.Timer` / asyncio | `TIMER 1s` → `threading.Timer(1.0, cb)` |
| `STOP_TIMER` | `timer.cancel()` | `STOP_TIMER t` → `t.cancel()` |
| `CRON` | external scheduler / `APScheduler` (declared, not auto-added) | `CRON "0 * * * *"` → declared scheduler |

**Example** — `NEW` has no keyword (just call the class); `COROUTINE`/`YIELD` are native generators;
`LOCK` is a scoped `with`; `AWAIT` is native.

```text
PROCEDURE ProcessBatch(paths)
START
    LOCK gate
    FOR each path IN paths
        worker = COROUTINE that reads path and YIELDs each line
        FOR each line IN worker
            CALL Handle(line)
        AWAIT Sleep 50 ms
    UNLOCK gate
END
```
```python
import asyncio
import threading

_gate = threading.Lock()


async def process_batch(paths: list[str]) -> None:
    for path in paths:
        # COROUTINE -> native generator; the suspendable producer yields one line at a time.
        def worker():
            with open(path, encoding="utf-8") as f:
                for line in f:
                    yield line.rstrip("\n")   # YIELD -> native

        with _gate:                           # LOCK/UNLOCK -> scoped `with` (no `new`, no manual free)
            for line in worker():
                handle(line)                  # CALL

        await asyncio.sleep(0.05)             # AWAIT -> native
```

### 4.8 Collections, math, caching

Comprehensions and `itertools` are Python's idiom — there is **no LINQ**, and the collection anchors
map to comprehensions and stdlib helpers.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `MAP` (transform) | `[f(x) for x in xs]` / `map()` | `MAP xs to x*2` → `[x * 2 for x in xs]` |
| `FILTER` | `[x for x in xs if …]` / `filter()` | `FILTER xs where x>0` → `[x for x in xs if x > 0]` |
| `SORT` | `sorted(xs, key=…, reverse=…)` | `SORT xs descending` → `sorted(xs, reverse=True)` |
| `FIND` | `next((x for x in xs if …), None)` | `FIND first x where x>0` → `next((x for x in xs if x > 0), None)` |
| `GROUP` | `itertools.groupby` (sorted) / `collections.defaultdict` | `GROUP users by role` → `defaultdict(list)` fold |
| `UNIQUE` | `set(xs)` / `dict.fromkeys` (order-preserving) | `UNIQUE xs` → `list(dict.fromkeys(xs))` |
| `LINQ` | **no LINQ** — comprehensions & `itertools` are the idiom | `LINQ select…where…` → `[… for … if …]` |
| `MATH` | `math` module / operators | `MATH max of xs` → `max(xs)` |
| `RANDOM` | `random` (non-crypto) / `secrets` (CSPRNG) | `RANDOM secure 16 bytes` → `secrets.token_hex(16)` |
| `CACHE` | `functools.lru_cache` / dict | `CACHE get key` → `@lru_cache` / `cache[key]` |

**Example** — `LINQ` has no Python form; it is lowered to a comprehension/`sorted` pipeline with a
`defaultdict` group.

```text
FUNCTION TopSpenders(orders) -> LIST
START
    totals  = GROUP orders by CustomerId summing Amount
    big     = FILTER totals where Total > 10000
    ranked  = SORT big by Total descending
    RETURN MAP ranked to CustomerId
END
```
```python
from collections import defaultdict
from decimal import Decimal


def top_spenders(orders: list["Order"]) -> list[str]:
    totals: dict[str, Decimal] = defaultdict(Decimal)
    for o in orders:                                            # GROUP ... summing amount
        totals[o.customer_id] += o.amount

    big = {cid: t for cid, t in totals.items() if t > 10_000}  # FILTER
    ranked = sorted(big, key=big.get, reverse=True)            # SORT desc + MAP -> customer id
    return ranked                                              # (LINQ has no Python form; comprehensions are the idiom)
```

### 4.9 GUI → native framework (defaults to Tkinter)

Python's **default** GUI framework is **Tkinter** — it ships with the standard library, so it needs no
declared dependency. When `TARGET_UI_FRAMEWORK` (or an explicit framework in `USES`) is absent, GUI
anchors resolve to Tkinter. To target any other toolkit, declare it explicitly; a *non-default*
framework is never chosen silently. Control anchors map to the **selected framework's control types**;
styling anchors map to that framework's properties; event anchors map to that framework's
callbacks/bindings.

Python's GUI options:

| Framework | Notes |
|---|---|
| **Tkinter** | **Standard library** (`tkinter` / `ttk`), desktop, cross-platform. **The default** — used when none is declared. |
| **PyQt / PySide (Qt)** | Full-featured Qt bindings; declared package. |
| **Kivy** | Touch-first / multi-platform; declared package. |
| **Textual** | Terminal (TUI) apps; declared package. |
| **custom:<name>** | Any explicitly declared toolkit. |

The detailed per-control / per-style / per-event anchor mappings live on the **framework page** — see
[Tkinter](../frameworks/tkinter.md) for the stdlib toolkit's `WINDOW`/`PANEL`/`BUTTON`/`LABEL`/`INPUT`/
`DROPDOWN` → widget mappings and per-anchor worked code. This page gives a representative overview and
defers the full tables to that page.

**Example** — a Tkinter window (the stdlib framework) for the same "Contact" blueprint. The **anchors**
fix the window/panel/control skeleton; the **natural language** inside them supplies the specifics (the
field width, the dropdown's contents, the button caption).

```text
WINDOW "Contact"
    PANEL laid out as a vertical stack
        LABEL "Name"
        INPUT name WIDTH: 240
        DROPDOWN country listing the supported shipping countries
        BUTTON "Save" WHEN_CLICKED Save CALL Submit(name, country)
END
```
```python
# TARGET_UI_FRAMEWORK : Tkinter   (the default; stdlib — PyQt/PySide, Kivy, or Textual must be declared to override)
import tkinter as tk
from tkinter import ttk


class ContactWindow(tk.Tk):                  # WINDOW "Contact"
    def __init__(self) -> None:
        super().__init__()
        self.title("Contact")

        panel = ttk.Frame(self)              # PANEL, "vertical stack"
        panel.pack(fill="both", expand=True)

        ttk.Label(panel, text="Name").pack(anchor="w")          # LABEL "Name"
        self.name = ttk.Entry(panel, width=30)                  # INPUT + WIDTH (~240px)
        self.name.pack(fill="x")

        self.country = ttk.Combobox(panel, values=self._countries())  # DROPDOWN
        self.country.pack(fill="x")

        ttk.Button(panel, text="Save", command=self.submit).pack()    # BUTTON + WHEN_CLICKED -> command

    def _countries(self) -> list[str]:
        return ["United Kingdom", "Ireland", "France"]   # "supported shipping countries"

    def submit(self) -> None:
        submit_contact(self.name.get(), self.country.get())
```

### 4.10 Files, directories & network

Files and directories are stdlib (`open`/`pathlib`/`os`/`shutil`). `PING` has no stdlib ICMP API
(raw sockets need root), so it falls back to `subprocess` to the system `ping` — reported, like PHP.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `FILE` | `open()` / `pathlib.Path` | `FILE "a.txt"` → `Path("a.txt")` |
| `OPEN` | `open(path, "r")` (prefer `with`) | `OPEN "a.txt" FOR READ` → `with open("a.txt") as f:` |
| `CLOSE` | `f.close()` / end of `with` | `CLOSE f` → `f.close()` (or `with` scope) |
| `READ` | `f.read()` / `f.readline()` | `READ all of f` → `f.read()` |
| `WRITE` | `f.write()` | `WRITE line to f` → `f.write(line)` |
| `EOF` | empty read / iteration ends (no EOF flag) | `WHILE NOT EOF f` → `for line in f:` |
| `PRINT` | `print()` | `PRINT msg` → `print(msg)` |
| `FILE.EXISTS` | `os.path.exists` / `Path.exists()` | `FILE.EXISTS "a.txt"` → `Path("a.txt").exists()` |
| `FILE.COPY` | `shutil.copy` | `FILE.COPY a TO b` → `shutil.copy(a, b)` |
| `FILE.MOVE` | `shutil.move` | `FILE.MOVE a TO b` → `shutil.move(a, b)` |
| `FILE.DELETE` | `os.remove` / `Path.unlink` | `FILE.DELETE "a.txt"` → `Path("a.txt").unlink()` |
| `DIRECTORY.CREATE` | `os.makedirs` / `Path.mkdir` | `DIRECTORY.CREATE "/d"` → `Path("/d").mkdir(parents=True, exist_ok=True)` |
| `DIRECTORY.DELETE` | `shutil.rmtree` | `DIRECTORY.DELETE "/d"` → `shutil.rmtree("/d")` |
| `DIRECTORY.LIST` | `os.listdir` / `Path.iterdir` / `os.scandir` | `DIRECTORY.LIST "/d"` → `list(Path("/d").iterdir())` |
| `NETWORK.REQUEST` | `urllib.request` (stdlib) or `requests`/`httpx` (declared) | `NETWORK.REQUEST url` → `urllib.request.urlopen(url)` |
| `NETWORK.RESPONSE` | response object `.read()` / `.text` | `NETWORK.RESPONSE body` → `resp.read()` |
| `NETWORK.HEADERS` | request/response headers dict | `NETWORK.HEADERS set "X-Api" = k` → `req.add_header("X-Api", k)` |
| `SOCKET.*` | `socket` module | `SOCKET.CONNECT host:port` → `socket.create_connection((host, port))` |
| `PING` | **no stdlib ICMP ping** (needs raw sockets/root) → `subprocess` to system `ping` or declared lib — reported | `PING host` → `subprocess.run(["ping", "-c", "1", host])` (reported) |
| `URL` | `urllib.parse` | `URL parse u` → `urllib.parse.urlparse(u)` |
| `CURL` | `urllib.request` / `requests` (declared) | `CURL GET url` → `urllib.request.urlopen(url)` |

**Example** — `PING` has no portable ICMP API in stdlib, so the reasonable interpretation is a
`subprocess` call to the system `ping` (reported).

```text
PROCEDURE Backup(src)
START
    IF FILE.EXISTS src THEN FILE.COPY src TO src + ".bak"
    DIRECTORY.CREATE "/var/backups/today"
    IF PING "mirror.example.com" THEN
        CURL PUT "https://mirror.example.com/upload" with body READ of src
END
```
```python
import shutil
import subprocess
import urllib.request
from pathlib import Path


def backup(src: str) -> None:
    path = Path(src)
    if path.exists():                                          # FILE.EXISTS
        shutil.copy(path, path.with_suffix(path.suffix + ".bak"))  # FILE.COPY

    Path("/var/backups/today").mkdir(parents=True, exist_ok=True)  # DIRECTORY.CREATE

    # PING -> no stdlib ICMP from Python; nearest reasonable check is the system `ping` (reported).
    reachable = subprocess.run(
        ["ping", "-c", "1", "mirror.example.com"],
        capture_output=True,
    ).returncode == 0

    if reachable:
        data = path.read_bytes()                               # READ of src
        req = urllib.request.Request(                          # CURL PUT
            "https://mirror.example.com/upload", data=data, method="PUT"
        )
        urllib.request.urlopen(req)
```

### 4.11 Database (`DATABASE.*`)

`sqlite3` is **stdlib**; every other provider (`postgres` → `psycopg`/`asyncpg`, `mysql` →
`mysql-connector`/`PyMySQL`, etc.) needs a declared `DATABASE_DRIVER`/`USES` or it pauses at Step 3.3.
Python idiom is **DB-API 2.0** with parameterized queries — note the paramstyle varies (`?` for
`sqlite3`, `%s` for `psycopg`). No ORM (SQLAlchemy/Django ORM) unless declared.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `DATABASE.CONNECT` | driver `connect(…)` | `DATABASE.CONNECT` → `conn = sqlite3.connect(dsn)` |
| `DATABASE.DISCONNECT` | `conn.close()` | `DATABASE.DISCONNECT` → `conn.close()` |
| `DATABASE.QUERY` | parameterized `cursor.execute` + fetch | `DATABASE.QUERY users WHERE email=e` → parameterized `SELECT` |
| `DATABASE.INSERT` | parameterized `INSERT` | `DATABASE.INSERT into orders` → `cur.execute("INSERT INTO orders (…) VALUES (?, ?)", …)` |
| `DATABASE.UPDATE` | parameterized `UPDATE` | `DATABASE.UPDATE customers` → `cur.execute("UPDATE customers SET … WHERE id = ?", …)` |
| `DATABASE.DELETE` | parameterized `DELETE` | `DATABASE.DELETE user id` → `cur.execute("DELETE … WHERE id = ?", (id,))` |
| `DATABASE.BEGIN` | `with conn:` transaction / `conn.begin()` | `DATABASE.BEGIN` → `with conn:` |
| `DATABASE.COMMIT` | `conn.commit()` (implicit on `with conn:`) | `DATABASE.COMMIT` → `conn.commit()` |
| `DATABASE.ROLLBACK` | `conn.rollback()` (implicit on `with conn:` error) | `DATABASE.ROLLBACK` → `conn.rollback()` |
| `DATABASE.CREATE` | dialect `CREATE DATABASE` DDL | `DATABASE.CREATE shop` → `CREATE DATABASE shop;` |
| `DATABASE.DROP` | dialect `DROP DATABASE` DDL | `DATABASE.DROP shop` → `DROP DATABASE shop;` |
| `DATABASE.TABLE.CREATE` | dialect `CREATE TABLE` DDL | `DATABASE.TABLE.CREATE users` → `CREATE TABLE users ( … )` |
| `DATABASE.TABLE.DROP` | dialect `DROP TABLE` DDL | `DATABASE.TABLE.DROP users` → `DROP TABLE users;` |
| `DATABASE.TABLE.KEY` | `PRIMARY KEY` constraint | `DATABASE.TABLE.KEY id` → `PRIMARY KEY (id)` |
| `DATABASE.TABLE.FOREIGNKEY` | `FOREIGN KEY … REFERENCES` constraint | `DATABASE.TABLE.FOREIGNKEY customerId -> customers(id)` → `FOREIGN KEY (customer_id) REFERENCES customers(id)` |
| `DATABASE.TABLE.UNIQUE` | `UNIQUE` constraint | `DATABASE.TABLE.UNIQUE email` → `UNIQUE (email)` |
| `DATABASE.TABLE.CHECK` | `CHECK` constraint | `DATABASE.TABLE.CHECK amount > 0` → `CHECK (amount > 0)` |
| `DATABASE.TABLE.DEFAULT` | column `DEFAULT` clause | `DATABASE.TABLE.DEFAULT status = 'new'` → `status TEXT DEFAULT 'new'` |
| `DATABASE.TABLE.INDEX` | `CREATE INDEX` DDL | `DATABASE.TABLE.INDEX users(email)` → `CREATE INDEX ix_users_email ON users(email);` |
| `DATABASE.VIEW.CREATE` | dialect `CREATE VIEW` DDL | `DATABASE.VIEW.CREATE active_users` → `CREATE VIEW active_users AS SELECT …` |
| `DATABASE.VIEW.DROP` | dialect `DROP VIEW` DDL | `DATABASE.VIEW.DROP active_users` → `DROP VIEW active_users;` |
| `DATABASE.STOREDPROCEDURE` | `cursor.callproc` / provider syntax | `…STOREDPROCEDURE p(x)` → `cur.callproc("p", (x,))` |

**Example** — a transaction via `with conn:` (commits on success, rolls back on exception) with
parameterized queries.

```text
// DATABASE_PROVIDER : postgresql   (USES psycopg)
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
```python
# DATABASE_PROVIDER : postgresql  ->  psycopg (declared); paramstyle is %s for psycopg (? for sqlite3)
from decimal import Decimal


def place_order(conn, customer_id: int, amount: Decimal) -> None:
    # DATABASE.BEGIN/COMMIT/ROLLBACK -> `with conn:` commits on success, rolls back on exception.
    with conn:
        with conn.cursor() as cur:
            cur.execute(
                "INSERT INTO orders (customer_id, amount) VALUES (%s, %s)",
                (customer_id, amount),                         # DATABASE.INSERT (parameterized)
            )
            cur.execute(
                "UPDATE customers SET last_order_at = NOW() WHERE id = %s",
                (customer_id,),                                # DATABASE.UPDATE
            )
```

### 4.12 Security & data operations (`references/security.md`)

Security is engineer-owned: the translator implements the named mechanism and **never invents** auth,
password, token, or session policy. Two sharp edges: **`bcrypt` is not in the stdlib** — it needs a
declared `bcrypt` package (reported, not silently swapped for another algorithm) — and **there is no
AES in the stdlib**, so `ENCRYPT`/`DECRYPT` need a declared `cryptography` package (reported).

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `SANITIZE` | target-specific encoder/guard (the qualifier picks the mechanism) | HTML → `html.escape(s)`; SQL → parameterized query, never concat; FILENAME → `os.path.basename(n)` + allow-list |
| `VALIDATE` | rule guard (form named in prose) | `VALIDATE(e, "EMAIL")` → regex / `email.utils.parseaddr`; `VALIDATE strNumber as a telephone number` → `re` guard |
| `HASH` | `hashlib` for sha256 etc.; **bcrypt is not stdlib** → declared `bcrypt` (reported) | `HASH pw WITH bcrypt` → `bcrypt.hashpw(...)` (declared); `HASH bytes with sha256` → `hashlib.sha256(b).hexdigest()` |
| `ENCRYPT` | **no AES in stdlib** → declared `cryptography` (reported) | `ENCRYPT d WITH AES` → `Fernet(key).encrypt(d)` (declared `cryptography`) |
| `DECRYPT` | **no AES in stdlib** → declared `cryptography` (reported) | `DECRYPT d` → `Fernet(key).decrypt(d)` (declared) |
| `SIGN` | `hmac` (stdlib) / `cryptography` (named algo) | `SIGN m` → `hmac.new(key, m, "sha256").hexdigest()` |
| `VERIFY` | `hmac.compare_digest` (constant-time) | `VERIFY m, sig` → `hmac.compare_digest(expected, sig)` |
| `TOKEN` | `secrets.token_hex` / `token_urlsafe` (CSPRNG) | `TOKEN 32` → `secrets.token_hex(32)` |
| `SECRET` | `os.environ.get` (never logged) | `SECRET "API_KEY"` → `os.environ.get("API_KEY")` |
| `PRECONDITIONS` | guard clauses | `PRECONDITIONS x>0` → `if x <= 0: raise ValueError(...)` |
| `POSTCONDITIONS` | checks before return / `assert` | `POSTCONDITIONS result != None` → `assert result is not None` before `return` |
| `INVARIANTS` | `assert` / consistency checks | `INVARIANTS balance >= 0` → `assert balance >= 0` |

**Example** — `bcrypt` is not in the stdlib, so `HASH … WITH bcrypt` uses a declared `bcrypt` package
and is reported rather than silently swapped.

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
```python
import secrets
from email.utils import parseaddr

import bcrypt   # HASH ... WITH bcrypt -> not in stdlib; declared `bcrypt` package (reported)


def register(email: str, password: str) -> str:
    # PRECONDITIONS -> guard clauses
    if not email or len(password) < 12:
        raise ValueError("email/password required")

    name, addr = parseaddr(email)                 # VALIDATE EMAIL
    if "@" not in addr or "." not in addr.split("@")[-1]:
        raise ValueError("bad email")

    # bcrypt is reported, not silently substituted for a different algorithm.
    hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())

    token = secrets.token_hex(32)                 # TOKEN (CSPRNG), never logged
    # persist `hashed` + `token` via a parameterized query …
    return token
```

### 4.13 Diagnostics, serialization, environment & localization

Note: stdlib `locale` is **process-global**; for per-call currency formatting a declared `babel` is
preferred.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `LOG` | `logging` module | `LOG warn "retry"` → `logging.warning("retry")` |
| `ERRORHANDLER` | `sys.excepthook` / try-except | `ERRORHANDLER h` → `sys.excepthook = h` |
| `SERIALIZE` | `json.dumps` | `SERIALIZE order AS JSON` → `json.dumps(order)` |
| `DESERIALIZE` | `json.loads` | `DESERIALIZE json AS Order` → `json.loads(s)` |
| `ENV` | `os.environ.get` | `ENV "APP_CONFIG"` → `os.environ.get("APP_CONFIG")` |
| `TRANSLATE` | `gettext` (localization, not GUI move) | `TRANSLATE "hello"` → `gettext.gettext("hello")` |
| `LOCALIZE` | `locale` (process-global) / `babel` (declared) for currency | `LOCALIZE total FOR "en_GB"` → `babel.numbers.format_currency(total, "GBP", locale="en_GB")` |
| `COMPRESS` | `gzip` / `zlib` / `bz2` (named algo) | `COMPRESS data gzip` → `gzip.compress(data)` |
| `DECOMPRESS` | `gzip` / `zlib` / `bz2` (named algo) | `DECOMPRESS data gzip` → `gzip.decompress(data)` |
| `ARCHIVE` | `zipfile` / `shutil.make_archive` | `ARCHIVE files INTO "out.zip"` → `shutil.make_archive("out", "zip", src)` |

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
```python
import gzip
import json
import logging
import os
from pathlib import Path

from babel.numbers import format_currency   # LOCALIZE -> babel (declared); stdlib `locale` is process-global


def export_report(order: "Order") -> None:
    app_locale = os.environ.get("APP_LOCALE", "en_GB")         # ENV (reasonable default if unset)
    payload = json.dumps(order.__dict__).encode()              # SERIALIZE AS JSON
    Path("report.json.gz").write_bytes(gzip.compress(payload)) # COMPRESS gzip

    label = format_currency(order.total, "GBP", locale=app_locale)  # LOCALIZE
    logging.info("exported")                                   # LOG info
```

### 4.14 Web application & services

Realized **only when explicitly present** — never auto-added — and need a declared framework/mechanism
(Flask/FastAPI/Django) or they pause at Step 3.3.

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `ENDPOINT` | Flask/FastAPI/Django route (declared) | `ENDPOINT GET "/users/{id}"` → `@app.get("/users/{id}")` |
| `ROUTE` | Flask/FastAPI/Django route (declared) | `ROUTE GET "/users/{id}"` → `@app.get("/users/{id}")` |
| `MIDDLEWARE` | framework middleware | `MIDDLEWARE Auth` → `@app.middleware("http")` / `class AuthMiddleware` |
| `RPC` | gRPC (declared `.proto`) / XML-RPC (stdlib) | `RPC call Orders.Get` → generated gRPC client |
| `EMAIL` | `smtplib` (stdlib) / declared transport | `EMAIL to user "Welcome"` → `smtplib.SMTP(...).send_message(...)` |
| `SESSION` | web-framework session (declared) | `SESSION.set "userId" = id` → `request.session["userId"] = id` |

**Example**

```text
// FastAPI declared
ENDPOINT GET "/users/{id}" -> Show
MIDDLEWARE Auth on ENDPOINT Show
FUNCTION Show(id) START RETURN repo.Find(id) END
```
```python
from fastapi import FastAPI, Request

app = FastAPI()


@app.get("/users/{user_id}")                  # ENDPOINT / ROUTE
def show(user_id: str):
    return repo.find(user_id)


@app.middleware("http")                       # MIDDLEWARE
async def auth(request: Request, call_next):
    # authenticate, then hand off:
    return await call_next(request)
```

### 4.15 Metadata & comments

Python has **only `#` line comments** — there is no `//` and no `/* */` block comment. Both map to `#`;
a block comment is consecutive `#` lines (or a module/`"""docstring"""` where appropriate).

| Anchor | Python mapping | Usage — UAB → Python |
|---|---|---|
| `//` / `/* */` | Python has only `#` line comments (no `//`, no `/* */`) → both map to `#` | `// running total` → `# running total` |
| `LISTOFVARIABLES` | local variable assignments / annotations | `LISTOFVARIABLES { total: INT }` → `total: int = 0` |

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
```python
def summarize(items: list) -> None:
    # LISTOFVARIABLES -> local declarations with type annotations
    total: int = 0
    name: str = ""

    # total accumulates the running sum   (// -> # ; Python has no // or /* */)
    for item in items:
        total += item.value

    print(total)  # PRINT
```

---

## 5. Capstone example — anchors + natural language → Python

```text
/*
 ============================================================
 TARGET_LANGUAGE         : Python
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : 3.11
 NAMING_CONVENTIONS      : snake_case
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

```python
# pricing.py
from dataclasses import dataclass
from decimal import Decimal

from babel.numbers import format_currency   # LOCALIZE -> babel (declared); stdlib `locale` is process-global


@dataclass(frozen=True)
class LineItem:
    name: str
    quantity: int
    unit_price: Decimal          # CURRENCY -> Decimal, never float


def format_total(items: list[LineItem]) -> str:
    total = sum((item.quantity * item.unit_price for item in items), Decimal("0"))
    return format_currency(total, "GBP", locale="en_GB")
```

---

## 6. What makes Python pause (Step 3.3)

The material-ambiguity checkpoint triggers when an unspecified detail would materially change the
output. On Python, the common triggers are:

- **GUI intent implying a non-stdlib toolkit with no `TARGET_UI_FRAMEWORK`** — bare GUI anchors
  default to Tkinter (stdlib), but a blueprint that clearly needs Qt/Kivy/Textual-specific capability
  without declaring it pauses rather than forcing it onto Tkinter.
- **Database intent beyond SQLite with no `DATABASE_PROVIDER`** — `sqlite3` is stdlib, but a
  non-SQLite driver (`psycopg`, `PyMySQL`, `pyodbc`…) must be declared; no ORM unless declared.
- **Security mechanism needing a non-stdlib package** — `bcrypt` (password hashing) or
  `cryptography`/AES (`ENCRYPT`/`DECRYPT`) is required but not declared.
- **MicroPython / `embedded_rtos` substitutions** — `decimal`/`datetime`/`threading`/`re`/`json`
  swaps that change semantics.
- **A capability needs a non-stdlib package** (e.g. `requests`/`httpx`, `babel`, an async DB driver)
  with no `USES`/`DATABASE_DRIVER` declaration.

---
