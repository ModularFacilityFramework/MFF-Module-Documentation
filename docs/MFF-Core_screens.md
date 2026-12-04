# Generated screens (programs run through Nucleo)

A program run through Nucleo that has Qt `.ui` screens can be shown in MFF without a module drawing them by hand.
Nucleo serves each screen as a **description** (the layout and widgets, from the `.ui` file) and **bindings** (what
each widget shows and which requests it may make). MFF draws them in its own theme. Core v0.1.280 or later; Nucleo
0.21.0 or later. Nucleo owns the format of descriptions and bindings, including the expression language. Core draws
format 1.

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
- A screen that is opened or included by another screen must be listed too.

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
- `registerAction(moduleId, name, fn)`: a browser-only action a binding may name. `fn(step, { session, screen })`;
  returning `false` stops the remaining steps. If two modules register one name, the first stays.
- `formats`: `{ min: 1, max: 1 }`, the formats this core draws. `contract`: `1`.
- Actions built in: `openScreen`, `closeScreen`, `copy`.

Widget component props: `node`, `objectName`, `props` (from the binding, already evaluated), `value`, `setValue`,
`disabled`, `send(name, args)` (a request the screen's bindings name), `emit(event, extra)` (runs the binding's steps
for that event), `image(image, options)` (address of a picture or PDF), `theme`, `session`, `screenId`.

In a binding's steps, `$item` is the chosen combo box, list or table item, and `$event` is the data a custom widget sends with `emit` (for `ImageView` clicks, `$event.x` and `$event.y`). A read may use another read's answer. An argument that does not resolve is sent as null.

`coreApi.theme.chart(i)` gives colour `i` of the theme's ten chart colours.

### Built-in widgets

- Standard Qt widgets: buttons, check boxes and radio buttons, labels, line and text edits, spin boxes, sliders, date
  and date-time edits, progress bars, combo boxes, tables, lists and trees.
- Containers: tab widgets, stacked widgets, tool boxes, group boxes, scroll areas, splitters, plain widgets, frames
  and dialogs.
- Custom widgets core provides: `ImageView` (zoom, pan, click, numbered marks), `Plot` / `QCustomPlot`, `PieChart` /
  `PieChartWidget`, `MarkedProgressBar`, `PdfView` / `QPdfView`.

### Not in this release

Video views; steps that submit a job, send an instrument command or toggle a value (a job or command step says so and stops); the actions `download`, `pickServerFolder`, `play` and `stop`; the instrument lease strip; absolute (non-layout) positioning; task parameter forms; editable table cells; tables sorted or paged by the program; a table's own `filter` and `sort_var`; tree tables and multiple selection; right-click menus; colours or pictures set by the program on buttons and labels; formatted (`html`) text; the `page`, `none`, `var_key` and `default_item` binding keys; and `program.` values in expressions.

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
