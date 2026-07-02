# WinForms — UI Framework Wiki (.NET)

> Derived from `references/platforms/csharp.md` (GUI section) and `references/anchors.md`
> (GUI Anchors). This page is for humans writing blueprints; it is **not** loaded at translation
> time. If it conflicts with those references, the references win.
>
> WinForms is a **.NET** framework: the host language may be **C#, F#, or VB.NET** (chosen by
> `TARGET_LANGUAGE`). Every non-GUI anchor is realized by that host language, and the GUI mappings
> below use the same `System.Windows.Forms` types from any of them. Examples are shown in **C#**,
> **F#**, and **VB.NET**; all three target the same framework in their own syntax.
>
> Companion page: the [.NET host-language reference](../platforms/csharp.md) — non-GUI anchors follow
> the same anchor→.NET mappings in whichever of C#, F#, or VB.NET the blueprint names. See the other
> .NET UI frameworks: [WPF](wpf.md) · [.NET MAUI](maui.md) · [Avalonia](avalonia.md).

---

## 1. Overview — what targeting WinForms means

**WinForms** (`System.Windows.Forms`) is the **default** .NET GUI framework on Windows. It is
**Windows-only** — the translator will not emit it for a Linux or macOS `TARGET_PLATFORM` (it would
pause and steer toward Avalonia/MAUI, see §6).

Paradigm: **imperative code-behind**. Controls are objects you create, set properties on, and add to
a parent's `Controls` collection. There is no XAML and no built-in MVVM — event handlers are wired
directly (`button.Click += …`). This makes WinForms the most literal mapping of the GUI anchors:
each control anchor becomes a `new` object, each styling anchor a property assignment, each event
anchor a `+=` handler.

Unlike [HTML](html.md)/[CSS](css.md) — which are *only* a view layer and answer "Not Supported" for
logic, data, and persistence — WinForms is a **.NET framework** running on a full .NET host language.
That host is **C#, F#, or VB.NET** (whichever `TARGET_LANGUAGE` names). So the non-GUI anchor
categories (§4.1–4.8, §4.10–4.15) *are* supported: they are realized by the **.NET host language
itself**, not by WinForms. WinForms' own contribution is exactly one category — the **GUI** (§4.9),
where the same `System.Windows.Forms` types are constructed from any of the three languages. Every
non-GUI section on this page therefore defers to the matching section of the
[.NET host-language reference](../platforms/csharp.md) — whichever of C#, F#, or VB.NET the blueprint
names, following the same anchor→.NET mappings in its own syntax.

When the blueprint requests a runnable app (a `Form` with an entry point), delivery is upgraded to
at least `both` (`references/header-schema.md`).

---

## 2. Header fields that matter for WinForms

| Field | Why it matters for WinForms |
|---|---|
| `TARGET_UI_FRAMEWORK: WinForms` | Selects this framework. Also the **default** when GUI is needed on Windows and none is declared. |
| `TARGET_LANGUAGE` | **C#**, **F#**, or **VB.NET** — the .NET host language. All three target the same WinForms types. |
| `TARGET_PLATFORM` | Must be **Windows**. WinForms on Linux/macOS pauses at Step 3.3. |
| `TARGET_LANGUAGE_VERSION` | `.NET 8` default; WinForms also runs on .NET Framework 4.x for legacy targets. |
| `NAMING_CONVENTIONS` | `PascalCase` types/members is the shared .NET idiom (C#, F#, and VB.NET). |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

WinForms tracks its .NET host: the translator targets **.NET 8** by default (C# 12 for a C# host, and
the current F# / VB.NET compilers for those hosts), and the same version gates described on the
[host-language reference](../platforms/csharp.md) §3 (`record`, file-scoped namespaces, `required`,
collection expressions, … for C#; the equivalent F#/VB.NET features) apply to the code-behind. Two
WinForms-specific notes:

| Target | Behaviour |
|---|---|
| **.NET 8** (default) | Modern WinForms on modern .NET; the default emission. |
| **.NET Framework 4.x** | Supported for **legacy** targets; pin it and the host falls back per the host-language reference §3 (no file-scoped namespaces, `Newtonsoft.Json` only if declared, etc.). |
| Platform | WinForms is **Windows-only** — a non-Windows `TARGET_PLATFORM` pauses (see §6); it is not gated by version. |

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the [host-language reference](../platforms/csharp.md) and the other framework pages.
WinForms' home category is the **GUI** anchors (§4.9) — the one category WinForms itself realizes. For
**every other category**, WinForms adds nothing: the anchors are supported by the **.NET host
language** (C#, F#, or VB.NET), so each row maps to that host and its **Usage** column defers to the
matching section of the [host-language reference](../platforms/csharp.md) — the same mappings in
whichever of C#, F#, or VB.NET the blueprint names. `…` marks an elided body.

### 4.1 Organization & dependencies

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `MODULE` | .NET host | Not Supported |
| `NAMESPACE` | .NET host | Not Supported |
| `USES` | .NET host | Not Supported |
| `DEPENDS_ON` | .NET host | Not Supported |
| `START` | .NET host | Not Supported |
| `END` | .NET host | Not Supported |

### 4.2 Types & members

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `CLASS` | .NET host | Not Supported |
| `STRUCT` | .NET host | Not Supported |
| `ENUM` | .NET host | Not Supported |
| `INTERFACE` | .NET host | Not Supported |
| `DELEGATE` | .NET host | Not Supported |
| `RECORD` | .NET host | Not Supported |
| `PROCEDURE` | .NET host | Not Supported |
| `FUNCTION` | .NET host | Not Supported |
| `PROPERTY` | .NET host | Not Supported |
| `CONSTRUCTOR` | .NET host | Not Supported |
| `DESTRUCTOR` | .NET host | Not Supported |
| `EXTENDS` | .NET host | Not Supported |
| `IMPLEMENTS` | .NET host | Not Supported |
| `GENERIC` | .NET host | Not Supported |
| `PUBLIC` | .NET host | Not Supported |
| `PRIVATE` | .NET host | Not Supported |
| `PROTECTED` | .NET host | Not Supported |
| `INTERNAL` | .NET host | Not Supported |

### 4.3 Modifiers, constants & metadata

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `CONSTANT` | .NET host | Not Supported |
| `READONLY` | .NET host | Not Supported |
| `STATIC` | .NET host | Not Supported |
| `ABSTRACT` | .NET host | Not Supported |
| `ATTRIBUTE` | .NET host | Not Supported |
| `ANNOTATION` | .NET host | Not Supported |
| `DECORATOR` | .NET host | Not Supported |

### 4.4 Data types

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `INT` | .NET host | Not Supported |
| `SHORT` | .NET host | Not Supported |
| `LONG` | .NET host | Not Supported |
| `UNSIGNED` | .NET host | Not Supported |
| `BYTE` | .NET host | Not Supported |
| `FLOAT` | .NET host | Not Supported |
| `DOUBLE` | .NET host | Not Supported |
| `DECIMAL` | .NET host | Not Supported |
| `CURRENCY` | .NET host | Not Supported |
| `STRING` | .NET host | Not Supported |
| `CHAR` | .NET host | Not Supported |
| `BOOLEAN` | .NET host | Not Supported |
| `DATE` | .NET host | Not Supported |
| `DATETIME` | .NET host | Not Supported |
| `TIME` | .NET host | Not Supported |
| `GUID` | .NET host | Not Supported |
| `UUID` | .NET host | Not Supported |
| `POINTER` | .NET host | Not Supported |
| `REFERENCE` | .NET host | Not Supported |
| `REF` | .NET host | Not Supported |
| `ARRAY` | .NET host | Not Supported |
| `LIST` | .NET host | Not Supported |
| `COLLECTION` | .NET host | Not Supported |
| `DICTIONARY` | .NET host | Not Supported |
| `TUPLE` | .NET host | Not Supported |
| `NULLABLE` | .NET host | Not Supported |
| `TRUE` | .NET host | Not Supported |
| `FALSE` | .NET host | Not Supported |
| `NULL` | .NET host | Not Supported |
| `NIL` | .NET host | Not Supported |

### 4.5 Operators

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `=` | .NET host | Not Supported |
| `ASSIGN` | .NET host | Not Supported |
| `==` | .NET host | Not Supported |
| `===` | .NET host | Not Supported |
| `!=` | .NET host | Not Supported |
| `AND` | .NET host | Not Supported |
| `OR` | .NET host | Not Supported |
| `XOR` | .NET host | Not Supported |
| `NOT` | .NET host | Not Supported |
| `SHIFTLEFT` | .NET host | Not Supported |
| `SHIFTRIGHT` | .NET host | Not Supported |
| `MOD` | .NET host | Not Supported |
| `EXP` | .NET host | Not Supported |
| `CAST` | .NET host | Not Supported |

### 4.6 Flow control

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `IF` | .NET host | Not Supported |
| `ELSEIF` | .NET host | Not Supported |
| `ELSE` | .NET host | Not Supported |
| `ENDIF` | .NET host | Not Supported |
| `SWITCH` | .NET host | Not Supported |
| `CASE` | .NET host | Not Supported |
| `DEFAULT` | .NET host | Not Supported |
| `ENDCASE` | .NET host | Not Supported |
| `MATCH` | .NET host | Not Supported |
| `PATTERN` | .NET host | Not Supported |
| `FOR` | .NET host | Not Supported |
| `ENDFOR` | .NET host | Not Supported |
| `WHILE` | .NET host | Not Supported |
| `DO` | .NET host | Not Supported |
| `REPEAT` | .NET host | Not Supported |
| `UNTIL` | .NET host | Not Supported |
| `BREAK` | .NET host | Not Supported |
| `CONTINUE` | .NET host | Not Supported |
| `RETURN` | .NET host | Not Supported |
| `EXIT` | .NET host | Not Supported |
| `CALL` | .NET host | Not Supported |
| `YIELD` | .NET host | Not Supported |
| `USING` | .NET host | Not Supported |
| `TRY` | .NET host | Not Supported |
| `CATCH` | .NET host | Not Supported |
| `FINALLY` | .NET host | Not Supported |
| `THROW` | .NET host | Not Supported |

### 4.7 Memory & concurrency

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET). (Note: UI updates
from background work must marshal back to the UI thread — `Control.Invoke`/`BeginInvoke` — but the
concurrency primitives themselves are the host language's.)

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `ASYNC` | .NET host | Not Supported |
| `NEW` | .NET host | Not Supported |
| `DELETE` | .NET host | Not Supported |
| `FREE` | .NET host | Not Supported |
| `ALLOCATE` | .NET host | Not Supported |
| `REALLOC` | .NET host | Not Supported |
| `SIZEOF` | .NET host | Not Supported |
| `STACK` | .NET host | Not Supported |
| `HEAP` | .NET host | Not Supported |
| `GARBAGECOLLECTION` | .NET host | Not Supported |
| `THREAD` | .NET host | Not Supported |
| `THREADPOOL` | .NET host | Not Supported |
| `MUTEX` | .NET host | Not Supported |
| `SEMAPHORE` | .NET host | Not Supported |
| `BARRIER` | .NET host | Not Supported |
| `LOCK` | .NET host | Not Supported |
| `UNLOCK` | .NET host | Not Supported |
| `JOIN` | .NET host | Not Supported |
| `SLEEP` | .NET host | Not Supported |
| `WAIT` | .NET host | Not Supported |
| `NOTIFY` | .NET host | Not Supported |
| `AWAIT` | .NET host | Not Supported |
| `COROUTINE` | .NET host | Not Supported |
| `TIMER` | .NET host (WinForms also has `System.Windows.Forms.Timer` for UI-thread ticks) | Not Supported |
| `STOP_TIMER` | .NET host | Not Supported |
| `CRON` | .NET host | Not Supported |

### 4.8 Collections, math, caching

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `MAP` | .NET host (LINQ `Select`) — the transform op, not the map widget | Not Supported |
| `FILTER` | .NET host | Not Supported |
| `SORT` | .NET host | Not Supported |
| `FIND` | .NET host | Not Supported |
| `GROUP` | .NET host | Not Supported |
| `UNIQUE` | .NET host | Not Supported |
| `LINQ` | .NET host | Not Supported |
| `MATH` | .NET host | Not Supported |
| `RANDOM` | .NET host | Not Supported |
| `CACHE` | .NET host | Not Supported |

### 4.9 GUI → WinForms

This is WinForms' **home** category — the one place the framework itself realizes the anchors.
Control anchors become `new` control objects, styling anchors become per-control property
assignments (no CSS, no XAML), and event anchors become `+=` handlers. Nested anchors become
`parent.Controls.Add(child)`; explicit `PARENT` overrides nesting. `…` marks an elided body.

**Containers**

| Anchor | WinForms type | Usage — UAB → .NET (C# shown) |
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

| Anchor | WinForms type | Usage — UAB → .NET (C# shown) |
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

| Anchor | WinForms property | Usage — UAB → .NET (C# shown) |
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
| `MOVE` | no toolkit transform → offset/relayout (reported) — GUI move, **not** localization `TRANSLATE` | `TRANSLATE 10,0` → reported; approximate via `Location` offset |
| `BRINGTOFRONT` | `Control.BringToFront()` | `BRINGTOFRONT ctrl` → `ctrl.BringToFront()` |
| `SENDTOBACK` | `Control.SendToBack()` | `SENDTOBACK ctrl` → `ctrl.SendToBack()` |

**Events**

| Anchor | WinForms event | Usage — UAB → .NET (C# shown) |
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
The same blueprint renders the identical `System.Windows.Forms` types from any of the three .NET host
languages — only the syntax differs.

**C#**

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

**F#**

```fsharp
type ContactForm() as this =                               // WINDOW "Contact"
    inherit Form()
    do
        this.Text <- "Contact"
        this.ClientSize <- Size(400, 300)                  // "sized 400 by 300"

        let panel =                                        // PANEL
            new FlowLayoutPanel(
                FlowDirection = FlowDirection.TopDown,      // "laid out top-to-bottom"
                Dock = DockStyle.Fill)

        let name = new TextBox(Width = 240)                // INPUT + WIDTH 240
        let save =                                         // BUTTON "Save"
            new Button(
                Text = "Save",
                Font = new Font("Segoe UI", 9.0f, FontStyle.Bold))  // "with bold font"
        save.Click.Add(fun _ -> this.Submit name.Text)     // WHEN_CLICKED + CALL Submit(name)

        panel.Controls.Add(new Label(Text = "Name"))       // LABEL
        panel.Controls.Add name
        panel.Controls.Add save
        this.Controls.Add panel

    member private _.Submit(name: string) = ()             // …
```

**VB.NET**

```vbnet
Public NotInheritable Class ContactForm                    ' WINDOW "Contact"
    Inherits Form

    Public Sub New()
        Text = "Contact"
        ClientSize = New Size(400, 300)                    ' "sized 400 by 300"

        Dim panel As New FlowLayoutPanel With {            ' PANEL
            .FlowDirection = FlowDirection.TopDown,         ' "laid out top-to-bottom"
            .Dock = DockStyle.Fill
        }

        Dim name As New TextBox With {.Width = 240}        ' INPUT + WIDTH 240
        Dim save As New Button With {                      ' BUTTON "Save"
            .Text = "Save",
            .Font = New Font("Segoe UI", 9, FontStyle.Bold) ' "with bold font"
        }
        AddHandler save.Click, Sub(s, e) Submit(name.Text)  ' WHEN_CLICKED + CALL Submit(name)

        panel.Controls.Add(New Label With {.Text = "Name"}) ' LABEL
        panel.Controls.Add(name)
        panel.Controls.Add(save)
        Controls.Add(panel)
    End Sub

    Private Sub Submit(ByVal name As String)                ' …
    End Sub
End Class
```

### 4.10 Files, directories & network

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `FILE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `OPEN` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `CLOSE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `READ` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `WRITE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `EOF` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `PRINT` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `FILE.EXISTS` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `FILE.COPY` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `FILE.MOVE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `FILE.DELETE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `DIRECTORY.CREATE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `DIRECTORY.DELETE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `DIRECTORY.LIST` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `NETWORK.REQUEST` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `NETWORK.RESPONSE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `NETWORK.HEADERS` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `SOCKET.CONNECT` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `SOCKET.SEND` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `SOCKET.RECEIVE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `SOCKET.CLOSE` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `PING` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `URL` | .NET host | handled by the .NET host — see the host-language reference §4.10 |
| `CURL` | .NET host | handled by the .NET host — see the host-language reference §4.10 |

### 4.11 Database

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET) (data-bound controls
like `DataGridView` display the results, but the `DATABASE.*` operations themselves are the host
language's).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `DATABASE.CONNECT` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.DISCONNECT` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.QUERY` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.INSERT` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.UPDATE` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.DELETE` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.BEGIN` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.COMMIT` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.ROLLBACK` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.CREATE` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.DROP` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.CREATE` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.DROP` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.KEY` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.FOREIGNKEY` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.UNIQUE` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.CHECK` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.DEFAULT` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.TABLE.INDEX` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.VIEW.CREATE` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.VIEW.DROP` | .NET host | handled by the .NET host — see the host-language reference §4.11 |
| `DATABASE.STOREDPROCEDURE` | .NET host | handled by the .NET host — see the host-language reference §4.11 |

### 4.12 Security & data operations

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `SANITIZE` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `ASSUME_SANITIZED` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `VALIDATE` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `ASSUME_VALIDATED` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `HASH` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `ENCRYPT` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `DECRYPT` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `SIGN` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `VERIFY` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `TOKEN` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `SECRET` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `PRECONDITIONS` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `POSTCONDITIONS` | .NET host | handled by the .NET host — see the host-language reference §4.12 |
| `INVARIANTS` | .NET host | handled by the .NET host — see the host-language reference §4.12 |

### 4.13 Diagnostics, serialization, environment & localization

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `LOG` | .NET host | handled by the .NET host — see the host-language reference §4.13 |
| `ERRORHANDLER` | .NET host | handled by the .NET host — see the host-language reference §4.13 |
| `SERIALIZE` | .NET host | handled by the .NET host — see the host-language reference §4.13 |
| `DESERIALIZE` | .NET host | handled by the .NET host — see the host-language reference §4.13 |
| `ENV` | .NET host | handled by the .NET host — see the host-language reference §4.13 |
| `TRANSLATE` | .NET host (localization — not the GUI move) | handled by the .NET host — see the host-language reference §4.13 |
| `LOCALIZE` | .NET host | handled by the .NET host — see the host-language reference §4.13 |

### 4.14 Web application & services

WinForms adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET) (a desktop app rarely
uses them, but when present they need ASP.NET Core or the named mechanism declared — see the
host-language reference).

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `ENDPOINT` | .NET host | handled by the .NET host — see the host-language reference §4.14 |
| `ROUTE` | .NET host | handled by the .NET host — see the host-language reference §4.14 |
| `MIDDLEWARE` | .NET host | handled by the .NET host — see the host-language reference §4.14 |
| `RPC` | .NET host | handled by the .NET host — see the host-language reference §4.14 |
| `EMAIL` | .NET host | handled by the .NET host — see the host-language reference §4.14 |
| `SESSION` | .NET host | handled by the .NET host — see the host-language reference §4.14 |

### 4.15 Metadata & comments

These are **both** framework and host-language concerns. The WinForms designer/generated code carries
comments (region banners) and per-control **field declarations**, while the **.NET host language**
(C#, F#, or VB.NET) supplies the comment/variable syntax and any hand-written ones. The syntax is the
host's, so detail defers to the host-language reference.

| Anchor | WinForms mapping | Usage — UAB → WinForms |
|---|---|---|
| `//` | framework code + .NET host | `//` line comments in generated `.Designer.cs` and hand-written code — host syntax; see the host-language reference §4.15 |
| `/* */` | framework code + .NET host | `/* */` block comments in framework/hand-written code — host syntax; see the host-language reference §4.15 |
| `LISTOFVARIABLES` | framework fields + .NET host | per-control field declarations the designer emits, plus host-language variables — see the host-language reference §4.15 |

---

## 5. Worked example — the "Contact" window

The same blueprint is rendered for all four frameworks so they can be compared, and here across all
three .NET host languages.

```text
Build a WINDOW titled "Contact", sized 420 by 320, and fill it with a PANEL laid out
top-to-bottom. In it place a "Name" LABEL and its INPUT (240 wide), a country DROPDOWN
listing the supported countries as selection-only, a subscribe CHECKBOX reading "Email me
updates", and a "Save" BUTTON that WHEN_CLICKED calls Submit with the name, country and
subscribe values.
```

**C#**

```csharp
using System.Windows.Forms;

public sealed class ContactForm : Form
{
    public ContactForm()
    {
        Text = "Contact";
        ClientSize = new Size(420, 320);

        var name = new TextBox { Width = 240 };
        var country = new ComboBox
        {
            DropDownStyle = ComboBoxStyle.DropDownList,
        };
        var subscribe = new CheckBox { Text = "Email me updates" };
        var save = new Button { Text = "Save" };
        save.Click += (_, _) => Submit(name.Text, country.Text, subscribe.Checked);

        var panel = new FlowLayoutPanel
        {
            FlowDirection = FlowDirection.TopDown,
            Dock = DockStyle.Fill,
        };
        panel.Controls.Add(new Label { Text = "Name" });
        panel.Controls.Add(name);
        panel.Controls.Add(country);
        panel.Controls.Add(subscribe);
        panel.Controls.Add(save);

        Controls.Add(panel);
    }

    private void Submit(string name, string country, bool subscribe) { /* … */ }
}
```

**F#**

```fsharp
open System.Windows.Forms

type ContactForm() as this =
    inherit Form()
    do
        this.Text <- "Contact"
        this.ClientSize <- Size(420, 320)

        let name = new TextBox(Width = 240)
        let country = new ComboBox(DropDownStyle = ComboBoxStyle.DropDownList)
        let subscribe = new CheckBox(Text = "Email me updates")
        let save = new Button(Text = "Save")
        save.Click.Add(fun _ -> this.Submit(name.Text, country.Text, subscribe.Checked))

        let panel =
            new FlowLayoutPanel(
                FlowDirection = FlowDirection.TopDown,
                Dock = DockStyle.Fill)
        panel.Controls.Add(new Label(Text = "Name"))
        panel.Controls.Add name
        panel.Controls.Add country
        panel.Controls.Add subscribe
        panel.Controls.Add save

        this.Controls.Add panel

    member private _.Submit(name: string, country: string, subscribe: bool) = ()
```

**VB.NET**

```vbnet
Imports System.Windows.Forms

Public NotInheritable Class ContactForm
    Inherits Form

    Public Sub New()
        Text = "Contact"
        ClientSize = New Size(420, 320)

        Dim name As New TextBox With {.Width = 240}
        Dim country As New ComboBox With {
            .DropDownStyle = ComboBoxStyle.DropDownList
        }
        Dim subscribe As New CheckBox With {.Text = "Email me updates"}
        Dim save As New Button With {.Text = "Save"}
        AddHandler save.Click, Sub(s, e) Submit(name.Text, country.Text, subscribe.Checked)

        Dim panel As New FlowLayoutPanel With {
            .FlowDirection = FlowDirection.TopDown,
            .Dock = DockStyle.Fill
        }
        panel.Controls.Add(New Label With {.Text = "Name"})
        panel.Controls.Add(name)
        panel.Controls.Add(country)
        panel.Controls.Add(subscribe)
        panel.Controls.Add(save)

        Controls.Add(panel)
    End Sub

    Private Sub Submit(ByVal name As String, ByVal country As String, ByVal subscribe As Boolean)
    End Sub
End Class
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
- **Non-GUI intent that the .NET host itself would pause on** — e.g. database with no
  `DATABASE_PROVIDER`, an unspecified security mechanism — pauses per the
  [host-language reference](../platforms/csharp.md) §6, since that logic is the host language's.

---
