# HTML — Engineer's Wiki

> Derived from the [HTML Living Standard](https://html.spec.whatwg.org/) and
> `references/anchors.md`. This page is for humans writing blueprints; it is **not** loaded at
> translation time. If it conflicts with the references, the references win.

---

## 1. Overview — what targeting HTML means

HTML plays **two roles** in UAB, and which one is in play changes how a blueprint is read:

- **HTML as the target language** (`TARGET_LANGUAGE: HTML`) — for a **simple static website**:
  a page (or set of pages) with structure and content but no server- or client-side logic. There
  is no host language behind it; the blueprint's GUI anchors *are* the whole program, and the
  non-GUI anchor categories (logic, data, database, …) simply have nothing to render — a blueprint
  that leans on them isn't a static site and should target a real host language instead.
- **HTML as a UI framework** (`TARGET_UI_FRAMEWORK: HTML`) — for a **larger project split into a
  frontend and a backend**: HTML is the *view* and a host language (PHP, Python, C#, Ruby,
  Node/JS, Go, Java) owns all the logic. The same GUI anchors produce the same markup regardless
  of which backend emits it.

Either way HTML is host-agnostic markup, and three responsibilities stay split:

- **HTML = structure + semantics.** Containers, controls, media, and the document outline. This
  page.
- **CSS = presentation.** Colour, fonts, spacing, transforms, stacking. See [CSS](css.md).
- **Host language = behaviour** (UI-framework role only). Data, validation, persistence, and any
  server- or client-side logic. See that language's platform page (e.g. [PHP](../platforms/php.md),
  [C#](../platforms/csharp.md)).

As a *UI framework* on a language with more than one GUI option, HTML is never chosen silently — a
blueprint with GUI anchors but no framework pauses. Some hosts whose *only* GUI target is the web
default to HTML/CSS and report it rather than pausing (e.g. [PHP](../platforms/php.md)).

---

## 2. Header fields that matter for HTML

| Field | Why it matters for HTML |
|---|---|
| `TARGET_LANGUAGE: HTML` | Selects the **static-site** role — HTML is the whole output and there is no host language. |
| `TARGET_UI_FRAMEWORK: HTML` | Selects the **view-layer** role — HTML realizes GUI anchors and the declared `TARGET_LANGUAGE` owns the logic. |
| `TARGET_PLATFORM` | Distinguishes server-rendered markup from a browser/client context; affects how events are wired (round-trip vs client JS). |
| styling | Presentational anchors resolve to [CSS](css.md); HTML carries only structural/semantic attributes. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

HTML is a **Living Standard** — there are no version numbers to pin. The translator emits current,
semantic HTML and does not gate features behind a `TARGET_LANGUAGE_VERSION`. A few semantic
elements are newer than others and degrade in very old browsers; the substitution is reported when
it matters:

| Element | Modern (default) | Very old browsers |
|---|---|---|
| `<dialog>` | native modal (`DIALOG`) | `<div role="dialog">` + report |
| `<details>` | native disclosure (`TREE`) | scripted expand/collapse + report |
| `<progress>` | native bar (`PROGRESSBAR`) | styled `<div>` + report |
| semantic sectioning (`<nav>`, `<section>`, `<footer>`) | used freely | `<div>` with ARIA `role` + report |

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the platform pages. HTML's home category is the **GUI** anchors (§4.9), but many
other anchors have a reasonable HTML interpretation — a document is organized with linked resources,
data-carrying intents surface as attributes/metadata, and so on. Where an anchor has no HTML form the
row is kept and the **Usage** column says **Not Supported**. Presentational anchors
(Styling, Transforms, Layering) belong to **[CSS](css.md)** and are noted in §4.9.

### 4.1 Organization & dependencies

An HTML document *is* an organizational unit, and it declares its dependencies with linked
resources — stylesheets, scripts, and other assets.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `MODULE` | a document or `<template>` partial | `MODULE "Header"` → `header.html` partial / `<template id="header">` |
| `NAMESPACE` | `xmlns` (XML / SVG / MathML namespaces) | `NAMESPACE svg` → `<svg xmlns="http://www.w3.org/2000/svg">` |
| `USES` | linked resource — `<link>` / `<script src>` | `USES "app.css"` → `<link rel="stylesheet" href="app.css">`; `USES "app.js"` → `<script src="app.js"></script>` |
| `DEPENDS_ON` | required asset hint — `<link rel="preload"/"modulepreload">` | `DEPENDS_ON "app.js"` → `<link rel="modulepreload" href="app.js">` |
| `START` | element opening tag | `PANEL START …` → `<div> …` |
| `END` | element closing tag | `… END` → `… </div>` |

**Example** — `MODULE`/`USES` are the anchors; the prose names the page and describes each dependency:

```text
MODULE "Page" — the public landing page
    USES the shared stylesheet "styles.css"
    USES the interactivity script "app.js", loaded deferred
```
```html
<!doctype html>
<html lang="en">
<head>
  <link rel="stylesheet" href="styles.css">  <!-- USES -->
  <script src="app.js" defer></script>        <!-- USES -->
</head>
<body><!-- MODULE "Page" --></body>
</html>
```

### 4.2 Types & members

HTML has no type system, but the `CLASS` anchor maps to the `class="…"` attribute — a named
category shared across elements (the hook CSS's `.name` selector targets) — and a document-level
"property" is metadata.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `CLASS` | `class="…"` attribute — a named category shared across elements (the hook CSS's `.name` selector targets, see [CSS](css.md) §4.2) | `CLASS Card` → `<div class="card">…</div>` |
| `STRUCT` | — | Not Supported |
| `ENUM` | — | Not Supported |
| `INTERFACE` | — | Not Supported |
| `DELEGATE` | — | Not Supported |
| `RECORD` | — | Not Supported |
| `PROCEDURE` | — | Not Supported |
| `FUNCTION` | — | Not Supported |
| `PROPERTY` | document metadata `<meta>` / an element attribute | `PROPERTY author = "…"` → `<meta name="author" content="…">` |
| `CONSTRUCTOR` | — | Not Supported |
| `DESTRUCTOR` | — | Not Supported |
| `EXTENDS` | customized built-in element (`is=`) | `Btn EXTENDS button` → `<button is="fancy-button">` (definition in JS) |
| `IMPLEMENTS` | — | Not Supported |
| `GENERIC` | — | Not Supported |
| `PUBLIC` | — | Not Supported |
| `PRIVATE` | shadow-DOM encapsulation (Web Components) | `PRIVATE …` → markup inside a `#shadow-root` |
| `PROTECTED` | — | Not Supported |
| `INTERNAL` | — | Not Supported |

**Example** — `CLASS` names a category on a body element; the prose supplies the name:

```text
CLASS Card — a reusable article card
```
```html
<div class="card">…</div>                      <!-- CLASS "Card" → shared category -->
```

A document-level `PROPERTY` is a separate concern — it becomes `<head>` metadata, not a member of any body element:

```text
PROPERTY author = "Ada Lovelace" recorded as document metadata
```
```html
<meta name="author" content="Ada Lovelace">    <!-- PROPERTY → document metadata -->
```

### 4.3 Modifiers, constants & metadata

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `CONSTANT` | — | Not Supported |
| `READONLY` | `readonly` attribute on form controls | `READONLY field` → `<input readonly>` |
| `STATIC` | — | Not Supported |
| `ABSTRACT` | — | Not Supported |
| `ATTRIBUTE` | HTML attribute / `data-*` / microdata (`itemprop`) | `ATTRIBUTE role "navigation"` → `<nav role="navigation">` |
| `ANNOTATION` | HTML attribute / microdata (synonym) | `ANNOTATION itemprop "name"` → `<span itemprop="name">` |
| `DECORATOR` | HTML attribute / `data-*` (synonym) | `DECORATOR data-tip "…"` → `<button data-tip="…">` |

**Example** — `READONLY`/`ATTRIBUTE` are the anchors; the prose says which element and which value:

```text
READONLY the generated "code" field so users can copy but not edit it
ATTRIBUTE role = "navigation" on the main menu
```
```html
<input value="ABC-123" readonly>   <!-- READONLY → copy-only "code" field -->
<nav role="navigation">…</nav>     <!-- ATTRIBUTE role = "navigation" -->
```

### 4.4 Data types

HTML has no type system, so a data-type anchor has **no automatic rendering** — it is not inherently
an input. It surfaces only when the value is either **entered** (a form field whose `type`/constraint
attributes carry the type — overlaps §4.9 controls) or **displayed** (`<data value>` / `<output>`,
`<time datetime>`, or plain formatted text). Which of the two applies is decided by the surrounding
intent, never by the type alone. The mapping column lists both contexts as **entry:** / **display:**.
Even within *entry*, HTML offers more than one form — a native control **or** a richer widget (e.g. a
scripted datepicker). The wiki lists the candidates; the translator resolves the specific one from
blueprint intent — the choice is **not decided here**.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `INT` | entry: `<input type="number" step="1">`; display: `<data value>` / text | displayed `INT count` → `<data value="42">42</data>`; entered → `<input type="number" step="1">` |
| `SHORT` | entry: `<input type="number" step="1">` (range noted); display: `<data value>` / text | as `INT`, narrower range |
| `LONG` | entry: `<input type="number" step="1">`; display: `<data value>` / text | as `INT`, wider range |
| `UNSIGNED` | entry: `<input type="number" min="0">`; display: `<data value>` / text | `UNSIGNED u` entered → `<input type="number" min="0">` |
| `BYTE` | entry: `<input type="number" min="0" max="255">`; display: `<data value>` / text | `BYTE b` entered → `<input type="number" min="0" max="255">` |
| `FLOAT` | entry: `<input type="number" step="any">`; display: `<data value>` / formatted text | `FLOAT f` displayed → `<data value="3.14">3.14</data>` |
| `DOUBLE` | entry: `<input type="number" step="any">`; display: `<data value>` / formatted text | as `FLOAT` |
| `DECIMAL` | entry: `<input type="number" step="any">`; display: `<data value>` / formatted text (exactness is host) | `DECIMAL amt` entered → `<input type="number" step="0.01">` |
| `CURRENCY` | entry: `<input type="number" step="0.01">`; display: `<data value>` / formatted text (formatting is host) | `CURRENCY price` displayed → `<data value="9.99">$9.99</data>` |
| `STRING` | entry: `<input type="text">` / `<textarea>`; display: text content | `STRING name` entered → `<input type="text">` |
| `CHAR` | entry: `<input type="text" maxlength="1">`; display: text content | `CHAR c` entered → `<input type="text" maxlength="1">` |
| `BOOLEAN` | entry: `<input type="checkbox">`; display: text (`Yes`/`No`) | `BOOLEAN ok` entered → `<input type="checkbox">` |
| `DATE` | entry: native `<input type="date">` or a scripted datepicker widget; display: `<time datetime>` | `DATE born` — resolved by intent: entry → `<input type="date">`; display → `<time datetime="1990-05-01">…</time>` |
| `DATETIME` | entry: `<input type="datetime-local">`; display: `<time datetime>` | `DATETIME ts` displayed → `<time datetime="2026-07-01T09:00">…</time>` |
| `TIME` | entry: `<input type="time">`; display: `<time datetime>` | `TIME t` entered → `<input type="time">` |
| `GUID` | entry: `<input type="text" pattern="…">`; display: text content | `GUID id` entered → `<input type="text" pattern="[0-9a-f-]{36}">` |
| `UUID` | entry: `<input type="text" pattern="…">`; display: text content | `UUID id` entered → `<input type="text" pattern="[0-9a-f-]{36}">` |
| `POINTER` | — | Not Supported |
| `REFERENCE` | — | Not Supported |
| `REF` | — | Not Supported |
| `ARRAY` | — | Not Supported |
| `LIST` | — | Not Supported |
| `COLLECTION` | — | Not Supported |
| `DICTIONARY` | — | Not Supported |
| `TUPLE` | — | Not Supported |
| `NULLABLE` | optional field (omit `required`) | `NULLABLE note` → `<input>` (no `required`) |
| `TRUE` | boolean attribute present / `checked` | `TRUE` → `checked` |
| `FALSE` | boolean attribute absent / unchecked | `FALSE` → (attribute omitted) |
| `NULL` | empty value / absent attribute | `NULL` → `value=""` |
| `NIL` | empty value / absent attribute | `NIL` → `value=""` |

**Example** — the data type never decides the HTML on its own. The **anchors around it** supply the
structure and guardrails; the **natural language** fills the specifics. The same `DATE` resolves
differently depending on which control anchor wraps it — it is **not decided by the type**.

Wrapped in an `INPUT`, it is a native date field:

```text
INPUT DATE born
```
```html
<input type="date" name="born">      <!-- INPUT + DATE → native date field "born" -->
```

Wrapped in a `PANEL` with a `DATEPICKER`, the anchors scaffold a widget and the prose supplies the detail:

```text
PANEL CLASS "born" with an ATTRIBUTE role = "group"
    DATEPICKER with today as the selected value
END
```
```html
<div class="born" role="group">                          <!-- PANEL + CLASS "born" + ATTRIBUTE role -->
  <div class="datepicker" data-value="2026-07-01"></div>  <!-- DATEPICKER, selected = today -->
</div>
```

With no control anchor — a `DATE` the prose only *shows* — it becomes display markup, not an input:

```text
born (a DATE) is only shown, never entered
```
```html
<time datetime="1990-05-01">1 May 1990</time>    <!-- displayed → <time>, not an input -->
```

### 4.5 Operators

*HTML evaluates nothing* — every operator is emitted by the host language / JS.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `=` | — | Not Supported |
| `ASSIGN` | — | Not Supported |
| `==` | — | Not Supported |
| `===` | — | Not Supported |
| `!=` | — | Not Supported |
| `AND` | — | Not Supported |
| `OR` | — | Not Supported |
| `XOR` | — | Not Supported |
| `NOT` | — | Not Supported |
| `SHIFTLEFT` | — | Not Supported |
| `SHIFTRIGHT` | — | Not Supported |
| `MOD` | — | Not Supported |
| `EXP` | — | Not Supported |
| `CAST` | — | Not Supported |

### 4.6 Flow control

*HTML is declarative* — no conditionals, loops, or error handling. All emitted by the host
language / JS.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `IF` | — | Not Supported |
| `ELSEIF` | — | Not Supported |
| `ELSE` | — | Not Supported |
| `ENDIF` | — | Not Supported |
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

### 4.7 Memory & concurrency

No memory model or threading in markup; the one exception is deferred/async **script loading**.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `ASYNC` | `<script async>` / `defer` (async loading) | `ASYNC "app.js"` → `<script src="app.js" async></script>` |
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

**Example** — the `ASYNC` anchor is the guardrail (a non-blocking load); the natural language names *what* to load and *why*:

```text
ASYNC load the analytics script "app.js" so it does not block first paint
```
```html
<script src="app.js" async></script>  <!-- ASYNC → non-blocking; "analytics script" names the resource -->
```

### 4.8 Collections, math, caching

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `MAP` | — | Not Supported |
| `FILTER` | — | Not Supported |
| `SORT` | — | Not Supported |
| `FIND` | — | Not Supported |
| `GROUP` | — | Not Supported |
| `UNIQUE` | — | Not Supported |
| `LINQ` | — | Not Supported |
| `MATH` | — | Not Supported |
| `RANDOM` | — | Not Supported |
| `CACHE` | HTTP cache hint — `<meta http-equiv="Cache-Control">` / `<link rel="preload">` | `CACHE preload "a.js"` → `<link rel="preload" href="a.js" as="script">` |

**Example** — `CACHE` is the anchor; the prose "preload … early" selects the *preload* hint over a `Cache-Control` meta:

```text
CACHE the main script "app.js" by preloading it early so it is ready on navigation
```
```html
<link rel="preload" href="app.js" as="script">  <!-- CACHE + "preload" → early-fetch hint -->
```

### 4.9 GUI → HTML elements & events

This is HTML's home category. Structural control anchors become elements; event anchors become
attributes or DOM handlers. The **presentational** GUI categories — Styling, Transforms, Layering —
are **not** HTML's job; they resolve to CSS rules while the HTML carries only the structural hooks
(element, `class`, `id`) the CSS targets. See [CSS](css.md). *(no native element)* marks anchors that
need script or a component.

**Containers & controls → HTML elements**

| Anchor | HTML |
|---|---|
| `WINDOW` | page document (`<html><body>`) |
| `DIALOG` | `<dialog>` |
| `PANEL` | `<div>` |
| `TAB` | `<section>` (tab panel) |
| `TABCONTROL` | `<div role="tablist">` + panels (script) |
| `SPLITTER` | CSS `resize` / script *(no native element)* |
| `GROUPBOX` | `<fieldset>` + `<legend>` |
| `SCROLLAREA` | `<div>` + CSS `overflow:auto` |
| `BUTTON` | `<button>` |
| `SWITCH` | `<input type="checkbox">` (styled switch) |
| `TOGGLE` | `<input type="checkbox">` (styled toggle) |
| `LABEL` | `<label>` |
| `TEXTBOX` | `<input type="text">` |
| `INPUT` | `<input>` (synonym of `TEXTBOX`) |
| `TEXTAREA` | `<textarea>` |
| `DROPDOWN` | `<select>` |
| `COMBOBOX` | `<input list="…">` + `<datalist>` (synonym of `DROPDOWN`) |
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
| `MAP` | `<iframe>` / script map *(no native element)* |
| `CANVAS` | `<canvas>` |
| `WEBBROWSER` | `<iframe>` |
| `TOOLTIP` | `title` attribute |
| `MENU` | `<nav>` / `<menu>` |
| `MENUBAR` | `<nav>` / `<menu>` |
| `MENUITEM` | `<li>` / `<a>` |
| `CONTEXTMENU` | `oncontextmenu` handler *(no native element)* |
| `TOOLBAR` | `<div role="toolbar">` |
| `STATUSBAR` | `<footer>` / `<div>` |
| `TRAYICON` | none — OS desktop feature *(no web equivalent)* |

*Nesting defines parent/child; explicit `PARENT` overrides it. Leaf controls should not contain
children — the translator moves them to the nearest valid parent and reports it.*

**Styling, Transforms, Layering → CSS**

`COLOUR`, `FORECOLOUR`, `BACKCOLOUR`, `BACKIMAGE`, `FONT`, `ALIGN`, `BORDER`, `PADDING`, `MARGIN`,
`WIDTH`, `HEIGHT`, `VISIBILITY`, `DIRECTION`, `CURSOR`, `PARENT`, `ROTATE`, `TRANSLATE`,
`BRINGTOFRONT`, `SENDTOBACK` are presentational and resolve to **[CSS](css.md)**, not HTML.

**Events → HTML attributes / DOM handlers**

Interactivity is either a **request round-trip** (a form `POST` handled by the host language) or a
**client handler** (an `on…` attribute / `addEventListener`). Which one depends on `TARGET_PLATFORM`
and what the blueprint declares. In the static-site role there is no host language, so an event that
requires a round-trip pauses (see §6).

| Anchor | HTML / DOM mapping |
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
| `RAISE` | `dispatchEvent` (script) |
| `EVENT` | `addEventListener` / custom event |

**Example** — anchors give the structure (`PANEL`, `BUTTON`, `WHEN_CLICKED`); the prose supplies the class, the caption and the handler:

```text
PANEL CLASS "toolbar" START
    BUTTON "Save" with a primary style, WHEN_CLICKED CALL save the form
END
```
```html
<div class="toolbar">                                    <!-- PANEL + CLASS "toolbar" -->
  <button class="btn-primary" onclick="save()">Save</button>  <!-- BUTTON "Save" + style + WHEN_CLICKED -->
</div>
```

### 4.10 Files, directories & network

The browser can *select* a file and *issue* requests via markup; filesystem I/O and socket access
are host concerns.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `FILE` | `<input type="file">` (user file selection) | `FILE upload` → `<input type="file">` |
| `OPEN` | `<input type="file">` (select) | `OPEN "*.csv"` → `<input type="file" accept=".csv">` |
| `CLOSE` | — | Not Supported |
| `READ` | — | Not Supported |
| `WRITE` | — | Not Supported |
| `EOF` | — | Not Supported |
| `PRINT` | — | Not Supported |
| `FILE.EXISTS` | — | Not Supported |
| `FILE.COPY` | — | Not Supported |
| `FILE.MOVE` | — | Not Supported |
| `FILE.DELETE` | — | Not Supported |
| `DIRECTORY.CREATE` | — | Not Supported |
| `DIRECTORY.DELETE` | — | Not Supported |
| `DIRECTORY.LIST` | `<input type="file" webkitdirectory>` (folder select) | `DIRECTORY.LIST` → `<input type="file" webkitdirectory>` |
| `NETWORK.REQUEST` | `<a href>` / `<form action>` / resource fetch (`src`) | `NETWORK.REQUEST "/x"` → `<a href="/x">` |
| `NETWORK.RESPONSE` | — | Not Supported |
| `NETWORK.HEADERS` | — | Not Supported |
| `SOCKET.CONNECT` | — | Not Supported |
| `SOCKET.SEND` | — | Not Supported |
| `SOCKET.RECEIVE` | — | Not Supported |
| `SOCKET.CLOSE` | — | Not Supported |
| `PING` | `<a ping="…">` (hyperlink auditing) | `PING "/log"` → `<a href="…" ping="/log">` |
| `URL` | `href` / `src` / `<base href>` | `URL "/p"` → `<a href="/p">` |
| `CURL` | — | Not Supported |

**Example** — the anchors (`FILE`, `URL`) fix the structure; the prose supplies the accepted types and link text:

```text
FILE upload — let the user pick a CSV or Excel file
URL "/download" labelled "Export"
```
```html
<input type="file" accept=".csv,.xlsx">   <!-- FILE + "CSV or Excel" → accept filter -->
<a href="/download">Export</a>            <!-- URL + "Export" → link text -->
```

### 4.11 Database

*Not supported* — HTML never touches a database. Every `DATABASE.*` anchor is emitted by the host
language; see its platform page.

| Anchor | HTML mapping | Usage — UAB → HTML |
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

HTML surfaces *client-side hints* — masked entry, constraint validation — which never replace
server-side enforcement in the host language.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `SANITIZE` | — | Not Supported |
| `ASSUME_SANITIZED` | — | Not Supported |
| `VALIDATE` | constraint-validation attributes (`required`, `pattern`, `min`/`max`, `type`) | `VALIDATE email` → `<input type="email" required>` |
| `ASSUME_VALIDATED` | — | Not Supported |
| `HASH` | — | Not Supported |
| `ENCRYPT` | — | Not Supported |
| `DECRYPT` | — | Not Supported |
| `SIGN` | — | Not Supported |
| `VERIFY` | — | Not Supported |
| `TOKEN` | carried in a hidden field (host generates the value) | `TOKEN csrf` → `<input type="hidden" name="csrf" value="…">` |
| `SECRET` | masked entry `<input type="password">` (display only, not storage) | `SECRET pw` → `<input type="password">` |
| `PRECONDITIONS` | client-side input constraints (`required`, advisory only) | `PRECONDITIONS name required` → `<input required>` |
| `POSTCONDITIONS` | — | Not Supported |
| `INVARIANTS` | — | Not Supported |

**Example** — `VALIDATE`/`SECRET` are the guardrails; the prose says which field and which rule:

```text
VALIDATE the email field — it is required and must be a valid address
SECRET the password field so it is masked on entry
```
```html
<input type="email" name="email" required>   <!-- VALIDATE + "required, valid address" -->
<input type="password" name="pw">             <!-- SECRET → masked entry -->
```

### 4.13 Diagnostics, serialization, environment & localization

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `LOG` | — | Not Supported |
| `ERRORHANDLER` | `onerror` attribute / `<noscript>` fallback | `<img onerror="…">` / `<noscript>…</noscript>` |
| `SERIALIZE` | embedded data — `<script type="application/json">` / JSON-LD | `SERIALIZE data AS JSON` → `<script type="application/json">…</script>` |
| `DESERIALIZE` | — | Not Supported |
| `ENV` | — | Not Supported |
| `TRANSLATE` | `translate` attribute (translation hint) | `TRANSLATE off` → `<span translate="no">` |
| `LOCALIZE` | `lang` / `dir` / `<time datetime>` hooks | `LOCALIZE "en-GB"` → `<html lang="en-GB">` |

**Example** — the anchors pick the mechanism; the prose supplies the locale and the payload:

```text
LOCALIZE the document to British English
SERIALIZE the current user record AS JSON so the client script can read it
```
```html
<html lang="en-GB">                                          <!-- LOCALIZE + "British English" -->
<script type="application/json">{"name":"Ada"}</script>     <!-- SERIALIZE + "user record AS JSON" -->
```

### 4.14 Web application & services

HTML *targets* routes and mail clients; the endpoints and services themselves live in the host
language.

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `ENDPOINT` | — | Not Supported |
| `ROUTE` | `<a href>` / `<form action>` targeting a route | `ROUTE "/users"` → `<a href="/users">` (endpoint is host) |
| `MIDDLEWARE` | — | Not Supported |
| `RPC` | — | Not Supported |
| `EMAIL` | `mailto:` link (opens client; does not send) | `EMAIL to "x@y"` → `<a href="mailto:x@y">` |
| `SESSION` | — | Not Supported |

**Example** — `ROUTE`/`EMAIL` fix the link kind; the prose gives the target and the visible label:

```text
ROUTE to the "/users" page, shown as "Manage users"
EMAIL the support address "help@acme.com", labelled "Contact support"
```
```html
<a href="/users">Manage users</a>                    <!-- ROUTE + label (endpoint is host) -->
<a href="mailto:help@acme.com">Contact support</a>   <!-- EMAIL + label -->
```

### 4.15 Metadata & comments

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `//` | HTML comment `<!-- … -->` (preserved verbatim) | `// nav starts here` → `<!-- nav starts here -->` |
| `/* */` | HTML comment `<!-- … -->` (preserved verbatim) | `/* banner */` → `<!-- banner -->` |
| `LISTOFVARIABLES` | — | Not Supported |

**Example**

```text
// primary navigation
MENU
    MENUITEM "Home"
    MENUITEM "About"
```
```html
<!-- primary navigation -->
<nav>                     <!-- MENU -->
  <ul>
    <li><a href="/">Home</a></li>    <!-- MENUITEM -->
    <li><a href="/about">About</a></li>
  </ul>
</nav>
```

---

## 5. Worked example — a contact form

In the UI-framework role the host language (not shown) supplies the data and handles the `POST`; in
the static-site role the same markup renders but the `action` would point at an external handler.
Styling is deferred to [CSS](css.md).

```text
// TARGET_UI_FRAMEWORK : HTML   (host language handles the POST)
WINDOW "Contact us"
    GROUPBOX "Your details"
        LABEL "Name"
        TEXTBOX name
        LABEL "Email"
        TEXTBOX email
        LABEL "Message"
        TEXTAREA message
        BUTTON "Send" WHEN_CLICKED submit
```
```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Contact us</title></head>
<body>
  <form method="post" action="/contact">     <!-- WHEN_CLICKED -> form POST -->
    <fieldset>                                <!-- GROUPBOX -->
      <legend>Your details</legend>
      <label for="name">Name</label>          <!-- LABEL -->
      <input type="text" id="name" name="name">        <!-- TEXTBOX -->
      <label for="email">Email</label>
      <input type="text" id="email" name="email">
      <label for="message">Message</label>
      <textarea id="message" name="message"></textarea> <!-- TEXTAREA -->
      <button type="submit">Send</button>     <!-- BUTTON -->
    </fieldset>
  </form>
</body>
</html>
```

What the translator inferred without pausing: the document scaffold (`<!doctype>`, `<head>`,
`charset`), `for`/`id` wiring between `LABEL` and its control, and the `<form>` wrapper implied by
`WHEN_CLICKED` on a server-rendered page. What it would report: that the form's `action` handler is
the host language's responsibility (or, in the static-site role, must be an external URL), and that
`TEXTBOX email` is `type="text"` (not `type="email"`) unless the blueprint asks for email validation.

---

## 6. What makes HTML pause (Step 3.3)

- **Role unclear** — GUI anchors alongside logic/data anchors, with neither `TARGET_LANGUAGE: HTML`
  (static site) nor a host `TARGET_LANGUAGE` + `TARGET_UI_FRAMEWORK: HTML` (view layer) settling
  which role applies.
- **Interactivity beyond markup** — an event anchor implies behaviour but the blueprint doesn't say
  whether it's a server round-trip or client JS, and `TARGET_PLATFORM` doesn't settle it (in the
  static-site role a round-trip event has no host to handle it).
- **Anchors with no native element** — `TRAYICON` (no web equivalent), `MAP`, `CONTEXTMENU`,
  `SPLITTER`: approximated + reported, or paused if the intent is material.
- **Non-GUI intent in a static site** — logic, data, or database anchors under `TARGET_LANGUAGE:
  HTML`, which has nothing to render them.
- **Semantic vs generic markup** when it changes accessibility (e.g. a styled `<div>` where a
  `<button>` is meant).

---