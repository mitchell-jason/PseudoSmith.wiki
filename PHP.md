# PHP — Engineer's Wiki

> Derived from `[references/platforms/php.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/platforms/php.md)`, `[references/anchors.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/anchors.md)`,
> `[references/core-language.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/core-language.md)`, `[references/security.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/security.md)`, and `[references/header-schema.md](https://github.com/mitchell-jason/PseudoSmith/blob/main/PsuedoSmith/references/header-schema.md)`.
> This page is for software engineers writing blueprints; it is **not** loaded at translation time. If it
> conflicts with those references, the references win.

---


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

## 7. Source references

- `references/platforms/php.md` — normative PHP rules (the authority for this page).
- `references/anchors.md` — anchor definitions and target-mapping rules.
- `references/core-language.md` — scope fidelity, inference, dependency, database/UI scope.
- `references/security.md` — `SANITIZE`, `VALIDATE`, security-operation policy.
- `references/header-schema.md` — header field definitions and defaults.

Companion wiki pages (PHP has no native GUI — the GUI anchors in §4.9 map to markup and styling):

- [HTML](../frameworks/html.md) — control → markup mapping (host-agnostic; used by PHP GUI).
- [CSS](../frameworks/css.md) — styling / transform / layering → CSS mapping (host-agnostic).