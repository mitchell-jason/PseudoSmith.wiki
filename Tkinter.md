# Tkinter — UI Framework Wiki (Python)

> Derived from `references/platforms/python.md` (GUI section) and `references/anchors.md`
> (GUI Anchors). This page is for humans writing blueprints; it is **not** loaded at translation
> time. If it conflicts with those references, the references win.
>
> Tkinter is **Python's standard-library GUI**; the GUI mappings below use `tkinter` / `tkinter.ttk` widgets.
>

---

## 1. Overview — what targeting Tkinter means

**Tkinter** (`tkinter`, a binding to Tcl/Tk) is Python's **standard-library GUI**. It is
**cross-platform** — Windows, macOS, and Linux — and ships with CPython, so there is **no install
step** (the interpreter already carries it).

The GUI anchors (§4.9) are the one category Tkinter realizes. Every other category is handled by the
**Python host** — the non-GUI sections below (§4.1–4.8, §4.10–4.15) defer to the matching section of
the [Python host-language reference](../platforms/python.md).

When the blueprint requests a runnable app (a root window with `mainloop()` as an entry point),
delivery is upgraded to at least `both` (`references/header-schema.md`).

---

## 2. Header fields that matter for Tkinter

| Field | Why it matters for Tkinter |
|---|---|
| `TARGET_UI_FRAMEWORK: Tkinter` | Selects this framework. The stdlib GUI default when a Python desktop GUI is needed and none is declared. |
| `TARGET_LANGUAGE` | Must be **Python**. Tkinter is Python-only — unlike the .NET frameworks there is **no** language choice. |
| `TARGET_PLATFORM` | Any desktop — **Windows, macOS, or Linux**. Tkinter is cross-platform and emits on all three. |
| `TARGET_LANGUAGE_VERSION` | **Python 3.11** default (bundled **Tk 8.6**). Note **Tk 9** is emerging. |
| `NAMING_CONVENTIONS` | `snake_case` for functions/variables and `PascalCase` for classes — the Python idiom. |

See `references/header-schema.md` for the full schema.

---

## 3. Version sensitivity

Tkinter tracks its **Python host** and the **bundled Tk version**. The translator targets **Python
3.11** by default, with **Tk 8.6** as the typical bundled Tcl/Tk. The same version gates described on
the [Python host-language reference](../platforms/python.md) §3 apply to the code-behind — those are
Python's, not Tkinter's. Three Tkinter-specific notes:

| Target | Behaviour |
|---|---|
| **Tk 8.6** (default) | The typical bundled Tcl/Tk; the default emission. `ttk` themed widgets are available. |
| **Tk 9** (emerging) | Newer Tk with additional styling (including a native-style switch on some platforms); pin it explicitly, otherwise 8.6 assumptions hold. |
| Platform quirks | **macOS** Tk has known rendering/focus quirks, and **`ttk` themes vary by platform** (`aqua`, `vista`, `clam`, `default`) — a style set on one platform may look different on another. Version gates on the *code-behind* are Python's — defer to the [Python host-language reference](../platforms/python.md) §3. |

---

## 4. Anchor reference — mapping & usage

This section lists **every** anchor in `references/anchors.md`, grouped by category, so the page
lines up 1:1 with the [host-language reference](../platforms/python.md) and the other framework pages.
Tkinter's home category is the **GUI** anchors (§4.9) — the one category Tkinter itself realizes. For
**every other category**, Tkinter adds nothing: the anchors are supported by the **Python host**, so
each row maps to that host and its **Usage** column defers to the matching section of the
[host-language reference](../platforms/python.md). `…` marks an elided body.

### 4.1 Organization & dependencies

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `MODULE` | Python host | Not Supported |
| `NAMESPACE` | Python host | Not Supported |
| `USES` | Python host | Not Supported |
| `DEPENDS_ON` | Python host | Not Supported |
| `START` | Python host | Not Supported |
| `END` | Python host | Not Supported |

### 4.2 Types & members

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `CLASS` | Python host | Not Supported |
| `STRUCT` | Python host | Not Supported |
| `ENUM` | Python host | Not Supported |
| `INTERFACE` | Python host | Not Supported |
| `DELEGATE` | Python host | Not Supported |
| `RECORD` | Python host | Not Supported |
| `PROCEDURE` | Python host | Not Supported |
| `FUNCTION` | Python host | Not Supported |
| `PROPERTY` | Python host | Not Supported |
| `CONSTRUCTOR` | Python host | Not Supported |
| `DESTRUCTOR` | Python host | Not Supported |
| `EXTENDS` | Python host | Not Supported |
| `IMPLEMENTS` | Python host | Not Supported |
| `GENERIC` | Python host | Not Supported |
| `PUBLIC` | Python host | Not Supported |
| `PRIVATE` | Python host | Not Supported |
| `PROTECTED` | Python host | Not Supported |
| `INTERNAL` | Python host | Not Supported |

### 4.3 Modifiers, constants & metadata

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `CONSTANT` | Python host | Not Supported |
| `READONLY` | Python host | Not Supported |
| `STATIC` | Python host | Not Supported |
| `ABSTRACT` | Python host | Not Supported |
| `ATTRIBUTE` | Python host | Not Supported |
| `ANNOTATION` | Python host | Not Supported |
| `DECORATOR` | Python host | Not Supported |

### 4.4 Data types

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `INT` | Python host | Not Supported |
| `SHORT` | Python host | Not Supported |
| `LONG` | Python host | Not Supported |
| `UNSIGNED` | Python host | Not Supported |
| `BYTE` | Python host | Not Supported |
| `FLOAT` | Python host | Not Supported |
| `DOUBLE` | Python host | Not Supported |
| `DECIMAL` | Python host | Not Supported |
| `CURRENCY` | Python host | Not Supported |
| `STRING` | Python host | Not Supported |
| `CHAR` | Python host | Not Supported |
| `BOOLEAN` | Python host | Not Supported |
| `DATE` | Python host | Not Supported |
| `DATETIME` | Python host | Not Supported |
| `TIME` | Python host | Not Supported |
| `GUID` | Python host | Not Supported |
| `UUID` | Python host | Not Supported |
| `POINTER` | Python host | Not Supported |
| `REFERENCE` | Python host | Not Supported |
| `REF` | Python host | Not Supported |
| `ARRAY` | Python host | Not Supported |
| `LIST` | Python host | Not Supported |
| `COLLECTION` | Python host | Not Supported |
| `DICTIONARY` | Python host | Not Supported |
| `TUPLE` | Python host | Not Supported |
| `NULLABLE` | Python host | Not Supported |
| `TRUE` | Python host | Not Supported |
| `FALSE` | Python host | Not Supported |
| `NULL` | Python host | Not Supported |
| `NIL` | Python host | Not Supported |

### 4.5 Operators

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `=` | Python host | Not Supported |
| `ASSIGN` | Python host | Not Supported |
| `==` | Python host | Not Supported |
| `===` | Python host | Not Supported |
| `!=` | Python host | Not Supported |
| `AND` | Python host | Not Supported |
| `OR` | Python host | Not Supported |
| `XOR` | Python host | Not Supported |
| `NOT` | Python host | Not Supported |
| `SHIFTLEFT` | Python host | Not Supported |
| `SHIFTRIGHT` | Python host | Not Supported |
| `MOD` | Python host | Not Supported |
| `EXP` | Python host | Not Supported |
| `CAST` | Python host | Not Supported |

### 4.6 Flow control

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `IF` | Python host | Not Supported |
| `ELSEIF` | Python host | Not Supported |
| `ELSE` | Python host | Not Supported |
| `ENDIF` | Python host | Not Supported |
| `SWITCH` | Python host | Not Supported |
| `CASE` | Python host | Not Supported |
| `DEFAULT` | Python host | Not Supported |
| `ENDCASE` | Python host | Not Supported |
| `MATCH` | Python host | Not Supported |
| `PATTERN` | Python host | Not Supported |
| `FOR` | Python host | Not Supported |
| `ENDFOR` | Python host | Not Supported |
| `WHILE` | Python host | Not Supported |
| `DO` | Python host | Not Supported |
| `REPEAT` | Python host | Not Supported |
| `UNTIL` | Python host | Not Supported |
| `BREAK` | Python host | Not Supported |
| `CONTINUE` | Python host | Not Supported |
| `RETURN` | Python host | Not Supported |
| `EXIT` | Python host | Not Supported |
| `CALL` | Python host | Not Supported |
| `YIELD` | Python host | Not Supported |
| `USING` | Python host | Not Supported |
| `TRY` | Python host | Not Supported |
| `CATCH` | Python host | Not Supported |
| `FINALLY` | Python host | Not Supported |
| `THROW` | Python host | Not Supported |

### 4.7 Memory & concurrency

Tkinter adds nothing here — these anchors are realized by the Python host. (Note: UI updates from
background work must marshal back to the Tk main loop — schedule via `widget.after(...)` /
`after_idle(...)` rather than touching widgets from another thread — but the concurrency primitives
themselves are the Python host's.)

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `ASYNC` | Python host | Not Supported |
| `NEW` | Python host | Not Supported |
| `DELETE` | Python host | Not Supported |
| `FREE` | Python host | Not Supported |
| `ALLOCATE` | Python host | Not Supported |
| `REALLOC` | Python host | Not Supported |
| `SIZEOF` | Python host | Not Supported |
| `STACK` | Python host | Not Supported |
| `HEAP` | Python host | Not Supported |
| `GARBAGECOLLECTION` | Python host | Not Supported |
| `THREAD` | Python host | Not Supported |
| `THREADPOOL` | Python host | Not Supported |
| `MUTEX` | Python host | Not Supported |
| `SEMAPHORE` | Python host | Not Supported |
| `BARRIER` | Python host | Not Supported |
| `LOCK` | Python host | Not Supported |
| `UNLOCK` | Python host | Not Supported |
| `JOIN` | Python host | Not Supported |
| `SLEEP` | Python host | Not Supported |
| `WAIT` | Python host | Not Supported |
| `NOTIFY` | Python host | Not Supported |
| `AWAIT` | Python host | Not Supported |
| `COROUTINE` | Python host | Not Supported |
| `TIMER` | Python host (Tkinter also has `widget.after(ms, cb)` for main-loop ticks) | Not Supported |
| `STOP_TIMER` | Python host (Tkinter `after_cancel(id)` cancels a scheduled `after`) | Not Supported |
| `CRON` | Python host | Not Supported |

### 4.8 Collections, math, caching

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `MAP` | Python host (comprehension / `map()`) — the transform op, not the map widget | Not Supported |
| `FILTER` | Python host | Not Supported |
| `SORT` | Python host | Not Supported |
| `FIND` | Python host | Not Supported |
| `GROUP` | Python host | Not Supported |
| `UNIQUE` | Python host | Not Supported |
| `LINQ` | Python host (comprehensions / `itertools`) | Not Supported |
| `MATH` | Python host | Not Supported |
| `RANDOM` | Python host | Not Supported |
| `CACHE` | Python host | Not Supported |

### 4.9 GUI → Tkinter

This is Tkinter's **home** category — the one place the framework itself realizes the anchors.
Control anchors become widget objects (prefer `tkinter.ttk` where a themed widget exists, else classic
`tk`), styling anchors become widget **options** (constructor kwargs / `.config()`) or `ttk.Style`
entries, and event anchors become `command=` callbacks or `.bind("<Sequence>", handler)` bindings.
Nested anchors become the widget's **parent (master) argument** at construction plus a geometry
manager call (`pack` / `grid` / `place`); explicit `PARENT` overrides nesting. `…` marks an elided
body.

**Containers**

| Anchor | Tkinter widget | Usage — UAB → Python |
|---|---|---|
| `WINDOW` | `tk.Tk` (root) / `tk.Toplevel` (secondary) | `WINDOW "Contact"` → `class ContactWindow(tk.Tk):` |
| `DIALOG` | `tk.Toplevel` + `grab_set()` for modal; or `tkinter.messagebox` / `simpledialog` / `filedialog` | `DIALOG "Confirm"` → `messagebox.askokcancel("Confirm", …)` |
| `PANEL` | `ttk.Frame` (or classic `tk.Frame`) | `PANEL` → `ttk.Frame(parent)` |
| `TAB` | a frame added to a `ttk.Notebook` via `notebook.add(frame, text=…)` | `TAB "Details"` → `nb.add(page, text="Details")` |
| `TABCONTROL` | `ttk.Notebook` | `TABCONTROL` → `ttk.Notebook(parent)` |
| `SPLITTER` | `ttk.PanedWindow` | `SPLITTER` → `ttk.PanedWindow(parent, orient="horizontal")` |
| `GROUPBOX` | `ttk.LabelFrame` | `GROUPBOX "Options"` → `ttk.LabelFrame(parent, text="Options")` |
| `SCROLLAREA` | **no single scrollable-frame widget** → `tk.Canvas` + `ttk.Scrollbar` + inner frame (composite — reported) | `SCROLLAREA` → composite Canvas+Scrollbar+frame recipe |

**Controls**

| Anchor | Tkinter widget | Usage — UAB → Python |
|---|---|---|
| `BUTTON` | `ttk.Button` | `BUTTON "Save"` → `ttk.Button(parent, text="Save")` |
| `SWITCH` | **no native switch pre-Tk 9** → `ttk.Checkbutton` (reported) | `SWITCH active` → `ttk.Checkbutton(...)` (reported; no toggle-switch style) |
| `TOGGLE` | `ttk.Checkbutton` styled as a toggle (`Checkbutton` with `indicatoron=0`) — reported | `TOGGLE active` → classic `tk.Checkbutton(indicatoron=0)` (reported) |
| `LABEL` | `ttk.Label` | `LABEL "Name"` → `ttk.Label(parent, text="Name")` |
| `TEXTBOX` | `ttk.Entry` | `TEXTBOX name` → `ttk.Entry(parent)` |
| `INPUT` | `ttk.Entry` (synonym) | `INPUT name` → `ttk.Entry(parent)` |
| `TEXTAREA` | `tk.Text` (multiline; note `ttk` has no `Text`) | `TEXTAREA notes` → `tk.Text(parent, height=5)` |
| `DROPDOWN` | `ttk.Combobox` (set `state="readonly"` for selection-only) | `DROPDOWN country` → `ttk.Combobox(parent, state="readonly")` |
| `COMBOBOX` | `ttk.Combobox` (synonym) | `COMBOBOX country` → `ttk.Combobox(parent, values=[…])` |
| `LISTBOX` | `tk.Listbox` (no `ttk` Listbox — note) | `LISTBOX items` → `tk.Listbox(parent)` |
| `LISTVIEW` | `ttk.Treeview` configured as a single-column / flat list | `LISTVIEW rows` → `ttk.Treeview(parent, show="tree")` |
| `CHECKBOX` | `ttk.Checkbutton` (with a `tk.BooleanVar`) | `CHECKBOX agree` → `ttk.Checkbutton(parent, text="Agree", variable=var)` |
| `RADIOGROUP` | several `ttk.Radiobutton` sharing one `tk.StringVar` via `variable=` | `RADIOGROUP size` → group of `ttk.Radiobutton(variable=size_var, value=…)` |
| `SLIDER` | `ttk.Scale` | `SLIDER vol` → `ttk.Scale(parent, from_=0, to=100)` |
| `SPINNER` | `ttk.Spinbox` | `SPINNER qty` → `ttk.Spinbox(parent, from_=0, to=99)` |
| `NUMERIC` | `ttk.Spinbox` (numeric) | `NUMERIC qty` → `ttk.Spinbox(parent, from_=0, to=99)` |
| `DATEPICKER` | **no native widget** → `tkcalendar.DateEntry` (declared package) — reported | `DATEPICKER dob` → `tkcalendar.DateEntry(parent)` (reported; needs `tkcalendar`) |
| `TABLE` | `ttk.Treeview` with columns (+ headings) | `TABLE rows` → `ttk.Treeview(parent, columns=(…), show="headings")` |
| `DATAGRID` | `ttk.Treeview` with columns (no editable grid natively — editing is reported) | `DATAGRID rows` → `ttk.Treeview(...)`; in-cell editing reported |
| `TREE` | `ttk.Treeview` | `TREE nodes` → `ttk.Treeview(parent)` |
| `TREEVIEW` | `ttk.Treeview` (synonym) | `TREEVIEW nodes` → `ttk.Treeview(parent)` |
| `IMAGE` | `ttk.Label` / `tk.Label` with `image=tk.PhotoImage(...)` (PNG/GIF native; JPEG needs Pillow — note) | `IMAGE logo` → `ttk.Label(parent, image=photo)` |
| `PICTURE` | same as `IMAGE` (synonym) | `PICTURE logo` → `ttk.Label(parent, image=photo)` |
| `PROGRESSBAR` | `ttk.Progressbar` | `PROGRESSBAR p` → `ttk.Progressbar(parent, value=50)` |
| `RICHTEXT` | `tk.Text` with tag styling (partial rich text — no full RTF, note) | `RICHTEXT body` → `tk.Text(...)` + `tag_configure(...)` (reported for full rich text) |
| `VIDEOPLAYER` | **no native** → declared package (e.g. `tkVideoPlayer`) — reported | `VIDEOPLAYER` → reported; needs a declared package |
| `SOUNDPLAYER` | **no cross-platform stdlib** → `winsound` (Windows only) or a declared package — reported | `SOUNDPLAYER beep` → `winsound.PlaySound(...)` (Windows) / package (reported) |
| `MAP` | **no native map widget** → declared package / embedded webview — reported (the map widget, not the transform op) | `MAP` → reported; needs a declared map package |
| `CANVAS` | `tk.Canvas` (**native, first-class — a Tkinter strength**) | `CANVAS` → `tk.Canvas(parent, width=…, height=…)` |
| `WEBBROWSER` | `webbrowser` opens the *system* browser; **no embedded browser widget natively** → declared package (`cefpython` / `pywebview`) — reported for embedded | `WEBBROWSER` → `webbrowser.open(url)` (system); embedded reported |
| `TOOLTIP` | **no native tooltip** → `idlelib.tooltip.Hovertip` or a small custom `Toplevel` recipe — reported | `TOOLTIP "help"` → `Hovertip(ctrl, "help")` (reported) |
| `MENU` | `tk.Menu` | `MENU` → `tk.Menu(parent)` |
| `MENUBAR` | `tk.Menu` set as the window's menu via `root.config(menu=menubar)` | `MENUBAR` → `root.config(menu=tk.Menu(root))` |
| `MENUITEM` | `menu.add_command(label=…, command=…)` (and `add_cascade` / `add_checkbutton` / `add_radiobutton`) | `MENUITEM "Open"` → `menu.add_command(label="Open", command=…)` |
| `CONTEXTMENU` | `tk.Menu` (`tearoff=0`) shown via `menu.tk_popup(x, y)` bound to `<Button-3>` | `CONTEXTMENU` → `ctrl.bind("<Button-3>", lambda e: m.tk_popup(e.x_root, e.y_root))` |
| `TOOLBAR` | **no native toolbar** → a `ttk.Frame` of buttons (composite — note) | `TOOLBAR` → `ttk.Frame` packed at top with `ttk.Button`s (composite) |
| `STATUSBAR` | **no native statusbar** → a `ttk.Label` docked at the bottom (composite — note) | `STATUSBAR` → `ttk.Label(root, relief="sunken").pack(side="bottom", fill="x")` (composite) |
| `TRAYICON` | **no native tray** → declared `pystray` package — reported | `TRAYICON` → `pystray.Icon(...)` (reported; needs `pystray`) |

*Nesting defines parent/child via the master argument + geometry manager; explicit `PARENT` overrides
it. Leaf controls should not contain children — the translator moves them to the nearest valid parent
and reports it.*

**Styling**

Tkinter styling is a **mix**: classic `tk` widgets take per-widget options directly (`fg`, `bg`,
`font`, …), while themed `ttk` widgets are styled through `ttk.Style().configure(...)` — many `ttk`
widgets do **not** accept `fg` / `bg` directly and require a `Style`.

| Anchor | Tkinter option | Usage — UAB → Python |
|---|---|---|
| `COLOUR` | `foreground` (classic `fg`) / `ttk.Style` `foreground` | `COLOUR red` → `lbl.config(foreground="red")` (classic) / `style.configure("T…", foreground="red")` |
| `FORECOLOUR` | `foreground` / `fg` | `FORECOLOUR red` → `ctrl.config(foreground="red")` |
| `BACKCOLOUR` | `background` / `bg` (ttk widgets need `Style`; classic tk take `bg`) | `BACKCOLOUR white` → `frame.config(bg="white")` (classic) / `style.configure(...)` (ttk) |
| `BACKIMAGE` | no direct bg-image option → a `tk.Label` with an image behind, or a `Canvas` (composite — reported) | `BACKIMAGE "bg.png"` → Label/Canvas image behind (composite, reported) |
| `FONT` | `font=(family, size, style)` or `tkinter.font.Font` | `FONT bold 12` → `font=("TkDefaultFont", 12, "bold")` |
| `ALIGN` | `anchor=` (widget content) / `justify=` (multi-line text) | `ALIGN center` → `lbl.config(anchor="center")` / `justify="center"` |
| `BORDER` | `borderwidth=` + `relief=` (classic); ttk via `Style` | `BORDER` → `ctrl.config(borderwidth=1, relief="solid")` |
| `PADDING` | `padding=` (ttk widgets) / `ipadx`, `ipady` | `PADDING 8` → `ttk_widget.config(padding=8)` |
| `MARGIN` | **no margin property** → `padx`, `pady` on the geometry-manager call (`.pack(padx=…, pady=…)` / `.grid(padx=…)`) — a layout option, not a widget property | `MARGIN 4` → `ctrl.pack(padx=4, pady=4)` (reported: layout-level) |
| `WIDTH` | `width=` (text widgets: **characters**; others: **pixels** — quirk) | `WIDTH 240` → `entry.config(width=30)` (chars) / pixel width for canvas |
| `HEIGHT` | `height=` (same **char/pixel** quirk as width) | `HEIGHT 80` → `text.config(height=5)` (chars) / pixel height for canvas |
| `VISIBILITY` | `grid_remove()` / `pack_forget()` to hide; re-add to show; or `state` | `VISIBILITY hidden` → `ctrl.pack_forget()` |
| `DIRECTION` | **limited RTL support** in Tk → reported | `DIRECTION rtl` → reported; Tk RTL support is limited |
| `CURSOR` | `cursor=` option | `CURSOR hand` → `ctrl.config(cursor="hand2")` |
| `PARENT` | the widget's **parent (master) argument** at construction + geometry manager | `PARENT panel` → `child = ttk.Label(panel)` (explicit `PARENT` overrides nesting) |

**Transforms**

| Anchor | Tkinter option | Usage — UAB → Python |
|---|---|---|
| `ROTATE` | **widgets can't rotate**; only `tk.Canvas` items (and image rotation via Pillow) — reported | `ROTATE 90` → reported; rotate a Canvas item / a Pillow image, not a widget |
| `MOVE` (`TRANSLATE`) | Canvas `canvas.move(item, dx, dy)` / re-`place()` a widget — reported for non-canvas (GUI move, **not** localization `TRANSLATE`) | `TRANSLATE 10,0` → `canvas.move(item, 10, 0)` / re-`place(x=…, y=…)` (reported) |

**Layering**

| Anchor | Tkinter option | Usage — UAB → Python |
|---|---|---|
| `BRINGTOFRONT` | `widget.lift()` (a.k.a. `tkraise()`) | `BRINGTOFRONT ctrl` → `ctrl.lift()` |
| `SENDTOBACK` | `widget.lower()` | `SENDTOBACK ctrl` → `ctrl.lower()` |

**Events**

Tkinter uses `command=` callbacks for some widgets and `.bind("<Sequence>", handler)` generally;
bound handlers receive an `event` argument.

| Anchor | Tkinter event | Usage — UAB → Python |
|---|---|---|
| `WHEN_CLICKED` | `command=handler` (buttons) or `.bind("<Button-1>", …)` | `WHEN_CLICKED Save` → `ttk.Button(..., command=self.submit)` |
| `LEFTCLICK` | `<Button-1>` | `LEFTCLICK` → `ctrl.bind("<Button-1>", handler)` |
| `RIGHTCLICK` | `<Button-3>` (note: `<Button-2>` on some macOS mice) | `RIGHTCLICK` → `ctrl.bind("<Button-3>", handler)` |
| `DOUBLECLICK` | `<Double-Button-1>` | `DOUBLECLICK` → `ctrl.bind("<Double-Button-1>", handler)` |
| `MOUSEMOVE` | `<Motion>` | `MOUSEMOVE` → `ctrl.bind("<Motion>", handler)` |
| `MOUSEENTER` | `<Enter>` | `MOUSEENTER` → `ctrl.bind("<Enter>", handler)` |
| `MOUSEEXIT` | `<Leave>` | `MOUSEEXIT` → `ctrl.bind("<Leave>", handler)` |
| `KEYPRESS` | `<KeyPress>` / `<Key>` (specific keys e.g. `<Return>`) | `KEYPRESS` → `ctrl.bind("<Key>", handler)` |
| `WHENSCROLL` | `<MouseWheel>` (Windows/macOS) / `<Button-4>` / `<Button-5>` (X11) — platform difference | `WHENSCROLL` → `ctrl.bind("<MouseWheel>", handler)` (reported: X11 differs) |
| `WHENRESIZE` | `<Configure>` | `WHENRESIZE` → `root.bind("<Configure>", handler)` |
| `WHENDRAG` | `<B1-Motion>` (manual drag; OS drag-and-drop needs `tkinterdnd2` — reported) | `WHENDRAG` → `ctrl.bind("<B1-Motion>", handler)` (OS DnD reported) |
| `WHENDROP` | **no native OS drop** → `tkinterdnd2` (declared) — reported | `WHENDROP` → `tkinterdnd2` drop target (reported; needs package) |
| `WHENLOADED` | **no native "loaded" event** → `<Map>` or `root.after_idle(...)` (note) | `WHENLOADED` → `root.after_idle(on_loaded)` (reported: no native event) |
| `WHENCLOSED` | `root.protocol("WM_DELETE_WINDOW", handler)` | `WHENCLOSED` → `root.protocol("WM_DELETE_WINDOW", on_close)` |
| `WHENCHANGED` | a `tk.StringVar` with `.trace_add("write", …)`, or `<KeyRelease>` / `<<ComboboxSelected>>` | `WHENCHANGED` → `var.trace_add("write", handler)` |
| `WHENSELECTED` | `<<ListboxSelect>>` / `<<ComboboxSelected>>` / `<<TreeviewSelect>>` (virtual events) | `WHENSELECTED` → `combo.bind("<<ComboboxSelected>>", handler)` |
| `RAISE` | `widget.event_generate("<<CustomEvent>>")` | `RAISE Saved` → `self.event_generate("<<Saved>>")` |
| `EVENT` | custom **virtual event** (`bind` / `event_generate` on `<<Name>>`) | `EVENT Saved` → `self.bind("<<Saved>>", handler)` |

**Example** — the anchors scaffold the window and its guardrails (a window of a given size, a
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
The blueprint renders idiomatic `tkinter` / `tkinter.ttk` code — one Python block (Tkinter is
Python-only), the natural language supplying the specifics while the anchors fix the skeleton.

```python
import tkinter as tk
from tkinter import ttk


class ContactWindow(tk.Tk):                       # WINDOW "Contact"
    def __init__(self):
        super().__init__()
        self.title("Contact")                     # "Contact"
        self.geometry("400x300")                  # "sized 400 by 300"

        frame = ttk.Frame(self, padding=8)        # PANEL
        frame.pack(fill="both", expand=True)      # "laid out top-to-bottom"

        ttk.Label(frame, text="Name").pack(anchor="w")   # LABEL

        self.name = ttk.Entry(frame, width=30)    # INPUT + WIDTH 240 (≈30 chars)
        self.name.pack(fill="x")

        bold = ("TkDefaultFont", 9, "bold")       # "with bold font"
        style = ttk.Style()
        style.configure("Bold.TButton", font=bold)
        save = ttk.Button(                        # BUTTON "Save"
            frame, text="Save", style="Bold.TButton",
            command=self.submit,                  # WHEN_CLICKED + CALL Submit(name)
        )
        save.pack(anchor="e", pady=(8, 0))        # packed in order

    def submit(self):                             # …
        name = self.name.get()
        ...
```

### 4.10 Files, directories & network

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `FILE` | Python host | Not Supported |
| `OPEN` | Python host | Not Supported |
| `CLOSE` | Python host | Not Supported |
| `READ` | Python host | Not Supported |
| `WRITE` | Python host | Not Supported |
| `EOF` | Python host | Not Supported |
| `PRINT` | Python host | Not Supported |
| `FILE.EXISTS` | Python host | Not Supported |
| `FILE.COPY` | Python host | Not Supported |
| `FILE.MOVE` | Python host | Not Supported |
| `FILE.DELETE` | Python host | Not Supported |
| `DIRECTORY.CREATE` | Python host | Not Supported |
| `DIRECTORY.DELETE` | Python host | Not Supported |
| `DIRECTORY.LIST` | Python host | Not Supported |
| `NETWORK.REQUEST` | Python host | Not Supported |
| `NETWORK.RESPONSE` | Python host | Not Supported |
| `NETWORK.HEADERS` | Python host | Not Supported |
| `SOCKET.CONNECT` | Python host | Not Supported |
| `SOCKET.SEND` | Python host | Not Supported |
| `SOCKET.RECEIVE` | Python host | Not Supported |
| `SOCKET.CLOSE` | Python host | Not Supported |
| `PING` | Python host | Not Supported |
| `URL` | Python host | Not Supported |
| `CURL` | Python host | Not Supported |

### 4.11 Database

Tkinter adds nothing here — these anchors are realized by the Python host (data-display widgets like
`ttk.Treeview` show the results, but the `DATABASE.*` operations themselves are the host language's).

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `DATABASE.CONNECT` | Python host | Not Supported |
| `DATABASE.DISCONNECT` | Python host | Not Supported |
| `DATABASE.QUERY` | Python host | Not Supported |
| `DATABASE.INSERT` | Python host | Not Supported |
| `DATABASE.UPDATE` | Python host | Not Supported |
| `DATABASE.DELETE` | Python host | Not Supported |
| `DATABASE.BEGIN` | Python host | Not Supported |
| `DATABASE.COMMIT` | Python host | Not Supported |
| `DATABASE.ROLLBACK` | Python host | Not Supported |
| `DATABASE.CREATE` | Python host | Not Supported |
| `DATABASE.DROP` | Python host | Not Supported |
| `DATABASE.TABLE.CREATE` | Python host | Not Supported |
| `DATABASE.TABLE.DROP` | Python host | Not Supported |
| `DATABASE.TABLE.KEY` | Python host | Not Supported |
| `DATABASE.TABLE.FOREIGNKEY` | Python host | Not Supported |
| `DATABASE.TABLE.UNIQUE` | Python host | Not Supported |
| `DATABASE.TABLE.CHECK` | Python host | Not Supported |
| `DATABASE.TABLE.DEFAULT` | Python host | Not Supported |
| `DATABASE.TABLE.INDEX` | Python host | Not Supported |
| `DATABASE.VIEW.CREATE` | Python host | Not Supported |
| `DATABASE.VIEW.DROP` | Python host | Not Supported |
| `DATABASE.STOREDPROCEDURE` | Python host | Not Supported |

### 4.12 Security & data operations

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `SANITIZE` | Python host | Not Supported |
| `ASSUME_SANITIZED` | Python host | Not Supported |
| `VALIDATE` | Python host | Not Supported |
| `ASSUME_VALIDATED` | Python host | Not Supported |
| `HASH` | Python host | Not Supported |
| `ENCRYPT` | Python host | Not Supported |
| `DECRYPT` | Python host | Not Supported |
| `SIGN` | Python host | Not Supported |
| `VERIFY` | Python host | Not Supported |
| `TOKEN` | Python host | Not Supported |
| `SECRET` | Python host | Not Supported |
| `PRECONDITIONS` | Python host | Not Supported |
| `POSTCONDITIONS` | Python host | Not Supported |
| `INVARIANTS` | Python host | Not Supported |

### 4.13 Diagnostics, serialization, environment & localization

Tkinter adds nothing here — these anchors are realized by the Python host.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `LOG` | Python host | Not Supported |
| `ERRORHANDLER` | Python host | Not Supported |
| `SERIALIZE` | Python host | Not Supported |
| `DESERIALIZE` | Python host | Not Supported |
| `ENV` | Python host | Not Supported |
| `TRANSLATE` | Python host (localization — not the GUI move) | Not Supported |
| `LOCALIZE` | Python host | Not Supported |

### 4.14 Web application & services

Tkinter adds nothing here — these anchors are realized by the Python host (a desktop app rarely uses
them, but when present they need a web framework or the named mechanism declared — see the
host-language reference).

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `ENDPOINT` | Python host | Not Supported |
| `ROUTE` | Python host | Not Supported |
| `MIDDLEWARE` | Python host | Not Supported |
| `RPC` | Python host | Not Supported |
| `EMAIL` | Python host | Not Supported |
| `SESSION` | Python host | Not Supported |

### 4.15 Metadata & comments

These are **both** framework and host-language concerns. Tkinter code carries `#` comments and
per-widget **variable bindings** (`tk.StringVar` / `tk.BooleanVar`, widget references), while the
**Python host** supplies the `#` comment and variable syntax and any hand-written ones. Note Python
has **no `/* */` block comment** — a block comment is a run of `#` lines (or a module/inline string
used as documentation). The syntax is the host's, so detail defers to the host-language reference.

| Anchor | Tkinter mapping | Usage — UAB → Tkinter |
|---|---|---|
| `//` | framework code + Python host | rendered as `#` line comments in the Tkinter code — host syntax; |
| `/* */` | framework code + Python host | Python has **no** `/* */`; lowered to a run of `#` lines (or a doc string) — host syntax; |
| `LISTOFVARIABLES` | framework variables + Python host | per-widget variable bindings (`tk.StringVar`, `tk.BooleanVar`, widget references) plus host-language variables |

---

## 5. Worked example — the "Contact" window

The same blueprint is rendered for all the frameworks so they can be compared; here it renders as a
single idiomatic Python/Tkinter block (Tkinter is Python-only — there is no multi-language triple).

```text
Build a WINDOW titled "Contact", sized 420 by 320, and fill it with a PANEL laid out
top-to-bottom. In it place a "Name" LABEL and its INPUT (240 wide), a country DROPDOWN
listing the supported countries as selection-only, a subscribe CHECKBOX reading "Email me
updates", and a "Save" BUTTON that WHEN_CLICKED calls Submit with the name, country and
subscribe values.
```

```python
import tkinter as tk
from tkinter import ttk


class ContactWindow(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Contact")
        self.geometry("420x320")

        panel = ttk.Frame(self, padding=8)
        panel.pack(fill="both", expand=True)

        ttk.Label(panel, text="Name").pack(anchor="w")
        self.name = ttk.Entry(panel, width=30)                 # INPUT (≈240 px)
        self.name.pack(fill="x")

        self.country = ttk.Combobox(                           # DROPDOWN, selection-only
            panel,
            state="readonly",
            values=["Australia", "Canada", "United Kingdom", "United States"],
        )
        self.country.pack(fill="x", pady=(8, 0))

        self.subscribe = tk.BooleanVar()
        ttk.Checkbutton(                                       # CHECKBOX
            panel,
            text="Email me updates",
            variable=self.subscribe,
        ).pack(anchor="w", pady=(8, 0))

        ttk.Button(                                            # BUTTON "Save"
            panel,
            text="Save",
            command=self.submit,                               # WHEN_CLICKED → Submit(...)
        ).pack(anchor="e", pady=(8, 0))

    def submit(self):
        name = self.name.get()
        country = self.country.get()
        subscribe = self.subscribe.get()
        ...


if __name__ == "__main__":
    ContactWindow().mainloop()
```

---

## 6. What makes Tkinter pause (Step 3.3)

- **A control with no native Tk widget that needs a declared package** — `DATEPICKER`
  (`tkcalendar`), `TRAYICON` (`pystray`), `VIDEOPLAYER`, an embedded `WEBBROWSER`
  (`cefpython` / `pywebview`), OS drag-and-drop (`tkinterdnd2`). The row is kept and reported; the
  package must be declared via `USES`.
- **A transform anchor** (`ROTATE`, `TRANSLATE`) — only meaningful on a `tk.Canvas` (Canvas items,
  or image rotation via Pillow). Widgets themselves do not rotate; reported and approximated, or
  paused if the effect is material.
- **A composite widget with no native equivalent** (`SCROLLAREA`, `TOOLBAR`, `STATUSBAR`, `TOOLTIP`)
  — the translator emits the idiomatic recipe and reports it.
- **Non-GUI intent that the Python host itself would pause on** — e.g. database with no
  `DATABASE_PROVIDER`, an unspecified security mechanism, unspecified serialization format — pauses
  per the [Python host-language reference](../platforms/python.md) §6, since that logic is the host
  language's.

---