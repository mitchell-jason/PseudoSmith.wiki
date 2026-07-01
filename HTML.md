# HTML — Engineer's Wiki

> Derived from the [HTML Living Standard](https://html.spec.whatwg.org/) and
> `references/anchors.md`. This page is for software engineers writing blueprints; it is **not** loaded at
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

HTML realizes only the **GUI** anchor categories that describe *structure and interaction*:
Containers & controls (→ elements) and Events (→ attributes / DOM handlers). Every other anchor
category keeps its heading below so this page lines up with the platform pages, but carries a
**not-supported** note instead of a mapping table: those anchors have no markup form. In the
static-site role they simply don't apply; in the UI-framework role the host language emits them —
see its platform page ([PHP](../platforms/php.md), [C#](../platforms/csharp.md)).

### 4.1 Organization & dependencies

*Not supported in HTML.* `MODULE`, `NAMESPACE`, `USES`, `DEPENDS_ON`, and the block anchors have no
markup form. Static sites have no dependency graph; in the UI-framework role the host language owns
organization — see its platform page.

### 4.2 Types & members

*Not supported in HTML.* Classes, interfaces, functions, and properties are program structure, not
markup. Emitted by the host language — see its platform page.

### 4.3 Modifiers, constants & metadata

*Not supported in HTML.* Access modifiers, constants, and code attributes have no markup form.
Emitted by the host language — see its platform page. (Document metadata like `<meta>`/`<title>` is
scaffolded automatically; see §5.)

### 4.4 Data types

*Not supported in HTML.* HTML has no type system. `INT`, `STRING`, `DECIMAL`, and the rest are host
concerns; a control's *input* type (`<input type="number">`) is a control mapping, in §4.9.

### 4.5 Operators

*Not supported in HTML.* Markup evaluates nothing. Operators are emitted by the host language — see
its platform page.

### 4.6 Flow control

*Not supported in HTML.* HTML is declarative and has no conditionals or loops. Repetition and
branching over data belong to the host language (or a templating layer) — see its platform page.

### 4.7 Memory & concurrency

*Not supported in HTML.* No allocation, threading, or synchronization exists in markup. Emitted by
the host language — see its platform page.

### 4.8 Collections, math, caching

*Not supported in HTML.* Transforms over collections and arithmetic are host concerns. HTTP-level
caching is expressed in headers/`<meta http-equiv>`, not in the anchor mapping.

### 4.9 GUI → HTML elements & events

This is HTML's home category. Structural control anchors become elements; event anchors become
attributes or DOM handlers. The **presentational** GUI categories — Styling, Transforms, Layering —
are **not** HTML's job; they resolve to CSS rules while the HTML carries only the structural hooks
(element, `class`, `id`) the CSS targets. See [CSS](css.md). Because the mapping is plain markup, the
tables list every anchor without per-anchor snippets; the worked example in §5 shows them together.
*(no native element)* marks anchors that need script or a component.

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

`COLOUR`, `FONT`, `BORDER`, `WIDTH`, `ROTATE`, `TRANSLATE`, `BRINGTOFRONT`, `SENDTOBACK`, and the
rest of the Styling / Transforms / Layering categories are presentational and resolve to
**[CSS](css.md)**, not HTML.

**Events → HTML attributes / DOM handlers**

HTML markup is static; interactivity is either a **request round-trip** (a form `POST` handled by
the host language) or a **client handler** (an `on…` attribute / `addEventListener`). Which one
depends on `TARGET_PLATFORM` and what the blueprint declares. In the static-site role there is no
host language, so an event that requires a round-trip pauses (see §6).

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

### 4.10 Files, directories & network

*Not supported in HTML.* Filesystem and socket access are host concerns. A `<form action>`,
`<a href>`, or `fetch()` call carries a *request*, but the I/O itself is the host language's — see
its platform page.

### 4.11 Database

*Not supported in HTML.* HTML never touches a database. `DATABASE.*` anchors are emitted by the host
language — see its platform page.

### 4.12 Security & data operations

*Not supported in HTML.* `SANITIZE`, `VALIDATE`, `HASH`, and the rest are host-owned. HTML surfaces
only *hints* — `<input required>`, `type="email"`, `autocomplete` — which never replace server-side
enforcement; that lives in the host language. See its platform page and `references/security.md`.

### 4.13 Diagnostics, serialization, environment & localization

*Not supported in HTML.* Logging, serialization, environment access, and localization are host
concerns. HTML carries only the `lang` attribute and text direction (`dir`) as localization hooks;
the rest is emitted by the host language — see its platform page.

### 4.14 Web application & services

*Not supported in HTML.* Routing, middleware, RPC, email, and sessions are backend concerns. HTML
provides the `<form>`/`<a>` that *targets* a route, but the endpoint itself is the host language's —
see its platform page.

### 4.15 Metadata & comments

| Anchor | HTML mapping | Usage — UAB → HTML |
|---|---|---|
| `//` / `/* */` | HTML comment `<!-- … -->` (preserved verbatim) | `// nav starts here` → `<!-- nav starts here -->` |
| `LISTOFVARIABLES` | *not supported* — no markup form (host language pre-declares locals) | — |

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

## 7. Source references

- [HTML Living Standard](https://html.spec.whatwg.org/) — the element and attribute authority for
  this page.
- `references/anchors.md` — GUI anchor definitions and target-mapping rules.
- [CSS](css.md) — the styling companion (Styling / Transforms / Layering anchors).
- Host platform pages — [PHP](../platforms/php.md), [C#](../platforms/csharp.md), and others — for
  every non-GUI anchor category (the UI-framework role only; static sites have no host).
