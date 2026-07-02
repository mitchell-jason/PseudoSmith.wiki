# .NET MAUI — UI Framework Wiki (.NET)

> Derived from `references/platforms/csharp.md` (GUI section) and `references/anchors.md`
> (GUI Anchors). This page is for the software engineer writing blueprints; it is **not** loaded at translation
> time. If it conflicts with those references, the references win.
>
> MAUI is a **.NET** framework. Its supported host languages are **C#** (primary) and **F#** — F#
> builds the UI in code rather than XAML, since it has no `x:Class` partial-class model. **VB.NET is
> not supported for MAUI** (Microsoft excludes VB from the mobile/MAUI workloads); use WinForms or WPF
> for a VB.NET desktop app. Examples are shown in **C#** and **F#**.
>
> Companion page: the [.NET host-language reference](../platforms/csharp.md) — non-GUI anchors follow
> the same anchor→.NET mappings in whichever of C# or F# the blueprint names. See the other .NET UI frameworks:
> [WinForms](winforms.md) · [WPF](wpf.md) · [Avalonia](avalonia.md).

---

## 1. Overview — what targeting .NET MAUI means

**.NET MAUI** (Multi-platform App UI, `Microsoft.Maui.Controls`) is the **cross-platform** .NET GUI
framework for **Windows, macOS, Android, and iOS** — the successor to Xamarin.Forms. It is the right
choice when the blueprint targets **mobile** or **macOS/Android** from a single codebase.

Paradigm: **XAML + MVVM** over a single control set that maps to each platform's native widgets. The
trade-off is that MAUI is **mobile-first**: several desktop-centric anchors (right-click,
key-press, status bar, tray icon, data grid) have **no native control** and are reported, often
needing the **.NET MAUI Community Toolkit** or a platform handler. Control anchors → MAUI views,
styling anchors → view properties / XAML (not CSS), event anchors → events, gesture recognizers, or
MVVM commands.

MAUI is a **UI framework on a full .NET host language** (C# or F#). Only the **GUI** anchors (§4.9)
are realized by MAUI itself; every other anchor category is realized by the **.NET host** exactly as
documented in the [host-language reference](../platforms/csharp.md) — the same mappings in whichever of
C# or F# the blueprint names. Unlike a
static-site view technology, MAUI never leaves logic, data, or database anchors unsupported — the host
language handles them.

A runnable MAUI app upgrades delivery to at least `both` (`references/header-schema.md`).

---

## 2. Header fields that matter for MAUI

| Field | Why it matters for MAUI |
|---|---|
| `TARGET_UI_FRAMEWORK: MAUI` | Selects this framework (never chosen silently); realizes the GUI anchors. |
| `TARGET_LANGUAGE` | **C#** (primary) or **F#** (code-first UI). **VB.NET is not supported for MAUI.** The host language owns every non-GUI anchor category. |
| `TARGET_PLATFORM` | Windows / macOS / Android / iOS (multi-target). A **mobile** target removes many desktop anchors. |
| `TARGET_LANGUAGE_VERSION` | `.NET 8` default (MAUI requires modern .NET; no .NET Framework). |
| `NAMING_CONVENTIONS` | `PascalCase` types/members (shared .NET idiom); `x:Name` for XAML views. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

MAUI targets **.NET 8 / C# 12** by default and does not run on the legacy .NET Framework. Because it
is a **cross-platform** framework, the same control set renders on **Android, iOS, macOS
(Mac Catalyst), and Windows (WinUI)** from one XAML codebase; the platform mix (set by
`TARGET_PLATFORM`) decides which desktop-only anchors survive. Host-language version gates
(`record`, `required`, file-scoped namespaces, collection expressions for C#; the equivalent F#
features) follow the host language — see the host-language reference §3.

| Dimension | MAUI (default) | Note |
|---|---|---|
| Runtime | .NET 8 | no .NET Framework; modern .NET only |
| UI markup | XAML (`Microsoft.Maui.Controls`) | single control set across targets |
| Targets | Android · iOS · macOS (Catalyst) · Windows (WinUI) | mobile-first; desktop anchors gated by platform |
| Host language | C# 12 or F# (code-first) | version gates defer to the host-language reference §3 |

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the [host-language reference](../platforms/csharp.md). MAUI's home category is the **GUI**
anchors (§4.9). Every other category (§4.1–4.8, §4.10–4.15) is realized not by MAUI but by the **.NET
host language** (C# or F#) — MAUI adds nothing there, so each row points at the matching section of
the host-language reference. The GUI section uses `| Anchor | MAUI (XAML) | Usage — UAB → MAUI |`;
the host-language sections use `| Anchor | .NET host | Usage — UAB → MAUI |`.

### 4.1 Organization & dependencies

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
|---|---|---|
| `MODULE` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `NAMESPACE` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `USES` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `DEPENDS_ON` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `START` | .NET host | handled by the .NET host — see the host-language reference §4.1 |
| `END` | .NET host | handled by the .NET host — see the host-language reference §4.1 |

### 4.2 Types & members

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
|---|---|---|
| `CLASS` | .NET host | Not Supported |
| `STRUCT` | .NET host | Not Supported |
| `INTERFACE` | .NET host | Not Supported |
| `ENUM` | .NET host | Not Supported |
| `DELEGATE` | .NET host | Not Supported |
| `RECORD` | .NET host | Not Supported |
| `GENERIC` | .NET host | Not Supported |
| `PROCEDURE` | .NET host | Not Supported |
| `FUNCTION` | .NET host | Not Supported |
| `PROPERTY` | .NET host | Not Supported |
| `CONSTRUCTOR` | .NET host | Not Supported |
| `DESTRUCTOR` | .NET host | Not Supported |
| `EXTENDS` | .NET host | Not Supported |
| `IMPLEMENTS` | .NET host | Not Supported |
| `PUBLIC` | .NET host | Not Supported |
| `PRIVATE` | .NET host | Not Supported |
| `PROTECTED` | .NET host | Not Supported |
| `INTERNAL` | .NET host | Not Supported |

### 4.3 Modifiers, constants & metadata

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
|---|---|---|
| `CONSTANT` | .NET host | Not Supported |
| `READONLY` | .NET host | Not Supported |
| `STATIC` | .NET host | Not Supported |
| `ABSTRACT` | .NET host | Not Supported |
| `ATTRIBUTE` | .NET host | Not Supported |
| `ANNOTATION` | .NET host | Not Supported |
| `DECORATOR` | .NET host | Not Supported |

### 4.4 Data types

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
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

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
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

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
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

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
|---|---|---|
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
| `ASYNC` | .NET host | Not Supported |
| `AWAIT` | .NET host | Not Supported |
| `COROUTINE` | .NET host | Not Supported |
| `TIMER` | .NET host | Not Supported |
| `STOP_TIMER` | .NET host | Not Supported |
| `CRON` | .NET host | Not Supported |

### 4.8 Collections, math, caching

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
|---|---|---|
| `MAP` | .NET host | handled by the .NET host (transform / LINQ `Select`) — see the host-language reference §4.8. *The GUI control `MAP` is in §4.9.* |
| `FILTER` | .NET host | Not Supported |
| `SORT` | .NET host | Not Supported |
| `FIND` | .NET host | Not Supported |
| `GROUP` | .NET host | Not Supported |
| `UNIQUE` | .NET host | Not Supported |
| `LINQ` | .NET host | Not Supported |
| `MATH` | .NET host | Not Supported |
| `RANDOM` | .NET host | Not Supported |
| `CACHE` | .NET host | Not Supported |

### 4.9 GUI → MAUI

This is MAUI's **home** category — the only anchors MAUI itself realizes. Control anchors become
`Microsoft.Maui.Controls` views, styling anchors become view properties / XAML (not CSS), and event
anchors become `Clicked`/`*Changed` handlers, gesture recognizers, or MVVM `ICommand` bindings.
Nested anchors become child views / `layout.Children.Add(...)`; explicit `PARENT` overrides nesting.
Anchors marked *reported* have no native MAUI view and need a declared package (e.g. the **.NET MAUI
Community Toolkit**) or a per-platform handler — MAUI is mobile-first, so several desktop anchors fall
here. `…` marks an elided body.

**Containers**

| Anchor | MAUI (XAML) | Usage — UAB → MAUI |
|---|---|---|
| `WINDOW` | `Window` / `ContentPage` | `WINDOW "Contact"` → `<ContentPage Title="Contact">…` |
| `DIALOG` | `DisplayAlert` / modal `ContentPage` | `DIALOG "Confirm"` → `await DisplayAlert("Confirm", …)` / `Navigation.PushModalAsync(page)` |
| `PANEL` | `VerticalStackLayout` / `Grid` / `FlexLayout` | `PANEL laid out in a vertical stack` → `<VerticalStackLayout>…</VerticalStackLayout>` |
| `TAB` | Shell `Tab` / `TabbedPage` page | `TAB "Details"` → `<Tab Title="Details">…</Tab>` |
| `TABCONTROL` | `TabbedPage` | `TABCONTROL` → `<TabbedPage>…</TabbedPage>` |
| `SPLITTER` | no native splitter → `Grid` columns + `GridSplitter` (Community Toolkit, *reported*) | `SPLITTER` → *reported*; approximate with a `Grid` layout |
| `GROUPBOX` | `Frame` / `Border` + header `Label` | `GROUPBOX "Options"` → `<Border><VerticalStackLayout>…</Border>` |
| `SCROLLAREA` | `ScrollView` | `SCROLLAREA` → `<ScrollView>…</ScrollView>` |

**Controls**

| Anchor | MAUI (XAML) | Usage — UAB → MAUI |
|---|---|---|
| `BUTTON` | `Button` | `BUTTON "Save" with bold font` → `<Button Text="Save" FontAttributes="Bold"/>` |
| `SWITCH` | `Switch` (native) | `SWITCH that starts on` → `<Switch IsToggled="True"/>` |
| `TOGGLE` | `Switch` (native) | `TOGGLE active` → `<Switch IsToggled="True"/>` |
| `LABEL` | `Label` | `LABEL "Name"` → `<Label Text="Name"/>` |
| `TEXTBOX` | `Entry` | `TEXTBOX name` → `<Entry x:Name="Name"/>` |
| `INPUT` | `Entry` | `INPUT name WIDTH 240` → `<Entry x:Name="Name" WidthRequest="240"/>` |
| `TEXTAREA` | `Editor` (multi-line) | `TEXTAREA notes that grows with content` → `<Editor AutoSize="TextChanges"/>` |
| `DROPDOWN` | `Picker` | `DROPDOWN country` → `<Picker Title="Country"/>` |
| `COMBOBOX` | `Picker` | `COMBOBOX country` → `<Picker Title="Country"/>` |
| `LISTBOX` | `CollectionView` (or `ListView`) | `LISTBOX rows` → `<CollectionView ItemsSource="{Binding Rows}"/>` |
| `LISTVIEW` | `CollectionView` (or `ListView`) | `LISTVIEW rows` → `<CollectionView ItemsSource="{Binding Rows}"/>` |
| `CHECKBOX` | `CheckBox` + paired `Label` | `CHECKBOX subscribe "Email me updates"` → `<CheckBox/>` + `<Label Text="Email me updates"/>` |
| `RADIOGROUP` | `RadioButton`s sharing `GroupName` | `RADIOGROUP size` → `<RadioButton GroupName="size"/>` |
| `SLIDER` | `Slider` | `SLIDER volume from 0 to 100` → `<Slider Minimum="0" Maximum="100"/>` |
| `SPINNER` | `Stepper` (or `Entry Keyboard="Numeric"`) | `SPINNER qty` → `<Stepper/>` |
| `NUMERIC` | `Stepper` (or `Entry Keyboard="Numeric"`) | `NUMERIC qty` → `<Stepper/>` |
| `DATEPICKER` | `DatePicker` | `DATEPICKER dob` → `<DatePicker/>` |
| `TABLE` | no native grid → `CollectionView` or `DataGrid` (Community Toolkit, *reported*) | `TABLE rows` → *reported*; use `CollectionView` / `DataGrid` package |
| `DATAGRID` | no native grid → `CollectionView` or `DataGrid` (Community Toolkit, *reported*) | `DATAGRID rows` → *reported*; use `CollectionView` / `DataGrid` package |
| `TREE` | no native tree → nested `CollectionView` (*reported*) | `TREE` → *reported* |
| `TREEVIEW` | no native tree → nested `CollectionView` (*reported*) | `TREEVIEW` → *reported* |
| `IMAGE` | `Image` | `IMAGE logo` → `<Image Source="logo.png"/>` |
| `PICTURE` | `Image` | `PICTURE logo` → `<Image Source="logo.png"/>` |
| `PROGRESSBAR` | `ProgressBar` | `PROGRESSBAR at half` → `<ProgressBar Progress="0.5"/>` |
| `RICHTEXT` | `Label` `FormattedText` (limited; editing *reported*) | `RICHTEXT body` → formatted `Label`; rich editing *reported* |
| `VIDEOPLAYER` | `MediaElement` (Community Toolkit, *reported*) | `VIDEOPLAYER` → *reported*; needs `CommunityToolkit.Maui.MediaElement` |
| `SOUNDPLAYER` | `MediaElement` (Community Toolkit, *reported*) | `SOUNDPLAYER` → *reported*; needs `CommunityToolkit.Maui.MediaElement` |
| `MAP` | `Microsoft.Maui.Controls.Maps.Map` (declared package) | `MAP centered on the office` → `<maps:Map/>` (needs Maps package). *The collection `MAP` is in §4.8.* |
| `CANVAS` | `GraphicsView` (`IDrawable`) | `CANVAS` → `<GraphicsView Drawable="{StaticResource …}"/>` |
| `WEBBROWSER` | `WebView` | `WEBBROWSER showing the docs URL` → `<WebView Source="https://…"/>` |
| `TOOLTIP` | `ToolTipProperties.SetText` (desktop) | `TOOLTIP "help"` → `ToolTipProperties.SetText(ctrl, "help")` |
| `MENU` | `MenuBarItem` (desktop) | `MENU "File"` → `<MenuBarItem Text="File"/>` |
| `MENUBAR` | `MenuBarItem` (desktop) | `MENUBAR` → `<MenuBarItem Text="File"/>` |
| `MENUITEM` | `MenuFlyoutItem` / `MenuBarItem` child | `MENUITEM "Open"` → `<MenuFlyoutItem Text="Open"/>` |
| `CONTEXTMENU` | `MenuFlyout` | `CONTEXTMENU` → `<FlyoutBase.ContextFlyout><MenuFlyout/>…` |
| `TOOLBAR` | `ToolbarItem` (page toolbar) | `TOOLBAR` → `<ContentPage.ToolbarItems>…` |
| `STATUSBAR` | no native bar → custom bottom layout (*reported*) | `STATUSBAR` → *reported*; build a bottom `Grid` row |
| `TRAYICON` | no native control (mobile) → desktop platform handler (*reported*) | `TRAYICON` → *reported* |

*Nesting defines parent/child; explicit `PARENT` overrides it. Leaf controls should not contain
children — the translator moves them to the nearest valid parent and reports it.*

**Styling**

MAUI styling is **view properties / XAML** (not CSS); reusable rules go in
`Style` / `ResourceDictionary`. Transform anchors (`ROTATE` → `Rotation`, `TRANSLATE` →
`TranslationX,Y`) and layering (`BRINGTOFRONT`/`SENDTOBACK` → `ZIndex`) are MAUI view properties too.

| Anchor | MAUI (XAML) | Usage — UAB → MAUI |
|---|---|---|
| `COLOUR` | `TextColor` | `COLOUR red` → `TextColor="Red"` |
| `FORECOLOUR` | `TextColor` | `FORECOLOUR red` → `TextColor="Red"` |
| `BACKCOLOUR` | `BackgroundColor` | `BACKCOLOUR a light grey` → `BackgroundColor="#FAFAFA"` |
| `BACKIMAGE` | `Background` `ImageBrush` (or `Image` behind content) | `BACKIMAGE "hero.png"` → `<Border.Background><ImageBrush Source="hero.png"/></Border.Background>` |
| `FONT` | `FontFamily` / `FontSize` / `FontAttributes` | `FONT bold 12` → `FontSize="12" FontAttributes="Bold"` |
| `ALIGN` | `HorizontalTextAlignment` / `HorizontalOptions` | `ALIGN center` → `HorizontalTextAlignment="Center"` |
| `BORDER` | `Border` view (`Stroke` / `StrokeThickness`) | `BORDER a thin grey line` → `<Border Stroke="Gray" StrokeThickness="1">…</Border>` |
| `PADDING` | `Padding` | `PADDING 8` → `Padding="8"` |
| `MARGIN` | `Margin` | `MARGIN 4` → `Margin="4"` |
| `WIDTH` | `WidthRequest` | `WIDTH 240` → `WidthRequest="240"` |
| `HEIGHT` | `HeightRequest` | `HEIGHT 80` → `HeightRequest="80"` |
| `VISIBILITY` | `IsVisible` (remove) / opacity for hide-but-reserve | `VISIBILITY hidden` → `IsVisible="False"` |
| `DIRECTION` | `FlowDirection` (LTR/RTL) | `DIRECTION right-to-left` → `FlowDirection="RightToLeft"` |
| `CURSOR` | pointer cursor via handler (desktop; *reported* on mobile) | `CURSOR hand` → platform cursor handler (*reported* on touch) |
| `PARENT` | layout nesting / `Children.Add` | `PARENT panel` → child of the named layout |
| `ROTATE` | `Rotation` | `ROTATE 45 degrees` → `Rotation="45"` |
| `MOVE` | `TranslationX` / `TranslationY` (GUI move, **not** localization) | `TRANSLATE right by 10` → `TranslationX="10"` |
| `BRINGTOFRONT` | high `ZIndex` | `BRINGTOFRONT` → `ZIndex="99"` |
| `SENDTOBACK` | low `ZIndex` | `SENDTOBACK` → `ZIndex="0"` |

**Events**

Touch-first: several pointer/keyboard anchors are **desktop-only** or need gesture recognizers.
Handlers wire in code-behind (`control.Event += …`) or bind to an MVVM `ICommand`.

| Anchor | MAUI (XAML) | Usage — UAB → MAUI |
|---|---|---|
| `WHEN_CLICKED` | `Clicked` (or `Command`) | `BUTTON "Save" WHEN_CLICKED CALL Submit(name)` → `save.Clicked += (s,e) => Submit(name)` / `Command="{Binding SaveCommand}"` |
| `LEFTCLICK` | `Clicked` (or `Command`) | `LEFTCLICK Save` → `save.Clicked += …` |
| `RIGHTCLICK` | desktop only → secondary `TapGestureRecognizer` (*reported* on mobile) | `RIGHTCLICK` → *reported* on touch platforms |
| `DOUBLECLICK` | `TapGestureRecognizer { NumberOfTapsRequired = 2 }` | `DOUBLECLICK` → double-tap recognizer |
| `MOUSEMOVE` | `PointerGestureRecognizer` `PointerMoved` (desktop) | `MOUSEMOVE` → `PointerMoved` |
| `MOUSEENTER` | `PointerGestureRecognizer` `PointerEntered` (desktop) | `MOUSEENTER` → `PointerEntered` |
| `MOUSEEXIT` | `PointerGestureRecognizer` `PointerExited` (desktop) | `MOUSEEXIT` → `PointerExited` |
| `KEYPRESS` | no cross-platform key event → `Entry.Completed` / platform handler (*reported*) | `KEYPRESS` → *reported* on mobile |
| `WHENSCROLL` | `Scrolled` | `WHENSCROLL` → `scroll.Scrolled += …` |
| `WHENRESIZE` | `SizeChanged` | `WHENRESIZE` → `page.SizeChanged += …` |
| `WHENDRAG` | `DragGestureRecognizer` | `WHENDRAG` → drag recognizer |
| `WHENDROP` | `DropGestureRecognizer` | `WHENDROP` → drop recognizer |
| `WHENLOADED` | `Loaded` / page `Appearing` | `WHENLOADED` → `page.Appearing += …` |
| `WHENCLOSED` | page `Disappearing` | `WHENCLOSED` → `page.Disappearing += …` |
| `WHENCHANGED` | `TextChanged` / `*Changed` | `WHENCHANGED` → `entry.TextChanged += …` |
| `WHENSELECTED` | `SelectedIndexChanged` / `SelectionChanged` | `WHENSELECTED` → `picker.SelectedIndexChanged += …` |
| `RAISE` | invoke `event` / execute command | `RAISE Saved` → `Saved?.Invoke(this, EventArgs.Empty);` |
| `EVENT` | `public event` / MVVM command | `EVENT Saved` → `public event EventHandler? Saved;` |

**Example** — anchors scaffold the structure and guardrails; the natural language supplies the
specifics. The `INPUT`/`BUTTON`/`WHEN_CLICKED` anchors fix *what* the views are; the prose fixes the
width, the font, and the handler.

```text
WINDOW "Contact"
    PANEL laid out in a vertical stack
        LABEL "Name"
        INPUT name WIDTH 240
        DROPDOWN country listing the shipping regions
        BUTTON "Save" with bold font WHEN_CLICKED CALL Submit(name, country)
END
```
```xml
<!-- ContactPage.xaml -->
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="App.ContactPage" Title="Contact">    <!-- WINDOW → ContentPage -->
    <VerticalStackLayout Padding="12" Spacing="8">          <!-- PANEL → VerticalStackLayout -->
        <Label Text="Name"/>                                <!-- LABEL → Label -->
        <Entry x:Name="Name" WidthRequest="240"/>           <!-- INPUT → Entry + WidthRequest -->
        <Picker x:Name="Country" Title="Country"/>          <!-- DROPDOWN → Picker -->
        <Button Text="Save" FontAttributes="Bold"           <!-- BUTTON + bold font -->
                Clicked="OnSave"/>                          <!-- WHEN_CLICKED → Clicked handler -->
    </VerticalStackLayout>
</ContentPage>
```

This is the C# route (XAML + `x:Class` code-behind for `OnSave`). F# has no XAML `x:Class` model, so
it builds the same views **code-first** and wires `save.Clicked.Add(fun _ -> …)` — see §5 for the full
F# page. **VB.NET is not a supported MAUI host.**

### 4.10 Files, directories & network

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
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

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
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

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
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

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
|---|---|---|
| `LOG` | .NET host | Not Supported |
| `ERRORHANDLER` | .NET host | Not Supported |
| `SERIALIZE` | .NET host | Not Supported |
| `DESERIALIZE` | .NET host | Not Supported |
| `ENV` | .NET host | Not Supported |
| `TRANSLATE` | .NET host | handled by the .NET host (localization, not GUI move) — see the host-language reference §4.13 |
| `LOCALIZE` | .NET host | Not Supported |

### 4.14 Web application & services

MAUI adds nothing here — these anchors are realized by the .NET host language (C# or F#).

| Anchor | .NET host | Usage — UAB → MAUI |
|---|---|---|
| `ENDPOINT` | .NET host | Not Supported |
| `ROUTE` | .NET host | Not Supported |
| `MIDDLEWARE` | .NET host | Not Supported |
| `RPC` | .NET host | Not Supported |
| `EMAIL` | .NET host | Not Supported |
| `SESSION` | .NET host | Not Supported |

### 4.15 Metadata & comments

These are **both** framework and host-language concerns. On the C# route the XAML markup carries its
own comments (`<!-- … -->`) and names/holds elements through `x:Name` and resources; on the F# route
the page is built code-first with no XAML, so everything is host code. Either way the **.NET host
language** (C# or F#) supplies the code comment/variable syntax and any hand-written declarations.

| Anchor | MAUI mapping | Usage — UAB → MAUI |
|---|---|---|
| `//` | framework XAML + .NET host | `<!-- … -->` in XAML markup (C# route), plus `//` line comments in host code — host syntax; see the host-language reference §4.15 |
| `/* */` | framework XAML + .NET host | `<!-- … -->` in XAML markup (C# route), plus `/* */` block comments in host code — host syntax; see the host-language reference §4.15 |
| `LISTOFVARIABLES` | framework elements + .NET host | named XAML elements (`x:Name`) and resources on the C# route, plus host-language variables — see the host-language reference §4.15 |

---

## 5. Worked example — the "Contact" page

The same blueprint is rendered for all four .NET frameworks so they can be compared; here MAUI builds
a `ContentPage`. C# uses the XAML + `x:Class` code-behind model; F# builds the page code-first (no
XAML). **VB.NET is not supported for MAUI**, so no VB.NET variant is shown.

```text
Build a WINDOW titled "Contact" holding a PANEL laid out as a vertical stack. In it place a
"Name" LABEL and its INPUT (240 wide), a country DROPDOWN listing the shipping regions, a
subscribe CHECKBOX reading "Email me updates" and starting unchecked, and a "Save" BUTTON in
bold that WHEN_CLICKED calls Submit with the name, country and subscribe values.
```
```xml
<!-- ContactPage.xaml -->
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="App.ContactPage" Title="Contact">
    <VerticalStackLayout Padding="12" Spacing="8">
        <Label Text="Name"/>
        <Entry x:Name="Name" WidthRequest="240"/>
        <Picker x:Name="Country" Title="Country"/>
        <HorizontalStackLayout>
            <CheckBox x:Name="Subscribe" IsChecked="False"/>
            <Label Text="Email me updates" VerticalOptions="Center"/>
        </HorizontalStackLayout>
        <Button Text="Save" FontAttributes="Bold" Clicked="OnSave"/>
    </VerticalStackLayout>
</ContentPage>
```
```csharp
// ContactPage.xaml.cs
public partial class ContactPage : ContentPage
{
    public ContactPage() => InitializeComponent();

    private void OnSave(object? sender, EventArgs e) =>
        Submit(Name.Text, Country.SelectedItem?.ToString() ?? "", Subscribe.IsChecked);

    private void Submit(string name, string country, bool subscribe) { /* … */ }
}
```

F# builds the same page code-first — no XAML, no `x:Class`; the controls are constructed and named in
code and the handler is a lambda:

```fsharp
// ContactPage.fs
type ContactPage() as this =
    inherit ContentPage(Title = "Contact")

    let name = Entry(WidthRequest = 240.0)
    let country = Picker(Title = "Country")
    let subscribe = CheckBox(IsChecked = false)
    let save = Button(Text = "Save", FontAttributes = FontAttributes.Bold)

    let submit name country subscribe = () // …

    do
        save.Clicked.Add(fun _ ->
            submit name.Text (string country.SelectedItem) subscribe.IsChecked)
        this.Content <-
            VerticalStackLayout(Padding = Thickness 12.0, Spacing = 8.0,
                Children =
                    [ Label(Text = "Name"); name; country
                      HorizontalStackLayout(Children =
                          [ subscribe; Label(Text = "Email me updates", VerticalOptions = LayoutOptions.Center) ])
                      save ])
```

---

## 6. What makes MAUI pause (Step 3.3)

- **Desktop anchors on a mobile target** (`RIGHTCLICK`, `KEYPRESS`, `STATUSBAR`, `TRAYICON`,
  `SPLITTER`, `CURSOR`) — no native equivalent; reported with the platform constraint.
- **A control needing a declared package** (`DATAGRID`/`TABLE`, `MAP`, `VIDEOPLAYER`/`SOUNDPLAYER`
  via the Community Toolkit or Maps) that the blueprint hasn't pulled in.
- **Ambiguous platform set** — which of Windows/macOS/Android/iOS to build for materially changes
  available anchors and handlers.
- **Non-GUI intent that pauses on the host** — anything in the Language §4.1–4.8 or §4.10–4.15 that would pause on
  the .NET host (unpinned version, missing `DATABASE_PROVIDER`, unspecified security mechanism) pauses
  the same way here; see the host-language reference §6.

---

## 7. Source references

- `references/platforms/csharp.md` — GUI rules (framework/platform authority).
- `references/anchors.md` — GUI Anchors (containers, controls, styling, events).
- `references/header-schema.md` — `TARGET_UI_FRAMEWORK`, `TARGET_PLATFORM`, delivery upgrade.
- [.NET host-language reference](../platforms/csharp.md) — the host owns every non-GUI anchor category
  (§4.1–4.8, §4.10–4.15), realized in whichever of C# or F# the blueprint names. (VB.NET is not a
  supported MAUI host.)
- Sibling .NET UI frameworks — [WinForms](winforms.md), [WPF](wpf.md), [Avalonia](avalonia.md).
</content>
</invoke>