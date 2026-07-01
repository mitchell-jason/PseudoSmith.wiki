# WinForms — UI Framework Wiki (C#)

> Derived from `references/platforms/csharp.md` (GUI section) and `references/anchors.md`
> (GUI Anchors). This page is for the software engineer writing blueprints; it is **not** loaded at translation
> time. If it conflicts with those references, the references win.
>
> Companion page: [C# platform wiki](../platforms/csharp.md). See the other C# UI frameworks:
> [WPF](wpf.md) · [.NET MAUI](maui.md) · [Avalonia](avalonia.md).

---

## 1. Overview — what targeting WinForms means

**WinForms** (`System.Windows.Forms`) is the **default** C# GUI framework on Windows. It is
**Windows-only** — the translator will not emit it for a Linux or macOS `TARGET_PLATFORM` (it would
pause and steer toward Avalonia/MAUI, see §6).

Paradigm: **imperative code-behind**. Controls are objects you create, set properties on, and add to
a parent's `Controls` collection. There is no XAML and no built-in MVVM — event handlers are wired
directly (`button.Click += …`). This makes WinForms the most literal mapping of the GUI anchors:
each control anchor becomes a `new` object, each styling anchor a property assignment, each event
anchor a `+=` handler.

Unlike [HTML](html.md)/[CSS](css.md) — which are *only* a view layer and answer "Not Supported" for
logic, data, and persistence — WinForms is a **C# framework** running on the full C# host language.
So the non-GUI anchor categories (§4.1–4.8, §4.10–4.15) *are* supported: they are realized by
**C# itself**, not by WinForms. WinForms' own contribution is exactly one category — the **GUI**
(§4.9). Every non-GUI section on this page therefore defers to the matching section of
[csharp.md](../platforms/csharp.md).

When the blueprint requests a runnable app (a `Form` with an entry point), delivery is upgraded to
at least `both` (`references/header-schema.md`).

---

## 2. Header fields that matter for WinForms

| Field | Why it matters for WinForms |
|---|---|
| `TARGET_UI_FRAMEWORK: WinForms` | Selects this framework. Also the **default** when GUI is needed on Windows and none is declared. |
| `TARGET_PLATFORM` | Must be **Windows**. WinForms on Linux/macOS pauses at Step 3.3. |
| `TARGET_LANGUAGE_VERSION` | `.NET 8` default; WinForms also runs on .NET Framework 4.x for legacy targets. |
| `NAMING_CONVENTIONS` | `PascalCase` types/members is the C# idiom. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

WinForms tracks its C# host: the translator targets **.NET 8 / C# 12** by default, and the same
version gates described on [csharp.md](../platforms/csharp.md) §3 (`record`, file-scoped namespaces,
`required`, collection expressions, …) apply to the code-behind. Two WinForms-specific notes:

| Target | Behaviour |
|---|---|
| **.NET 8** (default) | Modern WinForms on modern .NET; the default emission. |
| **.NET Framework 4.x** | Supported for **legacy** targets; pin it and the host falls back per csharp.md §3 (no file-scoped namespaces, `Newtonsoft.Json` only if declared, etc.). |
| Platform | WinForms is **Windows-only** — a non-Windows `TARGET_PLATFORM` pauses (see §6); it is not gated by version. |

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with [csharp.md](../platforms/csharp.md) and the other framework pages. WinForms' home
category is the **GUI** anchors (§4.9) — the one category WinForms itself realizes. For **every other
category**, WinForms adds nothing: the anchors are supported by the **C# host language**, so each row
maps to the C# host and its **Usage** column defers to the matching section of
[csharp.md](../platforms/csharp.md). `…` marks an elided body.

### 4.1 Organization & dependencies

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `MODULE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `NAMESPACE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `USES` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `DEPENDS_ON` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `START` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `END` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |

### 4.2 Types & members

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `CLASS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `STRUCT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `ENUM` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `INTERFACE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `DELEGATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `RECORD` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `PROCEDURE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `FUNCTION` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `PROPERTY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `CONSTRUCTOR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `DESTRUCTOR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `EXTENDS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `IMPLEMENTS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `GENERIC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `PUBLIC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `PRIVATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `PROTECTED` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |
| `INTERNAL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.2 |

### 4.3 Modifiers, constants & metadata

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `CONSTANT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `READONLY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `STATIC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `ABSTRACT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `ATTRIBUTE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `ANNOTATION` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `DECORATOR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |

### 4.4 Data types

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `INT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `SHORT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `LONG` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `UNSIGNED` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `BYTE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `FLOAT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `DOUBLE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `DECIMAL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `CURRENCY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `STRING` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `CHAR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `BOOLEAN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `DATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `DATETIME` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `TIME` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `GUID` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `UUID` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `POINTER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `REFERENCE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `REF` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `ARRAY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `LIST` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `COLLECTION` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `DICTIONARY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `TUPLE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `NULLABLE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `TRUE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `FALSE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `NULL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |
| `NIL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.4 |

### 4.5 Operators

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `=` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `ASSIGN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `==` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `===` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `!=` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `AND` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `OR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `XOR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `NOT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `SHIFTLEFT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `SHIFTRIGHT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `MOD` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `EXP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |
| `CAST` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.5 |

### 4.6 Flow control

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `IF` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `ELSEIF` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `ELSE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `ENDIF` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `SWITCH` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `CASE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `DEFAULT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `ENDCASE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `MATCH` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `PATTERN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `FOR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `ENDFOR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `WHILE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `DO` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `REPEAT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `UNTIL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `BREAK` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `CONTINUE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `RETURN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `EXIT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `CALL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `YIELD` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `USING` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `TRY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `CATCH` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `FINALLY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |
| `THROW` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.6 |

### 4.7 Memory & concurrency

WinForms adds nothing here — these anchors are realized by the C# host language. (Note: UI updates
from background work must marshal back to the UI thread — `Control.Invoke`/`BeginInvoke` — but the
concurrency primitives themselves are C#'s.)

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `ASYNC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `NEW` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `DELETE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `FREE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `ALLOCATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `REALLOC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `SIZEOF` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `STACK` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `HEAP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `GARBAGECOLLECTION` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `THREAD` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `THREADPOOL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `MUTEX` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `SEMAPHORE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `BARRIER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `LOCK` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `UNLOCK` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `JOIN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `SLEEP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `WAIT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `NOTIFY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `AWAIT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `COROUTINE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `TIMER` | C# host (WinForms also has `System.Windows.Forms.Timer` for UI-thread ticks) | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `STOP_TIMER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `CRON` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |

### 4.8 Collections, math, caching

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `MAP` | C# host (LINQ `Select`) — the transform op, not the map widget | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `FILTER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `SORT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `FIND` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `GROUP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `UNIQUE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `LINQ` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `MATH` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `RANDOM` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `CACHE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |

### 4.9 GUI → WinForms

This is WinForms' **home** category — the one place the framework itself realizes the anchors.
Control anchors become `new` control objects, styling anchors become per-control property
assignments (no CSS, no XAML), and event anchors become `+=` handlers. Nested anchors become
`parent.Controls.Add(child)`; explicit `PARENT` overrides nesting. `…` marks an elided body.

**Containers**

| Anchor | WinForms type | Usage — UAB → C# |
|---|---|---|
| `WINDOW` | `Form` | `WINDOW "Contact"` → `class ContactForm : Form` |
| `DIALOG` | `Form` (`ShowDialog()` for modal) | `DIALOG "Confirm"` → `new ConfirmForm().ShowDialog()` |
| `PANEL` | `Panel` / `FlowLayoutPanel` / `TableLayoutPanel` | `PANEL` → `new TableLayoutPanel { … }` |
| `TAB` | `TabPage` | `TAB` → `new TabPage("…")` |
| `TABCONTROL` | `TabControl` | `TABCONTROL` → `new TabControl()` |
| `SPLITTER` | `SplitContainer` | `SPLITTER` → `new SplitContainer { Orientation = … }` |
| `GROUPBOX` | `GroupBox` | `GROUPBOX "Options"` → `new GroupBox { Text = "Options" }` |
| `SCROLLAREA` | `Panel { AutoScroll = true }` | `SCROLLAREA` → `new Panel { AutoScroll = true }` |

**Controls**

| Anchor | WinForms type | Usage — UAB → C# |
|---|---|---|
| `BUTTON` | `Button` | `BUTTON "Save"` → `new Button { Text = "Save" }` |
| `SWITCH` | `CheckBox { Appearance = Button }` (no native toggle) | `SWITCH active` → `new CheckBox { Appearance = Appearance.Button }` |
| `TOGGLE` | `CheckBox { Appearance = Button }` (no native toggle) | `TOGGLE active` → `new CheckBox { Appearance = Appearance.Button }` |
| `LABEL` | `Label` | `LABEL "Name"` → `new Label { Text = "Name" }` |
| `TEXTBOX` | `TextBox` | `TEXTBOX name` → `new TextBox()` |
| `INPUT` | `TextBox` | `INPUT name` → `new TextBox()` |
| `TEXTAREA` | `TextBox { Multiline = true }` | `TEXTAREA notes` → `new TextBox { Multiline = true }` |
| `DROPDOWN` | `ComboBox` (`DropDownStyle`) | `DROPDOWN country` → `new ComboBox { DropDownStyle = DropDownList }` |
| `COMBOBOX` | `ComboBox` (`DropDownStyle`) | `COMBOBOX country` → `new ComboBox { DropDownStyle = DropDownList }` |
| `LISTBOX` | `ListBox` | `LISTBOX items` → `new ListBox()` |
| `LISTVIEW` | `ListView` | `LISTVIEW rows` → `new ListView { View = View.Details }` |
| `CHECKBOX` | `CheckBox` | `CHECKBOX agree` → `new CheckBox { Text = "Agree" }` |
| `RADIOGROUP` | `GroupBox` + `RadioButton`s | `RADIOGROUP size` → group of `new RadioButton()` in a `GroupBox` |
| `SLIDER` | `TrackBar` | `SLIDER vol` → `new TrackBar { Minimum = 0, Maximum = 100 }` |
| `SPINNER` | `NumericUpDown` | `SPINNER qty` → `new NumericUpDown()` |
| `NUMERIC` | `NumericUpDown` | `NUMERIC qty` → `new NumericUpDown()` |
| `DATEPICKER` | `DateTimePicker` | `DATEPICKER dob` → `new DateTimePicker()` |
| `TABLE` | `DataGridView` | `TABLE rows` → `new DataGridView { DataSource = rows }` |
| `DATAGRID` | `DataGridView` | `DATAGRID rows` → `new DataGridView { DataSource = rows }` |
| `TREE` | `TreeView` | `TREE nodes` → `new TreeView()` |
| `TREEVIEW` | `TreeView` | `TREEVIEW nodes` → `new TreeView()` |
| `IMAGE` | `PictureBox` | `IMAGE logo` → `new PictureBox { Image = … }` |
| `PICTURE` | `PictureBox` | `PICTURE logo` → `new PictureBox { Image = … }` |
| `PROGRESSBAR` | `ProgressBar` | `PROGRESSBAR p` → `new ProgressBar { Value = 50 }` |
| `RICHTEXT` | `RichTextBox` | `RICHTEXT body` → `new RichTextBox()` |
| `VIDEOPLAYER` | no native control → WMP COM / library (reported) | `VIDEOPLAYER` → reported, needs a declared component |
| `SOUNDPLAYER` | `System.Media.SoundPlayer` | `SOUNDPLAYER beep` → `new SoundPlayer(path).Play()` |
| `MAP` | no native control → `WebView2` + map (reported) — the map widget, not the LINQ `MAP` | `MAP` → reported; needs `WebView2`/library |
| `CANVAS` | `Panel` + `Paint` (custom GDI+ drawing) | `CANVAS` → `panel.Paint += (s,e) => e.Graphics…` |
| `WEBBROWSER` | `WebView2` (preferred) / legacy `WebBrowser` | `WEBBROWSER` → `new Microsoft.Web.WebView2.WinForms.WebView2()` |
| `TOOLTIP` | `ToolTip` component | `TOOLTIP "help"` → `tip.SetToolTip(ctrl, "help")` |
| `MENU` | `MenuStrip` | `MENU` → `new MenuStrip()` |
| `MENUBAR` | `MenuStrip` | `MENUBAR` → `new MenuStrip()` |
| `MENUITEM` | `ToolStripMenuItem` | `MENUITEM "Open"` → `new ToolStripMenuItem("Open")` |
| `CONTEXTMENU` | `ContextMenuStrip` | `CONTEXTMENU` → `ctrl.ContextMenuStrip = new ContextMenuStrip()` |
| `TOOLBAR` | `ToolStrip` | `TOOLBAR` → `new ToolStrip()` |
| `STATUSBAR` | `StatusStrip` | `STATUSBAR` → `new StatusStrip()` |
| `TRAYICON` | `NotifyIcon` | `TRAYICON` → `new NotifyIcon { Icon = …, Visible = true }` |

*Nesting defines parent/child; explicit `PARENT` overrides it. Leaf controls should not contain
children — the translator moves them to the nearest valid parent and reports it.*

**Styling**

WinForms styling is **per-control properties** (no CSS, no XAML).

| Anchor | WinForms property | Usage — UAB → C# |
|---|---|---|
| `COLOUR` | `ForeColor` | `COLOUR red` → `ctrl.ForeColor = Color.Red` |
| `FORECOLOUR` | `ForeColor` | `FORECOLOUR red` → `ctrl.ForeColor = Color.Red` |
| `BACKCOLOUR` | `BackColor` | `BACKCOLOUR white` → `ctrl.BackColor = Color.White` |
| `BACKIMAGE` | `BackgroundImage` | `BACKIMAGE "bg.png"` → `ctrl.BackgroundImage = Image.FromFile("bg.png")` |
| `FONT` | `Font` | `FONT bold 12` → `ctrl.Font = new Font("Segoe UI", 12, FontStyle.Bold)` |
| `ALIGN` | `TextAlign` | `ALIGN center` → `lbl.TextAlign = ContentAlignment.MiddleCenter` |
| `BORDER` | `BorderStyle` / `FormBorderStyle` | `BORDER` → `ctrl.BorderStyle = BorderStyle.FixedSingle` |
| `PADDING` | `Padding` | `PADDING 8` → `ctrl.Padding = new Padding(8)` |
| `MARGIN` | `Margin` | `MARGIN 4` → `ctrl.Margin = new Padding(4)` |
| `WIDTH` | `Width` (or `Size`) | `WIDTH 240` → `ctrl.Width = 240` |
| `HEIGHT` | `Height` (or `Size`) | `HEIGHT 80` → `ctrl.Height = 80` |
| `VISIBILITY` | `Visible` | `VISIBILITY hidden` → `ctrl.Visible = false` |
| `DIRECTION` | `RightToLeft` | `DIRECTION rtl` → `ctrl.RightToLeft = RightToLeft.Yes` |
| `CURSOR` | `Cursor` | `CURSOR hand` → `ctrl.Cursor = Cursors.Hand` |
| `PARENT` | `parent.Controls.Add(child)` | `PARENT panel` → `panel.Controls.Add(ctrl)` |
| `ROTATE` | no toolkit transform → GDI+ paint transform (reported) | `ROTATE 90` → reported; approximate via GDI+ `Graphics.RotateTransform` |
| `TRANSLATE` | no toolkit transform → offset/relayout (reported) — GUI move, **not** localization `TRANSLATE` | `TRANSLATE 10,0` → reported; approximate via `Location` offset |
| `BRINGTOFRONT` | `Control.BringToFront()` | `BRINGTOFRONT ctrl` → `ctrl.BringToFront()` |
| `SENDTOBACK` | `Control.SendToBack()` | `SENDTOBACK ctrl` → `ctrl.SendToBack()` |

**Events**

| Anchor | WinForms event | Usage — UAB → C# |
|---|---|---|
| `WHEN_CLICKED` | `Click` (defaults to left) | `WHEN_CLICKED Save` → `save.Click += (_,_) => …` |
| `LEFTCLICK` | `Click` | `LEFTCLICK Save` → `save.Click += (_,_) => …` |
| `RIGHTCLICK` | `MouseClick` (`e.Button == Right`) | `RIGHTCLICK` → `ctrl.MouseClick += (s,e) => { if (e.Button==MouseButtons.Right) … }` |
| `DOUBLECLICK` | `DoubleClick` | `DOUBLECLICK` → `ctrl.DoubleClick += …` |
| `MOUSEMOVE` | `MouseMove` | `MOUSEMOVE` → `ctrl.MouseMove += …` |
| `MOUSEENTER` | `MouseEnter` | `MOUSEENTER` → `ctrl.MouseEnter += …` |
| `MOUSEEXIT` | `MouseLeave` | `MOUSEEXIT` → `ctrl.MouseLeave += …` |
| `KEYPRESS` | `KeyPress` / `KeyDown` | `KEYPRESS` → `ctrl.KeyPress += …` |
| `WHENSCROLL` | `Scroll` | `WHENSCROLL` → `bar.Scroll += …` |
| `WHENRESIZE` | `Resize` | `WHENRESIZE` → `form.Resize += …` |
| `WHENDRAG` | `DragEnter` (`AllowDrop`) | `WHENDRAG` → `ctrl.DragEnter += …` |
| `WHENDROP` | `DragDrop` (`AllowDrop`) | `WHENDROP` → `ctrl.DragDrop += …` |
| `WHENLOADED` | `Load` | `WHENLOADED` → `form.Load += …` |
| `WHENCLOSED` | `FormClosed` | `WHENCLOSED` → `form.FormClosed += …` |
| `WHENCHANGED` | `TextChanged` / `*Changed` | `WHENCHANGED` → `box.TextChanged += …` |
| `WHENSELECTED` | `SelectedIndexChanged` | `WHENSELECTED` → `combo.SelectedIndexChanged += …` |
| `RAISE` | `public event` + `Invoke` | `RAISE Saved` → `Saved?.Invoke(this, e)` |
| `EVENT` | `public event` declaration | `EVENT Saved` → `public event EventHandler? Saved;` |

**Example** — the anchors scaffold the form and its guardrails (a window of a given size, a
top-to-bottom panel, a labelled input, a save button with a click handler); the **natural language**
fills the specifics (the caption, the width, "bold", what the click does).

```text
WINDOW "Contact" sized 400 by 300
    PANEL laid out top-to-bottom
        LABEL "Name"
        INPUT name WIDTH 240
        BUTTON "Save" with bold font WHEN_CLICKED CALL Submit(name)
END
```
```csharp
public sealed class ContactForm : Form                     // WINDOW "Contact"
{
    public ContactForm()
    {
        Text = "Contact";
        ClientSize = new Size(400, 300);                   // "sized 400 by 300"

        var panel = new FlowLayoutPanel                    // PANEL
        {
            FlowDirection = FlowDirection.TopDown,          // "laid out top-to-bottom"
            Dock = DockStyle.Fill,
        };

        var name = new TextBox { Width = 240 };            // INPUT + WIDTH 240
        var save = new Button                              // BUTTON "Save"
        {
            Text = "Save",
            Font = new Font("Segoe UI", 9, FontStyle.Bold), // "with bold font"
        };
        save.Click += (_, _) => Submit(name.Text);         // WHEN_CLICKED + CALL Submit(name)

        panel.Controls.Add(new Label { Text = "Name" });   // LABEL
        panel.Controls.Add(name);
        panel.Controls.Add(save);
        Controls.Add(panel);
    }

    private void Submit(string name) { /* … */ }
}
```

### 4.10 Files, directories & network

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `FILE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `OPEN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `CLOSE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `READ` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `WRITE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `EOF` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `PRINT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `FILE.EXISTS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `FILE.COPY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `FILE.MOVE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `FILE.DELETE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `DIRECTORY.CREATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `DIRECTORY.DELETE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `DIRECTORY.LIST` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `NETWORK.REQUEST` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `NETWORK.RESPONSE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `NETWORK.HEADERS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `SOCKET.CONNECT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `SOCKET.SEND` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `SOCKET.RECEIVE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `SOCKET.CLOSE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `PING` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `URL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |
| `CURL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.10 |

### 4.11 Database

WinForms adds nothing here — these anchors are realized by the C# host language (data-bound controls
like `DataGridView` display the results, but the `DATABASE.*` operations themselves are C#'s).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `DATABASE.CONNECT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.DISCONNECT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.QUERY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.INSERT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.UPDATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.DELETE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.BEGIN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.COMMIT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.ROLLBACK` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.CREATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.DROP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.CREATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.DROP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.KEY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.FOREIGNKEY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.UNIQUE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.CHECK` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.DEFAULT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.TABLE.INDEX` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.VIEW.CREATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.VIEW.DROP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |
| `DATABASE.STOREDPROCEDURE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.11 |

### 4.12 Security & data operations

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `SANITIZE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `ASSUME_SANITIZED` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `VALIDATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `ASSUME_VALIDATED` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `HASH` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `ENCRYPT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `DECRYPT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `SIGN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `VERIFY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `TOKEN` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `SECRET` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `PRECONDITIONS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `POSTCONDITIONS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |
| `INVARIANTS` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.12 |

### 4.13 Diagnostics, serialization, environment & localization

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `LOG` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `ERRORHANDLER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `SERIALIZE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `DESERIALIZE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `ENV` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `TRANSLATE` | C# host (localization — not the GUI move) | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `LOCALIZE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |

### 4.14 Web application & services

WinForms adds nothing here — these anchors are realized by the C# host language (a desktop app rarely
uses them, but when present they need ASP.NET Core or the named mechanism declared — see csharp.md).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `ENDPOINT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `ROUTE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `MIDDLEWARE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `RPC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `EMAIL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `SESSION` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |

### 4.15 Metadata & comments

WinForms adds nothing here — these anchors are realized by the C# host language.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `//` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.15 |
| `/* */` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.15 |
| `LISTOFVARIABLES` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.15 |

---

## 5. Worked example — the "Contact" window

```text
Build a WINDOW titled "Contact", sized 420 by 320, and fill it with a PANEL laid out
top-to-bottom. In it place a "Name" LABEL and its INPUT (240 wide), a country DROPDOWN
listing the supported countries as selection-only, a subscribe CHECKBOX reading "Email me
updates", and a "Save" BUTTON that WHEN_CLICKED calls Submit with the name, country and
subscribe values.
```
```csharp
using System.Windows.Forms;

public sealed class ContactForm : Form                 // WINDOW "Contact"
{
    public ContactForm()
    {
        Text = "Contact";
        ClientSize = new Size(420, 320);               // "sized 420 by 320"

        var name = new TextBox { Width = 240 };         // INPUT + WIDTH 240
        var country = new ComboBox                       // DROPDOWN
        {
            DropDownStyle = ComboBoxStyle.DropDownList, // "selection only" -> not free-text
        };
        var subscribe = new CheckBox { Text = "Email me updates" }; // CHECKBOX + caption
        var save = new Button { Text = "Save" };         // BUTTON "Save"
        save.Click += (_, _) =>                          // WHEN_CLICKED -> Click handler
            Submit(name.Text, country.Text, subscribe.Checked); // CALL Submit(name, country, subscribe)

        var panel = new FlowLayoutPanel                  // PANEL
        {
            FlowDirection = FlowDirection.TopDown,       // "laid out top-to-bottom"
            Dock = DockStyle.Fill,                       // "filling the form"
        };
        panel.Controls.Add(new Label { Text = "Name" }); // LABEL (PARENT via Controls.Add)
        panel.Controls.Add(name);
        panel.Controls.Add(country);
        panel.Controls.Add(subscribe);
        panel.Controls.Add(save);

        Controls.Add(panel);
    }

    private void Submit(string name, string country, bool subscribe) { /* … */ }
}
```
---

## 6. What makes WinForms pause (Step 3.3)

- **Non-Windows `TARGET_PLATFORM`.** WinForms is Windows-only; a Linux/macOS target pauses and the
  translator proposes Avalonia (Linux) or MAUI (macOS) instead.
- **A control with no native WinForms equivalent** (`VIDEOPLAYER`, map `MAP`, `WEBBROWSER` without
  `WebView2`) that needs a declared component/NuGet package.
- **A transform anchor** (`ROTATE`, `TRANSLATE`) where WinForms has no toolkit transform — reported
  and approximated via GDI+/relayout, or paused if the effect is material.
- **GUI anchors with no framework declared** on a non-Windows platform (the WinForms default only
  applies on Windows).
- **Non-GUI intent that C# itself would pause on** — e.g. database with no `DATABASE_PROVIDER`, an
  unspecified security mechanism — pauses per [csharp.md](../platforms/csharp.md) §6, since that
  logic is the C# host's.

--