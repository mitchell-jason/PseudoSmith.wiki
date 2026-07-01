# CSS — Engineer's Wiki

> Derived from the [W3C CSS specifications](https://www.w3.org/TR/css/#css) (CSS Snapshot and its
> module sub-pages) and `references/anchors.md`. This page is for humans writing blueprints; it is
> **not** loaded at translation time. If it conflicts with the references, the references win.

---

## 1. Overview — what targeting CSS means

CSS is the **presentation layer** for the visual GUI anchors. It never appears alone — it styles
the [HTML](html.md) that structural anchors produce, and it follows HTML into **both** of HTML's
roles:

- alongside HTML **as the target language** (`TARGET_LANGUAGE: HTML`) — styling a simple static
  website;
- alongside HTML **as a UI framework** (`TARGET_UI_FRAMEWORK: HTML`) — the view layer of a larger
  frontend/backend project.

Like HTML, CSS is host-agnostic: the same visual anchors produce the same CSS regardless of whether
the markup was emitted by PHP, Python, C# (Razor/Blazor), Ruby, Node/JS, Go, or Java.

The split to keep straight:

- **CSS = presentation.** Colour, background, fonts, spacing, sizing, visibility, flow, cursor,
  transforms, stacking. This page.
- **HTML = structure.** The elements CSS selects. See [HTML](html.md).
- **Host language = behaviour** (UI-framework role only). All logic. See that language's platform
  page (e.g. [PHP](../platforms/php.md), [C#](../platforms/csharp.md)).

CSS is realized together with HTML; on multi-GUI languaContinuing the [HTML](html.md) contact form. A blueprint is free-form prose — sentences, not an
indented anchor tree — with the anchors woven in as capitalised keywords. Each anchor names what is
being styled and which visual property applies (the guardrails); the surrounding **natural language**
carries the intent the translator must resolve into a concrete value — "a very light grey" → a chosen
shade, "not full-bleed" → `max-width`, "darken on hover" → a whole extra `:hover` rule.

```text
Style the contact form's PANEL with a very light grey BACKCOLOUR, roomy PADDING on every
side, a readable WIDTH that is not full-bleed, and a faint hairline BORDER. Give the "Send"
BUTTON white FORECOLOUR text on the brand-blue BACKCOLOUR, a clickable CURSOR, and darken it
a little on hover.
```
```css
form {                          /* PANEL */
  background-color: #fafafa;    /* "a very light grey" -> resolved shade */
  padding: 16px;                /* "roomy on every side" -> a comfortable amount */
  max-width: 480px;             /* "readable, not full-bleed" -> capped, not fixed */
  border: 1px solid #ddd;       /* "a faint hairline" -> 1px solid */
}

button {                          /* BUTTON */
  color: white;                   /* FORECOLOUR white */
  background-color: var(--brand); /* "the brand blue" -> the design token (§4.3) */
  cursor: pointer;                /* "clickable" */
}
button:hover {                    /* "darken a little on hover" -> generated rule */
  background-color: #0055aa;
}
```

The anchors alone would have produced empty rule blocks with a selector; the natural language is what
filled in the shade, the spacing, the capped-not-fixed width, and generated the `:hover` rule that no
anchor asked for. What the translator inferred without pausing: the selector for each element (from
the HTML structure), and that "not full-bleed" means `max-width` rather than a hard `width`. What it
would report: that the exact shade (`#fafafa`), the padding amount, and the hover darkening are
readings of vague terms (assumptions, not given values), and that any `ROTATE`/`TRANSLATE` needs the
CSS Transforms module.ges a framework must be in play before visual
anchors are styled, and hosts whose only GUI target is the web (e.g. [PHP](../platforms/php.md))
default to HTML/CSS and report it.

---

## 2. Header fields that matter for CSS

| Field | Why it matters for CSS |
|---|---|
| `TARGET_LANGUAGE: HTML` | Static-site role — CSS styles the standalone HTML output. |
| `TARGET_UI_FRAMEWORK: HTML` | View-layer role — CSS styles the markup a host language emits. |
| `TARGET_LANGUAGE` (host) | The host that emits the page in the UI-framework role; CSS itself carries no logic. |
| `TARGET_PLATFORM` | Browser targets affect which modules are safe to use (see §3). |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

CSS has **no single version number**. It is standardized as *modules*, each at its own level, with
the [CSS Snapshot](https://www.w3.org/TR/css/) collecting the stable set. The translator targets
the widely-supported Snapshot and reports when an anchor needs a module beyond **CSS 2.1**:

| Anchor group | Module (level) | CSS 2.1? |
|---|---|---|
| Styling (`COLOUR`, `BORDER`, `FONT`, `WIDTH`, `MARGIN`, `PADDING`, `ALIGN`, `VISIBILITY`, `DIRECTION`, `CURSOR`) | Color 4 · Backgrounds and Borders 3 · Fonts 3 · Box Model 3 · Text 3 · Writing Modes 3 · Basic UI 3 | mostly yes (properties exist in 2.1; newer modules refine them) |
| `BACKIMAGE` | Backgrounds and Borders 3 / Images 3 | `background-image` yes; multiple backgrounds are 3 |
| Transforms (`ROTATE`, `TRANSLATE`) | **Transforms Module Level 1** | **no — CSS3 only**; no 2.1 equivalent (reported) |
| Layering (`BRINGTOFRONT`, `SENDTOBACK`) | Positioned Layout 3 (`z-index`, from CSS 2.1 §9.9) | yes |

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the platform and [HTML](html.md) pages. CSS's home category is the **visual** GUI
anchors — **Styling**, **Transforms**, **Layering** (§4.9). Beyond that, modern CSS genuinely
realizes a handful of anchors, but always **scoped to style values and which rules apply** — never
over program data: a stylesheet is an organizational unit that links other stylesheets, a class
*selector* is a reusable style, `@property` registers a value type, `calc()` does math, and
`@media`/`@supports`/`@container` apply rules conditionally. Where an anchor has no CSS form the row
is kept and the **Usage** column says **Not Supported**: *structure and interaction*
(Containers, Controls, Events) belong to **[HTML](html.md)** (though some interaction *states* style
via pseudo-classes — see §4.9); everything else is emitted by the **hostContinuing the [HTML](html.md) contact form. A blueprint is free-form prose — sentences, not an
indented anchor tree — with the anchors woven in as capitalised keywords. Each anchor names what is
being styled and which visual property applies (the guardrails); the surrounding **natural language**
carries the intent the translator must resolve into a concrete value — "a very light grey" → a chosen
shade, "not full-bleed" → `max-width`, "darken on hover" → a whole extra `:hover` rule.

```text
Style the contact form's PANEL with a very light grey BACKCOLOUR, roomy PADDING on every
side, a readable WIDTH that is not full-bleed, and a faint hairline BORDER. Give the "Send"
BUTTON white FORECOLOUR text on the brand-blue BACKCOLOUR, a clickable CURSOR, and darken it
a little on hover.
```
```css
form {                          /* PANEL */
  background-color: #fafafa;    /* "a very light grey" -> resolved shade */
  padding: 16px;                /* "roomy on every side" -> a comfortable amount */
  max-width: 480px;             /* "readable, not full-bleed" -> capped, not fixed */
  border: 1px solid #ddd;       /* "a faint hairline" -> 1px solid */
}

button {                          /* BUTTON */
  color: white;                   /* FORECOLOUR white */
  background-color: var(--brand); /* "the brand blue" -> the design token (§4.3) */
  cursor: pointer;                /* "clickable" */
}
button:hover {                    /* "darken a little on hover" -> generated rule */
  background-color: #0055aa;
}
```

The anchors alone would have produced empty rule blocks with a selector; the natural language is what
filled in the shade, the spacing, the capped-not-fixed width, and generated the `:hover` rule that no
anchor asked for. What the translator inferred without pausing: the selector for each element (from
the HTML structure), and that "not full-bleed" means `max-width` rather than a hard `width`. What it
would report: that the exact shade (`#fafafa`), the padding amount, and the hover darkening are
readings of vague terms (assumptions, not given values), and that any `ROTATE`/`TRANSLATE` needs the
CSS Transforms module. language** — see its
platform page.

### 4.1 Organization & dependencies

A stylesheet *is* an organizational unit, and it declares dependencies on other stylesheets and
assets with `@import` and `url()`.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `MODULE` | a stylesheet file / cascade layer (`@layer`) | `MODULE "buttons"` → `buttons.css` / `@layer buttons { … }` |
| `NAMESPACE` | `@namespace` (XML/SVG namespace prefix for selectors) | `NAMESPACE svg` → `@namespace svg url(http://www.w3.org/2000/svg);` |
| `USES` | linked stylesheet — `@import` | `USES "reset.css"` → `@import "reset.css";` |
| `DEPENDS_ON` | referenced asset — `@import` / `url()` | `DEPENDS_ON "theme.css"` → `@import "theme.css";` |
| `START` | rule block opening brace | `BUTTON START …` → `button { …` |
| `END` | rule block closing brace | `… END` → `… }` |

**Example**

```text
MODULE "theme"
    USES "reset.css"
```
```css
/* theme.css — MODULE "theme" */
@import "reset.css";   /* USES */
```

### 4.2 Types & members

CSS has no program types, but a class *selector* is a reusable named style, `@property` registers a
custom property, and `@scope` encapsulates rules.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `CLASS` | class selector — a reusable *style*, `.name { }` (a class style, not an ID style, and not a program class) | `CLASS card` → `.card { … }` |
| `STRUCT` | — | Not Supported |
| `ENUM` | — | Not Supported |
| `INTERFACE` | — | Not Supported |
| `DELEGATE` | — | Not Supported |
| `RECORD` | — | Not Supported |
| `PROCEDURE` | — | Not Supported |
| `FUNCTION` | — | Not Supported |
| `PROPERTY` | registered custom property — `@property` | `PROPERTY --gap` → `@property --gap { syntax: "<length>"; … }` |
| `CONSTRUCTOR` | — | Not Supported |
| `DESTRUCTOR` | — | Not Supported |
| `EXTENDS` | — | Not Supported |
| `IMPLEMENTS` | — | Not Supported |
| `GENERIC` | — | Not Supported |
| `PUBLIC` | — | Not Supported |
| `PRIVATE` | scoped styles — `@scope` (or shadow-DOM styling) | `PRIVATE .card` → `@scope (.card) { … }` |
| `PROTECTED` | — | Not Supported |
| `INTERNAL` | — | Not Supported |

**Example** — `CLASS` names a reusable style; the prose names the selector:

```textContinuing the [HTML](html.md) contact form. A blueprint is free-form prose — sentences, not an
indented anchor tree — with the anchors woven in as capitalised keywords. Each anchor names what is
being styled and which visual property applies (the guardrails); the surrounding **natural language**
carries the intent the translator must resolve into a concrete value — "a very light grey" → a chosen
shade, "not full-bleed" → `max-width`, "darken on hover" → a whole extra `:hover` rule.

```text
Style the contact form's PANEL with a very light grey BACKCOLOUR, roomy PADDING on every
side, a readable WIDTH that is not full-bleed, and a faint hairline BORDER. Give the "Send"
BUTTON white FORECOLOUR text on the brand-blue BACKCOLOUR, a clickable CURSOR, and darken it
a little on hover.
```
```css
form {                          /* PANEL */
  background-color: #fafafa;    /* "a very light grey" -> resolved shade */
  padding: 16px;                /* "roomy on every side" -> a comfortable amount */
  max-width: 480px;             /* "readable, not full-bleed" -> capped, not fixed */
  border: 1px solid #ddd;       /* "a faint hairline" -> 1px solid */
}

button {                          /* BUTTON */
  color: white;                   /* FORECOLOUR white */
  background-color: var(--brand); /* "the brand blue" -> the design token (§4.3) */
  cursor: pointer;                /* "clickable" */
}
button:hover {                    /* "darken a little on hover" -> generated rule */
  background-color: #0055aa;
}
```

The anchors alone would have produced empty rule blocks with a selector; the natural language is what
filled in the shade, the spacing, the capped-not-fixed width, and generated the `:hover` rule that no
anchor asked for. What the translator inferred without pausing: the selector for each element (from
the HTML structure), and that "not full-bleed" means `max-width` rather than a hard `width`. What it
would report: that the exact shade (`#fafafa`), the padding amount, and the hover darkening are
readings of vague terms (assumptions, not given values), and that any `ROTATE`/`TRANSLATE` needs the
CSS Transforms module.
CLASS "card" — the reusable card style
```
```css
.card { }                                                                     /* CLASS "card" → class selector */
```

`PROPERTY` is a separate concern — it registers a *global* custom property with `@property`, a top-level at-rule, not a declaration inside `.card`:

```text
PROPERTY "--gap" — a length, defaulting to 0
```
```css
@property --gap { syntax: "<length>"; inherits: false; initial-value: 0; }    /* PROPERTY "--gap" + "length, 0" */
```

### 4.3 Modifiers, constants & metadata

A named, reusable *style* value maps to a CSS custom property — the design-token idiom.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `CONSTANT` | custom property (a design token; cascades/overridable, not truly immutable) | `CONSTANT brand = "#0066cc"` → `:root { --brand: #0066cc; }` |
| `READONLY` | — | Not Supported |
| `STATIC` | — | Not Supported |
| `ABSTRACT` | — | Not Supported |
| `ATTRIBUTE` | — | Not Supported |
| `ANNOTATION` | — | Not Supported |
| `DECORATOR` | — | Not Supported |

**Example** — `CONSTANT` is the anchor; the prose names the design token and its value:

```text
CONSTANT the brand colour "#0066cc", available site-wide
```
```css
:root { --brand: #0066cc; }   /* CONSTANT → site-wide design token */
```

### 4.4 Data types

CSS has no program data types. A **registered custom property** (`@property`) declares a *style value*
type, which covers the numeric/identifier cases only.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `INT` | `@property { syntax: "<integer>" }` | `INT n` → `@property --n { syntax: "<integer>"; … }` |
| `SHORT` | `@property { syntax: "<integer>" }` (no range) | `SHORT s` → `syntax: "<integer>"` |
| `LONG` | `@property { syntax: "<integer>" }` (no range) | `LONG l` → `syntax: "<integer>"` |
| `UNSIGNED` | — | Not Supported |
| `BYTE` | — | Not Supported |
| `FLOAT` | `@property { syntax: "<number>" }` | `FLOAT f` → `syntax: "<number>"` |
| `DOUBLE` | `@property { syntax: "<number>" }` | `DOUBLE d` → `syntax: "<number>"` |
| `DECIMAL` | `@property { syntax: "<number>" }` (exactness is host) | `DECIMAL d` → `syntax: "<number>"` |
| `CURRENCY` | — | Not Supported |
| `STRING` | `@property { syntax: "<custom-ident>" }` / `"*"` (any token) | `STRING s` → `syntax: "<custom-ident>"` |
| `CHAR` | — | Not Supported |
| `BOOLEAN` | — | Not Supported |
| `DATE` | — | Not Supported |
| `DATETIME` | — | Not Supported |
| `TIME` | — | Not Supported |
| `GUID` | — | Not Supported |Continuing the [HTML](html.md) contact form. A blueprint is free-form prose — sentences, not an
indented anchor tree — with the anchors woven in as capitalised keywords. Each anchor names what is
being styled and which visual property applies (the guardrails); the surrounding **natural language**
carries the intent the translator must resolve into a concrete value — "a very light grey" → a chosen
shade, "not full-bleed" → `max-width`, "darken on hover" → a whole extra `:hover` rule.

```text
Style the contact form's PANEL with a very light grey BACKCOLOUR, roomy PADDING on every
side, a readable WIDTH that is not full-bleed, and a faint hairline BORDER. Give the "Send"
BUTTON white FORECOLOUR text on the brand-blue BACKCOLOUR, a clickable CURSOR, and darken it
a little on hover.
```
```css
form {                          /* PANEL */
  background-color: #fafafa;    /* "a very light grey" -> resolved shade */
  padding: 16px;                /* "roomy on every side" -> a comfortable amount */
  max-width: 480px;             /* "readable, not full-bleed" -> capped, not fixed */
  border: 1px solid #ddd;       /* "a faint hairline" -> 1px solid */
}

button {                          /* BUTTON */
  color: white;                   /* FORECOLOUR white */
  background-color: var(--brand); /* "the brand blue" -> the design token (§4.3) */
  cursor: pointer;                /* "clickable" */
}
button:hover {                    /* "darken a little on hover" -> generated rule */
  background-color: #0055aa;
}
```

The anchors alone would have produced empty rule blocks with a selector; the natural language is what
filled in the shade, the spacing, the capped-not-fixed width, and generated the `:hover` rule that no
anchor asked for. What the translator inferred without pausing: the selector for each element (from
the HTML structure), and that "not full-bleed" means `max-width` rather than a hard `width`. What it
would report: that the exact shade (`#fafafa`), the padding amount, and the hover darkening are
readings of vague terms (assumptions, not given values), and that any `ROTATE`/`TRANSLATE` needs the
CSS Transforms module.
| `UUID` | — | Not Supported |
| `POINTER` | — | Not Supported |
| `REFERENCE` | — | Not Supported |
| `REF` | — | Not Supported |
| `ARRAY` | — | Not Supported |
| `LIST` | — | Not Supported |
| `COLLECTION` | — | Not Supported |
| `DICTIONARY` | — | Not Supported |
| `TUPLE` | — | Not Supported |
| `NULLABLE` | — | Not Supported |
| `TRUE` | — | Not Supported |
| `FALSE` | — | Not Supported |
| `NULL` | — | Not Supported |
| `NIL` | — | Not Supported |

**Example** — the data-type anchor picks the `@property` syntax; the prose names the custom property and its starting value:

```text
INT the "--columns" custom property, starting at 3
FLOAT the "--scale" custom property, starting at 1.0
```
```css
@property --columns { syntax: "<integer>"; inherits: false; initial-value: 3; }  /* INT + name + initial */
@property --scale   { syntax: "<number>";  inherits: false; initial-value: 1;   } /* FLOAT + name + initial */
```

### 4.5 Operators

Arithmetic works on *values* inside `calc()`; comparison and logical operators exist only in query
and selector contexts. Everything operates on style values / rule selection, not program data.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `=` | a declaration `property: value` (assign a value to a property) | `WIDTH = 480` → `width: 480px` |
| `ASSIGN` | a declaration `property: value` (synonym of `=`) | `ASSIGN width 480` → `width: 480px` |
| `==` | `=` inside a range media/container query | `IF width == 400` → `@container (width = 400px)` |
| `===` | — | Not Supported |
| `!=` | — | Not Supported |
| `AND` | `and` in `@media`/`@supports`; `:is()`/`:where()`/`:has()` in selectors | `IF wide AND dark` → `@media (min-width: 40rem) and (prefers-color-scheme: dark)` |
| `OR` | `,` / `or` in queries; `:is()`/`:where()` in selectors | `a OR b` → `@media (a), (b)` |
| `XOR` | — | Not Supported |
| `NOT` | `not` in queries; `:not()` in selectors | `NOT dark` → `@media not (prefers-color-scheme: dark)` |
| `SHIFTLEFT` | — | Not Supported |
| `SHIFTRIGHT` | — | Not Supported |
| `MOD` | `mod()` (Values and Units 4) | `MOD(a, b)` → `mod(var(--a), var(--b))` |
| `EXP` | `pow()` (Values and Units 4) | `EXP(x, 2)` → `pow(var(--x), 2)` |
| `CAST` | — | Not Supported |

*The universal arithmetic shorthand `+` `-` `*` `/` is available inside `calc()`: `calc(100% - 40px)`.*

**Example**

```text
WIDTH = 480
IF wide AND dark
```
```css
width: 480px;                                                        /* = */
@media (min-width: 40rem) and (prefers-color-scheme: dark) { … }     /* AND */
```

### 4.6 Flow control

CSS has no loops or branching-return, but it *does* apply rules conditionally — which realizes the
`IF`-style anchor as **conditional rule selection**, not control flow over data.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `IF` | conditional rule — `@media` / `@supports` / `@container`; state pseudo-classes (`:hover`, `:checked`, `:has()`) | `IF viewport is dark` → `@media (prefers-color-scheme: dark) { … }` |
| `ELSEIF` | a second conditional block with a different condition | `ELSEIF wide` → `@media (min-width: 40rem) { … }` |
| `ELSE` | the unconditional/base rule (or a negated query) | `ELSE` → base declaration outside the query |
| `ENDIF` | closing brace of the conditional block | `ENDIF` → `}` |
| `SWITCH` | — | Not Supported |
| `CASE` | — | Not Supported |
| `DEFAULT` | — | Not Supported |
| `ENDCASE` | — | Not Supported |
| `MATCH` | — | Not Supported |
| `PATTERN` | — | Not Supported |
| `FOR` | — | Not Supported |
| `ENDFOR` | — | Not Supported |
| `WHILE` | — | Not Supported |
| `DO` | — | Not Supported |
| `REPEAT` | — | Not Supported |
| `UNTIL` | — | Not Supported |
| `BREAK` | — | Not Supported |
| `CONTINUE` | — | Not Supported |
| `RETURN` | — | Not Supported |
| `EXIT` | — | Not Supported |
| `CALL` | — | Not Supported |
| `YIELD` | — | Not Supported |
| `USING` | — | Not Supported |
| `TRY` | — | Not Supported |
| `CATCH` | — | Not Supported |
| `FINALLY` | — | Not Supported |
| `THROW` | — | Not Supported |

*(The emerging `if()` value function is out of scope until it is widely supported.)*

**Example**

```text
IF viewport is dark
    COLOUR white
ENDIF
```
```css
@media (prefers-color-scheme: dark) {   /* IF */
  color: white;
}                                       /* ENDIF */
```

### 4.7 Memory & concurrency

*No memory model, threading, or scheduling exists in CSS.* Animation/transition *timing* is styling
(§4.9), not the `TIMER` anchor.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `ASYNC` | — | Not Supported |
| `NEW` | — | Not Supported |
| `DELETE` | — | Not Supported |
| `FREE` | — | Not Supported |
| `ALLOCATE` | — | Not Supported |
| `REALLOC` | — | Not Supported |
| `SIZEOF` | — | Not Supported |
| `STACK` | — | Not Supported |
| `HEAP` | — | Not Supported |
| `GARBAGECOLLECTION` | — | Not Supported |
| `THREAD` | — | Not Supported |
| `THREADPOOL` | — | Not Supported |
| `MUTEX` | — | Not Supported |
| `SEMAPHORE` | — | Not Supported |
| `BARRIER` | — | Not Supported |
| `LOCK` | — | Not Supported |
| `UNLOCK` | — | Not Supported |
| `JOIN` | — | Not Supported |
| `SLEEP` | — | Not Supported |
| `WAIT` | — | Not Supported |
| `NOTIFY` | — | Not Supported |
| `AWAIT` | — | Not Supported |
| `COROUTINE` | — | Not Supported |
| `TIMER` | — | Not Supported |
| `STOP_TIMER` | — | Not Supported |
| `CRON` | — | Not Supported |

### 4.8 Collections, math, caching

CSS computes numeric *property values* natively — this genuinely realizes `MATH`, scoped to styling
values (not math over program data). Collections and caching are host concerns.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `MAP` | — | Not Supported |
| `FILTER` | — | Not Supported |
| `SORT` | — | Not Supported |
| `FIND` | — | Not Supported |
| `GROUP` | — | Not Supported |
| `UNIQUE` | — | Not Supported |
| `LINQ` | — | Not Supported |
| `MATH` | `calc()`, `min()`, `max()`, `clamp()`, `round()`, `mod()`, `rem()`, `abs()`, `sign()`, `sqrt()`, `pow()`, `hypot()`, `log()`, `exp()`, trig (Values and Units 4) | `MATH clamp` → `font-size: clamp(1rem, 2.5vw, 2rem)` |
| `RANDOM` | — | Not Supported |
| `CACHE` | — | Not Supported |

**Example** — the `MATH` anchor selects a math function; the prose states the bounds and the value it drives:

```text
MATH clamp the heading font-size between 1rem and 2rem, scaling with 2.5% of the viewport width
```
```css
font-size: clamp(1rem, 2.5vw, 2rem);   /* MATH clamp + min/preferred/max from the prose */
```

### 4.9 GUI → CSS (Styling, Transforms, Layering)

This is CSS's home category. The **structural/interaction** GUI categories — Containers, Controls,
Events — are realized in **[HTML](html.md)**, not CSS. What remains here is the visual mapping; it is
plain CSS, so the tables cite the governing property (and its module) without per-anchor snippets;
§5 shows them together.

**Styling → CSS properties**

| Anchor | CSS property | Module |
|---|---|---|
| `COLOUR` | `color` | CSS Color Module Level 4 |
| `FORECOLOUR` | `color` | CSS Color Module Level 4 |
| `BACKCOLOUR` | `background-color` | CSS Backgrounds and Borders Level 3 |
| `BACKIMAGE` | `background-image` | CSS Backgrounds and Borders Level 3 / CSS Images Level 3 |
| `FONT` | `font-family` / `font-size` / `font-weight` | CSS Fonts Module Level 3 |
| `ALIGN` | `text-align` / flex `justify-content`·`align-items` | CSS Text Level 3 / CSS Flexible Box Level 1 |
| `BORDER` | `border` | CSS Backgrounds and Borders Level 3 |
| `PADDING` | `padding` | CSS Box Model Module Level 3 |
| `MARGIN` | `margin` | CSS Box Model Module Level 3 |
| `WIDTH` | `width` | CSS Box Model Module Level 3 |
| `HEIGHT` | `height` | CSS Box Model Module Level 3 |
| `VISIBILITY` | `visibility` (hide, reserve space) / `display:none` (remove from layout) | CSS Display Level 3 (from CSS 2.1) |
| `DIRECTION` | `direction` (`ltr`/`rtl`) | CSS Writing Modes Level 3 |
| `CURSOR` | `cursor` | CSS Basic User Interface Module Level 3 |
| `PARENT` | containing block / selector context (not a property) | CSS Box Model Module Level 3 |

*`VISIBILITY` preserves the hide-but-reserve-space (`visibility:hidden`) vs remove-from-layout
(`display:none`) distinction when the blueprint states it.*

**Transforms → CSS `transform`**

| Anchor | CSS | Module |
|---|---|---|
| `ROTATE` | `transform: rotate()` | CSS Transforms Module Level 1 |
| `TRANSLATE` | `transform: translate()` — GUI move, **not** localization `TRANSLATE` | CSS Transforms Module Level 1 |

**Layering → CSS `z-index`** (plain stacking order is inferred from source order; these anchors are
for **explicit** reordering only)

| Anchor | CSS | Module |
|---|---|---|
| `BRINGTOFRONT` | higher `z-index` (positioned element) | CSS Positioned Layout Level 3 (CSS 2.1 §9.9) |
| `SENDTOBACK` | lower `z-index` (positioned element) | CSS Positioned Layout Level 3 (CSS 2.1 §9.9) |

**Containers & Controls → HTML**

`WINDOW`, `PANEL`, `BUTTON`, `TEXTBOX`, and the rest of the structural GUI categories are realized in
**[HTML](html.md)**, not CSS. CSS only styles the elements they produce.

**Events → CSS state pseudo-classes (styling only)**

CSS cannot *handle* events (run logic — that's HTML/JS), but it *can* style the interaction states
some events represent, with no script. This is presentational reaction only.

| Anchor | CSS state |
|---|---|
| `WHEN_CLICKED` | `:active` (while pressed) — presentational only |
| `LEFTCLICK` | `:active` (while pressed) — presentational only |
| `RIGHTCLICK` | Not Supported |
| `DOUBLECLICK` | Not Supported |
| `MOUSEMOVE` | Not Supported |
| `MOUSEENTER` | `:hover` |
| `MOUSEEXIT` | `:hover` absence (base rule) |
| `KEYPRESS` | `:focus` / `:focus-visible` (focus state only) |
| `WHENSCROLL` | Not Supported |
| `WHENRESIZE` | Not Supported |
| `WHENDRAG` | Not Supported |
| `WHENDROP` | Not Supported |
| `WHENLOADED` | Not Supported |
| `WHENCLOSED` | Not Supported |
| `WHENCHANGED` | `:checked` / `:valid` / `:invalid` (styling of the resulting state) |
| `WHENSELECTED` | `:checked` (styling of the resulting state) |
| `RAISE` | Not Supported |
| `EVENT` | Not Supported |

**Example**

```text
BUTTON
    BACKCOLOUR "#0066cc"
    PADDING 8
    WHEN_CLICKED (highlight)
```
```css
button {
  background-color: #0066cc;   /* BACKCOLOUR */
  padding: 8px;                /* PADDING */
}
button:active { filter: brightness(0.9); }   /* WHEN_CLICKED → :active (styling only) */
```

### 4.10 Files, directories & network

CSS *references* assets with `url()` and can style the print medium, but performs no filesystem or
socket I/O.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `FILE` | — | Not Supported |
| `OPEN` | — | Not Supported |
| `CLOSE` | — | Not Supported |
| `READ` | — | Not Supported |
| `WRITE` | — | Not Supported |
| `EOF` | — | Not Supported |
| `PRINT` | print-medium styling — `@media print` | `PRINT` → `@media print { … }` (paged presentation only) |
| `FILE.EXISTS` | — | Not Supported |
| `FILE.COPY` | — | Not Supported |
| `FILE.MOVE` | — | Not Supported |
| `FILE.DELETE` | — | Not Supported |
| `DIRECTORY.CREATE` | — | Not Supported |
| `DIRECTORY.DELETE` | — | Not Supported |
| `DIRECTORY.LIST` | — | Not Supported |
| `NETWORK.REQUEST` | asset fetch only — `url()` (background, font, image) | `NETWORK.REQUEST "bg.png"` → `background-image: url("bg.png")` |
| `NETWORK.RESPONSE` | — | Not Supported |
| `NETWORK.HEADERS` | — | Not Supported |
| `SOCKET.CONNECT` | — | Not Supported |
| `SOCKET.SEND` | — | Not Supported |
| `SOCKET.RECEIVE` | — | Not Supported |
| `SOCKET.CLOSE` | — | Not Supported |
| `PING` | — | Not Supported |
| `URL` | `url()` value (reference an asset) | `URL "font.woff2"` → `src: url("font.woff2")` |
| `CURL` | — | Not Supported |

**Example**

```text
PRINT — hide the site navigation on the printed page
URL "font.woff2" — load the brand webfont
```
```css
@media print { nav { display: none; } }   /* PRINT + "hide navigation" */
src: url("font.woff2");                    /* URL → asset reference */
```

### 4.11 Database

*Not supported* — CSS never touches a database. Every `DATABASE.*` anchor is emitted by the host
language; see its platform page.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `DATABASE.CONNECT` | — | Not Supported |
| `DATABASE.DISCONNECT` | — | Not Supported |
| `DATABASE.QUERY` | — | Not Supported |
| `DATABASE.INSERT` | — | Not Supported |
| `DATABASE.UPDATE` | — | Not Supported |
| `DATABASE.DELETE` | — | Not Supported |
| `DATABASE.BEGIN` | — | Not Supported |
| `DATABASE.COMMIT` | — | Not Supported |
| `DATABASE.ROLLBACK` | — | Not Supported |
| `DATABASE.CREATE` | — | Not Supported |
| `DATABASE.DROP` | — | Not Supported |
| `DATABASE.TABLE.CREATE` | — | Not Supported |
| `DATABASE.TABLE.DROP` | — | Not Supported |
| `DATABASE.TABLE.KEY` | — | Not Supported |
| `DATABASE.TABLE.FOREIGNKEY` | — | Not Supported |
| `DATABASE.TABLE.UNIQUE` | — | Not Supported |
| `DATABASE.TABLE.CHECK` | — | Not Supported |
| `DATABASE.TABLE.DEFAULT` | — | Not Supported |
| `DATABASE.TABLE.INDEX` | — | Not Supported |
| `DATABASE.VIEW.CREATE` | — | Not Supported |
| `DATABASE.VIEW.DROP` | — | Not Supported |
| `DATABASE.STOREDPROCEDURE` | — | Not Supported |

### 4.12 Security & data operations

CSS can *style* the validity states of a form control (presentational reaction only); it never
enforces anything — enforcement is the host language's.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `SANITIZE` | — | Not Supported |
| `ASSUME_SANITIZED` | — | Not Supported |
| `VALIDATE` | styling of validity states only — `:valid` / `:invalid` / `:required` / `:in-range` | `VALIDATE email` → `input:invalid { border-color: red; }` (display only, not enforcement) |
| `ASSUME_VALIDATED` | — | Not Supported |
| `HASH` | — | Not Supported |
| `ENCRYPT` | — | Not Supported |
| `DECRYPT` | — | Not Supported |
| `SIGN` | — | Not Supported |
| `VERIFY` | — | Not Supported |
| `TOKEN` | — | Not Supported |
| `SECRET` | — | Not Supported |
| `PRECONDITIONS` | — | Not Supported |
| `POSTCONDITIONS` | — | Not Supported |
| `INVARIANTS` | — | Not Supported |

**Example** — `VALIDATE` selects the validity pseudo-class; the prose says which field and how to flag it (styling only):

```text
VALIDATE the email field — show a red border while it is invalid
```
```css
input[type="email"]:invalid { border-color: red; }   /* VALIDATE + "email" + "red border" (display only) */
```

### 4.13 Diagnostics, serialization, environment & localization

CSS reads **UA environment variables** (`env()`) and expresses **localized presentation**
(`:lang()`, `direction`, logical properties); logging, serialization, and OS environment are host
concerns.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `LOG` | — | Not Supported |
| `ERRORHANDLER` | — | Not Supported |
| `SERIALIZE` | — | Not Supported |
| `DESERIALIZE` | — | Not Supported |
| `ENV` | user-agent environment variables — `env()` (e.g. `safe-area-inset-*`) | `ENV safe-area` → `padding: env(safe-area-inset-top)` |
| `TRANSLATE` | — | Not Supported |
| `LOCALIZE` | localized presentation — `:lang()` selector, `direction`, logical properties | `LOCALIZE ar` → `:lang(ar) { direction: rtl; }` |

**Example** — the anchors pick `env()` / `:lang()`; the prose says which variable and which locale:

```text
ENV — pad the header by the device safe-area inset at the top
LOCALIZE Arabic content to read right-to-left
```
```css
header { padding-top: env(safe-area-inset-top); }   /* ENV + "top safe-area" */
:lang(ar) { direction: rtl; }                        /* LOCALIZE + "Arabic → RTL" */
```

### 4.14 Web application & services

*Not supported* — routing, middleware, RPC, email, and sessions are backend concerns emitted by the
host language.

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `ENDPOINT` | — | Not Supported |
| `ROUTE` | — | Not Supported |
| `MIDDLEWARE` | — | Not Supported |
| `RPC` | — | Not Supported |
| `EMAIL` | — | Not Supported |
| `SESSION` | — | Not Supported |

### 4.15 Metadata & comments

| Anchor | CSS mapping | Usage — UAB → CSS |
|---|---|---|
| `//` | CSS comment `/* … */` (CSS has no line comment; converted) | `// brand palette` → `/* brand palette */` |
| `/* */` | CSS comment `/* … */` (preserved verbatim) | `/* brand palette */` → `/* brand palette */` |
| `LISTOFVARIABLES` | a `:root` custom-property block, when the variables are *style tokens* (host language pre-declares program locals) | `LISTOFVARIABLES { brand, gap }` → `:root { --brand: …; --gap: …; }` |

**Example**

```text
// brand palette
BUTTON
    BACKCOLOUR "#0066cc"
```
```css
/* brand palette */
button {                     /* BUTTON (element selected; structure is HTML) */
  background-color: #0066cc; /* BACKCOLOUR */
}
```

---

## 5. Worked example — styling the contact form

```text
Style the contact form's PANEL with a very light grey BACKCOLOUR, roomy PADDING on every
side, a readable WIDTH that is not full-bleed, and a faint hairline BORDER. Give the "Send"
BUTTON white FORECOLOUR text on the brand-blue BACKCOLOUR, a clickable CURSOR, and darken it
a little on hover.
```
```css
form {                          /* PANEL */
  background-color: #fafafa;    /* "a very light grey" -> resolved shade */
  padding: 16px;                /* "roomy on every side" -> a comfortable amount */
  max-width: 480px;             /* "readable, not full-bleed" -> capped, not fixed */
  border: 1px solid #ddd;       /* "a faint hairline" -> 1px solid */
}

button {                          /* BUTTON */
  color: white;                   /* FORECOLOUR white */
  background-color: var(--brand); /* "the brand blue" -> the design token (§4.3) */
  cursor: pointer;                /* "clickable" */
}
button:hover {                    /* "darken a little on hover" -> generated rule */
  background-color: #0055aa;
}
```


## 6. What makes CSS pause (Step 3.3)

- **Units unstated where they change layout** — a bare `WIDTH 480` is assumed `px`, but a
  percentage/`rem`/`vw` intent that's material and unstated pauses.
- **Transforms on a CSS 2.1 target** — `ROTATE`/`TRANSLATE` have no 2.1 equivalent; reported, or
  paused if a legacy target is pinned and the transform is essential.
- **Styling anchors with no HTML/UI framework** — visual intent with nothing to style.
- **Layout model unspecified** — alignment or positioning intent that could be flexbox, grid, or
  flow, where the choice materially changes the result.

---