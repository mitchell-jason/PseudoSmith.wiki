# WPF — UI Framework Wiki (.NET)

> Derived from `references/platforms/csharp.md` (GUI section) and `references/anchors.md`
> (GUI Anchors). This page is for humans writing blueprints; it is **not** loaded at translation
> time. If it conflicts with those references, the references win.
>
> WPF is a **.NET** framework: the host language may be **C#, F#, or VB.NET** (chosen by
> `TARGET_LANGUAGE`). The GUI is declared in shared **XAML**; every non-GUI anchor is realized by the
> host language, and the code-behind is written in whichever of the three the blueprint targets.
> Examples are shown in **C#**, **F#**, and **VB.NET**.
>
> Companion page: the [.NET host-language reference](../platforms/csharp.md) — non-GUI anchors follow
> the same anchor→.NET mappings in whichever of C#, F#, or VB.NET the blueprint names. See the other
> .NET UI frameworks: [WinForms](winforms.md) · [.NET MAUI](maui.md) · [Avalonia](avalonia.md).

---

## 1. Overview — what targeting WPF means

**WPF** (Windows Presentation Foundation, `System.Windows.Controls`) is a **Windows-only** .NET GUI
framework. It is not the default (WinForms is) but is preferred when the blueprint wants rich
layout, data binding, styling, or an **MVVM** architecture.

Paradigm: **XAML + data binding**. UI is normally declared in `*.xaml` with a code-behind or
ViewModel; controls support `{Binding}`, `ICommand`, styles, and templates. The translator can emit
either XAML markup or equivalent code-behind object construction depending on what the blueprint
implies — control anchors → WPF control elements, styling anchors → XAML attributes / dependency
properties (**not** CSS), event anchors → routed-event handlers or MVVM commands.

WPF is a **view layer only**. It does not carry program logic: everything that is not a GUI concern
— types, flow control, data, files, database, security, services — is realized by the **.NET host
language** (C#, F#, or VB.NET) that WPF runs on, exactly as the
[host-language reference](../platforms/csharp.md) describes. So this page splits two responsibilities:

- **WPF = the view.** Windows, panels, controls, styling, and events. This page's §4.9.
- **The .NET host = everything else.** All non-GUI anchors defer to the
  [host-language reference](../platforms/csharp.md) — the same mappings in whichever of C#, F#, or
  VB.NET the blueprint names; WPF adds nothing to them.

A runnable WPF app (`App.xaml` + `Window`) upgrades delivery to at least `both`
(`references/header-schema.md`).

---

## 2. Header fields that matter for WPF

| Field | Why it matters for WPF |
|---|---|
| `TARGET_UI_FRAMEWORK: WPF` | Selects this framework (never chosen silently). |
| `TARGET_PLATFORM` | Must be **Windows**. WPF on Linux/macOS pauses at Step 3.3. |
| `TARGET_LANGUAGE` | **C#**, **F#**, or **VB.NET** — the .NET host language owns all non-GUI anchors and the code-behind. C# and VB.NET use the `x:Class` partial-class model; F# loads the XAML and wires by name. |
| `TARGET_LANGUAGE_VERSION` | `.NET 8` default; WPF also targets .NET Framework 4.x for legacy. |
| `NAMING_CONVENTIONS` | `PascalCase` types/members (shared .NET idiom); `x:Name` for XAML elements. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

WPF ships as part of the .NET SDK; the translator targets **.NET 8** by default (C# 12 for a C# host;
the current F# / VB.NET compilers otherwise), the same baseline as the
[host-language reference](../platforms/csharp.md) (§3). A few WPF-specific points:

| Concern | Modern (default) | Older / legacy target |
|---|---|---|
| Target framework | **.NET 8** (Windows Desktop) | .NET Framework 4.x — for legacy apps; reported |
| Platform | **Windows only** — WPF has no cross-platform runtime | non-Windows target → pauses; Avalonia (Linux) / MAUI (macOS) proposed |
| UI declaration | **XAML** (`*.xaml`) + code-behind / MVVM | equivalent code-behind object construction |
| `WebView2` control | Edge Chromium `WebView2` (declared package) | legacy `WebBrowser` (IE-based) — reported |

Language-version gates (`record`, `required`, file-scoped namespaces, collection expressions for C#;
the equivalent F#/VB.NET features) are the host language's and are covered on the
[host-language reference](../platforms/csharp.md) §3.

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the [host-language reference](../platforms/csharp.md) and the other framework pages.
WPF's home category is the **GUI** anchors (§4.9) — the only anchors WPF itself realizes. Every
other category (§4.1–4.8, §4.10–4.15) is realized by the **.NET host language** (C#, F#, or VB.NET),
not WPF: the mapping is that host and the **Usage** column defers to the matching section of the
[host-language reference](../platforms/csharp.md) — the same mappings in whichever of C#, F#, or
VB.NET the blueprint names. `…` marks an elided body.

### 4.1 Organization & dependencies

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `MODULE` | .NET host | Not Supported|
| `NAMESPACE` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `USES` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `DEPENDS_ON` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `START` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `END` | .NET host | handled by the .NET host — see the host-language reference §4.1 |

### 4.2 Types & members

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `CLASS` | .NET host | Not Supported|
| `STRUCT` | .NET host | Not Supported|
| `ENUM` | .NET host | Not Supported|
| `INTERFACE` | .NET host | Not Supported|
| `DELEGATE` | .NET host | Not Supported|
| `RECORD` | .NET host | Not Supported|
| `PROCEDURE` | .NET host | Not Supported|
| `FUNCTION` | .NET host | Not Supported|
| `PROPERTY` | .NET host | Not Supported|
| `CONSTRUCTOR` | .NET host | Not Supported|
| `DESTRUCTOR` | .NET host | Not Supported|
| `EXTENDS` | .NET host | Not Supported|
| `IMPLEMENTS` | .NET host | Not Supported|
| `GENERIC` | .NET host | Not Supported|
| `PUBLIC` | .NET host | Not Supported|
| `PRIVATE` | .NET host | Not Supported|
| `PROTECTED` | .NET host | Not Supported|
| `INTERNAL` | .NET host | Not Supported|

### 4.3 Modifiers, constants & metadata

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `CONSTANT` | .NET host | Not Supported |
| `READONLY` | .NET host | Not Supported |
| `STATIC` | .NET host | Not Supported |
| `ABSTRACT` | .NET host | Not Supported |
| `ATTRIBUTE` | .NET host | Not Supported |
| `ANNOTATION` | .NET host | Not Supported |
| `DECORATOR` | .NET host | Not Supported |

### 4.4 Data types

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).
(WPF's own UI-thread dispatcher and async handlers are still the host language's `Task`/`Dispatcher`;
see the host-language reference §4.7.)

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `MAP` | .NET host | Not Supported (GUI `MAP` widget is §4.9) |
| `FILTER` | .NET host | Not Supported |
| `SORT` | .NET host | Not Supported |
| `FIND` | .NET host | Not Supported |
| `GROUP` | .NET host | Not Supported |
| `UNIQUE` | .NET host | Not Supported |
| `LINQ` | .NET host | Not Supported |
| `MATH` | .NET host | Not Supported |
| `RANDOM` | .NET host | Not Supported |
| `CACHE` | .NET host | Not Supported |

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
| `MOVE` | `TranslateTransform` (GUI move, **not** localization `TRANSLATE`) | `TRANSLATE x 10` → `<TranslateTransform X="10"/>` |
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
specifics. WPF realizes the GUI shell as shared XAML while the .NET host owns the handler body — shown
below in C#, F#, and VB.NET.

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
The XAML above is shared. The code-behind handler is the host language's — C# and VB.NET use the
`x:Class` partial-class model wired to `Click="Apply_Click"`; F# has no partial-class model, so it
loads the XAML and wires the handler by element name instead.

```csharp
// SettingsWindow.xaml.cs — the handler body is C# host logic (see the host-language reference §4.6)
private void Apply_Click(object sender, RoutedEventArgs e) =>      // WHEN_CLICKED handler
    SaveSettings(Theme.Text, Compact.IsChecked == true, Volume.Value);
```
```vbnet
' SettingsWindow.xaml.vb — the handler body is VB.NET host logic (see the host-language reference §4.6)
Private Sub Apply_Click(sender As Object, e As RoutedEventArgs)    ' WHEN_CLICKED handler
    SaveSettings(Theme.Text, Compact.IsChecked = True, Volume.Value)
End Sub
```
```fsharp
// SettingsWindow.fs — F# loads the XAML (which uses x:Name, not Click=) and wires by name
let window = Application.LoadComponent(Uri("SettingsWindow.xaml", UriKind.Relative)) :?> Window
let theme = window.FindName("Theme") :?> ComboBox
let compact = window.FindName("Compact") :?> CheckBox
let volume = window.FindName("Volume") :?> Slider
let apply = window.FindName("Apply") :?> Button
apply.Click.Add(fun _ ->                                           // WHEN_CLICKED handler
    saveSettings theme.Text (compact.IsChecked = Nullable true) volume.Value)
```

### 4.10 Files, directories & network

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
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

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `LOG` | .NET host | Not Supported |
| `ERRORHANDLER` | .NET host | Not Supported |
| `SERIALIZE` | .NET host | Not Supported |
| `DESERIALIZE` | .NET host | Not Supported |
| `ENV` | .NET host | Not Supported |
| `TRANSLATE` | .NET host | Not Supported (localization, not the GUI move) |
| `LOCALIZE` | .NET host | Not Supported |

### 4.14 Web application & services

WPF adds nothing here — these anchors are realized by the .NET host language (C#, F#, or VB.NET).

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `ENDPOINT` | .NET host | Not Supported |
| `ROUTE` | .NET host | Not Supported |
| `MIDDLEWARE` | .NET host | Not Supported |
| `RPC` | .NET host | Not Supported |
| `EMAIL` | .NET host | Not Supported |
| `SESSION` | .NET host | Not Supported |

### 4.15 Metadata & comments

These are **both** framework and host-language concerns. The XAML markup carries its own comments
(`<!-- … -->`) and names/holds elements through `x:Name` and resources, while the **.NET host language**
(C#, F#, or VB.NET) supplies the code comment/variable syntax and any hand-written declarations.

| Anchor | WPF mapping | Usage — UAB → WPF |
|---|---|---|
| `//` | framework XAML + .NET host | `<!-- … -->` in XAML markup, plus `//` line comments in host code — host syntax; |
| `/* */` | framework XAML + .NET host | `<!-- … -->` in XAML markup, plus `/* */` block comments in host code — host syntax; |
| `LISTOFVARIABLES` | framework elements + .NET host | named XAML elements (`x:Name`) and resources the markup declares, plus host-language variables |

---

## 5. Worked example — the "Contact" window

The same blueprint is rendered for all four .NET frameworks so they can be compared. WPF realizes the
GUI shell as shared XAML; the .NET host owns the `Submit` logic (host-language reference §4.6), shown
in C#, VB.NET, and F#.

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
        Title="Contact" SizeToContent="WidthAndHeight">
    <StackPanel Margin="12">
        <Label Content="Name"/>
        <TextBox x:Name="Name" Width="240"/>
        <ComboBox x:Name="Country"/>
        <CheckBox x:Name="Subscribe" Content="Email me updates"/>
        <Button Content="Save" Click="Save_Click"/>
    </StackPanel>
</Window>
```
```csharp
// ContactWindow.xaml.cs
public partial class ContactWindow : Window
{
    public ContactWindow() => InitializeComponent();

    private void Save_Click(object sender, RoutedEventArgs e) =>
        Submit(Name.Text, Country.Text, Subscribe.IsChecked == true);

    private void Submit(string name, string country, bool subscribe) { /* … host logic */ }
}
```
```vbnet
' ContactWindow.xaml.vb
Partial Public Class ContactWindow
    Inherits Window

    Public Sub New()
        InitializeComponent()
    End Sub

    Private Sub Save_Click(sender As Object, e As RoutedEventArgs)
        Submit(Name.Text, Country.Text, Subscribe.IsChecked = True)
    End Sub

    Private Sub Submit(name As String, country As String, subscribe As Boolean)
        ' … host logic
    End Sub
End Class
```
```fsharp
// ContactWindow.fs — F# loads the XAML (using x:Name, no Click=) and wires Save by name
type ContactWindow() =
    let window = Application.LoadComponent(Uri("ContactWindow.xaml", UriKind.Relative)) :?> Window
    let name = window.FindName("Name") :?> TextBox
    let country = window.FindName("Country") :?> ComboBox
    let subscribe = window.FindName("Subscribe") :?> CheckBox
    let save = window.FindName("Save") :?> Button
    do save.Click.Add(fun _ ->
        ContactWindow.Submit(name.Text, country.Text, subscribe.IsChecked = Nullable true))
    member _.Window = window
    static member private Submit(name: string, country: string, subscribe: bool) = ()  // … host logic
```

---

## 6. What makes WPF pause (Step 3.3)

- **Non-Windows `TARGET_PLATFORM`.** WPF is Windows-only; the translator proposes Avalonia (the
  closest XAML cross-platform option) for Linux or MAUI for macOS.
- **A control with no native WPF element** (`SPINNER`/`NUMERIC`, `TRAYICON`, map `MAP`,
  `WEBBROWSER`) needing a declared NuGet package (Extended WPF Toolkit, Hardcodet, WebView2).
- **MVVM vs code-behind ambiguity** when the blueprint implies binding/commands but no pattern is
  stated and the choice materially shapes the architecture.
- **Non-GUI intent handled by the host** — logic, data, database, or service anchors are the .NET
  host's concern (C#, F#, or VB.NET); if they are unclear they pause per the
  host-language reference, not WPF.

---

## 7. Source references

- `references/platforms/csharp.md` — GUI rules (framework/platform authority).
- `references/anchors.md` — GUI Anchors (containers, controls, styling, events).
- `references/header-schema.md` — `TARGET_UI_FRAMEWORK`, `TARGET_PLATFORM`, delivery upgrade.
- [.NET host-language reference](../platforms/csharp.md) — every non-GUI anchor category (§4.1–4.8,
  §4.10–4.15) is realized by the .NET host language in whichever of C#, F#, or VB.NET the blueprint names.
- Sibling .NET UI frameworks — [WinForms](winforms.md), [.NET MAUI](maui.md), [Avalonia](avalonia.md).