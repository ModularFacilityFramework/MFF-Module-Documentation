# AI module: skills

A skill is a short set of written instructions for one kind of task, for example how the facility wants a buffer recipe written. Skills are built like Claude Code skills.

## What a skill is
- SKILL.md: a frontmatter block, then the steps:
  ```
  ---
  name: buffer-recipe
  description: Use when someone asks how to make a buffer from stock solutions (what it does and exactly when to use it).
  ---
  1. First step ...
  ```
- name: lowercase letters, digits and hyphens; at most 64 characters; unique.
- description: required; at most 1024 characters. It is what the AI reads to decide when to use the skill.
- Steps: required. The whole SKILL.md is at most 8,000 characters.
- Reference files (optional): at most 10, plain text, at most 50,000 characters each. A skill and its files together are at most 250,000 characters. File names use letters, digits, ".", "-" and "_".
- Module tag (optional): a label such as slurm or bookings, used to filter the list.
- Level: Standard (everyone) or Advanced (administrators and developers); default Standard. See `docs/MFF-Module-AI_safety.md`, "Who is who".
- Optional frontmatter fields (module `ai` 0.1.52 and later):
  - `groups`: a comma list, for example "cryoEM, MX" (at most 5). Each group gives the chat one "Use <group> skills" button. A group marked "always on" gets no button (see "Skill groups").
  - `command`: for example "cryosparc". Typing "/cryosparc Example_ABC_010126" in the chat starts that skill. Typing "/" lists the commands.
  - `when`: in which situations to use the skill.
  - `examples`: a "- " list of example requests.
- A "## Defaults" section in the body (optional): values the AI uses for whatever the person does not say.

## How the AI uses skills
- Every answer from a model that can use tools gets, in its system prompt, the name and description of each skill that is on and meant for the asker's level (an Advanced skill is offered at the Advanced level only). At most 40 skills are listed (by name); each description is cut to 300 characters there.
- When a question matches a description, the AI calls the tool load_skill(name), gets the steps, and follows them. If the steps say so, it reads a reference file with read_skill_file(skill, file, start).
- These two tools come with skills. They need no install on the Tools tab, and they work even if no other tool is installed.
- Models that cannot use tools (Mistral, DeepSeek) never see skills and answer as before.
- The chat shows a skill load like any other tool use ("Used 2 tools: Load skill, Read skill file").
- A skill loaded in an earlier answer shows up shortened in later questions; the AI is told to load it again when it needs the steps.

## Skill groups
Module `ai` 0.1.52 and later.
- A button group (for example "Use cryoEM skills") makes that group's skill come **first**, and the backend enforces it:
  - If the backend can tell which skill fits, it loads that skill before the model starts. That is the case when the group has only one skill, or when one skill clearly matches the words of the question. cryoSPARC numbers such as P67, W3 and J12 count as words.
  - Otherwise, the model's first round offers only `load_skill`, `find_skill`, `no_skill` and `ask_user`. Any other tool is refused until a skill has been read, or `no_skill` says that none fits.
  - When two skills could fit, the AI asks with clickable choices.
- The answer shows "Skill used: <name>" (the name opens the skill, read-only). When none fits, it shows "No <group> skill matched this question."
- If the steps of a loaded skill name a tool that is switched off for the person, the AI is told so. It says so to the person instead of getting the data another way.
- **Always-on groups** are set on Setup -> Skills ("Groups always on", default "General"). Their skills are listed in every chat, by name and description, with no button. The chat shows a small "General ✓" chip.

## Ready-made skills
- The module ships these skills. An administrator adds each one with one click in the banner of Setup -> Skills:
  - `cryosparc-standard-pipeline` (group cryoEM, command /cryosparc);
  - `pdb-structure-gif` (groups MX and cryoEM, command /pdbgif);
  - `mff-database` (group General, Advanced only);
  - `structural-biology-writing` (group General);
  - `cryosparc-picking-2d` (command /pick), `cryosparc-ab-initio-refine` (command /refine) and `cryosparc-validation` (command /validate), with the apoferritin training project's reference numbers as reference files;
  - `structure-literature-check` (command /literature).
- When the stored text differs from the module's version, the banner shows "Update". Update saves the module's text and files as a **new version**; History keeps the old one.
- `mff-database` is about MFF's MariaDB:
  - production databases are `MFF_core` and `mff_module_<id>`; development databases are `*_dev` and `nucleodev_*`; the old app's databases are named separately;
  - `SHOW TABLES` and `DESCRIBE` before any `SELECT`; `information_schema.TABLES WHERE TABLE_SCHEMA='<db>'`;
  - `LIMIT` on every query; stop after two errors; never select secret columns;
  - its reference file `table-map.md` maps the core and AI tables.
- `structural-biology-writing` covers materials and methods, papers and grants. It works from the facility's records, marks gaps "[to check]", writes the full draft at once, and takes citations only from tool results.

## Database tool safeguards
The tool `db_query_mariadb` (Advanced only):
- It is refused until `mff-database` has been read in that answer.
- After two failed queries in one answer, further queries are refused.
- Errors come with a hint: for `<db>.INFORMATION_SCHEMA`, an unknown column (run `DESCRIBE` first) or an unknown table (run `SHOW TABLES`).
- Columns named like password, hash, token, secret, API key or MFA are shown as "(hidden)".

## Setup -> Skills (core page setup)
- Who can see it: anyone with access to the Setup page. Only administrators and developers can create, edit, switch on or off, or delete; everyone else gets a read-only view.
- What it shows:
  - the list, with search, a module tag filter and On/Off;
  - "New skill", which opens an editor with a template; tabs for SKILL.md and each reference file, "+ Reference file", and a For choice;
  - "Skills loaded in answers": the last 50 loads, with when, person ("First Last (username)"), skill, file (SKILL.md or the reference file), model, and the first 8 characters of the answer id;
  - "History of changes": create, edit, rename, enable, disable, delete; who did it and when.
  - "History of saved versions" (module 0.1.52 and later): show a version, or restore one as a **new** version (table `ai_skill_versions`).
  - in the editor, the fields Groups, Command, When to use and Example requests.
- Page state kept per user: the sub-tab, the filter, the open sections, the file open in the editor, and the unsaved draft. Unchanged reference files are not copied into the draft. A draft larger than about 60 KB is kept only while the page is open, and the page says so.
- If the skill being edited is deleted meanwhile, the draft is kept as a new skill, with a notice.

## Storage
Skills live in the module's own database:
- `ai_skills`: the whole SKILL.md, with name and description copied from its frontmatter, plus the tag and on/off.
- `ai_skill_files`: the reference files.
- `ai_skill_log`: one row per load. It holds the answer id, user_id, skill, file_name (NULL for SKILL.md) and model keyword, but never any question or answer text.
- `ai_skill_audit`: the changes.
- `ai_skill_versions`: every saved version (see "History of saved versions").

## API (all under `<api>/ai`, page setup; writes need administrator or developer)
- `GET /setup/skills`: the list, limits, template, recent loads and recent changes.
- `GET /setup/skills/:id`
- `POST /setup/skills` `{content, tag, audience: 'standard'|'advanced', enabled, files:[{name, content}]}`. The older values `'user'`, `'staff'` and `'developer'` are still accepted and read as standard, advanced and advanced.
- `PUT /setup/skills/:id` with the same body. It replaces all files of the skill.
- `POST /setup/skills/:id/enabled` `{enabled}`
- `DELETE /setup/skills/:id`
