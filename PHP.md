# PHP — Engineer's Wiki

> Derived from [references/platforms/php.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/platforms/php.md), [references/anchors.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/anchors.md),
> [references/core-language.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/core-language.md), [references/security.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/security.md), and [references/header-schema.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/header-schema.md).
> This page is for software engineers writing blueprints; it is **not** loaded at translation time. If it
> conflicts with those references, the references win.

---


## 1. Overview — what targeting PHP means

PHP is a good UAB target when you want server-side logic, CLI tooling, or HTML-rendered output
and you want the translator to lean on PHP's large standard library rather than pull in
frameworks. The translator emits idiomatic, modern PHP and **does not** scaffold Composer,
build files, a web framework, or a project skeleton unless the blueprint asks for them
(`references/core-language.md` → Scope Fidelity).

Two things about PHP shape almost every decision and are worth getting right in the header:

- **Runtime context.** PHP runs as a CLI process *or* under a web SAPI. The same blueprint
  produces different code if it touches request/response globals, sessions, cookies, or CLI
  args. `TARGET_PLATFORM` alone does not tell the translator which one — say so explicitly if
  the blueprint relies on either, or it will pause (see §6).
- **Language version.** PHP's syntax surface changed a lot across 7.x → 8.0 → 8.1+. The
  translator defaults to **PHP 8.1+**; if you need 7.x compatibility, declare it, because
  several anchors map to 8.x-only constructs (see §3).

---

## 2. Header fields that matter for PHP

| Field | Why it matters on PHP |
|---|---|
| `TARGET_LANGUAGE: PHP` | Required. |
| `TARGET_PLATFORM` | Required, but does **not** resolve CLI-vs-web SAPI on its own. |
| `TARGET_LANGUAGE_VERSION` | Defaults to `8.1+`. Set `7.4` (etc.) to get fallbacks instead of `match`/enums/union types. |
| `DATABASE_PROVIDER` | Conditionally required as soon as any `DATABASE.*` anchor or persistence intent appears. Picks the PDO driver. |
| `DATABASE_DRIVER` | Declares a non-PDO or non-standard driver. |
| `TARGET_UI_FRAMEWORK` | PHP has **no native GUI**. GUI anchors require this; `HTML` maps controls to markup (see §4.9). |
| `NAMING_CONVENTIONS` | PHP idiom is `camelCase` methods / `PascalCase` classes; honored if set. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

The translator targets **8.1+** by default. When you pin an older version, these anchors fall
back and the substitution is reported:

| Construct | 8.1+ (default) | If `TARGET_LANGUAGE_VERSION` is 7.x |
|---|---|---|
| `MATCH` | `match` expression | lowered to `switch` / `if`-chain |
| `PATTERN` | `match` expression | lowered to `switch` / `if`-chain |
| `ENUM` | native `enum` (8.1) | class constants |
| union types (`A\|B`) | allowed (8.0) | single type or `@param` docblock |
| `ATTRIBUTE` | native attributes `#[Attr]` (8.0) | docblock annotation + report |
| `ANNOTATION` | native attributes `#[Attr]` (8.0) | docblock annotation + report |
| `DECORATOR` | native attributes `#[Attr]` (8.0) | docblock annotation + report |
| `READONLY` property | `readonly` (8.1) | private prop + getter-only |
| constructor promotion | used freely (8.0) | explicit property + assignment |

If you do not declare a version, you get the 8.1+ form.

---

## 4. Anchor reference — mapping & usage

**Every** anchor in `references/anchors.md`, grouped by category. Each category has a per-anchor
**mapping table** (anchor → PHP, with an inline `UAB → PHP` snippet) followed by a full
**Example** showing the anchors working together. Where PHP has *no direct equivalent*, the
example shows the reasonable interpretation the translator would emit — never a blank. Capitalized
anchors set the structure; the natural language inside them supplies the intent, and routine
helpers are inferred without pausing (`references/core-language.md` → Inference Rule). `…` marks
elided body.

### 4.1 Organization & dependencies

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `MODULE` | a logical unit (usually one `.php` file) | `MODULE "Billing"` → `<?php // Billing.php` |
| `NAMESPACE` | `namespace …;` (no forced directories) | `NAMESPACE App\Billing` → `namespace App\Billing;` |
| `USES` | declared dependency (`use …;`) | `USES App\Mail\Mailer` → `use App\Mail\Mailer;` |
| `DEPENDS_ON` | constructor injection | `DEPENDS_ON Mailer mailer` → `__construct(private readonly Mailer $mailer)` |
| `START` | opening block brace | `FUNCTION f START …` → `function f() { …` |
| `END` | closing block brace | `… END` → `… }` |

**Example**

```text
MODULE "Billing"
    NAMESPACE App\Billing
    USES PRIVATE App\Mail\Mailer
    CLASS InvoiceService
        DEPENDS_ON Mailer mailer
        PROCEDURE send(invoice) START CALL mailer.deliver(invoice) END
END MODULE
```
```php
<?php
namespace App\Billing;

use App\Mail\Mailer;

final class InvoiceService
{
    public function __construct(
        private readonly Mailer $mailer,
    ) {}

    public function send(Invoice $invoice): void
    {
        $this->mailer->deliver($invoice);
    }
}
```

### 4.2 Types & members

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `CLASS` | `class` | `CLASS Circle` → `final class Circle { … }` |
| `STRUCT` | `class` (value semantics reported) | `STRUCT Point` → `final class Point { … } // value type` |
| `INTERFACE` | `interface` | `INTERFACE Shape` → `interface Shape { … }` |
| `ENUM` | `enum` (8.1+) / class consts (7.x) | `ENUM Suit { HEARTS }` → `enum Suit { case Hearts; }` |
| `DELEGATE` | `callable` / `Closure` | `DELEGATE Handler` → `callable $handler` |
| `RECORD` | `readonly` class + `==` equality | `RECORD Point {x,y}` → readonly value object |
| `GENERIC` | docblock `@template` (runtime `mixed`) | `GENERIC Box<T>` → `/** @template T */ final class Box { … }` |
| `PROCEDURE` | `function` returning `void` | `PROCEDURE save()` → `function save(): void { … }` |
| `FUNCTION` | `function` returning a value | `FUNCTION area() -> DOUBLE` → `function area(): float { … }` |
| `PROPERTY` | typed property | `PROPERTY radius: DOUBLE` → `public float $radius;` |
| `CONSTRUCTOR` | `__construct` | `CONSTRUCTOR(name)` → `public function __construct(string $name) { … }` |
| `DESTRUCTOR` | `__destruct` | `DESTRUCTOR` → `public function __destruct() { … }` |
| `EXTENDS` | `extends` | `CLASS Dog EXTENDS Animal` → `class Dog extends Animal { … }` |
| `IMPLEMENTS` | `implements` | `CLASS Circle IMPLEMENTS Shape` → `class Circle implements Shape { … }` |
| `PUBLIC` | `public` | `PUBLIC FUNCTION run()` → `public function run() { … }` |
| `PRIVATE` | `private` | `PRIVATE PROPERTY x` → `private int $x;` |
| `PROTECTED` | `protected` | `PROTECTED FUNCTION init()` → `protected function init() { … }` |
| `INTERNAL` | `public` + report (no internal level) | `INTERNAL FUNCTION helper()` → `public function helper() { … }` |

**Example** — note `STRUCT`, `RECORD`, `GENERIC`, and `INTERNAL` have no direct PHP form, so the
translator emits the nearest reasonable construct and records the substitution.

```text
INTERFACE Shape
    FUNCTION area() -> DOUBLE
STRUCT Point { x: DOUBLE, y: DOUBLE }          // value type
RECORD Money { amount: INT, currency: STRING }
GENERIC CLASS Box<T>
    PROPERTY value: T
CLASS Circle IMPLEMENTS Shape
    INTERNAL PROPERTY radius: DOUBLE
    FUNCTION area() -> DOUBLE START return pi * radius squared END
```
```php
interface Shape
{
    public function area(): float;
}

// STRUCT -> class. PHP has no value-type struct; where value (copy) semantics matter the
// translator clones on assignment and notes it.
final class Point
{
    public function __construct(public float $x, public float $y) {}
}

// RECORD -> immutable readonly value object; `==` already gives value equality.
final class Money
{
    public function __construct(
        public readonly int $amount,
        public readonly string $currency,
    ) {}
}

/**
 * GENERIC -> PHP has no runtime generics; the type parameter survives only as a docblock
 * for static analysers (PHPStan/Psalm). At runtime the property is `mixed`.
 * @template T
 */
final class Box
{
    /** @param T $value */
    public function __construct(public mixed $value) {}
}

final class Circle implements Shape
{
    // INTERNAL -> PHP has no internal access level; nearest reasonable mapping is private.
    public function __construct(private float $radius) {}

    public function area(): float
    {
        return M_PI * $this->radius ** 2;
    }
}
```

### 4.3 Modifiers, constants & metadata

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `CONSTANT` | `const` / `define()` | `CONSTANT TABLE = "items"` → `const TABLE = 'items';` |
| `READONLY` | `readonly` (8.1) / getter-only | `READONLY PROPERTY id: INT` → `public readonly int $id;` |
| `STATIC` | `static` member | `STATIC FUNCTION make()` → `public static function make(): self { … }` |
| `ABSTRACT` | `abstract` class/method | `ABSTRACT FUNCTION run()` → `abstract public function run(): void;` |
| `ATTRIBUTE` | native attribute `#[…]` (8.0+) | `ATTRIBUTE Deprecated on f` → `#[Deprecated] public function f() { … }` |
| `ANNOTATION` | native attribute `#[…]` (8.0+) — equivalent metadata anchor | `ANNOTATION Route("/x") on f` → `#[Route('/x')] public function f() { … }` |
| `DECORATOR` | native attribute `#[…]` (8.0+) — equivalent metadata anchor | `DECORATOR Cached on f` → `#[Cached] public function f() { … }` |

**Example**

```text
ABSTRACT CLASS Repository
    CONSTANT TABLE = "items"
    READONLY PROPERTY connection: PDO
    STATIC FUNCTION make(pdo) -> Repository
    ABSTRACT FUNCTION all() -> ARRAY
    ATTRIBUTE Deprecated on FUNCTION legacyAll
```
```php
abstract class Repository
{
    public const TABLE = 'items';

    public function __construct(
        public readonly PDO $connection,   // READONLY (8.1) + promoted property
    ) {}

    public static function make(PDO $pdo): static  // STATIC
    {
        return new static($pdo);
    }

    abstract public function all(): array;          // ABSTRACT

    #[Deprecated]                                   // ATTRIBUTE (8.0+)
    public function legacyAll(): array { /* … */ }
}
```

### 4.4 Data types

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `INT` | `int` | `count: INT` → `int $count` |
| `SHORT` | `int` (range noted) | `s: SHORT` → `int $s; // 16-bit range` |
| `LONG` | `int` | `l: LONG` → `int $l` |
| `UNSIGNED` | `int` (no native unsigned) | `u: UNSIGNED` → `int $u; // >= 0 by contract` |
| `BYTE` | `int` (0..255) | `b: BYTE` → `int $b; // 0..255` |
| `FLOAT` | `float` | `f: FLOAT` → `float $f` |
| `DOUBLE` | `float` | `d: DOUBLE` → `float $d` |
| `DECIMAL` | `bcmath`/`decimal` ext (never float) | `amt: DECIMAL` → `$amt = bcadd($a, $b, 2);` |
| `CURRENCY` | **integer minor units** (never float) | `price: CURRENCY` → `int $price; // pence` |
| `STRING` | `string` | `name: STRING` → `string $name` |
| `CHAR` | `string` (length 1) | `c: CHAR` → `string $c; // single char` |
| `BOOLEAN` | `bool` | `ok: BOOLEAN` → `bool $ok` |
| `DATE` | `DateTimeImmutable` | `d: DATE` → `DateTimeImmutable $d` |
| `DATETIME` | `DateTimeImmutable` | `ts: DATETIME` → `DateTimeImmutable $ts` |
| `TIME` | `DateTimeImmutable` | `t: TIME` → `DateTimeImmutable $t` |
| `GUID` | `string` (generator only if declared) | `id: GUID` → `string $id` |
| `UUID` | `string` (generator only if declared) | `id: UUID` → `string $id` |
| `POINTER` | reference (no raw pointers) | `p: POINTER` → `&$p` |
| `REFERENCE` | `&$var` | `r: REFERENCE` → `&$r` |
| `REF` | by-reference param | `REF counter: INT` → `function bump(int &$counter) { … }` |
| `ARRAY` | `array` | `xs: ARRAY` → `array $xs;` |
| `LIST` | `array` | `xs: LIST` → `array $xs; // list<T>` |
| `COLLECTION` | `array` (unordered) / `Ds\Set` | `s: COLLECTION` → `array $s; // unordered` |
| `DICTIONARY` | `array` (key→value) | `m: DICTIONARY` → `array $m; // key => value` |
| `TUPLE` | `array` + destructuring | `-> TUPLE(a, b)` → `return [$a, $b];` |
| `NULLABLE` | `?Type` | `last: NULLABLE STRING` → `?string $last` |
| `TRUE` | `true` | `done = TRUE` → `$done = true;` |
| `FALSE` | `false` | `done = FALSE` → `$done = false;` |
| `NULL` | `null` | `x = NULL` → `$x = null;` |
| `NIL` | `null` | `x = NIL` → `$x = null;` |

**Example** — `BYTE`, `UNSIGNED`, `DECIMAL`, `CURRENCY`, `UUID`, and `TUPLE` lack exact PHP types;
the example shows the reasonable representation plus the contract that preserves intent.

```text
RECORD Reading {
    sensorId: UUID,
    raw: BYTE,
    temperature: DECIMAL,
    price: CURRENCY,
    capturedAt: DATETIME,
    note: NULLABLE STRING
}
FUNCTION split(full: STRING) -> TUPLE(first: STRING, last: NULLABLE STRING)
```
```php
final class Reading
{
    public function __construct(
        public readonly string $sensorId,              // UUID -> string
        public readonly int $raw,                      // BYTE -> int, constrained 0..255 by contract
        public readonly string $temperature,           // DECIMAL -> bcmath string (exact, never float)
        public readonly int $price,                    // CURRENCY -> integer minor units (pence)
        public readonly DateTimeImmutable $capturedAt, // DATETIME
        public readonly ?string $note = null,          // NULLABLE -> ?string
    ) {}
}

/**
 * TUPLE -> PHP has no tuple type; returned as a positional array and consumed by destructuring.
 * @return array{0: string, 1: ?string}
 */
function split(string $full): array
{
    $parts = explode(' ', trim($full), 2);
    return [$parts[0], $parts[1] ?? null];
}
// usage: [$first, $last] = split($name);
```

### 4.5 Operators

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `=` | `=` | `x = 1` → `$x = 1;` |
| `ASSIGN` | `=` | `ASSIGN 1 to x` → `$x = 1;` |
| `==` | `==` (value equality) | `IF a == b` → `if ($a == $b)` |
| `===` | `===` (strict/identity) | `IF a === b` → `if ($a === $b)` |
| `!=` | `!=` | `IF a != b` → `if ($a != $b)` |
| `AND` | `&&` (or `&` bitwise) | `a AND b` → `$a && $b` |
| `OR` | `\|\|` (or `\|` bitwise) | `a OR b` → `$a \|\| $b` |
| `XOR` | `^` / `xor` | `a XOR b` → `$a ^ $b` |
| `NOT` | `!` (or `~` bitwise) | `NOT a` → `!$a` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `$mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `$mask >> 2` |
| `MOD` | `%` / `fmod()` | `n MOD 2` → `$n % 2` |
| `EXP` | `**` | `x EXP 2` → `$x ** 2` |
| `CAST` | cast / parse, with guard | `CAST(s AS INT)` → `(int) $s` (guarded) |

**Example**

```text
FUNCTION luhn_ok(digits: STRING) -> BOOLEAN
START
    sum = 0
    FOR each d AT index i IN digits reversed
        n = CAST(d AS INT)
        IF i MOD 2 == 1 THEN n = n EXP 1 * 2
        IF n > 9 THEN n = n - 9
        sum = sum + n
    RETURN sum MOD 10 == 0 AND length of digits >= 13
END
```
```php
function luhnOk(string $digits): bool
{
    $sum = 0;
    $reversed = strrev($digits);
    for ($i = 0, $len = strlen($reversed); $i < $len; $i++) {
        if (!ctype_digit($reversed[$i])) {        // CAST guard — fallible conversion not swallowed
            return false;
        }
        $n = (int) $reversed[$i];                 // CAST AS INT
        if ($i % 2 === 1) {                       // MOD
            $n *= 2;
        }
        if ($n > 9) {
            $n -= 9;
        }
        $sum += $n;
    }
    return $sum % 10 === 0 && strlen($digits) >= 13; // MOD, AND
}
```

### 4.6 Flow control

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if ($a) { … }` |
| `ELSEIF` | `elseif` | `ELSEIF b THEN …` → `elseif ($b) { … }` |
| `ELSE` | `else` | `ELSE …` → `else { … }` |
| `ENDIF` | `}` (close conditional) | `… ENDIF` → `… }` |
| `SWITCH` | `switch` | `SWITCH x` → `switch ($x) { … }` |
| `CASE` | `case` | `CASE 1: …` → `case 1: …;` |
| `DEFAULT` | `default` | `DEFAULT: …` → `default: …;` |
| `ENDCASE` | `}` (close switch) | `… ENDCASE` → `… }` |
| `MATCH` | `match` (8.0+) else `switch` | `MATCH s 200 -> "OK"` → `match ($s) { 200 => 'OK', … }` |
| `PATTERN` | `match` arm (8.0+) else `switch` case | `PATTERN 200 -> "OK"` → `200 => 'OK',` |
| `FOR` | `for` / `foreach` | `FOR each x IN xs` → `foreach ($xs as $x) { … }` |
| `ENDFOR` | `}` (close loop) | `… ENDFOR` → `… }` |
| `WHILE` | `while` | `WHILE more` → `while ($more) { … }` |
| `DO` | `do … while` body open | `DO … WHILE cond` → `do { … } while ($cond);` |
| `REPEAT` | `do` body open (paired with `UNTIL`) | `REPEAT … UNTIL done` → `do { … } while (!$done);` |
| `UNTIL` | `while(!cond)` loop tail | `… UNTIL done` → `… } while (!$done);` |
| `BREAK` | `break` | `BREAK` → `break;` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue;` |
| `RETURN` | `return` | `RETURN total` → `return $total;` |
| `EXIT` | `return` / `exit()` | `EXIT 1` → `exit(1);` |
| `CALL` | function/method call | `CALL handle(item)` → `handle($item);` |
| `YIELD` | `yield` | `YIELD line` → `yield $line;` |
| `USING` | `try`/`finally` disposal | `USING f = OPEN(...)` → `try { … } finally { fclose($f); }` |
| `TRY` | `try` | `TRY …` → `try { … }` |
| `CATCH` | `catch` | `CATCH e …` → `catch (\Throwable $e) { … }` |
| `FINALLY` | `finally` | `FINALLY …` → `finally { … }` |
| `THROW` | `throw` | `THROW err` → `throw $err;` |

**Example** — PHP has no `repeat/until` or `using`; the translator lowers them to `do/while` and
`try/finally` respectively.

```text
FUNCTION classify(n: INT) -> STRING
START
    RETURN MATCH true
        n < 0  -> "negative"
        n == 0 -> "zero"
        DEFAULT -> "positive"
END

PROCEDURE drain(queue)
START
    REPEAT
        item = queue.pop()
        IF item is NULL THEN BREAK
        TRY
            CALL handle(item)
        CATCH e
            CONTINUE
        FINALLY
            CALL metrics.tick()
        END TRY
    UNTIL queue is empty
END
```
```php
function classify(int $n): string
{
    return match (true) {                 // MATCH -> match (8.0+)
        $n < 0  => 'negative',
        $n === 0 => 'zero',
        default => 'positive',
    };
}

function drain(SplStack $queue): void
{
    do {                                  // REPEAT/UNTIL -> do/while
        $item = $queue->isEmpty() ? null : $queue->pop();
        if ($item === null) {
            break;                        // BREAK
        }
        try {
            handle($item);                // CALL
        } catch (\Throwable $e) {
            continue;                     // CONTINUE
        } finally {
            metricsTick();                // FINALLY
        }
    } while (!$queue->isEmpty());
}
```

### 4.7 Memory & concurrency

PHP is request-scoped and garbage-collected, so most low-level memory and threading anchors have
no direct equivalent. The translator does **not** leave them blank — it emits the nearest
reasonable PHP and records the substitution.

| Anchor | PHP mapping (reasonable interpretation) | Usage — UAB → PHP |
|---|---|---|
| `NEW` | `new` | `NEW Circle(2)` → `new Circle(2)` |
| `DELETE` | `unset()` (hand back to GC) | `DELETE obj` → `unset($obj);` |
| `FREE` | `unset()` (hand back to GC) | `FREE buf` → `unset($buf);` |
| `ALLOCATE` | preallocated `SplFixedArray`/string | `ALLOCATE buf 1024` → `$buf = new SplFixedArray(1024);` |
| `REALLOC` | resize `SplFixedArray`/string | `REALLOC buf 2048` → `$buf->setSize(2048);` |
| `SIZEOF` | `count`/`strlen` | `SIZEOF xs` → `count($xs)` |
| `STACK` | n/a — comment + GC note | `STACK alloc` → `// PHP manages the stack (reported)` |
| `HEAP` | n/a — comment + GC note | `HEAP alloc` → `// PHP manages the heap (reported)` |
| `GARBAGECOLLECTION` | `gc_collect_cycles()` | `GARBAGECOLLECTION` → `gc_collect_cycles();` |
| `THREAD` | sequential, or ext-parallel if declared | `THREAD work` → `// runs inline; ext-parallel needs USES` |
| `THREADPOOL` | sequential, or ext-parallel pool if declared | `THREADPOOL 4` → `// runs inline; ext-parallel pool needs USES` |
| `MUTEX` | `Sync*` ext / advisory `flock` | `MUTEX m` → `$m = new SyncMutex('m');` |
| `SEMAPHORE` | `Sync*` ext / advisory `flock` | `SEMAPHORE s` → `$s = new SyncSemaphore('s', 3);` |
| `LOCK` | `flock()` / `$m->lock()` | `LOCK f` → `flock($f, LOCK_EX);` |
| `UNLOCK` | `flock()` / `$m->unlock()` | `UNLOCK f` → `flock($f, LOCK_UN);` |# PHP — Engineer's Wiki
final class Reading
{
    public function __construct(
        public readonly string $sensorId,              // UUID -> string
        public readonly int $raw,                      // BYTE -> int, constrained 0..255 by contract
        public readonly string $temperature,           // DECIMAL -> bcmath string (exact, never float)
        public readonly int $price,                    // CURRENCY -> integer minor units (pence)
        public readonly DateTimeImmutable $capturedAt, // DATETIME
        public readonly ?string $note = null,          // NULLABLE -> ?string
    ) {}
}

/**
 * TUPLE -> PHP has no tuple type; returned as a positional array and consumed by destructuring.
 * @return array{0: string, 1: ?string}
 */
function split(string $full): array
{
    $parts = explode(' ', trim($full), 2);
    return [$parts[0], $parts[1] ?? null];
}
// usage: [$first, $last] = split($name);
```

### 4.5 Operators

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `=` | `=` | `x = 1` → `$x = 1;` |
| `ASSIGN` | `=` | `ASSIGN 1 to x` → `$x = 1;` |
| `==` | `==` (value equality) | `IF a == b` → `if ($a == $b)` |
| `===` | `===` (strict/identity) | `IF a === b` → `if ($a === $b)` |
| `!=` | `!=` | `IF a != b` → `if ($a != $b)` |
| `AND` | `&&` (or `&` bitwise) | `a AND b` → `$a && $b` |
| `OR` | `\|\|` (or `\|` bitwise) | `a OR b` → `$a \|\| $b` |
| `XOR` | `^` / `xor` | `a XOR b` → `$a ^ $b` |
| `NOT` | `!` (or `~` bitwise) | `NOT a` → `!$a` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `$mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `$mask >> 2` |
| `MOD` | `%` / `fmod()` | `n MOD 2` → `$n % 2` |
| `EXP` | `**` | `x EXP 2` → `$x ** 2` |
| `CAST` | cast / parse, with guard | `CAST(s AS INT)` → `(int) $s` (guarded) |

**Example**

```text
FUNCTION luhn_ok(digits: STRING) -> BOOLEAN
START
    sum = 0
    FOR each d AT index i IN digits reversed
        n = CAST(d AS INT)
        IF i MOD 2 == 1 THEN n = n EXP 1 * 2
        IF n > 9 THEN n = n - 9
        sum = sum + n
    RETURN sum MOD 10 == 0 AND length of digits >= 13
END
```
```php
function luhnOk(string $digits): bool
{
    $sum = 0;
    $reversed = strrev($digits);
    for ($i = 0, $len = strlen($reversed); $i < $len; $i++) {
        if (!ctype_digit($reversed[$i])) {        // CAST guard — fallible conversion not swallowed
            return false;
        }
        $n = (int) $reversed[$i];                 // CAST AS INT
        if ($i % 2 === 1) {                       // MOD
            $n *= 2;
        }
        if ($n > 9) {
            $n -= 9;
        }
        $sum += $n;
    }
    return $sum % 10 === 0 && strlen($digits) >= 13; // MOD, AND
}
```

### 4.6 Flow control

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if ($a) { … }` |
| `ELSEIF` | `elseif` | `ELSEIF b THEN …` → `elseif ($b) { … }` |
| `ELSE` | `else` | `ELSE …` → `else { … }` |
| `ENDIF` | `}` (close conditional) | `… ENDIF` → `… }` |
| `SWITCH` | `switch` | `SWITCH x` → `switch ($x) { … }` |
| `CASE` | `case` | `CASE 1: …` → `case 1: …;` |
| `DEFAULT` | `default` | `DEFAULT: …` → `default: …;` |
| `ENDCASE` | `}` (close switch) | `… ENDCASE` → `… }` |
| `MATCH` | `match` (8.0+) else `switch` | `MATCH s 200 -> "OK"` → `match ($s) { 200 => 'OK', … }` |
| `PATTERN` | `match` arm (8.0+) else `switch` case | `PATTERN 200 -> "OK"` → `200 => 'OK',` |
| `FOR` | `for` / `foreach` | `FOR each x IN xs` → `foreach ($xs as $x) { … }` |
| `ENDFOR` | `}` (close loop) | `… ENDFOR` → `… }` |
| `WHILE` | `while` | `WHILE more` → `while ($more) { … }` |
| `DO` | `do … while` body open | `DO … WHILE cond` → `do { … } while ($cond);` |
| `REPEAT` | `do` body open (paired with `UNTIL`) | `REPEAT … UNTIL done` → `do { … } while (!$done);` |
| `UNTIL` | `while(!cond)` loop tail | `… UNTIL done` → `… } while (!$done);` |
| `BREAK` | `break` | `BREAK` → `break;` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue;` |
| `RETURN` | `return` | `RETURN total` → `return $total;` |
| `EXIT` | `return` / `exit()` | `EXIT 1` → `exit(1);` |
| `CALL` | function/method call | `CALL handle(item)` → `handle($item);` |
| `YIELD` | `yield` | `YIELD line` → `yield $line;` |
| `USING` | `try`/`finally` disposal | `USING f = OPEN(...)` → `try { … } finally { fclose($f); }` |
| `TRY` | `try` | `TRY …` → `try { … }` |
| `CATCH` | `catch` | `CATCH e …` → `catch (\Throwable $e) { … }` |
| `FINALLY` | `finally` | `FINALLY …` → `finally { … }` |
| `THROW` | `throw` | `THROW err` → `throw $err;` |

**Example** — PHP has no `repeat/until` or `using`; the translator lowers them to `do/while` and
`try/finally` respectively.

```text
| `BARRIER` | ext-only — fall back + report | `BARRIER b` → `// BARRIER needs ext-parallel (reported)` |
| `JOIN` | ext-only — fall back + report | `JOIN w` → `// JOIN needs ext-parallel (reported)` |
| `WAIT` | ext-only — fall back + report | `WAIT c` → `// WAIT needs ext-parallel (reported)` |
| `NOTIFY` | ext-only — fall back + report | `NOTIFY c` → `// NOTIFY needs ext-parallel (reported)` |
| `SLEEP` | `sleep()` / `usleep()` | `SLEEP 200 ms` → `usleep(200_000);` |
| `ASYNC` | synchronous, or Fiber/loop if declared | `ASYNC f()` → `f(); // sync` |
| `AWAIT` | synchronous, or Fiber/loop if declared | `AWAIT f()` → `f(); // sync` |
| `COROUTINE` | `Fiber` (8.1+) | `COROUTINE r` → `new Fiber(fn () => … Fiber::suspend($x))` |
| `TIMER` | not auto-added (env-owned) | `TIMER 5s` → `// owned by cron/systemd` |
| `STOP_TIMER` | not auto-added (env-owned) | `STOP_TIMER t` → `// owned by cron/systemd` |
| `CRON` | not auto-added (env-owned) | `CRON daily` → `// owned by cron/systemd` |

**Example** — almost nothing here has a native PHP form; the example is mostly reasonable
fallbacks.
# PHP — Engineer's Wiki
final class Reading
{
    public function __construct(
        public readonly string $sensorId,              // UUID -> string
        public readonly int $raw,                      // BYTE -> int, constrained 0..255 by contract
        public readonly string $temperature,           // DECIMAL -> bcmath string (exact, never float)
        public readonly int $price,                    // CURRENCY -> integer minor units (pence)
        public readonly DateTimeImmutable $capturedAt, // DATETIME
        public readonly ?string $note = null,          // NULLABLE -> ?string
    ) {}
}

/**
 * TUPLE -> PHP has no tuple type; returned as a positional array and consumed by destructuring.
 * @return array{0: string, 1: ?string}
 */
function split(string $full): array
{
    $parts = explode(' ', trim($full), 2);
    return [$parts[0], $parts[1] ?? null];
}
// usage: [$first, $last] = split($name);
```

### 4.5 Operators

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `=` | `=` | `x = 1` → `$x = 1;` |
| `ASSIGN` | `=` | `ASSIGN 1 to x` → `$x = 1;` |
| `==` | `==` (value equality) | `IF a == b` → `if ($a == $b)` |
| `===` | `===` (strict/identity) | `IF a === b` → `if ($a === $b)` |
| `!=` | `!=` | `IF a != b` → `if ($a != $b)` |
| `AND` | `&&` (or `&` bitwise) | `a AND b` → `$a && $b` |
| `OR` | `\|\|` (or `\|` bitwise) | `a OR b` → `$a \|\| $b` |
| `XOR` | `^` / `xor` | `a XOR b` → `$a ^ $b` |
| `NOT` | `!` (or `~` bitwise) | `NOT a` → `!$a` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `$mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `$mask >> 2` |
| `MOD` | `%` / `fmod()` | `n MOD 2` → `$n % 2` |
| `EXP` | `**` | `x EXP 2` → `$x ** 2` |
| `CAST` | cast / parse, with guard | `CAST(s AS INT)` → `(int) $s` (guarded) |

**Example**

```text
FUNCTION luhn_ok(digits: STRING) -> BOOLEAN
START
    sum = 0
    FOR each d AT index i IN digits reversed
        n = CAST(d AS INT)
        IF i MOD 2 == 1 THEN n = n EXP 1 * 2
        IF n > 9 THEN n = n - 9
        sum = sum + n
    RETURN sum MOD 10 == 0 AND length of digits >= 13
END
```
```php
function luhnOk(string $digits): bool
{
    $sum = 0;
    $reversed = strrev($digits);
    for ($i = 0, $len = strlen($reversed); $i < $len; $i++) {
        if (!ctype_digit($reversed[$i])) {        // CAST guard — fallible conversion not swallowed
            return false;
        }
        $n = (int) $reversed[$i];                 // CAST AS INT
        if ($i % 2 === 1) {                       // MOD
            $n *= 2;
        }
        if ($n > 9) {
            $n -= 9;
        }
        $sum += $n;
    }
    return $sum % 10 === 0 && strlen($digits) >= 13; // MOD, AND
}
```

### 4.6 Flow control

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if ($a) { … }` |
| `ELSEIF` | `elseif` | `ELSEIF b THEN …` → `elseif ($b) { … }` |
| `ELSE` | `else` | `ELSE …` → `else { … }` |
| `ENDIF` | `}` (close conditional) | `… ENDIF` → `… }` |
| `SWITCH` | `switch` | `SWITCH x` → `switch ($x) { … }` |
| `CASE` | `case` | `CASE 1: …` → `case 1: …;` |
| `DEFAULT` | `default` | `DEFAULT: …` → `default: …;` |
| `ENDCASE` | `}` (close switch) | `… ENDCASE` → `… }` |
| `MATCH` | `match` (8.0+) else `switch` | `MATCH s 200 -> "OK"` → `match ($s) { 200 => 'OK', … }` |
| `PATTERN` | `match` arm (8.0+) else `switch` case | `PATTERN 200 -> "OK"` → `200 => 'OK',` |
| `FOR` | `for` / `foreach` | `FOR each x IN xs` → `foreach ($xs as $x) { … }` |# PHP — Engineer's Wiki
final class Reading
{
    public function __construct(
        public readonly string $sensorId,              // UUID -> string
        public readonly int $raw,                      // BYTE -> int, constrained 0..255 by contract
        public readonly string $temperature,           // DECIMAL -> bcmath string (exact, never float)
        public readonly int $price,                    // CURRENCY -> integer minor units (pence)
        public readonly DateTimeImmutable $capturedAt, // DATETIME
        public readonly ?string $note = null,          // NULLABLE -> ?string
    ) {}
}

/**
 * TUPLE -> PHP has no tuple type; returned as a positional array and consumed by destructuring.
 * @return array{0: string, 1: ?string}
 */
function split(string $full): array
{
    $parts = explode(' ', trim($full), 2);
    return [$parts[0], $parts[1] ?? null];
}
// usage: [$first, $last] = split($name);
```

### 4.5 Operators

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `=` | `=` | `x = 1` → `$x = 1;` |
| `ASSIGN` | `=` | `ASSIGN 1 to x` → `$x = 1;` |
| `==` | `==` (value equality) | `IF a == b` → `if ($a == $b)` |
| `===` | `===` (strict/identity) | `IF a === b` → `if ($a === $b)` |
| `!=` | `!=` | `IF a != b` → `if ($a != $b)` |
| `AND` | `&&` (or `&` bitwise) | `a AND b` → `$a && $b` |
| `OR` | `\|\|` (or `\|` bitwise) | `a OR b` → `$a \|\| $b` |
| `XOR` | `^` / `xor` | `a XOR b` → `$a ^ $b` |
| `NOT` | `!` (or `~` bitwise) | `NOT a` → `!$a` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `$mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `$mask >> 2` |
| `MOD` | `%` / `fmod()` | `n MOD 2` → `$n % 2` |
| `EXP` | `**` | `x EXP 2` → `$x ** 2` |
| `CAST` | cast / parse, with guard | `CAST(s AS INT)` → `(int) $s` (guarded) |

**Example**

```text
FUNCTION luhn_ok(digits: STRING) -> BOOLEAN
START
    sum = 0
    FOR each d AT index i IN digits reversed
        n = CAST(d AS INT)
        IF i MOD 2 == 1 THEN n = n EXP 1 * 2
        IF n > 9 THEN n = n - 9
        sum = sum + n
    RETURN sum MOD 10 == 0 AND length of digits >= 13
END
```
```php
function luhnOk(string $digits): bool
{
    $sum = 0;
    $reversed = strrev($digits);
    for ($i = 0, $len = strlen($reversed); $i < $len; $i++) {
        if (!ctype_digit($reversed[$i])) {        // CAST guard — fallible conversion not swallowed
            return false;
        }
        $n = (int) $reversed[$i];                 // CAST AS INT
        if ($i % 2 === 1) {                       // MOD
            $n *= 2;
        }
        if ($n > 9) {
            $n -= 9;
        }
        $sum += $n;
    }
    return $sum % 10 === 0 && strlen($digits) >= 13; // MOD, AND
}
```

### 4.6 Flow control

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if ($a) { … }` |
| `ELSEIF` | `elseif` | `ELSEIF b THEN …` → `elseif ($b) { … }` |
| `ELSE` | `else` | `ELSE …` → `else { … }` |
| `ENDIF` | `}` (close conditional) | `… ENDIF` → `… }` |
| `SWITCH` | `switch` | `SWITCH x` → `switch ($x) { … }` |
| `CASE` | `case` | `CASE 1: …` → `case 1: …;` |
| `DEFAULT` | `default` | `DEFAULT: …` → `default: …;` |
| `ENDCASE` | `}` (close switch) | `… ENDCASE` → `… }` |
| `MATCH` | `match` (8.0+) else `switch` | `MATCH s 200 -> "OK"` → `match ($s) { 200 => 'OK', … }` |
| `PATTERN` | `match` arm (8.0+) else `switch` case | `PATTERN 200 -> "OK"` → `200 => 'OK',` |
| `FOR` | `for` / `foreach` | `FOR each x IN xs` → `foreach ($xs as $x) { … }` |
| `ENDFOR` | `}` (close loop) | `… ENDFOR` → `… }` |
| `WHILE` | `while` | `WHILE more` → `while ($more) { … }` |
| `DO` | `do … while` body open | `DO … WHILE cond` → `do { … } while ($cond);` |
| `REPEAT` | `do` body open (paired with `UNTIL`) | `REPEAT … UNTIL done` → `do { … } while (!$done);` |
| `UNTIL` | `while(!cond)` loop tail | `… UNTIL done` → `… } while (!$done);` |
| `BREAK` | `break` | `BREAK` → `break;` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue;` |
| `RETURN` | `return` | `RETURN total` → `return $total;` |
| `EXIT` | `return` / `exit()` | `EXIT 1` → `exit(1);` |
| `CALL` | function/method call | `CALL handle(item)` → `handle($item);` |
| `YIELD` | `yield` | `YIELD line` → `yield $line;` |
| `USING` | `try`/`finally` disposal | `USING f = OPEN(...)` → `try { … } finally { fclose($f); }` |
| `TRY` | `try` | `TRY …` → `try { … }` |
| `CATCH` | `catch` | `CATCH e …` → `catch (\Throwable $e) { … }` |
| `FINALLY` | `finally` | `FINALLY …` → `finally { … }` |
| `THROW` | `throw` | `THROW err` → `throw $err;` |

**Example** — PHP has no `repeat/until` or `using`; the translator lowers them to `do/while` and
`try/finally` respectively.

```text
| `ENDFOR` | `}` (close loop) | `… ENDFOR` → `… }` |
| `WHILE` | `while` | `WHILE more` → `while ($more) { … }` |
| `DO` | `do … while` body open | `DO … WHILE cond` → `do { … } while ($cond);` |
| `REPEAT` | `do` body open (paired with `UNTIL`) | `REPEAT … UNTIL done` → `do { … } while (!$done);` |
| `UNTIL` | `while(!cond)` loop tail | `… UNTIL done` → `… } while (!$done);` |
| `BREAK` | `break` | `BREAK` → `break;` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue;` |
| `RETURN` | `return` | `RETURN total` → `return $total;` |
| `EXIT` | `return` / `exit()` | `EXIT 1` → `exit(1);` |
| `CALL` | function/method call | `CALL handle(item)` → `handle($item);` |
| `YIELD` | `yield` | `YIELD line` → `yield $line;` |
| `USING` | `try`/`finally` disposal | `USING f = OPEN(...)` → `try { … } finally { fclose($f); }` |
| `TRY` | `try` | `TRY …` → `try { … }` |
| `CATCH` | `catch` | `CATCH e …` → `catch (\Throwable $e) { … }` |
| `FINALLY` | `finally` | `FINALLY …` → `finally { … }` |
| `THROW` | `throw` | `THROW err` → `throw $err;` |

**Example** — PHP has no `repeat/until` or `using`; the translator lowers them to `do/while` and
`try/finally` respectively.

```text
```text
PROCEDURE process_batch(paths)
START
    buffer = ALLOCATE 1024 bytes
    LOCK lockFile
    FOR each path IN paths
        worker = COROUTINE that reads path and YIELDs each line
        WHILE worker has more
            line = AWAIT worker.next()
            CALL handle(line)
        SLEEP 50 ms
    UNLOCK lockFile
    DELETE buffer
END
```
```php
function processBatch(array $paths): void
{
    // ALLOCATE -> PHP manages memory; a fixed buffer is emulated with SplFixedArray when size matters.
    $buffer = new SplFixedArray(1024);

    // LOCK -> advisory file lock; the nearest portable primitive (no in-process mutex per request).
    $lock = fopen('batch.lock', 'c');
    flock($lock, LOCK_EX);

    foreach ($paths as $path) {
        // COROUTINE -> Fiber (8.1+); the suspendable reader yields one line at a time.
        $worker = new Fiber(function () use ($path): void {
            foreach (file($path, FILE_IGNORE_NEW_LINES) as $line) {
                Fiber::suspend($line); // YIELD
            }
        });

        // AWAIT -> PHP has no awaitable scheduler; the Fiber is driven synchronously.
        $line = $worker->start();
        while (!$worker->isTerminated()) {
            handle($line);
            $line = $worker->resume();
        }

        usleep(50_000); // SLEEP 50 ms
    }

    flock($lock, LOCK_UN); // UNLOCK
    fclose($lock);

    unset($buffer); // DELETE -> hand back to GC (no manual free in PHP)
}
```

### 4.8 Collections, math, caching

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `MAP` (transform) | `array_map` | `MAP xs to x*2` → `array_map(fn ($x) => $x * 2, $xs)` |
| `FILTER` | `array_filter` | `FILTER xs where x>0` → `array_filter($xs, fn ($x) => $x > 0)` |
| `SORT` | `usort` / `sort` | `SORT xs descending` → `usort($xs, fn ($a, $b) => $b <=> $a);` |
| `FIND` | loop / `array_find` (8.4) | `FIND first x where x>0` → `array_find($xs, fn ($x) => $x > 0)` |
| `GROUP` | fold into keyed array | `GROUP users by role` → `$g[$u->role][] = $u;` |
| `UNIQUE` | `array_unique` | `UNIQUE xs` → `array_unique($xs)` |
| `LINQ` | array-pipeline + reported | `LINQ select…where…` → `array_map(..., array_filter(...))` |
| `MATH` | `round`/`abs`/`max`… | `MATH max of xs` → `max($xs)` |
| `RANDOM` | `random_int` / CSPRNG | `RANDOM secure 16 bytes` → `bin2hex(random_bytes(16));` |
| `CACHE` | in-process array / APCu if declared | `CACHE get key` → `$cache[$key] ?? null` |

**Example** — `LINQ` has no PHP form; it is lowered to the native array-pipeline idiom and `CACHE`
defaults to an in-process store (no external cache unless declared).

```text
FUNCTION top_spenders(orders) -> ARRAY
START
    totals  = GROUP orders by customerId summing amount
    big     = FILTER totals where total > 10000
    ranked  = SORT big by total descending
    highest = MATH max of totals
    nonce   = RANDOM secure 8-byte hex
    CACHE set "top_spenders" = ranked
    RETURN MAP ranked to customerId
END
```
```php
/** @param list<Order> $orders @return list<string> */
function topSpenders(array $orders): array
{
    static $cache = [];                         // CACHE -> in-process store (no external service)

    $totals = [];
    foreach ($orders as $o) {                   // GROUP ... summing amount
        $totals[$o->customerId] = ($totals[$o->customerId] ?? 0) + $o->amount;
    }

    $big = array_filter($totals, fn ($t) => $t > 10000); // FILTER
    arsort($big);                                        // SORT by total desc

    $highest = max($totals);                    // MATH max
    $nonce   = bin2hex(random_bytes(8));        // RANDOM (CSPRNG)

    $cache['top_spenders'] = $big;              // CACHE set
    return array_keys($big);                    // MAP ranked -> customerId
}
```

### 4.9 GUI → HTML + CSS (only when `TARGET_UI_FRAMEWORK: HTML`)

PHP has no native GUI. When `HTML` is selected, **GUI is handled by HTML and CSS**: structural
control anchors become HTML elements, visual/styling anchors become CSS rules, and event anchors —
which have no server-side event loop — are interpreted as a request round-trip (form `POST`) or an
inline JS handler. The translator does not invent a desktop toolkit and will **not** choose HTML
silently. Because the mapping is plain HTML/CSS, the tables below list every GUI anchor without
per-anchor code examples. *(no native HTML element)* marks anchors that need JS or a component.

**Containers & controls → HTML**

| Anchor | HTML |
|---|---|
| `WINDOW` | page document |
| `DIALOG` | `<dialog>` |
| `PANEL` | `<div>` |
| `TAB` | `<section>` (tab panel) |
| `TABCONTROL` | `<div role="tablist">` + panels (CSS/JS) |
| `SPLITTER` | CSS `resize` / JS *(no native HTML element)* |
| `GROUPBOX` | `<fieldset>` + `<legend>` |
| `SCROLLAREA` | `<div style="overflow:auto">` |
| `BUTTON` | `<button>` |
| `SWITCH` | `<input type="checkbox">` (styled switch) |
| `TOGGLE` | `<input type="checkbox">` (styled toggle) |
| `LABEL` | `<label>` |
| `TEXTBOX` | `<input type="text">` |
| `INPUT` | `<input>` (synonym of `TEXTBOX`) |
| `TEXTAREA` | `<textarea>` |
| `DROPDOWN` | `<select>` |
| `COMBOBOX` | `<select>` / `<input list="…">` (synonym of `DROPDOWN`) |
| `LISTBOX` | `<select multiple>` |
| `LISTVIEW` | `<ul>` / `<table>` |
| `CHECKBOX` | `<input type="checkbox">` |
| `RADIOGROUP` | `<input type="radio">` group (shared `name`) |
| `SLIDER` | `<input type="range">` |
| `SPINNER` | `<input type="number">` |
| `NUMERIC` | `<input type="number">` |
| `DATEPICKER` | `<input type="date">` |
| `TABLE` | `<table>` |
| `DATAGRID` | `<table>` (synonym of `TABLE`) |
| `TREE` | nested `<ul>` / `<details>` |
| `TREEVIEW` | nested `<ul>` / `<details>` (synonym of `TREE`) |
| `IMAGE` | `<img>` |
| `PICTURE` | `<picture>` / `<img>` (synonym of `IMAGE`) |
| `PROGRESSBAR` | `<progress>` |
| `RICHTEXT` | `contenteditable` `<div>` / `<textarea>` + editor |
| `VIDEOPLAYER` | `<video>` |
| `SOUNDPLAYER` | `<audio>` |
| `MAP` | `<iframe>` / JS map *(no native HTML element)* |
| `CANVAS` | `<canvas>` |
| `WEBBROWSER` | `<iframe>` |
| `TOOLTIP` | `title` attribute |
| `MENU` | `<nav>` / `<menu>` |
| `MENUBAR` | `<nav>` / `<menu>` |
| `MENUITEM` | `<li>` / `<a>` |
| `CONTEXTMENU` | `oncontextmenu` JS handler *(no native HTML element)* |
| `TOOLBAR` | `<div role="toolbar">` |
| `STATUSBAR` | `<footer>` / `<div>` |
| `TRAYICON` | none — OS desktop feature *(no web equivalent)* |

**Styling → CSS**

| Anchor | CSS |# PHP — Engineer's Wiki
final class Reading
{
    public function __construct(
        public readonly string $sensorId,              // UUID -> string
        public readonly int $raw,                      // BYTE -> int, constrained 0..255 by contract
        public readonly string $temperature,           // DECIMAL -> bcmath string (exact, never float)
        public readonly int $price,                    // CURRENCY -> integer minor units (pence)
        public readonly DateTimeImmutable $capturedAt, // DATETIME
        public readonly ?string $note = null,          // NULLABLE -> ?string
    ) {}
}

/**
 * TUPLE -> PHP has no tuple type; returned as a positional array and consumed by destructuring.
 * @return array{0: string, 1: ?string}
 */
function split(string $full): array
{
    $parts = explode(' ', trim($full), 2);
    return [$parts[0], $parts[1] ?? null];
}
// usage: [$first, $last] = split($name);
```

### 4.5 Operators

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `=` | `=` | `x = 1` → `$x = 1;` |
| `ASSIGN` | `=` | `ASSIGN 1 to x` → `$x = 1;` |
| `==` | `==` (value equality) | `IF a == b` → `if ($a == $b)` |
| `===` | `===` (strict/identity) | `IF a === b` → `if ($a === $b)` |
| `!=` | `!=` | `IF a != b` → `if ($a != $b)` |
| `AND` | `&&` (or `&` bitwise) | `a AND b` → `$a && $b` |
| `OR` | `\|\|` (or `\|` bitwise) | `a OR b` → `$a \|\| $b` |
| `XOR` | `^` / `xor` | `a XOR b` → `$a ^ $b` |
| `NOT` | `!` (or `~` bitwise) | `NOT a` → `!$a` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `$mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `$mask >> 2` |
| `MOD` | `%` / `fmod()` | `n MOD 2` → `$n % 2` |
| `EXP` | `**` | `x EXP 2` → `$x ** 2` |
| `CAST` | cast / parse, with guard | `CAST(s AS INT)` → `(int) $s` (guarded) |

**Example**

```text
FUNCTION luhn_ok(digits: STRING) -> BOOLEAN
START
    sum = 0
    FOR each d AT index i IN digits reversed
        n = CAST(d AS INT)
        IF i MOD 2 == 1 THEN n = n EXP 1 * 2
        IF n > 9 THEN n = n - 9
        sum = sum + n
    RETURN sum MOD 10 == 0 AND length of digits >= 13
END
```
```php
function luhnOk(string $digits): bool
{
    $sum = 0;
    $reversed = strrev($digits);
    for ($i = 0, $len = strlen($reversed); $i < $len; $i++) {
        if (!ctype_digit($reversed[$i])) {        // CAST guard — fallible conversion not swallowed
            return false;
        }
        $n = (int) $reversed[$i];                 // CAST AS INT
        if ($i % 2 === 1) {                       // MOD
            $n *= 2;
        }
        if ($n > 9) {
            $n -= 9;
        }
        $sum += $n;
    }
    return $sum % 10 === 0 && strlen($digits) >= 13; // MOD, AND
}
```

### 4.6 Flow control

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if ($a) { … }` |
| `ELSEIF` | `elseif` | `ELSEIF b THEN …` → `elseif ($b) { … }` |
| `ELSE` | `else` | `ELSE …` → `else { … }` |
| `ENDIF` | `}` (close conditional) | `… ENDIF` → `… }` |
| `SWITCH` | `switch` | `SWITCH x` → `switch ($x) { … }` |
| `CASE` | `case` | `CASE 1: …` → `case 1: …;` |
| `DEFAULT` | `default` | `DEFAULT: …` → `default: …;` |
| `ENDCASE` | `}` (close switch) | `… ENDCASE` → `… }` |
| `MATCH` | `match` (8.0+) else `switch` | `MATCH s 200 -> "OK"` → `match ($s) { 200 => 'OK', … }` |
| `PATTERN` | `match` arm (8.0+) else `switch` case | `PATTERN 200 -> "OK"` → `200 => 'OK',` |
| `FOR` | `for` / `foreach` | `FOR each x IN xs` → `foreach ($xs as $x) { … }` |
| `ENDFOR` | `}` (close loop) | `… ENDFOR` → `… }` |
| `WHILE` | `while` | `WHILE more` → `while ($more) { … }` |
| `DO` | `do … while` body open | `DO … WHILE cond` → `do { … } while ($cond);` |
| `REPEAT` | `do` body open (paired with `UNTIL`) | `REPEAT … UNTIL done` → `do { … } while (!$done);` |
| `UNTIL` | `while(!cond)` loop tail | `… UNTIL done` → `… } while (!$done);` |
| `BREAK` | `break` | `BREAK` → `break;` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue;` |
| `RETURN` | `return` | `RETURN total` → `return $total;` |
| `EXIT` | `return` / `exit()` | `EXIT 1` → `exit(1);` |
| `CALL` | function/method call | `CALL handle(item)` → `handle($item);` |
| `YIELD` | `yield` | `YIELD line` → `yield $line;` |
| `USING` | `try`/`finally` disposal | `USING f = OPEN(...)` → `try { … } finally { fclose($f); }` |
| `TRY` | `try` | `TRY …` → `try { … }` |
| `CATCH` | `catch` | `CATCH e …` → `catch (\Throwable $e) { … }` |
| `FINALLY` | `finally` | `FINALLY …` → `finally { … }` |
| `THROW` | `throw` | `THROW err` → `throw $err;` |

**Example** — PHP has no `repeat/until` or `using`; the translator lowers them to `do/while` and
`try/finally` respectively.

```text
|---|---|
| `COLOUR` | `color` |
| `FORECOLOUR` | `color` |
| `BACKCOLOUR` | `background-color` |
| `BACKIMAGE` | `background-image` |
| `FONT` | `font-family` / `font-size` / `font-weight` |
| `ALIGN` | `text-align` / flex alignment |
| `BORDER` | `border` |
| `PADDING` | `padding` |
| `MARGIN` | `margin` |
| `WIDTH` | `width` |
| `HEIGHT` | `height` |
| `VISIBILITY` | `visibility` (hidden) / `display: none` (collapse) |
| `DIRECTION` | `direction` (`ltr`/`rtl`) |
| `CURSOR` | `cursor` |
| `PARENT` | DOM nesting / containing element |

**Transforms → CSS** (`transform`)

| Anchor | CSS |
|---|---|
| `ROTATE` | `transform: rotate()` |
| `TRANSLATE` | `transform: translate()` — GUI move, **not** localization `TRANSLATE` |

**Layering → CSS** (`z-index`; plain stacking is inferred from source order)

| Anchor | CSS |
|---|---|
| `BRINGTOFRONT` | higher `z-index` / append later in the DOM |
| `SENDTOBACK` | lower `z-index` |

**Events → request round-trip / JS** (PHP renders markup server-side; interactivity is a form
`POST` or a client `on…` handler)

| Anchor | Web mapping |
|---|---|
| `WHEN_CLICKED` | form `POST` / `onclick` (defaults to left) |
| `LEFTCLICK` | `onclick` |
| `RIGHTCLICK` | `oncontextmenu` |
| `DOUBLECLICK` | `ondblclick` |
| `MOUSEMOVE` | `onmousemove` |
| `MOUSEENTER` | `onmouseenter` |
| `MOUSEEXIT` | `onmouseleave` |
| `KEYPRESS` | `onkeydown` |
| `WHENSCROLL` | `onscroll` |
| `WHENRESIZE` | `onresize` |
| `WHENDRAG` | `ondragstart` |
| `WHENDROP` | `ondrop` |
| `WHENLOADED` | page load / `DOMContentLoaded` |
| `WHENCLOSED` | `onbeforeunload` |
| `WHENCHANGED` | `onchange` / `oninput` |
| `WHENSELECTED` | `onchange` (on `<select>`) |
| `RAISE` | `dispatchEvent` (JS) |
| `EVENT` | `addEventListener` / custom event |

### 4.10 Files, directories & network

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `FILE` | `fopen` (or `file_get_contents`) | `FILE "a.txt"` → `$f = fopen('a.txt', 'rb');` |
| `OPEN` | `fopen` (or `file_get_contents`) | `OPEN "a.txt" FOR READ` → `$f = fopen('a.txt', 'rb');` |
| `CLOSE` | `fclose` | `CLOSE f` → `fclose($f);` |
| `READ` | `fread`/`fgets`/`stream_get_contents` | `READ all of f` → `stream_get_contents($f)` |
| `WRITE` | `fwrite` | `WRITE line to f` → `fwrite($f, $line);` |
| `EOF` | `feof` | `WHILE NOT EOF f` → `while (!feof($f))` |
| `PRINT` | `echo` | `PRINT msg` → `echo $msg;` |
| `FILE.EXISTS` | `file_exists` | `FILE.EXISTS "a.txt"` → `file_exists('a.txt')` |
| `FILE.COPY` | `copy` | `FILE.COPY a TO b` → `copy('a', 'b');` |
| `FILE.MOVE` | `rename` | `FILE.MOVE a TO b` → `rename('a', 'b');` |
| `FILE.DELETE` | `unlink` | `FILE.DELETE "a.txt"` → `unlink('a.txt');` |
| `DIRECTORY.CREATE` | `mkdir` | `DIRECTORY.CREATE "/d"` → `mkdir('/d', recursive: true);` |
| `DIRECTORY.DELETE` | `rmdir` | `DIRECTORY.DELETE "/d"` → `rmdir('/d');` |
| `DIRECTORY.LIST` | `scandir` | `DIRECTORY.LIST "/d"` → `scandir('/d')` |
| `NETWORK.REQUEST` | stream context request | `NETWORK.REQUEST url` → `file_get_contents($url, false, $ctx)` |
| `NETWORK.RESPONSE` | stream response body/status | `NETWORK.RESPONSE` → `$body = stream_get_contents($s);` |
| `NETWORK.HEADERS` | `get_headers` | `NETWORK.HEADERS url` → `get_headers($url)` |
| `SOCKET.CONNECT` | `stream_socket_client` | `SOCKET.CONNECT host:port` → `stream_socket_client("tcp://$host:$port")` |
| `SOCKET.SEND` | `fwrite` on socket | `SOCKET.SEND data` → `fwrite($sock, $data);` |
| `SOCKET.RECEIVE` | `fread` on socket | `SOCKET.RECEIVE 1024` → `fread($sock, 1024)` |# PHP — Engineer's Wiki
final class Reading
{
    public function __construct(
        public readonly string $sensorId,              // UUID -> string
        public readonly int $raw,                      // BYTE -> int, constrained 0..255 by contract
        public readonly string $temperature,           // DECIMAL -> bcmath string (exact, never float)
        public readonly int $price,                    // CURRENCY -> integer minor units (pence)
        public readonly DateTimeImmutable $capturedAt, // DATETIME
        public readonly ?string $note = null,          // NULLABLE -> ?string
    ) {}
}

/**
 * TUPLE -> PHP has no tuple type; returned as a positional array and consumed by destructuring.
 * @return array{0: string, 1: ?string}
 */
function split(string $full): array
{
    $parts = explode(' ', trim($full), 2);
    return [$parts[0], $parts[1] ?? null];
}
// usage: [$first, $last] = split($name);
```

### 4.5 Operators

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `=` | `=` | `x = 1` → `$x = 1;` |
| `ASSIGN` | `=` | `ASSIGN 1 to x` → `$x = 1;` |
| `==` | `==` (value equality) | `IF a == b` → `if ($a == $b)` |
| `===` | `===` (strict/identity) | `IF a === b` → `if ($a === $b)` |
| `!=` | `!=` | `IF a != b` → `if ($a != $b)` |
| `AND` | `&&` (or `&` bitwise) | `a AND b` → `$a && $b` |
| `OR` | `\|\|` (or `\|` bitwise) | `a OR b` → `$a \|\| $b` |
| `XOR` | `^` / `xor` | `a XOR b` → `$a ^ $b` |
| `NOT` | `!` (or `~` bitwise) | `NOT a` → `!$a` |
| `SHIFTLEFT` | `<<` | `mask SHIFTLEFT 2` → `$mask << 2` |
| `SHIFTRIGHT` | `>>` | `mask SHIFTRIGHT 2` → `$mask >> 2` |
| `MOD` | `%` / `fmod()` | `n MOD 2` → `$n % 2` |
| `EXP` | `**` | `x EXP 2` → `$x ** 2` |
| `CAST` | cast / parse, with guard | `CAST(s AS INT)` → `(int) $s` (guarded) |

**Example**

```text
FUNCTION luhn_ok(digits: STRING) -> BOOLEAN
START
    sum = 0
    FOR each d AT index i IN digits reversed
        n = CAST(d AS INT)
        IF i MOD 2 == 1 THEN n = n EXP 1 * 2
        IF n > 9 THEN n = n - 9
        sum = sum + n
    RETURN sum MOD 10 == 0 AND length of digits >= 13
END
```
```php
function luhnOk(string $digits): bool
{
    $sum = 0;
    $reversed = strrev($digits);
    for ($i = 0, $len = strlen($reversed); $i < $len; $i++) {
        if (!ctype_digit($reversed[$i])) {        // CAST guard — fallible conversion not swallowed
            return false;
        }
        $n = (int) $reversed[$i];                 // CAST AS INT
        if ($i % 2 === 1) {                       // MOD
            $n *= 2;
        }
        if ($n > 9) {
            $n -= 9;
        }
        $sum += $n;
    }
    return $sum % 10 === 0 && strlen($digits) >= 13; // MOD, AND
}
```

### 4.6 Flow control

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `IF` | `if` | `IF a THEN …` → `if ($a) { … }` |
| `ELSEIF` | `elseif` | `ELSEIF b THEN …` → `elseif ($b) { … }` |
| `ELSE` | `else` | `ELSE …` → `else { … }` |
| `ENDIF` | `}` (close conditional) | `… ENDIF` → `… }` |
| `SWITCH` | `switch` | `SWITCH x` → `switch ($x) { … }` |
| `CASE` | `case` | `CASE 1: …` → `case 1: …;` |
| `DEFAULT` | `default` | `DEFAULT: …` → `default: …;` |
| `ENDCASE` | `}` (close switch) | `… ENDCASE` → `… }` |
| `MATCH` | `match` (8.0+) else `switch` | `MATCH s 200 -> "OK"` → `match ($s) { 200 => 'OK', … }` |
| `PATTERN` | `match` arm (8.0+) else `switch` case | `PATTERN 200 -> "OK"` → `200 => 'OK',` |
| `FOR` | `for` / `foreach` | `FOR each x IN xs` → `foreach ($xs as $x) { … }` |
| `ENDFOR` | `}` (close loop) | `… ENDFOR` → `… }` |
| `WHILE` | `while` | `WHILE more` → `while ($more) { … }` |
| `DO` | `do … while` body open | `DO … WHILE cond` → `do { … } while ($cond);` |
| `REPEAT` | `do` body open (paired with `UNTIL`) | `REPEAT … UNTIL done` → `do { … } while (!$done);` |
| `UNTIL` | `while(!cond)` loop tail | `… UNTIL done` → `… } while (!$done);` |
| `BREAK` | `break` | `BREAK` → `break;` |
| `CONTINUE` | `continue` | `CONTINUE` → `continue;` |
| `RETURN` | `return` | `RETURN total` → `return $total;` |
| `EXIT` | `return` / `exit()` | `EXIT 1` → `exit(1);` |
| `CALL` | function/method call | `CALL handle(item)` → `handle($item);` |
| `YIELD` | `yield` | `YIELD line` → `yield $line;` |
| `USING` | `try`/`finally` disposal | `USING f = OPEN(...)` → `try { … } finally { fclose($f); }` |
| `TRY` | `try` | `TRY …` → `try { … }` |
| `CATCH` | `catch` | `CATCH e …` → `catch (\Throwable $e) { … }` |
| `FINALLY` | `finally` | `FINALLY …` → `finally { … }` |
| `THROW` | `throw` | `THROW err` → `throw $err;` |

**Example** — PHP has no `repeat/until` or `using`; the translator lowers them to `do/while` and
`try/finally` respectively.

```text
| `SOCKET.CLOSE` | `fclose` on socket | `SOCKET.CLOSE` → `fclose($sock);` |
| `PING` | TCP-connect probe (no portable ICMP) | `PING host` → `@fsockopen($host, 443, …)` |
| `URL` | `parse_url` / `http_build_query` | `URL parse u` → `parse_url($u)` |
| `CURL` | `curl_*` / HTTP streams | `CURL GET url` → `curl_init($url); … curl_exec($ch);` |

**Example** — `PING` has no portable ICMP API in PHP, so the reasonable interpretation is a
TCP-connect reachability probe.

```text
PROCEDURE backup(src)
START
    IF FILE.EXISTS src THEN FILE.COPY src TO src + ".bak"
    DIRECTORY.CREATE "/var/backups/today"
    IF PING "mirror.example.com" THEN
        CURL PUT "https://mirror.example.com/upload" with body READ of src
END
```
```php
function backup(string $src): void
{
    if (file_exists($src)) {                          // FILE.EXISTS
        copy($src, $src . '.bak');                    // FILE.COPY
    }
    if (!is_dir('/var/backups/today')) {
        mkdir('/var/backups/today', recursive: true); // DIRECTORY.CREATE
    }

    // PING -> no portable ICMP from PHP; nearest reasonable check is a TCP-connect probe.
    $probe = @fsockopen('mirror.example.com', 443, $errno, $errstr, 2.0);
    if ($probe !== false) {
        fclose($probe);
        $ch = curl_init('https://mirror.example.com/upload'); // CURL PUT
        curl_setopt_array($ch, [
            CURLOPT_PUT => true,
            CURLOPT_INFILE => fopen($src, 'rb'),       // READ of src
            CURLOPT_RETURNTRANSFER => true,
        ]);
        curl_exec($ch);
        curl_close($ch);
    }
}
```

### 4.11 Database (`DATABASE.*`)

Requires `DATABASE_PROVIDER` before any SQL/connection code. PHP idiom is **PDO** with prepared
statements.

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `DATABASE.CONNECT` | `new PDO(…)` | `DATABASE.CONNECT` → `$pdo = new PDO($dsn, $u, $p);` |
| `DATABASE.DISCONNECT` | drop the handle | `DATABASE.DISCONNECT` → `$pdo = null;` |
| `DATABASE.QUERY` | prepare/execute/fetch | `DATABASE.QUERY users WHERE email=e` → prepared `SELECT` |
| `DATABASE.INSERT` | prepared `INSERT` | `DATABASE.INSERT into orders` → prepared `INSERT INTO orders ( … )` |
| `DATABASE.UPDATE` | prepared `UPDATE` | `DATABASE.UPDATE customers` → prepared `UPDATE customers SET … WHERE id=:id` |
| `DATABASE.DELETE` | prepared `DELETE` | `DATABASE.DELETE user id` → prepared `DELETE … WHERE id=:id` |
| `DATABASE.BEGIN` | `beginTransaction` | `DATABASE.BEGIN` → `$pdo->beginTransaction();` |
| `DATABASE.COMMIT` | `commit` | `DATABASE.COMMIT` → `$pdo->commit();` |
| `DATABASE.ROLLBACK` | `rollBack` | `DATABASE.ROLLBACK` → `$pdo->rollBack();` |
| `DATABASE.CREATE` | dialect `CREATE DATABASE` DDL | `DATABASE.CREATE shop` → `CREATE DATABASE shop;` |
| `DATABASE.DROP` | dialect `DROP DATABASE` DDL | `DATABASE.DROP shop` → `DROP DATABASE shop;` |
| `DATABASE.TABLE.CREATE` | dialect `CREATE TABLE` DDL | `DATABASE.TABLE.CREATE users` → `CREATE TABLE users ( … )` |
| `DATABASE.TABLE.DROP` | dialect `DROP TABLE` DDL | `DATABASE.TABLE.DROP users` → `DROP TABLE users;` |
| `DATABASE.TABLE.KEY` | `PRIMARY KEY` constraint | `DATABASE.TABLE.KEY id` → `PRIMARY KEY (id)` |
| `DATABASE.TABLE.FOREIGNKEY` | `FOREIGN KEY … REFERENCES` constraint | `DATABASE.TABLE.FOREIGNKEY userId -> users(id)` → `FOREIGN KEY (user_id) REFERENCES users(id)` |
| `DATABASE.TABLE.UNIQUE` | `UNIQUE` constraint | `DATABASE.TABLE.UNIQUE email` → `UNIQUE (email)` |
| `DATABASE.TABLE.CHECK` | `CHECK` constraint | `DATABASE.TABLE.CHECK amount > 0` → `CHECK (amount > 0)` |
| `DATABASE.TABLE.DEFAULT` | column `DEFAULT` clause | `DATABASE.TABLE.DEFAULT status "new"` → `status VARCHAR(…) DEFAULT 'new'` |
| `DATABASE.TABLE.INDEX` | `CREATE INDEX` | `DATABASE.TABLE.INDEX email` → `CREATE INDEX … ON users (email)` |
| `DATABASE.VIEW.CREATE` | `CREATE VIEW` | `DATABASE.VIEW.CREATE active` → `CREATE VIEW active AS …` |
| `DATABASE.VIEW.DROP` | `DROP VIEW` | `DATABASE.VIEW.DROP active` → `DROP VIEW active;` |
| `DATABASE.STOREDPROCEDURE` | `CALL`/provider syntax | `…STOREDPROCEDURE p(x)` → `CALL p(:x)` |

**Example**

```text
// DATABASE_PROVIDER : postgresql
PROCEDURE place_order(customerId, amount)
START
    DATABASE.BEGIN
    TRY
        DATABASE.INSERT into orders (customerId, amount)
        DATABASE.UPDATE customers SET lastOrderAt = now WHERE id = customerId
        DATABASE.COMMIT
    CATCH e
        DATABASE.ROLLBACK
        THROW e
    END TRY
END
```
```php
// DATABASE_PROVIDER : postgresql  ->  pdo_pgsql
function placeOrder(PDO $pdo, int $customerId, int $amount): void
{
    $pdo->beginTransaction();                                   // DATABASE.BEGIN
    try {
        $pdo->prepare('INSERT INTO orders (customer_id, amount) VALUES (:c, :a)')
            ->execute(['c' => $customerId, 'a' => $amount]);    // DATABASE.INSERT (parameterized)
        $pdo->prepare('UPDATE customers SET last_order_at = NOW() WHERE id = :id')
            ->execute(['id' => $customerId]);                   // DATABASE.UPDATE
        $pdo->commit();                                         // DATABASE.COMMIT
    } catch (\Throwable $e) {
        $pdo->rollBack();                                       // DATABASE.ROLLBACK
        throw $e;
    }
}
```

### 4.12 Security & data operations (`references/security.md`)

Security is engineer-owned: the translator implements the named mechanism and **never invents**
auth, password, token, or session policy. Under-specified security pauses at Step 3.3.

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `SANITIZE` | target-specific encoder/guard (qualifier picks the form) | HTML → `htmlspecialchars($s, ENT_QUOTES \| ENT_SUBSTITUTE, 'UTF-8')`; SQL → prepared statement, never concat; FILENAME → `basename($n);` + allow-list |
| `ASSUME_SANITIZED` | suppress inferred cleaning (recorded) | `ASSUME_SANITIZED s` → `// trusted (report note)` |
| `ASSUME_VALIDATED` | suppress inferred validation (recorded) | `ASSUME_VALIDATED x` → `// trusted (report note)` |
| `VALIDATE` | `filter_var(…)` / rule guard (form named in prose) | `VALIDATE(e, "EMAIL")` → `filter_var($e, FILTER_VALIDATE_EMAIL)`; `VALIDATE the string strNumber as a telephone number` → pattern/`preg_match` guard |
| `HASH` | `password_hash` (algorithm named in prose) | `HASH pw WITH bcrypt` → `password_hash($pw, PASSWORD_BCRYPT)`; `HASH the file bytes with sha256` → `hash('sha256', $bytes)` |
| `ENCRYPT` | `sodium_*`/`openssl_*` (named algo) | `ENCRYPT d WITH …` → `sodium_crypto_secretbox($d, $nonce, $key)` |
| `DECRYPT` | `sodium_*`/`openssl_*` (named algo) | `DECRYPT d WITH …` → `sodium_crypto_secretbox_open($c, $nonce, $key)` |
| `SIGN` | `sodium_*`/`hash_hmac` (named algo) | `SIGN m WITH …` → `hash_hmac('sha256', $m, $key)` |
| `VERIFY` | `sodium_*`/`hash_equals` (constant-time) | `VERIFY m, sig` → `hash_equals($expected, $sig)` |
| `TOKEN` | `random_bytes`-based | `TOKEN 32` → `bin2hex(random_bytes(32))` |
| `SECRET` | retrieved, never logged | `SECRET "API_KEY"` → `getenv('API_KEY');` |
| `PRECONDITIONS` | entry guard clauses | `PRECONDITIONS x>0` → `if ($x <= 0) throw …;` |
| `POSTCONDITIONS` | pre-return checks | `POSTCONDITIONS r != null` → `assert($r !== null);` before `return` |
| `INVARIANTS` | asserted loop/state conditions | `INVARIANTS total >= 0` → `assert($total >= 0);` |

**Example**

```text
FUNCTION register(email: STRING, password: STRING) -> STRING
PRECONDITIONS email is not empty, password length >= 12
START
    IF NOT VALIDATE(email, "EMAIL") THEN THROW "bad email"
    hash  = HASH password WITH bcrypt
    token = TOKEN 32
    // store hash + token ...
    RETURN token
END
```
```php
function register(string $email, string $password): string
{
    // PRECONDITIONS -> entry guard clauses
    if ($email === '' || strlen($password) < 12) {
        throw new InvalidArgumentException('email/password required');
    }
    if (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {  // VALIDATE EMAIL
        throw new InvalidArgumentException('bad email');
    }

    $hash  = password_hash($password, PASSWORD_BCRYPT);          // HASH WITH bcrypt
    $token = bin2hex(random_bytes(32));                         // TOKEN (CSPRNG), never logged
    // persist $hash + $token via a prepared statement …
    return $token;
}
```

### 4.13 Diagnostics, serialization, environment & localization

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `LOG` | `error_log` (severity from context) | `LOG warn "retry"` → `error_log('[warning] retry');` |
| `ERRORHANDLER` | `set_error_handler` / `set_exception_handler` | `ERRORHANDLER h` → `set_exception_handler($h);` |
| `SERIALIZE` | `json_encode` (error-wrapped) | `SERIALIZE order AS JSON` → `json_encode($order, JSON_THROW_ON_ERROR)` |
| `DESERIALIZE` | `json_decode` (error-wrapped) | `DESERIALIZE s AS JSON` → `json_decode($s, true, 512, JSON_THROW_ON_ERROR)` |
| `ENV` | `getenv` / `$_ENV` | `ENV "APP_CONFIG"` → `getenv('APP_CONFIG')` |
| `TRANSLATE` | `gettext` / `ext-intl` (localization, not GUI move) | `TRANSLATE "hello"` → `gettext('hello')` |
| `LOCALIZE` | `ext-intl` formatters | `LOCALIZE total FOR "en_GB"` → `new NumberFormatter('en_GB', …)` |
| `COMPRESS` | `gzencode` (named algo) | `COMPRESS data gzip` → `gzencode($data)` |
| `DECOMPRESS` | `gzdecode` (named algo) | `DECOMPRESS data gzip` → `gzdecode($data)` |
| `ARCHIVE` | `ZipArchive`/`PharData` (sanitize paths) | `ARCHIVE files INTO "out.zip"` → `new ZipArchive(); …` |

**Example**

```text
PROCEDURE export_report(order)
START
    locale  = ENV "APP_LOCALE"
    payload = SERIALIZE order AS JSON
    COMPRESS payload gzip INTO "report.json.gz"
    label   = LOCALIZE order.total AS CURRENCY FOR locale
    LOG info "exported"
END
```
```php
function exportReport(Order $order): void
{
    $locale  = getenv('APP_LOCALE') ?: 'en_GB';                  // ENV (reasonable default if unset)
    $payload = json_encode($order, JSON_THROW_ON_ERROR);         // SERIALIZE AS JSON
    file_put_contents('report.json.gz', gzencode($payload));     // COMPRESS gzip

    $fmt   = new NumberFormatter($locale, NumberFormatter::CURRENCY); // LOCALIZE
    $label = $fmt->formatCurrency($order->total / 100, 'GBP');

    error_log('[info] exported');                                // LOG info
}
```

### 4.14 Web application & services

Realized **only when explicitly present** — never auto-added — and need a declared
framework/mechanism or they pause at Step 3.3. The example assumes a routing framework and PSR-15
are declared.

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `ENDPOINT` | handler bound to method+path | `ENDPOINT GET "/users" -> list` → `#[Route('/users', methods: ['GET'])]` |
| `ROUTE` | handler bound to method+path | `ROUTE GET "/users" -> list` → `#[Route('/users', methods: ['GET'])]` |
| `MIDDLEWARE` | PSR-15 middleware | `MIDDLEWARE Auth` → `final class Auth implements MiddlewareInterface { … }` |
| `RPC` | gRPC/JSON-RPC/SOAP (declared contract) | `RPC call Orders.Get` → declared RPC client call |
| `EMAIL` | declared mail transport | `EMAIL to user "Welcome"` → `$mailer->send(...);` |
| `SESSION` | `session_*` / declared store | `SESSION.set "userId" = id` → `$_SESSION['userId'] = $id;` |

**Example**

```text
// USES PRIVATE Psr\Http\Server\MiddlewareInterface
ENDPOINT GET "/users/{id}" -> show
MIDDLEWARE Auth on ENDPOINT show
FUNCTION show(id) START RETURN repo.find(id) END
```
```php
use Psr\Http\Server\MiddlewareInterface;

final class UserController
{
    public function __construct(private readonly UserRepository $repo) {}

    #[Route('/users/{id}', methods: ['GET'])]    // ENDPOINT GET
    public function show(string $id): Response
    {
        return new JsonResponse($this->repo->find($id));
    }
}

final class Auth implements MiddlewareInterface   // MIDDLEWARE
{
    public function process(ServerRequestInterface $req, RequestHandlerInterface $next): ResponseInterface
    {
        // authenticate, then hand off:
        return $next->handle($req);
    }
}
```

### 4.15 Metadata & comments

| Anchor | PHP mapping | Usage — UAB → PHP |
|---|---|---|
| `//` / `/* */` | preserved verbatim as comments | `// running total` → `// running total` |
| `LISTOFVARIABLES` | pre-declared typed locals | `LISTOFVARIABLES { total: INT }` → `$total = 0;` |

**Example**

```text
PROCEDURE summarize(items)
START
    LISTOFVARIABLES { total: INT, name: STRING }
    // total accumulates the running sum
    FOR each item IN items
        total = total + item.value
    PRINT total
END
```
```php
function summarize(array $items): void
{
    // LISTOFVARIABLES -> typed locals pre-declared per PHP idiom
    $total = 0;
    $name  = '';

    // total accumulates the running sum   (comment preserved verbatim)
    foreach ($items as $item) {
        $total += $item->value;
    }
    echo $total; // PRINT
}
```

---

## 5. Capstone example — anchors + natural language → PHP

A small blueprint. The **anchors** (`MODULE`, `RECORD`, `FUNCTION`, `START`/`END`) fix the
skeleton; the **natural language** inside `START…END` defines behavior; the newer anchors
(`RECORD`, `CURRENCY`, `LOCALIZE`) drive idiomatic, version-aware PHP.

```text
/*
 ============================================================
 TARGET_LANGUAGE         : PHP
 TARGET_PLATFORM         : linux
 TARGET_LANGUAGE_VERSION : 8.1
 NAMING_CONVENTIONS      : camelCase
 ============================================================
*/

MODULE "Pricing"

    RECORD LineItem { name: STRING, quantity: INT, unitPrice: CURRENCY }

    FUNCTION formatTotal(items)
    START
        Sum quantity * unitPrice across all items.
        Keep the currency math exact — never use floating point for money.
        LOCALIZE the total as a currency string for the "en_GB" locale and return it.
    END

END MODULE
```

```php
<?php

declare(strict_types=1);

/** RECORD -> readonly value object; CURRENCY held as integer minor units (pence). */
final class LineItem
{
    public function __construct(
        public readonly string $name,
        public readonly int $quantity,
        public readonly int $unitPrice, // minor units, never float
    ) {}
}

/**
 * @param list<LineItem> $items
 */
function formatTotal(array $items): string
{
    // Exact integer math for money — no floating point.
    $totalMinor = 0;
    foreach ($items as $item) {
        $totalMinor += $item->quantity * $item->unitPrice;
    }

    // LOCALIZE -> ext-intl NumberFormatter for the en_GB locale.
    $formatter = new NumberFormatter('en_GB', NumberFormatter::CURRENCY);
    return $formatter->formatCurrency($totalMinor / 100, 'GBP');
}
```

What the translator inferred without pausing: the loop body, the running total, the
minor-units representation of `CURRENCY`, and the `NumberFormatter` for `LOCALIZE`. What it
would flag in the report: `CURRENCY` stored as integer pence (overridable), and that
`LOCALIZE` needs `ext-intl`.

---

## 6. What makes PHP pause (Step 3.3)

The material-ambiguity checkpoint triggers when an unspecified detail would materially change
the output. On PHP, the common triggers are:

- **Runtime context unclear** — the blueprint touches request/response globals, sessions,
  cookies, or CLI args but doesn't say CLI vs web SAPI.
- **GUI anchors with no `TARGET_UI_FRAMEWORK`** — it will not default to HTML.
- **Database intent with no `DATABASE_PROVIDER`**, or a non-standard driver with no
  `DATABASE_DRIVER`.
- **Security-sensitive intent without a mechanism** — "store password securely", session
  policy, token signing, encryption with no algorithm/key policy.
- **Serialization/compression format unspecified** when it changes behavior.
- **A capability needs a dependency** that isn't declared and has no stdlib equivalent.

---