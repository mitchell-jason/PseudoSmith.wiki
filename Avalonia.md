# Avalonia — UI Framework Wiki (.NET)

> Derived from `references/anchors.md`
> (GUI Anchors). This page is for the software engineers writing blueprints; it is **not** loaded at translation
> time. If it conflicts with those references, the references win.
>
> Avalonia is a **.NET** framework. Its supported host languages are **C#**, **F#**, and **VB.NET** —
> all three share the same AXAML markup and anchor→Avalonia mappings; only the host-language syntax
> differs. C# and VB.NET use the `x:Class` code-behind model; F# loads the AXAML with
> `AvaloniaXamlLoader.Load(this)`. Examples below are shown in all three.
>
> Companion page: the [.NET host-language reference](../platforms/csharp.md) — non-GUI anchors follow
> the same mappings in whichever of C#, F#, or VB.NET the blueprint names. See the other .NET UI
> frameworks: [WinForms](winforms.md) · [WPF](wpf.md) · [.NET MAUI](maui.md).

---

## 1. Overview — what targeting Avalonia means

**Avalonia** (`Avalonia.Controls`) is the **cross-platform desktop** .NET GUI framework and the
**Linux** choice — it also runs on Windows, macOS, and (experimentally) mobile/WebAssembly. When the
blueprint has a **Linux `TARGET_PLATFORM`** with GUI anchors, Avalonia is what the translator
selects; it is never chosen silently and must match `TARGET_PLATFORM`.

Paradigm: **XAML (AXAML) + MVVM**, deliberately close to WPF — if you know WPF, the control set,
data binding, and styling concepts transfer directly. Differences worth knowing: Avalonia has
**native `NumericUpDown` and `TrayIcon`** (which WPF lacks), uses a **CSS-like Styles** system with
selectors, and uses `ToggleSwitch` for toggles. Control anchors → Avalonia controls, styling anchors
→ properties/AXAML or Styles (not browser CSS), event anchors → routed events or `ICommand` bindings.

Crucially, Avalonia is a **UI framework on a full .NET host language** (C#, F#, or VB.NET), not a
standalone language: it realizes only the **GUI** anchors (§4.9). Every other anchor category —
organization, types, flow control, data, database, security, and so on — is handled by the **.NET
host language**, exactly as on the [host-language reference](../platforms/csharp.md) — the same
mappings in whichever of C#, F#, or VB.NET the blueprint names. Where a section below defers, it
defers to the host, not to "not supported."

The Avalonia `DataGrid` lives in a separate package (`Avalonia.Controls.DataGrid`). A runnable app
upgrades delivery to at least `both` (`references/header-schema.md`).

---

## 2. Header fields that matter for Avalonia

| Field | Why it matters for Avalonia |
|---|---|
| `TARGET_UI_FRAMEWORK: Avalonia` | Selects this framework — the **Linux GUI** choice; also cross-platform (Windows / macOS). |
| `TARGET_PLATFORM` | Linux / Windows / macOS. Avalonia is the cross-platform (and Linux) option; the framework must match it. |
| `TARGET_LANGUAGE` | **C#**, **F#**, or **VB.NET** — Avalonia rides on the .NET host language; all non-GUI anchors are the host's. C# and VB.NET use `x:Class` code-behind; F# loads AXAML via `AvaloniaXamlLoader`. |
| `TARGET_LANGUAGE_VERSION` | `.NET 8` (modern .NET); older targets fall back (see §3 and the host-language reference §3). |
| `NAMING_CONVENTIONS` | `PascalCase` types/members; `x:Name` for AXAML controls; honored if set. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

Avalonia targets **.NET 8** by default (C# 12 / the matching F# and VB.NET versions) and runs
**cross-platform desktop** — Windows, Linux, and macOS — from a single AXAML/MVVM codebase. The
host-language version gates (C# records, file-scoped namespaces, `required` members, collection
expressions, and the F#/VB.NET equivalents) are the host language's and are detailed on
[the host reference](../platforms/csharp.md) §3. Avalonia-specific points:

| Concern | Default | Note |
|---|---|---|
| Runtime | .NET 8 (modern .NET) | pin an older `.NET` and the host-language fallbacks in [the host reference](../platforms/csharp.md) §3 apply |
| Platforms | Windows · Linux · macOS | one AXAML codebase; Linux is Avalonia's distinctive target |
| Markup | AXAML (Avalonia XAML) | close to WPF XAML; compiled bindings available |
| `DataGrid` | separate `Avalonia.Controls.DataGrid` package | must be declared; reported if used without it |

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the platform and sibling framework pages. Avalonia's home category is the **GUI**
anchors (§4.9) — the only category Avalonia itself realizes. Every other category (§4.1–4.8 and
§4.10–4.15) is handled by the **.NET host language** (C#, F#, or VB.NET), so those rows map to the
.NET host and defer to the matching section of [the host reference](../platforms/csharp.md).

### 4.1 Organization & dependencies

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `MODULE` | .NET host | Not Supported |
| `NAMESPACE` | .NET host | Not Supported |
| `USES` | .NET host | Not Supported |
| `DEPENDS_ON` | .NET host | Not Supported |
| `START` | .NET host | Not Supported |
| `END` | .NET host | Not Supported |

### 4.2 Types & members

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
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

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `CONSTANT` | .NET host | Not Supported |
| `READONLY` | .NET host | Not Supported |
| `STATIC` | .NET host | Not Supported |
| `ABSTRACT` | .NET host | Not Supported |
| `ATTRIBUTE` | .NET host | Not Supported |
| `ANNOTATION` | .NET host | Not Supported |
| `DECORATOR` | .NET host | Not Supported |

### 4.4 Data types

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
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

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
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

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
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

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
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
| `TIMER` | .NET host | Not Supported |
| `STOP_TIMER` | .NET host | Not Supported |
| `CRON` | .NET host | Not Supported |

### 4.8 Collections, math, caching

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `MAP` | .NET host | Not Supported (transform op; the GUI map widget is in §4.9) |
| `FILTER` | .NET host | Not Supported |
| `SORT` | .NET host | Not Supported |
| `FIND` | .NET host | Not Supported |
| `GROUP` | .NET host | Not Supported |
| `UNIQUE` | .NET host | Not Supported |
| `LINQ` | .NET host | Not Supported |
| `MATH` | .NET host | Not Supported |
| `RANDOM` | .NET host | Not Supported |
| `CACHE` | .NET host | Not Supported |

### 4.9 GUI → Avalonia

This is Avalonia's **home** category — the only one Avalonia itself realizes. Container and control
anchors become Avalonia controls; styling anchors become properties/AXAML or CSS-like Styles (not
browser CSS); event anchors become routed events or MVVM `ICommand` bindings. `…` marks an elided
body. Nested anchors become child elements / `panel.Children.Add(...)`; explicit `PARENT` overrides
nesting. Anchors marked *reported* have no native control and need a declared package. Transforms
(`ROTATE`, `TRANSLATE`) and Layering (`BRINGTOFRONT`, `SENDTOBACK`) are listed under **Styling**.

**Containers**

| Anchor | Avalonia (AXAML) | Usage — UAB → Avalonia |
|---|---|---|
| `WINDOW` | `Window` | `WINDOW "Contact"` → `<Window …>` / `class ContactWindow : Window` |
| `DIALOG` | `Window` (`ShowDialog()` for modal) | `DIALOG "Confirm"` → `new ConfirmWindow().ShowDialog(owner)` |
| `PANEL` | `Grid` / `StackPanel` / `DockPanel` / `WrapPanel` | `PANEL` → `<StackPanel>…</StackPanel>` |
| `TAB` | `TabItem` (within `TabControl`) | `TAB "General"` → `<TabItem Header="General">…</TabItem>` |
| `TABCONTROL` | `TabControl` + `TabItem` | `TABCONTROL` → `<TabControl><TabItem …/></TabControl>` |
| `SPLITTER` | `GridSplitter` | `SPLITTER` → `<GridSplitter Width="5"/>` |
| `GROUPBOX` | `HeaderedContentControl` / `Expander` (no `GroupBox`; reported) | `GROUPBOX "Options"` → `<Expander Header="Options">` |
| `SCROLLAREA` | `ScrollViewer` | `SCROLLAREA` → `<ScrollViewer>…</ScrollViewer>` |

**Controls**

| Anchor | Avalonia (AXAML) | Usage — UAB → Avalonia |
|---|---|---|
| `BUTTON` | `Button` | `BUTTON "Save"` → `<Button Content="Save"/>` |
| `SWITCH` | `ToggleSwitch` (native) | `SWITCH active` → `<ToggleSwitch/>` |
| `TOGGLE` | `ToggleSwitch` (native) | `TOGGLE active` → `<ToggleSwitch/>` |
| `LABEL` | `TextBlock` / `Label` | `LABEL "Name"` → `<TextBlock Text="Name"/>` |
| `TEXTBOX` | `TextBox` | `TEXTBOX name` → `<TextBox/>` |
| `INPUT` | `TextBox` | `INPUT name` → `<TextBox/>` |
| `TEXTAREA` | `TextBox { AcceptsReturn = true }` | `TEXTAREA notes` → `<TextBox AcceptsReturn="True" TextWrapping="Wrap"/>` |
| `DROPDOWN` | `ComboBox` | `DROPDOWN country` → `<ComboBox/>` |
| `COMBOBOX` | `ComboBox` | `COMBOBOX country` → `<ComboBox/>` |
| `LISTBOX` | `ListBox` | `LISTBOX items` → `<ListBox/>` |
| `LISTVIEW` | `ListBox` / `DataGrid` (no distinct ListView) | `LISTVIEW rows` → `<ListBox/>` or `<DataGrid/>` |
| `CHECKBOX` | `CheckBox` | `CHECKBOX agree` → `<CheckBox Content="Agree"/>` |
| `RADIOGROUP` | `RadioButton`s sharing `GroupName` | `RADIOGROUP size` → `<RadioButton GroupName="size"/>` |
| `SLIDER` | `Slider` | `SLIDER vol` → `<Slider Minimum="0" Maximum="100"/>` |
| `SPINNER` | `NumericUpDown` (native) | `SPINNER qty` → `<NumericUpDown/>` |
| `NUMERIC` | `NumericUpDown` (native) | `NUMERIC qty` → `<NumericUpDown/>` |
| `DATEPICKER` | `DatePicker` / `CalendarDatePicker` | `DATEPICKER dob` → `<DatePicker/>` or `<CalendarDatePicker/>` |
| `TABLE` | `DataGrid` (`Avalonia.Controls.DataGrid` package) | `TABLE rows` → `<DataGrid ItemsSource="{Binding Rows}"/>` |
| `DATAGRID` | `DataGrid` (`Avalonia.Controls.DataGrid` package) | `DATAGRID rows` → `<DataGrid ItemsSource="{Binding Rows}"/>` |
| `TREE` | `TreeView` | `TREE nodes` → `<TreeView/>` |
| `TREEVIEW` | `TreeView` | `TREEVIEW nodes` → `<TreeView/>` |
| `IMAGE` | `Image` | `IMAGE logo` → `<Image Source="…"/>` |
| `PICTURE` | `Image` | `PICTURE logo` → `<Image Source="…"/>` |
| `PROGRESSBAR` | `ProgressBar` | `PROGRESSBAR p` → `<ProgressBar Value="50"/>` |
| `RICHTEXT` | no native control → `TextBox` / AvaloniaEdit (reported) | `RICHTEXT body` → reported; needs AvaloniaEdit |
| `VIDEOPLAYER` | no native control → LibVLCSharp (reported) | `VIDEOPLAYER` → reported; needs LibVLCSharp.Avalonia |
| `SOUNDPLAYER` | no native control → LibVLCSharp (reported) | `SOUNDPLAYER` → reported; needs LibVLCSharp.Avalonia |
| `MAP` | no native control → mapping library (reported) | `MAP` (widget) → reported; GUI map, not the `MAP` transform op (§4.8) |
| `CANVAS` | `Canvas` | `CANVAS` → `<Canvas>…</Canvas>` |
| `WEBBROWSER` | no native control → WebView library (reported) | `WEBBROWSER` → reported; needs WebView.Avalonia/CefGlue |
| `TOOLTIP` | `ToolTip.Tip` attached property | `TOOLTIP "help"` → `ToolTip.Tip="help"` |
| `MENU` | `Menu` (or `NativeMenu`) | `MENU` → `<Menu>…</Menu>` |
| `MENUBAR` | `Menu` (or `NativeMenu`) | `MENUBAR` → `<Menu>…</Menu>` |
| `MENUITEM` | `MenuItem` | `MENUITEM "Open"` → `<MenuItem Header="Open"/>` |
| `CONTEXTMENU` | `ContextMenu` / `Flyout` | `CONTEXTMENU` → `<ctrl.ContextMenu><ContextMenu/>` |
| `TOOLBAR` | no native control → `StackPanel`/`DockPanel` of buttons (reported) | `TOOLBAR` → reported; compose a horizontal panel |
| `STATUSBAR` | no native control → bottom `DockPanel` row (reported) | `STATUSBAR` → reported; build a docked panel |
| `TRAYICON` | `TrayIcon` (native) | `TRAYICON` → `<TrayIcon.Icons><TrayIcon Icon="…"/>` |

*Nesting defines parent/child; explicit `PARENT` overrides it. Leaf controls should not contain
children — the translator moves them to the nearest valid parent and reports it.*

**Styling**

Avalonia styling is **properties/AXAML** plus a **CSS-like Styles** system with selectors (in
`Styles`/`ResourceDictionary`) — not browser CSS. Transforms map to `RenderTransform`; layering maps
to `ZIndex` (plain stacking is inferred from declaration order — use these anchors for explicit
reordering only).

| Anchor | Avalonia (AXAML) | Usage — UAB → Avalonia |
|---|---|---|
| `COLOUR` | `Foreground` | `COLOUR red` → `Foreground="Red"` |
| `FORECOLOUR` | `Foreground` | `FORECOLOUR red` → `Foreground="Red"` |
| `BACKCOLOUR` | `Background` | `BACKCOLOUR white` → `Background="White"` |
| `BACKIMAGE` | `ImageBrush` background | `BACKIMAGE "bg.png"` → `<Panel.Background><ImageBrush Source="bg.png"/></Panel.Background>` |
| `FONT` | `FontFamily` / `FontSize` / `FontWeight` | `FONT bold 12` → `FontSize="12" FontWeight="Bold"` |
| `ALIGN` | `HorizontalAlignment` / `TextAlignment` | `ALIGN center` → `TextAlignment="Center"` |
| `BORDER` | wrap in `Border` (`BorderBrush`/`BorderThickness`) | `BORDER` → `<Border BorderBrush="Gray" BorderThickness="1">` |
| `PADDING` | `Padding` | `PADDING 8` → `Padding="8"` |
| `MARGIN` | `Margin` | `MARGIN 4` → `Margin="4"` |
| `WIDTH` | `Width` | `WIDTH 240` → `Width="240"` |
| `HEIGHT` | `Height` | `HEIGHT 80` → `Height="80"` |
| `VISIBILITY` | `IsVisible` (removes from layout) | `VISIBILITY hidden` → `IsVisible="False"` (hide-but-reserve-space via `Opacity`/collapse, reported when material) |
| `DIRECTION` | `FlowDirection` | `DIRECTION rtl` → `FlowDirection="RightToLeft"` |
| `CURSOR` | `Cursor` | `CURSOR hand` → `Cursor="Hand"` |
| `PARENT` | element nesting / `panel.Children.Add` | `PARENT panel` → child of `<StackPanel>` |
| `ROTATE` | `RotateTransform` (`RenderTransform`) | `ROTATE 45` → `<Control.RenderTransform><RotateTransform Angle="45"/></Control.RenderTransform>` |
| `TRANSLATE` | `TranslateTransform` (`RenderTransform`) — GUI move, **not** localization `TRANSLATE` | `TRANSLATE 10 5` → `<TranslateTransform X="10" Y="5"/>` |
| `BRINGTOFRONT` | high `ZIndex` | `BRINGTOFRONT card` → `ZIndex="100"` |
| `SENDTOBACK` | low `ZIndex` | `SENDTOBACK card` → `ZIndex="0"` |

**Events**

Events map to routed/CLR events in code-behind, or to `ICommand`/`Command` bindings under MVVM.

| Anchor | Avalonia (AXAML) | Usage — UAB → Avalonia |
|---|---|---|
| `WHEN_CLICKED` | `Click` (or `Command`) | `WHEN_CLICKED Save` → `save.Click += …` / `Command="{Binding SaveCommand}"` |
| `LEFTCLICK` | `Click` (or `Command`) | `LEFTCLICK Save` → `save.Click += …` / `Command="{Binding SaveCommand}"` |
| `RIGHTCLICK` | `PointerPressed` (`e.GetCurrentPoint(...).Properties.IsRightButtonPressed`) | `RIGHTCLICK` → check right button in `PointerPressed` |
| `DOUBLECLICK` | `DoubleTapped` | `DOUBLECLICK` → `ctrl.DoubleTapped += …` |
| `MOUSEMOVE` | `PointerMoved` | `MOUSEMOVE` → `ctrl.PointerMoved += …` |
| `MOUSEENTER` | `PointerEntered` | `MOUSEENTER` → `ctrl.PointerEntered += …` |
| `MOUSEEXIT` | `PointerExited` | `MOUSEEXIT` → `ctrl.PointerExited += …` |
| `KEYPRESS` | `KeyDown` | `KEYPRESS` → `ctrl.KeyDown += …` |
| `WHENSCROLL` | `ScrollChanged` | `WHENSCROLL` → `viewer.ScrollChanged += …` |
| `WHENRESIZE` | `Window.Resized` / `LayoutUpdated` | `WHENRESIZE` → `win.Resized += …` |
| `WHENDRAG` | `DragDrop.DragEnter` | `WHENDRAG` → `DragDrop.DragEnter` attached event |
| `WHENDROP` | `DragDrop.Drop` | `WHENDROP` → `DragDrop.Drop` attached event |
| `WHENLOADED` | `Loaded` / `Opened` | `WHENLOADED` → `win.Opened += …` |
| `WHENCLOSED` | `Closed` | `WHENCLOSED` → `win.Closed += …` |
| `WHENCHANGED` | `TextChanged` / `PropertyChanged` | `WHENCHANGED` → `box.TextChanged += …` |
| `WHENSELECTED` | `SelectionChanged` | `WHENSELECTED` → `combo.SelectionChanged += …` |
| `RAISE` | routed event / `RaiseEvent` | `RAISE Saved` → `RaiseEvent(new RoutedEventArgs(SavedEvent));` |
| `EVENT` | `public event` | `EVENT Saved` → `public event EventHandler? Saved;` |

**Example** — the anchors scaffold the window; the natural language supplies the specifics
(dimensions, layout direction, font weight, what the click does). Bare controls are never enough on
their own.

```text
WINDOW "Contact" sized 400 by 300
    PANEL laid out in a vertical stack, 8px spacing
        LABEL "Name"
        INPUT name WIDTH 240
        DROPDOWN country listing the shipping regions
        CHECKBOX subscribe "Email me updates"
        BUTTON "Save" with bold font WHEN_CLICKED CALL Submit(name, country, subscribe)
END
```
```xml
<!-- ContactWindow.axaml -->
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        x:Class="App.ContactWindow"
        Title="Contact" Width="400" Height="300">          <!-- WINDOW + sized 400 by 300 -->
    <StackPanel Orientation="Vertical" Margin="12" Spacing="8">  <!-- PANEL, vertical stack -->
        <TextBlock Text="Name"/>                            <!-- LABEL -->
        <TextBox x:Name="Name" Width="240"/>                <!-- INPUT + WIDTH -->
        <ComboBox x:Name="Country"/>                        <!-- DROPDOWN (shipping regions) -->
        <CheckBox x:Name="Subscribe" Content="Email me updates"/>  <!-- CHECKBOX -->
        <Button Content="Save" FontWeight="Bold" Click="OnSave"/>  <!-- BUTTON + FONT + WHEN_CLICKED -->
    </StackPanel>
</Window>
```

The AXAML controls/layout/styling are shared by all three host languages; only the handler wiring
differs. C# and VB.NET use the `x:Class` partial model and keep the XAML `Click="OnSave"` attribute; F#
has no partial model, so it loads the same markup with `AvaloniaXamlLoader.Load(this)`, drops the
`Click` attribute, names the button (`x:Name="Save"`), and wires `save.Click` in code.

```csharp
// ContactWindow.axaml.cs — C#
public partial class ContactWindow : Window
{
    public ContactWindow() => InitializeComponent();
    private void OnSave(object? sender, RoutedEventArgs e) =>
        Submit(Name.Text ?? "", Country.SelectedItem?.ToString() ?? "", Subscribe.IsChecked == true);
}
```
```vbnet
' ContactWindow.axaml.vb — VB.NET
Partial Public Class ContactWindow
    Inherits Window
    Public Sub New()
        InitializeComponent()
    End Sub
    Private Sub OnSave(sender As Object, e As RoutedEventArgs)
        Submit(Name.Text, Country.SelectedItem?.ToString(), Subscribe.IsChecked = True)
    End Sub
End Class
```
```fsharp
// ContactWindow.fs — F# (button carries x:Name="Save", no Click attribute)
type ContactWindow() as this =
    inherit Window()
    do AvaloniaXamlLoader.Load(this)
    let name = this.FindControl<TextBox>("Name")
    let country = this.FindControl<ComboBox>("Country")
    let subscribe = this.FindControl<CheckBox>("Subscribe")
    let save = this.FindControl<Button>("Save")
    do save.Click.Add(fun _ ->
        submit name.Text (string country.SelectedItem) (subscribe.IsChecked = Nullable true))
```

### 4.10 Files, directories & network

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `FILE` | .NET host | Not Supported |
| `OPEN` | .NET host | Not Supported |
| `CLOSE` | .NET host | Not Supported |
| `READ` | .NET host | Not Supported |
| `WRITE` | .NET host | Not Supported |
| `EOF` | .NET host | Not Supported |
| `PRINT` | .NET host | Not Supported |
| `FILE.EXISTS` | .NET host | Not Supported |
| `FILE.COPY` | .NET host | Not Supported |
| `FILE.MOVE` | .NET host | Not Supported |
| `FILE.DELETE` | .NET host | Not Supported |
| `DIRECTORY.CREATE` | .NET host | Not Supported |
| `DIRECTORY.DELETE` | .NET host | Not Supported |
| `DIRECTORY.LIST` | .NET host | Not Supported |
| `NETWORK.REQUEST` | .NET host | Not Supported |
| `NETWORK.RESPONSE` | .NET host | Not Supported |
| `NETWORK.HEADERS` | .NET host | Not Supported |
| `SOCKET.CONNECT` | .NET host | Not Supported |
| `SOCKET.SEND` | .NET host | Not Supported |
| `SOCKET.RECEIVE` | .NET host | Not Supported |
| `SOCKET.CLOSE` | .NET host | Not Supported |
| `PING` | .NET host | Not Supported |
| `URL` | .NET host | Not Supported |
| `CURL` | .NET host | Not Supported |

### 4.11 Database

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `DATABASE.CONNECT` | .NET host | Not Supported |
| `DATABASE.DISCONNECT` | .NET host | Not Supported |
| `DATABASE.QUERY` | .NET host | Not Supported |
| `DATABASE.INSERT` | .NET host | Not Supported |
| `DATABASE.UPDATE` | .NET host | Not Supported |
| `DATABASE.DELETE` | .NET host | Not Supported |
| `DATABASE.BEGIN` | .NET host | Not Supported |
| `DATABASE.COMMIT` | .NET host | Not Supported |
| `DATABASE.ROLLBACK` | .NET host | Not Supported |
| `DATABASE.CREATE` | .NET host | Not Supported |
| `DATABASE.DROP` | .NET host | Not Supported |
| `DATABASE.TABLE.CREATE` | .NET host | Not Supported |
| `DATABASE.TABLE.DROP` | .NET host | Not Supported |
| `DATABASE.TABLE.KEY` | .NET host | Not Supported |
| `DATABASE.TABLE.FOREIGNKEY` | .NET host | Not Supported |
| `DATABASE.TABLE.UNIQUE` | .NET host | Not Supported |
| `DATABASE.TABLE.CHECK` | .NET host | Not Supported |
| `DATABASE.TABLE.DEFAULT` | .NET host | Not Supported |
| `DATABASE.TABLE.INDEX` | .NET host | Not Supported |
| `DATABASE.VIEW.CREATE` | .NET host | Not Supported |
| `DATABASE.VIEW.DROP` | .NET host | Not Supported |
| `DATABASE.STOREDPROCEDURE` | .NET host | Not Supported |

### 4.12 Security & data operations

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `SANITIZE` | .NET host | Not Supported |
| `ASSUME_SANITIZED` | .NET host | Not Supported |
| `VALIDATE` | .NET host | Not Supported |
| `ASSUME_VALIDATED` | .NET host | Not Supported |
| `HASH` | .NET host | Not Supported |
| `ENCRYPT` | .NET host | Not Supported |
| `DECRYPT` | .NET host | Not Supported |
| `SIGN` | .NET host | Not Supported |
| `VERIFY` | .NET host | Not Supported |
| `TOKEN` | .NET host | Not Supported |
| `SECRET` | .NET host | Not Supported |
| `PRECONDITIONS` | .NET host | Not Supported |
| `POSTCONDITIONS` | .NET host | Not Supported |
| `INVARIANTS` | .NET host | Not Supported |

### 4.13 Diagnostics, serialization, environment & localization

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `LOG` | .NET host | Not Supported |
| `ERRORHANDLER` | .NET host | Not Supported |
| `SERIALIZE` | .NET host | Not Supported |
| `DESERIALIZE` | .NET host | Not Supported |
| `ENV` | .NET host | Not Supported |
| `TRANSLATE` | .NET host | Not Supported (localization string, not the GUI `TRANSLATE` transform in §4.9) |
| `LOCALIZE` | .NET host | Not Supported |

### 4.14 Web application & services

Avalonia adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `ENDPOINT` | .NET host | Not Supported |
| `ROUTE` | .NET host | Not Supported |
| `MIDDLEWARE` | .NET host | Not Supported |
| `RPC` | .NET host | Not Supported |
| `EMAIL` | .NET host | Not Supported |
| `SESSION` | .NET host | Not Supported |

### 4.15 Metadata & comments

These are **both** framework and host-language concerns. The AXAML markup carries its own comments
(`<!-- … -->`) and names/holds controls through `x:Name` and resources, while the **.NET host language**
(C#, F#, or VB.NET) supplies the code comment/variable syntax and any hand-written declarations.

| Anchor | Avalonia mapping | Usage — UAB → Avalonia |
|---|---|---|
| `//` | framework AXAML + .NET host | `<!-- … -->` in AXAML markup, plus `//` line comments in host code — host syntax; |
| `/* */` | framework AXAML + .NET host | `<!-- … -->` in AXAML markup, plus `/* */` block comments in host code — host syntax; |
| `LISTOFVARIABLES` | framework controls + .NET host | named AXAML controls (`x:Name`) and resources the markup declares, plus host-language variables5 |

---

## 5. Worked example — the "Contact" window

The same blueprint is rendered across the four .NET frameworks so they can be compared; Avalonia AXAML
is close to WPF, with `ToggleSwitch`/`NumericUpDown` available natively. The AXAML is shared; the
code-behind is shown in all three host languages — C# and VB.NET on the `x:Class` partial model, F#
loading the markup with `AvaloniaXamlLoader`.

```text
Build a WINDOW titled "Contact" sized to its content, containing a PANEL laid out as a
vertical stack with 8px spacing and a 12px margin. In it place a "Name" LABEL and its INPUT
(240 wide), a country DROPDOWN, a subscribe CHECKBOX reading "Email me updates", and a "Save"
BUTTON that WHEN_CLICKED calls Submit with the name, country and subscribe values.
```
```xml
<!-- ContactWindow.axaml -->
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        x:Class="App.ContactWindow" Title="Contact" SizeToContent="WidthAndHeight">
    <StackPanel Orientation="Vertical" Margin="12" Spacing="8">
        <TextBlock Text="Name"/>
        <TextBox x:Name="Name" Width="240"/>
        <ComboBox x:Name="Country"/>
        <CheckBox x:Name="Subscribe" Content="Email me updates"/>
        <Button Content="Save" Click="OnSave"/>
    </StackPanel>
</Window>
```
```csharp
// ContactWindow.axaml.cs
public partial class ContactWindow : Window
{
    public ContactWindow() => InitializeComponent();

    private void OnSave(object? sender, Avalonia.Interactivity.RoutedEventArgs e) =>
        Submit(Name.Text ?? "", Country.SelectedItem?.ToString() ?? "", Subscribe.IsChecked == true);

    private void Submit(string name, string country, bool subscribe) { /* … */ }
}
```
```vbnet
' ContactWindow.axaml.vb — VB.NET
Partial Public Class ContactWindow
    Inherits Window
    Public Sub New()
        InitializeComponent()
    End Sub

    Private Sub OnSave(sender As Object, e As RoutedEventArgs)
        Submit(If(Name.Text, ""), If(Country.SelectedItem?.ToString(), ""), Subscribe.IsChecked = True)
    End Sub

    Private Sub Submit(name As String, country As String, subscribe As Boolean)
        ' …
    End Sub
End Class
```
```fsharp
// ContactWindow.fs — F# (button carries x:Name="Save", no Click attribute in the AXAML)
type ContactWindow() as this =
    inherit Window()
    do AvaloniaXamlLoader.Load(this)
    let name = this.FindControl<TextBox>("Name")
    let country = this.FindControl<ComboBox>("Country")
    let subscribe = this.FindControl<CheckBox>("Subscribe")
    let save = this.FindControl<Button>("Save")

    let submit (name: string) (country: string) (subscribe: bool) = () // …

    do save.Click.Add(fun _ ->
        submit
            (Option.ofObj name.Text |> Option.defaultValue "")
            (string country.SelectedItem)
            (subscribe.IsChecked = Nullable true))
```

---

## 6. What makes Avalonia pause (Step 3.3)

- **A control with no native Avalonia equivalent** (`RICHTEXT`, `VIDEOPLAYER`, `SOUNDPLAYER`,
  `WEBBROWSER`, `TOOLBAR`, `STATUSBAR`, map `MAP`) needing a declared package (AvaloniaEdit,
  LibVLCSharp, a WebView library) — reported, not silently swapped.
- **`DATAGRID`/`TABLE` without the `Avalonia.Controls.DataGrid` package** declared.
- **MVVM vs code-behind ambiguity** when binding/commands are implied but no pattern is stated and
  the choice materially shapes the architecture.
- **A framework/platform mismatch** — Avalonia requested where `TARGET_PLATFORM` points at a
  Windows-only stack the blueprint actually wants (WinForms/WPF), or vice versa.
- **Non-GUI intent that is really the host's** — logic, data, or database anchors resolve on the .NET
  host language (see [the host reference](../platforms/csharp.md)); Avalonia pauses only on
  GUI-specific ambiguity.

---