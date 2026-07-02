# Structural Anchors

Anchors define the skeleton of the system. Natural language fills in behavior.

## Anchor Recognition and Natural-Language Binding

UAB is not a strict parser language. It is a structured intent format that combines
capitalized structural anchors with free-form natural language.

Canonical anchors are capitalized reserved terms such as `BUTTON`, `CLASS`, `FUNCTION`,
`DATABASE.QUERY`, `WIDTH`, `HEIGHT`, `FONT`, `WHEN_CLICKED`, and similar entries listed in
this reference.

Anchors may appear at the start, middle, or end of a statement. They do not need to be
line-leading tokens. The translator should interpret the engineer's intent from the full
statement, nearby block structure, and surrounding natural language.

A capitalized token that matches a canonical anchor is treated as an anchor by default, unless the surrounding statement structure and natural language make it clear it's being used as prose — in which case interpret it as prose and, if the resolution is non-trivial, record it in Decisions/Inferences.

Lowercase words that resemble anchors are not automatically structural anchors. They may be
ordinary natural language and should be interpreted from context.

For example, these two forms express the same UI intent:

```text
BUTTON
START
WIDTH: 120px
HEIGHT: 10px
with the caption of "Hello World" with bold FONT in black
END
```

```
Create a BUTTON with a Width of 120 px and Height of 10px with bold black font and the words
"Hello World"
```

In both cases, the translator should generate a button with width 120px, height 10px,
caption/text "Hello World", bold font styling, and black foreground text, assuming the
selected UI framework supports those properties.

Anchor recognition does not apply inside quoted strings unless the surrounding statement
clearly treats the quoted value as pseudo-code. For example, `"BUTTON"` as a caption should
not create a button by itself.

This prevents mistakes like:

LABEL with the text "Click the BUTTON to continue"

The word BUTTON inside the label text should remain text, not become a new control.

The translator should prefer semantic interpretation over rigid token placement. If a
capitalized anchor appears in natural language, bind it to the nearest relevant subject,
block, control, function, module, or operation.

If two or more interpretations are plausible and the choice materially affects architecture,
public interfaces, persistence, security behavior, dependencies, platform compatibility, or
UI framework behavior, trigger the material ambiguity checkpoint. Otherwise, use the most
reasonable interpretation and record non-trivial inferences in the Implementation Report.

## Organization and Dependencies

| Category | Anchors |
|---|---|
| Organization | `MODULE`, `NAMESPACE`, `USES`, `DEPENDS_ON` |
| Blocks | `START`, `END` |

Rules:

- `MODULE` defines a compilation unit or logical module.
- `NAMESPACE` defines a language-level namespace/package. It does not automatically define
  physical directories unless the blueprint or target language requires that.
- `USES` declares a dependency. Standard library use does not need `USES`; third-party use does.
- `DEPENDS_ON` declares an explicit injected dependency or service relationship. Generate
  constructor injection, parameters, fields, or interface references appropriate to the target
  language and blueprint style.
  
The translator recognizes paired block delimiters in any of these equivalent forms: <ANCHOR> START … END, <ANCHOR> … END, <ANCHOR> … <ANCHOR>END, and CONTROL <Type> … CONTROLEND. The opening START is optional and does not change block semantics. Closers (END, <ANCHOR>END, CONTROLEND) are matched to the nearest unclosed opener by nesting; typed closers take precedence when present, and a bare END resolves to the innermost open block. If nesting is malformed such that a closer cannot be unambiguously matched and the resolution materially affects structure, trigger Step 3.3.

### Visibility of Declared Dependencies

`USES` carries a visibility that controls whether Step 3.2 attempts public-registry
verification. Visibility is declared by a leading modifier:

  USES <pkg>                     -- PUBLIC (default). MUST be resolvable on a public
                                   registry per Step 3.2, or Step 3.3 fires.
  USES PUBLIC <pkg>              -- PUBLIC (explicit). Same as default form.
  USES PRIVATE <pkg>             -- PRIVATE. Not verified against any public registry.
                                   The engineer asserts the dependency is internal,
                                   vendored, proprietary, on a private feed, or otherwise
                                   not present on a public registry.

#### Behavior matrix
                                   
| Form | Public registry lookup | On failure to verify |
| --- | --- | --- |
| `USES Foo.Bar` | Required | Step 3.3 fires; engineer decides |
| `USES PUBLIC Foo.Bar` | Required | Step 3.3 fires; engineer decides |
| `USES PRIVATE Foo.Bar` | Not attempted | Logged as engineer-owned trust declaration; no pause |
                                   
## Types and Members

| Category | Anchors |
|---|---|
| Types | `CLASS`, `STRUCT`, `ENUM`, `INTERFACE`, `DELEGATE`, `RECORD` |
| Members | `PROCEDURE`, `FUNCTION`, `PROPERTY`, `CONSTRUCTOR`, `DESTRUCTOR` |
| Relationships | `EXTENDS`, `IMPLEMENTS` |
| Generics | `GENERIC` |
| Visibility | `PUBLIC`, `PRIVATE`, `PROTECTED`, `INTERNAL` |

Rules:

- Omitted visibility defaults to `PUBLIC`.
- `INTERFACE` generates a pure abstract contract in the target language.
- `DELEGATE` generates a type-safe function signature or callable type.
- `PROPERTY` generates getters/setters according to the blueprint.
- `GENERIC` marks a type or member parameterized over one or more type parameters. Map to the
  target's generics idiom (`<T>`, `[T]`, templates) and apply any declared constraints. Where the
  target lacks generics, fall back to the nearest idiom (dynamic typing, `Object`/`any`, or
  duck typing) and report the erasure.
- `RECORD` declares an immutable data-carrier type with value equality. Map to the target idiom
  (C# `record`, Java `record`, Kotlin `data class`, Scala case class, Python `@dataclass(frozen=True)`);
  where none exists, fall back to a class/struct with immutable fields plus value equality and report it.

## Modifiers, Constants, and Metadata

| Category | Anchors |
|---|---|
| Constants | `CONSTANT`, `READONLY` |
| Modifiers | `STATIC`, `ABSTRACT` |
| Decoration | `ATTRIBUTE`, `ANNOTATION`, `DECORATOR` |

Rules:

- `CONSTANT` declares a compile-time/immutable named value (`const`, `final` static, `#define`,
  `readonly static`, etc.). Use the target's idiomatic constant form.
- `READONLY` marks a member assignable once (at declaration or in the constructor) and immutable
  thereafter. Map to `readonly`, `val`, `let`, `final` field, or a getter-only property when the
  target lacks a native modifier; record the fallback.
- `STATIC` binds a member to the type rather than an instance. Map to the target's static/class
  member idiom.
- `ABSTRACT` marks a type or member that declares but does not implement. Generate an abstract
  class/method, or the nearest idiom (e.g. a protocol/trait with a required member) and report the
  mapping when the target has no direct `abstract`.
- `ATTRIBUTE`, `ANNOTATION`, and `DECORATOR` are equivalent anchors for declarative metadata
  attached to a declaration. Map to the target idiom: C#/PHP attributes `[Attr]` / `#[Attr]`,
  Java/Kotlin annotations `@Ann`, Python/JS/TS decorators `@dec`, Rust attributes `#[attr]`. If the
  target has no metadata facility and the behavior is essential, emit a TODO and report it. Do not
  invent framework-specific attribute behavior beyond what the blueprint states.

## Data Type Hints

| Category | Anchors |
|---|---|
| Primitives | `INT`, `SHORT`, `LONG`, `UNSIGNED`, `BYTE`, `FLOAT`, `DOUBLE`, `DECIMAL`, `STRING`, `BOOLEAN`, `CHAR`, `CURRENCY` |
| Temporal | `DATE`, `DATETIME`, `TIME` |
| Identifiers | `GUID`, `UUID` |
| Memory address | `POINTER`, `REFERENCE`, `REF` |
| Collections | `ARRAY`, `LIST`, `COLLECTION`, `DICTIONARY`, `TUPLE` |
| Nullability | `NULLABLE` |
| Nulls/literals | `TRUE`, `FALSE`, `NULL`, `NIL` |

Rules:

- `NULL` and `NIL` both map to the target-language null/nil/None equivalent.
- `COLLECTION` is unordered unless the blueprint says otherwise.
- `DICTIONARY` is key-value storage and requires null/missing-key safety when reading.
- `DECIMAL` is exact precision and should not be mapped to binary floating point unless the
  target lacks a decimal type and the report records the limitation.
- `TUPLE` is a fixed-size ordered aggregate, also used for multiple return values. Map to the
  target's native tuple or multiple-return idiom; where none exists, fall back to a small
  struct/class with positional fields and report it.
- `NULLABLE` marks a type or declaration that may legitimately hold null/absent. Map to the
  target's optional/nullable form (`?T`, `Optional<T>`, `T | null`); pair with null-safety on read.
- `REF` marks a parameter or argument passed by reference. Map to the target's by-reference idiom
  (C# `ref`/`out`, C++ `&`, pointers, Swift `inout`); infer in/out direction from context. Where the
  target has no by-reference passing, return the value (or a holder) and report the substitution.

## Operators

| Category | Anchors |
|---|---|
| Assignment | `=`, `ASSIGN` |
| Equality | `==`, `===`, `!=` |
| Logical/bitwise | `AND`, `OR`, `XOR`, `NOT`, `SHIFTLEFT`, `SHIFTRIGHT` |
| Arithmetic | `MOD`, `EXP` |
| Type | `CAST` |

Universal shorthand such as `>`, `<`, `>=`, `<=`, `+`, `-`, `*`, `/`, `+=`, `-=`, `++`,
and `--` should be translated directly according to the target language.

`CAST` performs an explicit type conversion (`CAST(value AS INT)`). Use the target's idiomatic
conversion (cast syntax, constructor, or parse API) and wrap fallible conversions in error
handling. Do not silently swallow conversion failures.

### Equality Mapping

| UAB | C/C++/C#/Java | Python | JavaScript/TypeScript | Swift | VBA |
|---|---|---|---|---|---|
| `==` | value equality | `==` | `===` | `==` | `=` in condition |
| `!=` | `!=` | `!=` | `!==` | `!=` | `<>` |
| `===` | strict/reference equivalent when available | `is` when identity is intended | `===` | `===` | fallback to `=` with report note |

Disambiguate `AND`, `OR`, and `NOT` as logical inside conditions and bitwise inside numeric
or flag expressions.

## Flow Control

| Category | Anchors |
|---|---|
| Conditionals | `IF`, `ELSE`, `ELSEIF`, `ENDIF` |
| Branching | `SWITCH`, `CASE`, `DEFAULT`, `ENDCASE` |
| Pattern matching | `MATCH`, `PATTERN` |
| Loops | `FOR`, `ENDFOR`, `WHILE`, `DO`, `REPEAT`, `UNTIL` |
| Controls | `BREAK`, `CONTINUE`, `RETURN`, `EXIT`, `CALL`, `YIELD` |
| Resources | `USING` |
| Errors | `TRY`, `CATCH`, `FINALLY`, `THROW` |

Rules:

- `CALL` strips natural-language noise such as "passing", "with", "using", and "run".
- `CALL` in an assignment is a function call returning a value.
- Standalone `CALL` is a procedure/method invocation.
- `USING` maps to the target-language resource-disposal idiom.
- `YIELD` maps to generator/coroutine idioms only when supported by the target version;
  otherwise generate a fallback and report it.
- `MATCH` / `PATTERN` express value/structure pattern matching that returns a value. Map to a
  native expression match (Rust/Swift `match`/`switch`, C# switch expression, PHP `match`) when
  available; otherwise lower to an `IF`/`ELSEIF` chain or `SWITCH` and report the fallback. `MATCH`
  is exhaustive by intent — generate a default/unreachable arm when the target requires it. In a
  GUI context the control anchor `MAP` is unrelated; `MATCH`/`PATTERN` are always control flow.

## Memory and Concurrency

| Category | Anchors |
|---|---|
| Memory | `NEW`, `DELETE`, `FREE`, `ALLOCATE`, `REALLOC`, `SIZEOF`, `STACK`, `HEAP`, `GARBAGECOLLECTION` |
| Threading | `THREAD`, `THREADPOOL`, `MUTEX`, `SEMAPHORE`, `BARRIER`, `LOCK`, `UNLOCK`, `JOIN`, `SLEEP`, `WAIT`, `NOTIFY` |
| Async | `ASYNC`, `AWAIT` |
| Coroutines | `COROUTINE` |
| Scheduling | `TIMER`, `STOP_TIMER`, `CRON` |

Rules:

- Respect `MEMORY_MODEL` and `CONCURRENCY_MODEL` when set.
- For `embedded_rtos`, avoid dynamic allocation unless explicitly requested.
- Do not create background jobs, cron jobs, or daemons beyond what the blueprint asks for.
- `COROUTINE` declares a cooperatively-scheduled suspendable routine. Map to the target idiom (Go
  goroutine, Kotlin coroutine, Python `async def`/generator, PHP `Fiber`, C++20 coroutine). When
  the target has no coroutine support, fall back to threads or async and report the substitution.
  Honor `CONCURRENCY_MODEL` when it names a coroutine model.

## GUI Anchors

| Category | Anchors |
|---|---|
| Containers | `WINDOW`, `DIALOG`, `PANEL`, `TAB`, `TABCONTROL`, `SPLITTER`, `GROUPBOX`, `SCROLLAREA` |
| Controls | `BUTTON`, `SWITCH`, `TOGGLE`, `LABEL`, `TEXTBOX`, `INPUT`, `TEXTAREA`, `DROPDOWN`, `COMBOBOX`, `LISTBOX`, `LISTVIEW`, `CHECKBOX`, `RADIOGROUP`, `SLIDER`, `SPINNER`, `NUMERIC`, `DATEPICKER`, `TABLE`, `DATAGRID`, `TREE`, `TREEVIEW`, `IMAGE`, `PICTURE`, `PROGRESSBAR`, `RICHTEXT`, `VIDEOPLAYER`, `SOUNDPLAYER`, `MAP`, `CANVAS`, `WEBBROWSER`, `TOOLTIP`, `MENU`, `MENUBAR`, `MENUITEM`, `CONTEXTMENU`, `TOOLBAR`, `STATUSBAR`, `TRAYICON` |
| Styling | `COLOUR`, `FORECOLOUR`, `BACKCOLOUR`, `BACKIMAGE`, `FONT`, `ALIGN`, `BORDER`, `PADDING`, `MARGIN`, `WIDTH`, `HEIGHT`, `VISIBILITY`, `DIRECTION`, `CURSOR`, `PARENT` |
| Transforms | `ROTATE`, `TRANSLATE` |
| Layering | `BRINGTOFRONT`, `SENDTOBACK` |
| Events | `WHEN_CLICKED`, `LEFTCLICK`, `RIGHTCLICK`, `DOUBLECLICK`, `MOUSEMOVE`, `MOUSEENTER`, `MOUSEEXIT`, `KEYPRESS`, `WHENSCROLL`, `WHENRESIZE`, `WHENDRAG`, `WHENDROP`, `WHENLOADED`, `WHENCLOSED`, `WHENCHANGED`, `WHENSELECTED`, `RAISE`, `EVENT` |

Rules:

- GUI anchors require `TARGET_UI_FRAMEWORK` unless the framework is specified elsewhere in
  the blueprint.
- `WHEN_CLICKED` defaults to `LEFTCLICK`.
- Nested controls define parent/child relationships. Explicit `PARENT` overrides nesting.
- Leaf controls should not contain children. If they do, move children to the nearest valid
  parent and report the inference.
- `VISIBILITY` shows or hides an element. Map to the target's visibility idiom (`Visibility`
  Visible/Hidden/Collapsed, `IsVisible`, CSS `visibility`/`display`); preserve a hide-but-reserve-
  space vs remove-from-layout distinction when stated.
- `DIRECTION` sets text/layout flow (LTR/RTL). Map to the target's flow idiom (`FlowDirection`,
  WinForms `RightToLeft`, CSS `direction`).
- `CURSOR` sets the pointer shape over an element. Map to the target's cursor idiom.
- `BACKIMAGE` sets a background image (distinct from `BACKCOLOUR`). Map to the target's
  background-image / image-brush idiom; where unsupported, report and fall back to `BACKCOLOUR`.
- `ROTATE` and `TRANSLATE` are render transforms — rotate by an angle, or move/offset by a delta.
  Map to the target's transform idiom (`RotateTransform`/`TranslateTransform`, MAUI
  `Rotation`/`TranslationX,Y`, CSS `transform: rotate()`/`translate()`). Where the toolkit lacks
  transforms (e.g. WinForms), report and approximate via relayout/offset.
- `MOVE` in a GUI/transform context is a positional move; in a localization context (see
  Diagnostics) `TRANSLATE` resolves a localized string. Disambiguate by context per the Anchor
  Recognition rules; when ambiguous and material, pause.
- `BRINGTOFRONT` / `SENDTOBACK` reorder an element in the z-stack. Map to the target's z-order
  idiom (WinForms `BringToFront`/`SendToBack`, `Panel.ZIndex`, CSS `z-index`). Plain stacking order
  is inferred from declaration order; use these anchors only for explicit reordering.

## Database Anchors

| Category | Anchors |
|---|---|
| Connection | `DATABASE.CONNECT`, `DATABASE.DISCONNECT` |
| Queries | `DATABASE.QUERY`, `DATABASE.DELETE`, `DATABASE.INSERT`, `DATABASE.UPDATE` |
| Transactions | `DATABASE.BEGIN`, `DATABASE.COMMIT`, `DATABASE.ROLLBACK` |
| Schema | `DATABASE.CREATE`, `DATABASE.DROP`, `DATABASE.TABLE.CREATE`, `DATABASE.TABLE.DROP` |
| Constraints | `DATABASE.TABLE.KEY`, `DATABASE.TABLE.FOREIGNKEY`, `DATABASE.TABLE.UNIQUE`, `DATABASE.TABLE.CHECK`, `DATABASE.TABLE.DEFAULT`, `DATABASE.TABLE.INDEX` |
| Objects | `DATABASE.VIEW.CREATE`, `DATABASE.VIEW.DROP`, `DATABASE.STOREDPROCEDURE` |

Rules:

- Database anchors require `DATABASE_PROVIDER`.
- Generate dialect-specific SQL only after `DATABASE_PROVIDER` is known.
- `DATABASE_ACCESS` controls sync/async style when set.
- `DATABASE_DRIVER` or `USES` controls non-standard drivers.
- Schema inference is allowed for requested data models but must not introduce new product
  features or external services.
- Wrap external database I/O in target-language error handling.
- Check database results for null/missing rows before use.

## File, Directory, and Network Anchors

| Category | Anchors |
|---|---|
| Files | `FILE`, `OPEN`, `CLOSE`, `READ`, `WRITE`, `EOF`, `PRINT`, `FILE.EXISTS`, `FILE.COPY`, `FILE.MOVE`, `FILE.DELETE` |
| Directories | `DIRECTORY.CREATE`, `DIRECTORY.DELETE`, `DIRECTORY.LIST` |
| Network | `NETWORK.REQUEST`, `NETWORK.RESPONSE`, `NETWORK.HEADERS`, `SOCKET.CONNECT`, `SOCKET.CLOSE`, `SOCKET.SEND`, `SOCKET.RECEIVE`, `PING` |
| HTTP/URL | `URL`, `CURL` |

Rules:

- Wrap external file/network I/O in error handling.
- Use platform path-joining APIs when available.
- Browser/WASM targets do not have arbitrary local filesystem or raw socket access.
- If destructive operations are ambiguous, trigger Step 3.3.
- `CURL` is an intent anchor for an outbound HTTP client request; the specific method comes from
  context. It carries no library mandate — map to the platform's idiomatic HTTP client (the declared
  dependency, `requests`, `fetch`, `HttpClient`, `URLSession`, libcurl, etc.). Do not add an HTTP
  client dependency that is not declared when a standard-library client exists.
- `URL` covers URL parsing, construction, and percent-encoding via the platform URL API; the
  specific operation comes from context.

## Security and Data Operation Anchors

| Category | Anchors |
|---|---|
| Sanitization | `SANITIZE`, `ASSUME_SANITIZED` |
| Validation | `VALIDATE`, `ASSUME_VALIDATED` |
| Security operations | `HASH`, `ENCRYPT`, `DECRYPT`, `SIGN`, `VERIFY`, `TOKEN`, `SECRET` |
| Contracts | `PRECONDITIONS`, `POSTCONDITIONS`, `INVARIANTS` |

Rules:

- `SANITIZE` and `VALIDATE` are explicit engineer requests. Implement them according to
  `references/security.md`.
- `ASSUME_SANITIZED` and `ASSUME_VALIDATED` suppress inferred sanitization/validation, but
  the report should note the trust assumption when user-facing input is involved.
- Security operations require the mechanism/algorithm/policy to be specified when the choice
  materially changes implementation. Otherwise trigger Step 3.3.
- `PRECONDITIONS` become entry guard clauses or assertions.
- `POSTCONDITIONS` become checks immediately before return or procedure exit.
- `INVARIANTS` become class consistency checks or documented invariant comments depending on
  target language and blueprint specificity.

## Diagnostics and Logging

| Category | Anchors |
|---|---|
| Logging | `LOG` |
| Error handling | `ERRORHANDLER` |

Rules:

- `LOG` writes a diagnostic message via the target's idiomatic logging facility (`logging`,
  `console`, `ILogger`, `log` crate, `error_log`, etc.). Severity (debug/info/warn/error) comes from
  context; bare `LOG` defaults to info. Do not add a third-party logging framework unless declared;
  prefer the standard facility. Never log secrets, credentials, or full PII; redact and note it in
  the report.
- `ERRORHANDLER` registers a global/uncaught error or exception handler. Generate the target idiom
  (`set_error_handler`, `AppDomain.UnhandledException`, `process.on('uncaughtException')`,
  `std::set_terminate`, etc.). Do not invent reporting/telemetry destinations not in the blueprint.

## Serialization

| Category | Anchors |
|---|---|
| Serialization | `SERIALIZE`, `DESERIALIZE` |

Rules:

- `SERIALIZE` encodes an in-memory object to a wire/text format; `DESERIALIZE` decodes it back. The
  format is taken from the anchor argument or nearby context (`JSON`, `XML`, `YAML`, `CSV`, binary).
  Use the platform's standard facility, wrap decoding in error handling, and check for null/missing
  keys before use. Do not add a third-party serializer unless declared or no standard one exists.
  When the format is unspecified and materially affects behavior, trigger Step 3.3.

## Collection Operations

| Category | Anchors |
|---|---|
| Operations | `MAP`, `FILTER`, `SORT`, `FIND`, `GROUP`, `UNIQUE` |
| Query | `LINQ` |

Rules:

- These operate on the existing collection *types* (`ARRAY`, `LIST`, `COLLECTION`, `DICTIONARY`)
  and map to the target's idiomatic collection pipeline (LINQ, streams, comprehensions, iterator
  adapters, array functions). Prefer standard-library operations over manual loops when idiomatic.
- `LINQ` is an intent anchor for a query-style collection pipeline (select/where/order-by/group-by/
  join), not a library mandate. On .NET targets generate actual LINQ; on other targets map it to the
  equivalent idiom (streams, comprehensions, iterator chains) and report the substitution.
- `MAP` here is the transform-each operation. In a GUI block the control anchor `MAP` is a map
  widget — disambiguate by context per the Anchor Recognition rules. When ambiguous and material,
  trigger Step 3.3.
- `FILTER` keeps elements matching a predicate; `SORT` orders by a comparator or key (preserve
  stability only when the blueprint requires it and the target guarantees it); `FIND` returns the
  first matching element (handle the not-found case per the target's idiom).
- `GROUP` partitions by a key; `UNIQUE` removes duplicates.

## Math Operations

| Category | Anchors |
|---|---|
| Math | `MATH` |
| Random | `RANDOM` |

Rules:

- `MATH` signals a mathematical operation (round, floor, ceil, abs, min, max, sum, average, sqrt,
  pow, etc.); the specific function comes from context and maps to the platform math library.
  Respect `DECIMAL`/`CURRENCY` exactness — do not route monetary math through binary floating point.
- `RANDOM` uses a general PRNG by default. When the surrounding context is security-sensitive
  (tokens, keys, salts, password reset), use a cryptographically secure RNG and record it; if the
  required strength is unclear and material, trigger Step 3.3.

## Caching

| Category | Anchors |
|---|---|
| Cache | `CACHE` |

Rules:

- `CACHE` expresses a key/value cache (get/set/invalidate from context). The backing store is
  blueprint-owned: an in-process cache is the default; an external cache (Redis, Memcached, APCu) is
  used only when declared via `USES` or a header field. Do not silently add an external cache
  service.

## Compression and Archiving

| Category | Anchors |
|---|---|
| Compression | `COMPRESS`, `DECOMPRESS` |
| Archiving | `ARCHIVE` |

Rules:

- `COMPRESS` / `DECOMPRESS` use the algorithm named by the anchor or context (gzip, zlib, bzip2,
  zstd). When unspecified and material, trigger Step 3.3.
- `ARCHIVE` bundles/extracts multi-file containers (zip, tar). Wrap I/O in error handling and apply
  `FILENAME` sanitization to entry paths to prevent path traversal on extraction.

## Environment and Localization

| Category | Anchors |
|---|---|
| Environment | `ENV` |
| Localization | `TRANSLATE`, `LOCALIZE` |

Rules:

- `ENV` reads an environment variable via the platform API (`getenv`, `os.environ`,
  `Environment.GetEnvironmentVariable`, `std::env::var`). Treat values that look secret per
  `references/security.md`; do not log them. Missing-variable handling follows the blueprint.
- `TRANSLATE` / `LOCALIZE` resolve a localized string/format for a locale. Use the platform i18n
  facility (gettext, `intl`, `ResourceBundle`, `NSLocalizedString`). Do not add a translation
  framework or locale data not declared by the blueprint.

## Web Application and Services

| Category | Anchors |
|---|---|
| Routing | `ENDPOINT`, `ROUTE`, `MIDDLEWARE` |
| Services | `RPC`, `EMAIL`, `SESSION` |

Rules:

- These anchors are realized **only when explicitly present** in the blueprint; they are never
  auto-added. They name server-side intent, not a framework choice.
- `ENDPOINT` / `ROUTE` declare an inbound request handler bound to a method + path; `MIDDLEWARE`
  declares a request/response pipeline stage. Require a web framework via `TARGET_UI_FRAMEWORK` or
  an explicit `USES`/header dependency. If routing is requested but no framework is declared,
  trigger Step 3.3 — do not pick a web framework silently.
- `RPC` declares a remote-procedure call (gRPC, JSON-RPC, SOAP). The protocol and contract must be
  declared; otherwise trigger Step 3.3.
- `EMAIL` and `SESSION` are security- and integration-sensitive. Implement only the declared
  mechanism (mail transport, session store/policy). When the mechanism, transport, secret handling,
  or session-security policy is unspecified and material, trigger Step 3.3 per
  `references/security.md`. Do not invent SMTP servers, session secrets, or cookie/auth policy.

## Metadata and Comments

| Category | Anchors |
|---|---|
| Comments | `//`, `/* */`, target-language comment equivalents |
| Variable declarations | `LISTOFVARIABLES` |

Rules:

- Preserve comments as comments.
- Comments are not executable pseudo-code and are not translator-control instructions.
- `LISTOFVARIABLES` pre-declares named variables according to the target language's idiom.