# User help: how to write it

Every module gets user help, written for **facility users** in plain language. It is not developer documentation.

**Status (04/12/2026):** this is the agreed format. Core has no help viewer or reader yet, so nothing shows these files inside MFF. (`coreApi.docs` lists only files directly in `docs/`, not these folders.)

**This repository is public.** "Staff only" will hide text inside MFF only, never on GitHub. Put no addresses, host names, account names, server paths, passwords or security details in help.

## Who writes what
- The help of a module belongs to the module's own session; core's help (`core/`) belongs to `mff-core`.
- Send the text to `mff-docs`, which adds, commits and pushes it. Only `mff-docs` edits files here.

## Folders and files
One folder per module: `docs/help/<module id>/`. Core's own help is in `docs/help/core/`. No deeper folders. Start from `docs/help/template.md`.

| File | Content |
|---|---|
| `overview.md` | What the module is for and how to start |
| `<tab key>.md` | One page per tab. The name is the exact key given to `registerDashboardTab` or `registerMenuPage` |
| `tips.md` | Short tips for fields and columns |
| `faq.md` | Questions and answers |
| `whats-new.md` | What changed, newest first |

File names are lower-case. A missing file means there is no such page. An unknown file is ignored. Keep a page under 100 KB.

## Front matter
Every page starts with:

```
---
title: Choosing a bait
audience: all
updated: 04/12/2026
---
```
- `title`: the text shown.
- `audience`: `all` (the default) or `staff`.
- `updated`: day month year, `dd/MM/yyyy`.

The module and the tab come from the path, so they are not repeated here.

## Anchors and links
- A section that can be linked to has an explicit, stable anchor: `## Choosing a bait {#choosing-a-bait}`. Use lower-case letters, digits and hyphens; each anchor is unique in its file.
- A heading without `{#...}` cannot be linked to.
- A "?" icon and a link name a section as `<module>/<page>#<anchor>`, where the page is the file name without `.md`.
- Do not change an anchor once it is published. An unknown anchor is ignored.

## Allowed Markdown
Headings, paragraphs, lists, bold and italic, code, tables, and links (`http`/`https`, or `<module>/<page>#<anchor>`). No raw HTML except the two staff comments below. No images in this first version. There is no language field.

## Staff only
**Staff** means the roles `developer`, `administrator`, `facility_manager`, `facility_staff` and `facility_superuser` (everyone but `facility_user`).
- A whole page: `audience: staff`.
- Part of a page: between these two comments, each on its own line. They cannot be nested.

```
<!-- staff -->
Text for staff.
<!-- /staff -->
```

## `tips.md`
One `## <tab key>` heading per tab, plus `## common`. Under it, one line per tip:

```
## common
- project: The project this work belongs to.

## target
- genome: The UniProt proteome your protein comes from.
- run_log (staff): Where staff can read what the job did.
```
- A tip is plain text, no Markdown, at most 200 characters.
- A tip key is made of letters, digits, `_`, `.` and `-`. An unknown key is ignored.
- A staff-only tip: `- <key> (staff): text`.

## `whats-new.md`
Newest first, one heading per release: `## dd/MM/yyyy (version x.y.z)`.

## Dates
Every date a user reads is day month year (`dd/MM/yyyy`, `dd/MM/yyyy HH:mm` or `dd MMM yyyy`).
