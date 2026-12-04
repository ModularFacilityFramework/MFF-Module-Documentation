# Generated screens (programs run through Nucleo)

A program run through Nucleo that has Qt `.ui` screens can be shown in MFF without a module drawing them by hand.
Nucleo serves each screen as a **description** (the layout and widgets, from the `.ui` file) and **bindings** (what
each widget shows and which requests it may make). MFF draws them in its own theme. Core v0.1.280 or later; Nucleo
0.21.0 or later. Nucleo owns the format of descriptions and bindings, including the expression language. Core draws
format 1. What core v0.1.288 to v0.1.291 add or change below is in development only, not deployed.

The browser never talks to Nucleo. Every request goes through core, in the name of the signed-in user.

### Manifest: `nucleoScreens`

```json
"nucleoScreens": [ { "app": "crystaleye", "screens": ["main", "setup"], "page": "screens" } ],
"pages": [ { "key": "screens", "label": "Screens" } ]
```

- `app`: the program's name in Nucleo. `screens`: the screens the module may show.
- `page` (optional): one of the module's own `pages`. A user needs it on the Access page. Without it only access to the
  module applies, and core logs a warning.
- An invalid entry is dropped with a warning. A second entry for the same `app` is ignored.
- `nucleoScreens` must list both the window and every screen it includes or opens. Since core v0.1.292 (not deployed; Nucleo 0.24.0), every request of a window, those of included screens too, is named as the window: core's `/api/screens` routes take `top` for that.

### Showing a screen

```js
registerDashboardTab('crystaleye', { key: 'screens', label: 'CrystalEye', pageKey: 'screens', viewer: true, focus: true,
  component: () => <coreApi.ui.ScreenHost module="crystaleye" app="crystaleye" screen="main" /> });
```

| `ScreenHost` prop | Meaning |
|---|---|
| `module` | The module showing the screen (its manifest lists it). Defaults to `app`. |
| `app` | The program. |
| `screen` | The top-level screen. |
| `className` | Optional extra CSS class. |

It fills the area it is given, so use it in a `viewer` tab or page. Screens opened from it appear as sub-tabs or
dialogs. What the user chose in it is kept per user (page state `screens.<app>.<screen>`). Dates are shown as day month
year. A tool tip may come from data (`tooltip` in the bindings). Tables use core's shared sorting. Test for the feature with `!!coreApi.screens` (an older core has none).

### `coreApi.screens`

- `registerWidget(moduleId, className, Component)`: draws a custom (promoted) Qt widget with the module's own
  component. A module's widget wins over a built-in of the same name. If two modules register one name, the first stays.
  A class nobody registered is shown as a labelled box.
- `formats`: `{ min: 1, max: 1 }`, the formats this core draws. `contract`: `1`.
- A screen module is **UI only** and adds no client actions: every action comes from the served bindings (v0.1.288; `registerAction` was removed).
- Client actions built in: `openScreen`, `closeScreen`, `copy`, `play`, `stop`.

Widget component props: `node`, `objectName`, `props` (from the binding, already evaluated), `value`, `setValue`,
`disabled`, `send(name, args)` (a request the screen's bindings name), `emit(event, extra)` (runs the binding's steps
for that event), `image(image, options)` (address of a picture or PDF), `theme`, `session`, `screenId`.

In a binding's steps, `$item` is the chosen combo box, list or table item, and `$event` is the data a custom widget sends with `emit`; there are no per-event names such as `$click`. For an `ImageView` click: `$event.x` and `$event.y` (fractions), and `$event.width` and `$event.height` (pixels of the picture as loaded, so the scaled size when `max` is given). A read may use another read's answer. An argument that does not resolve is sent as null.

`coreApi.theme.chart(i)` gives colour `i` of the theme's ten chart colours.

### Built-in widgets

- Standard Qt widgets: buttons, check boxes and radio buttons, labels, line and text edits, spin boxes, sliders, date
  and date-time edits, progress bars, combo boxes, tables, lists and trees.
- Containers: tab widgets, stacked widgets, tool boxes, group boxes, scroll areas, splitters, plain widgets, frames
  and dialogs.
- Custom widgets core provides: `ImageView` (zoom, pan, click, numbered marks), `Plot` / `QCustomPlot`, `PieChart` /
  `PieChartWidget`, `MarkedProgressBar`, `PdfView` / `QPdfView`.

### Binding features drawn (v0.1.288 to v0.1.291)

- The binding keys `page`, `none`, `var_key` with `default_item`, `filter`, `sort_var` and `multi` (Ctrl and Shift as in Qt).
- `colour` and `colour_swatch` (`#rrggbb` or a theme role; on a list or table, `colour` names the row's field).
- `image` on a label or a button (`max` defaults to 256).
- Column editors (text, number, colour, choice, check) and `edit_var` drafts.
- `tree` (the open branches are kept per user).
- `format: html`: harmless tags only; no links, pictures, styles or scripts.
- `program.name` and `program.version` in expressions.
- The steps `toggle`, `play` and `stop`. `play` does not set its running variable itself; it ends at the last item and clears it.
- A default-ticked list ticks only enabled boxes. A "local" line edit gives its value as typed.

### Not in this release

Context menus; `task_form`; `download`; `pickServerFolder`; mode `server`; `needs_lease`; `submit` and `command` steps (the page says so and stops); video; the instrument lease strip; absolute (non-layout) positioning.

### Core's routes

All are under `/api/screens/<module>/<app>/`. The browser's `ScreenHost` uses them; a module does not need to.

| Route | Takes | Returns |
|---|---|---|
| `GET screen/<screen>` | nothing | `{ ok, description, bindings, hash, program, formats, notice }`. `notice` is set when the screen's format is one this core cannot draw. |
| `POST quick` | `{ screen, name, args, project? }` | The program's answer `{ ok, message, errors, result, events }`. An answer without a true/false `ok` is returned as a failure (`reason: bad_answer`). |
| `GET file` | `screen`, `root`, `path`, `max?` (256, 512, 1024 or 2048) | A JPEG, PNG, WebP, GIF or PDF. |
| `GET events` | `screen` | A stream of `events`, `reset` or `unavailable` messages for this user's open screen. If it is unavailable the page asks again every 15 seconds. |

**Answers.** Every screen request answers `{ ok, message, errors, result, events }`. A screen reads only inside `result`. With `ok: false` the message is shown, each entry of `errors` appears under the widget of that name, and the remaining steps stop. A read that fails shows its message.

### Access and what a screen may ask

- The user needs the module and, when the entry names one, the page. A screen that is not listed, or a module the user
  does not have, answers 404. A missing page answers 403.
- The screen's bindings are the only list of what may be asked: a request must have a name and argument names that a
  binding of that screen gives. Anything else is refused (403). Files are served only from the file roots the bindings
  name.
- A screen in a format core cannot draw is not run (409).
- Without Nucleo configured the routes answer 503.
- What a user may do inside the program is still the program's and Nucleo's decision.
