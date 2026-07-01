# WPF — UI Framework Wiki (C#)

> Derived from `references/platforms/csharp.md` (GUI section) and `references/anchors.md`
> (GUI Anchors). This page is for humans writing blueprints; it is **not** loaded at translation
> time. If it conflicts with those references, the references win.
>
> Companion page: [C# platform wiki](../platforms/csharp.md). See the other C# UI frameworks:
> [WinForms](winforms.md) · [.NET MAUI](maui.md) · [Avalonia](avalonia.md).

---

## 1. Overview — what targeting WPF means

**WPF** (Windows Presentation Foundation, `System.Windows.Controls`) is a **Windows-only** C# GUI
framework. It is not the default (WinForms is) but is preferred when the blueprint wants rich
layout, data binding, styling, or an **MVVM** architecture.

Paradigm: **XAML + data binding**. UI is normally declared in `*.xaml` with a code-behind or
ViewModel; controls support `{Binding}`, `ICommand`, styles, and templates. The translator can emit
either XAML markup or equivalent code-behind object construction depending on what the blueprint
implies — control anchors → WPF control elements, styling anchors → XAML attributes / dependency
properties (**not** CSS), event anchors → routed-event handlers or MVVM commands.

WPF is a **view layer only**. It does not carry program logic: everything that is not a GUI concern
— types, flow control, data, files, database, security, services — is realized by the **C# host
language** that WPF runs on, exactly as the [C# platform page](../platforms/csharp.md) describes. So
this page splits two responsibilities:

- **WPF = the view.** Windows, panels, controls, styling, and events. This page's §4.9.
- **.NET (C#, F#, VB.NET) = everything else.** All non-GUI anchors defer to the appropriate supporting Language; WPF adds
  nothing to them.

A runnable WPF app (`App.xaml` + `Window`) upgrades delivery to at least `both`
(`references/header-schema.md`).

---

## 2. Header fields that matter for WPF

| Field | Why it matters for WPF |
|---|---|
| `TARGET_UI_FRAMEWORK: WPF` | Selects this framework (never chosen silently). |
| `TARGET_PLATFORM` | Must be **Windows**. WPF on Linux/macOS pauses at Step 3.3. |
| `TARGET_LANGUAGE: C#` | WPF is a C# framework; the host language owns all non-GUI anchors. |
| `TARGET_LANGUAGE_VERSION` | `.NET 8` default; WPF also targets .NET Framework 4.x for legacy. |
| `NAMING_CONVENTIONS` | `PascalCase` types/members; `x:Name` for XAML elements. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

WPF ships as part of the .NET SDK; the translator targets **.NET 8 / C# 12** by default, the same
baseline as the [C# platform page](../platforms/csharp.md) (§3). A few WPF-specific points:

| Concern | Modern (default) | Older / legacy target |
|---|---|---|
| Target framework | **.NET 8** (Windows Desktop) | .NET Framework 4.x — for legacy apps; reported |
| Platform | **Windows only** — WPF has no cross-platform runtime | non-Windows target → pauses; Avalonia (Linux) / MAUI (macOS) proposed |
| UI declaration | **XAML** (`*.xaml`) + code-behind / MVVM | equivalent code-behind object construction |
| `WebView2` control | Edge Chromium `WebView2` (declared package) | legacy `WebBrowser` (IE-based) — reported |

Language-version gates (`record`, `required`, file-scoped namespaces, collection expressions) are
the host language's and are covered on [csharp.md](../platforms/csharp.md) §3.

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the [C# platform page](../platforms/csharp.md) and the other framework pages.
WPF's home category is the **GUI** anchors (§4.9) — the only anchors WPF itself realizes. Every
other category (§4.1–4.8, §4.10–4.15) is realized by the **C# host language**, not WPF: the mapping
is the C# host and the **Usage** column defers to the matching section of
[csharp.md](../platforms/csharp.md). `…` marks an elided body.

### 4.1 Organization & dependencies

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `MODULE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `NAMESPACE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `USES` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `DEPENDS_ON` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `START` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |
| `END` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.1 |

### 4.2 Types & members

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `CONSTANT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `READONLY` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `STATIC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `ABSTRACT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `ATTRIBUTE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `ANNOTATION` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |
| `DECORATOR` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.3 |

### 4.4 Data types

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the C# host language. (WPF's own UI-thread
dispatcher and `async`/`await` handlers are still the host language's `Task`/`Dispatcher`; see
csharp.md §4.7.)

| Anchor | WPF mapping | Usage — UAB → WPF |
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
| `TIMER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `STOP_TIMER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |
| `CRON` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.7 |

### 4.8 Collections, math, caching

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `MAP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 (GUI `MAP` widget is §4.9) |
| `FILTER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `SORT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `FIND` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `GROUP` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `UNIQUE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `LINQ` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `MATH` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `RANDOM` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |
| `CACHE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.8 |

### 4.9 GUI → WPF

This is WPF's home category — the only anchors WPF itself realizes. Container and control anchors
become XAML elements (or equivalent code-behind objects), styling anchors become XAML attributes /
dependency properties / `Style` resources (**not** CSS), and event anchors become routed-event
handlers or MVVM `ICommand` bindings. Nesting defines parent/child (`Children.Add(...)`); explicit
`PARENT` overrides it. Leaf controls should not contain children — the translator moves them to the
nearest valid parent and reports it. *Reported* marks anchors with no native WPF element that need a
declared NuGet package or interop.

**Containers**

| Anchor | WPF (XAML) | Usage — UAB → WPF |
|---|---|---|
| `WINDOW` | `Window` | `WINDOW "Contact"` → `<Window …>` / `class ContactWindow : Window` |
| `DIALOG` | `Window` (`ShowDialog()` for modal) | `DIALOG "Confirm"` → `new ConfirmWindow().ShowDialog()` |
| `PANEL` | `Grid` / `StackPanel` / `DockPanel` / `WrapPanel` | `PANEL` → `<StackPanel>…</StackPanel>` |
| `TAB` | `TabItem` (inside a `TabControl`) | `TAB "General"` → `<TabItem Header="General">…</TabItem>` |
| `TABCONTROL` | `TabControl` + `TabItem` | `TABCONTROL` → `<TabControl><TabItem …/></TabControl>` |
| `SPLITTER` | `GridSplitter` (inside a `Grid`) | `SPLITTER` → `<GridSplitter Width="5"/>` |
| `GROUPBOX` | `GroupBox` | `GROUPBOX "Options"` → `<GroupBox Header="Options">` |
| `SCROLLAREA` | `ScrollViewer` | `SCROLLAREA` → `<ScrollViewer>…</ScrollViewer>` |

**Controls**

| Anchor | WPF (XAML) | Usage — UAB → WPF |
|---|---|---|
| `BUTTON` | `Button` | `BUTTON "Save"` → `<Button Content="Save"/>` |
| `SWITCH` | `ToggleButton` (or `CheckBox`) | `SWITCH active` → `<ToggleButton/>` |
| `TOGGLE` | `ToggleButton` (or `CheckBox`) | `TOGGLE active` → `<ToggleButton/>` |
| `LABEL` | `Label` / `TextBlock` | `LABEL "Name"` → `<Label Content="Name"/>` |
| `TEXTBOX` | `TextBox` | `TEXTBOX name` → `<TextBox/>` |
| `INPUT` | `TextBox` (synonym of `TEXTBOX`) | `INPUT name` → `<TextBox/>` |
| `TEXTAREA` | `TextBox { AcceptsReturn = true }` | `TEXTAREA notes` → `<TextBox AcceptsReturn="True" TextWrapping="Wrap"/>` |
| `DROPDOWN` | `ComboBox` | `DROPDOWN country` → `<ComboBox/>` |
| `COMBOBOX` | `ComboBox` (synonym of `DROPDOWN`) | `COMBOBOX country` → `<ComboBox/>` |
| `LISTBOX` | `ListBox` | `LISTBOX items` → `<ListBox/>` |
| `LISTVIEW` | `ListView` | `LISTVIEW rows` → `<ListView/>` |
| `CHECKBOX` | `CheckBox` | `CHECKBOX agree` → `<CheckBox Content="Agree"/>` |
| `RADIOGROUP` | `RadioButton`s sharing `GroupName` | `RADIOGROUP size` → `<RadioButton GroupName="size"/>` |
| `SLIDER` | `Slider` | `SLIDER vol` → `<Slider Minimum="0" Maximum="100"/>` |
| `SPINNER` | no native control → `Slider`/`TextBox` or library (*reported*) | `SPINNER qty` → *reported*; needs Extended WPF Toolkit or custom |
| `NUMERIC` | no native control → `Slider`/`TextBox` or library (*reported*) | `NUMERIC qty` → *reported*; needs Extended WPF Toolkit or custom |
| `DATEPICKER` | `DatePicker` | `DATEPICKER dob` → `<DatePicker/>` |
| `TABLE` | `DataGrid` | `TABLE rows` → `<DataGrid ItemsSource="{Binding Rows}"/>` |
| `DATAGRID` | `DataGrid` (synonym of `TABLE`) | `DATAGRID rows` → `<DataGrid ItemsSource="{Binding Rows}"/>` |
| `TREE` | `TreeView` | `TREE nodes` → `<TreeView/>` |
| `TREEVIEW` | `TreeView` (synonym of `TREE`) | `TREEVIEW nodes` → `<TreeView/>` |
| `IMAGE` | `Image` | `IMAGE logo` → `<Image Source="…"/>` |
| `PICTURE` | `Image` (synonym of `IMAGE`) | `PICTURE logo` → `<Image Source="…"/>` |
| `PROGRESSBAR` | `ProgressBar` | `PROGRESSBAR p` → `<ProgressBar Value="50"/>` |
| `RICHTEXT` | `RichTextBox` | `RICHTEXT body` → `<RichTextBox/>` |
| `VIDEOPLAYER` | `MediaElement` | `VIDEOPLAYER` → `<MediaElement Source="…"/>` |
| `SOUNDPLAYER` | `MediaElement` | `SOUNDPLAYER` → `<MediaElement Source="…" LoadedBehavior="Play"/>` |
| `MAP` | no native control → `WebView2` + map (*reported*) | `MAP` → *reported*; needs `WebView2`/library (GUI widget, not the collection `MAP`) |
| `CANVAS` | `Canvas` | `CANVAS` → `<Canvas>…</Canvas>` |
| `WEBBROWSER` | `WebView2` (preferred) / legacy `WebBrowser` | `WEBBROWSER` → `<wv2:WebView2/>` |
| `TOOLTIP` | `ToolTip` (`ToolTip` property) | `TOOLTIP "help"` → `ctrl.ToolTip = "help"` |
| `MENU` | `Menu` | `MENU` → `<Menu>…</Menu>` |
| `MENUBAR` | `Menu` | `MENUBAR` → `<Menu>…</Menu>` |
| `MENUITEM` | `MenuItem` | `MENUITEM "Open"` → `<MenuItem Header="Open"/>` |
| `CONTEXTMENU` | `ContextMenu` | `CONTEXTMENU` → `ctrl.ContextMenu = new ContextMenu()` |
| `TOOLBAR` | `ToolBar` (in `ToolBarTray`) | `TOOLBAR` → `<ToolBar>…</ToolBar>` |
| `STATUSBAR` | `StatusBar` | `STATUSBAR` → `<StatusBar>…</StatusBar>` |
| `TRAYICON` | no native control → WinForms `NotifyIcon` interop / library (*reported*) | `TRAYICON` → *reported*; needs Hardcodet.NotifyIcon.Wpf or interop |

**Styling**

WPF styling is **XAML attributes / dependency properties** (not CSS); reusable rules go in `Style`
resources.

| Anchor | WPF (XAML) | Usage — UAB → WPF |
|---|---|---|
| `COLOUR` | `Foreground` | `COLOUR red` → `Foreground="Red"` |
| `FORECOLOUR` | `Foreground` | `FORECOLOUR red` → `Foreground="Red"` |
| `BACKCOLOUR` | `Background` | `BACKCOLOUR white` → `Background="White"` |
| `BACKIMAGE` | `ImageBrush` background | `BACKIMAGE "bg.png"` → `<Grid.Background><ImageBrush ImageSource="bg.png"/></Grid.Background>` |
| `FONT` | `FontFamily` / `FontSize` / `FontWeight` | `FONT bold 12` → `FontSize="12" FontWeight="Bold"` |
| `ALIGN` | `HorizontalAlignment` / `TextAlignment` | `ALIGN center` → `TextAlignment="Center"` |
| `BORDER` | wrap in `Border` (`BorderBrush`/`BorderThickness`) | `BORDER` → `<Border BorderBrush="Gray" BorderThickness="1">` |
| `PADDING` | `Padding` | `PADDING 8` → `Padding="8"` |
| `MARGIN` | `Margin` | `MARGIN 4` → `Margin="4"` |
| `WIDTH` | `Width` | `WIDTH 240` → `Width="240"` |
| `HEIGHT` | `Height` | `HEIGHT 80` → `Height="80"` |
| `VISIBILITY` | `Visibility` (`Visible`/`Hidden`/`Collapsed`) | `VISIBILITY hidden` → `Visibility="Hidden"` (reserve space) / `Collapsed` (remove from layout) |
| `DIRECTION` | `FlowDirection` (`LeftToRight`/`RightToLeft`) | `DIRECTION rtl` → `FlowDirection="RightToLeft"` |
| `CURSOR` | `Cursor` | `CURSOR hand` → `Cursor="Hand"` |
| `PARENT` | element nesting / `panel.Children.Add` | `PARENT panel` → child of `<StackPanel>` |
| `ROTATE` | `RotateTransform` (`RenderTransform`) | `ROTATE 45` → `<Button.RenderTransform><RotateTransform Angle="45"/></Button.RenderTransform>` |
| `TRANSLATE` | `TranslateTransform` (GUI move, **not** localization `TRANSLATE`) | `TRANSLATE x 10` → `<TranslateTransform X="10"/>` |
| `BRINGTOFRONT` | `Panel.SetZIndex` (high) | `BRINGTOFRONT card` → `Panel.SetZIndex(card, 100)` |
| `SENDTOBACK` | `Panel.SetZIndex` (low) | `SENDTOBACK card` → `Panel.SetZIndex(card, 0)` |

**Events**

Event anchors map to WPF routed events (code-behind handlers) or, under MVVM, to `Command`
bindings.

| Anchor | WPF (XAML) | Usage — UAB → WPF |
|---|---|---|
| `WHEN_CLICKED` | `Click` (or `Command`) — defaults to left | `WHEN_CLICKED Save` → `save.Click += …` / `Command="{Binding SaveCommand}"` |
| `LEFTCLICK` | `Click` (or `MouseLeftButtonUp`) | `LEFTCLICK` → `ctrl.MouseLeftButtonUp += …` |
| `RIGHTCLICK` | `MouseRightButtonUp` | `RIGHTCLICK` → `ctrl.MouseRightButtonUp += …` |
| `DOUBLECLICK` | `MouseDoubleClick` | `DOUBLECLICK` → `ctrl.MouseDoubleClick += …` |
| `MOUSEMOVE` | `MouseMove` | `MOUSEMOVE` → `ctrl.MouseMove += …` |
| `MOUSEENTER` | `MouseEnter` | `MOUSEENTER` → `ctrl.MouseEnter += …` |
| `MOUSEEXIT` | `MouseLeave` | `MOUSEEXIT` → `ctrl.MouseLeave += …` |
| `KEYPRESS` | `KeyDown` / `PreviewKeyDown` | `KEYPRESS` → `ctrl.KeyDown += …` |
| `WHENSCROLL` | `ScrollChanged` | `WHENSCROLL` → `viewer.ScrollChanged += …` |
| `WHENRESIZE` | `SizeChanged` | `WHENRESIZE` → `win.SizeChanged += …` |
| `WHENDRAG` | `DragEnter` (`AllowDrop`) | `WHENDRAG` → `ctrl.DragEnter += …` |
| `WHENDROP` | `Drop` (`AllowDrop`) | `WHENDROP` → `ctrl.Drop += …` |
| `WHENLOADED` | `Loaded` | `WHENLOADED` → `win.Loaded += …` |
| `WHENCLOSED` | `Closed` | `WHENCLOSED` → `win.Closed += …` |
| `WHENCHANGED` | `TextChanged` / `*Changed` | `WHENCHANGED` → `box.TextChanged += …` |
| `WHENSELECTED` | `SelectionChanged` | `WHENSELECTED` → `combo.SelectionChanged += …` |
| `RAISE` | `RaiseEvent(...)` | `RAISE Saved` → `RaiseEvent(new RoutedEventArgs(SavedEvent))` |
| `EVENT` | `public event` (routed event) | `EVENT Saved` → `public event RoutedEventHandler Saved` |

**Example** — the anchors are the structure and guardrails; the natural language supplies the
specifics. WPF realizes the GUI shell while the C# host owns the handler body.

```text
WINDOW "Settings" sized 400 by 300
    PANEL laid out in a vertical stack with 12px MARGIN
        GROUPBOX "Appearance"
            LABEL "Theme"
            DROPDOWN theme listing Light and Dark
            CHECKBOX compact "Use compact spacing"
        SLIDER volume from 0 to 100 with the current level
        BUTTON "Apply" with bold FONT WHEN_CLICKED CALL SaveSettings(theme, compact, volume)
END
```
```xml
<!-- SettingsWindow.xaml -->
<Window x:Class="App.SettingsWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Settings" Width="400" Height="300">   <!-- WINDOW + sized 400 by 300 -->
  <StackPanel Margin="12">                            <!-- PANEL, vertical stack + MARGIN -->
    <GroupBox Header="Appearance">                    <!-- GROUPBOX -->
      <StackPanel>
        <Label Content="Theme"/>                      <!-- LABEL -->
        <ComboBox x:Name="Theme">                     <!-- DROPDOWN, items from prose -->
          <ComboBoxItem>Light</ComboBoxItem>
          <ComboBoxItem>Dark</ComboBoxItem>
        </ComboBox>
        <CheckBox x:Name="Compact" Content="Use compact spacing"/>  <!-- CHECKBOX -->
      </StackPanel>
    </GroupBox>
    <Slider x:Name="Volume" Minimum="0" Maximum="100"/>            <!-- SLIDER + range -->
    <Button Content="Apply" FontWeight="Bold" Click="Apply_Click"/> <!-- BUTTON + FONT + WHEN_CLICKED -->
  </StackPanel>
</Window>
```
```csharp
// SettingsWindow.xaml.cs — the handler body is C# host logic (see csharp.md §4.6)
private void Apply_Click(object sender, RoutedEventArgs e) =>      // WHEN_CLICKED handler
    SaveSettings(Theme.Text, Compact.IsChecked == true, Volume.Value);
```

### 4.10 Files, directories & network

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `LOG` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `ERRORHANDLER` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `SERIALIZE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `DESERIALIZE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `ENV` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |
| `TRANSLATE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 (localization, not the GUI move) |
| `LOCALIZE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.13 |

### 4.14 Web application & services

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `ENDPOINT` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `ROUTE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `MIDDLEWARE` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `RPC` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `EMAIL` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |
| `SESSION` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.14 |

### 4.15 Metadata & comments

WPF adds nothing here — these anchors are realized by the C# host language.

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `//` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.15 (XAML comments are `<!-- … -->`) |
| `/* */` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.15 (XAML comments are `<!-- … -->`) |
| `LISTOFVARIABLES` | C# host | handled by C# — see [csharp.md](../platforms/csharp.md) §4.15 |

---

## 5. Worked example — the "Contact" window

```text
Build a WINDOW titled "Contact" sized to its content, containing a PANEL laid out as a
vertical stack with a 12px MARGIN. In it place a "Name" LABEL and its INPUT (240 wide), a
country DROPDOWN listing the supported shipping countries, a subscribe CHECKBOX reading
"Email me updates", and a "Save" BUTTON that WHEN_CLICKED calls Submit with the name,
country and subscribe values.
```
```xml
<!-- ContactWindow.xaml -->
<Window x:Class="App.ContactWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Contact" SizeToContent="WidthAndHeight">   <!-- WINDOW + sized to content -->
    <StackPanel Margin="12">                               <!-- PANEL, vertical stack + MARGIN -->
        <Label Content="Name"/>                            <!-- LABEL -->
        <TextBox x:Name="Name" Width="240"/>               <!-- INPUT + WIDTH 240 -->
        <ComboBox x:Name="Country"/>                        <!-- DROPDOWN, items from prose -->
        <CheckBox x:Name="Subscribe" Content="Email me updates"/> <!-- CHECKBOX -->
        <Button Content="Save" Click="Save_Click"/>        <!-- BUTTON + WHEN_CLICKED -->
    </StackPanel>
</Window>
```
```csharp
// ContactWindow.xaml.cs
public partial class ContactWindow : Window
{
    public ContactWindow() => InitializeComponent();

    private void Save_Click(object sender, RoutedEventArgs e) =>     // WHEN_CLICKED handler
        Submit(Name.Text, Country.Text, Subscribe.IsChecked == true);

    private void Submit(string name, string country, bool subscribe) { /* … C# host logic */ }
}
```

---

## 6. What makes WPF pause (Step 3.3)

- **Non-Windows `TARGET_PLATFORM`.** WPF is Windows-only; the translator proposes Avalonia (the
  closest XAML cross-platform option) for Linux or MAUI for macOS.
- **A control with no native WPF element** (`SPINNER`/`NUMERIC`, `TRAYICON`, map `MAP`,
  `WEBBROWSER`) needing a declared NuGet package (Extended WPF Toolkit, Hardcodet, WebView2).
- **MVVM vs code-behind ambiguity** when the blueprint implies binding/commands but no pattern is
  stated and the choice materially shapes the architecture.
- **Non-GUI intent handled by the host** — logic, data, database, or service anchors are the C#
  host's concern; if they are unclear they pause per the [C# page](../platforms/csharp.md) §6, not
  WPF.