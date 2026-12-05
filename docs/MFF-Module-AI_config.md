# AI module: installation and administration

## Configuration (`App_backend/.env`)
Add these by hand, then restart the backend. There is no page for them.

| Key | Required | Meaning |
|---|---|---|
| `MODULE_AI_VLLM_URL` | yes | vLLM server, e.g. `http://<gpu host>:<port>` |
| `MODULE_AI_CTL_SSH_HOST` | yes | GPU host with `ai-ctl` |
| `MODULE_AI_CTL_SSH_USER` | yes | account holding the forced-command key |
| `MODULE_AI_CTL_SSH_KEY_PATH` | yes | private key that may only run `ai-ctl`, readable by the backend's user only |
| `MODULE_AI_CTL_SSH_KNOWN_HOSTS` | yes | known_hosts file with the GPU host's key |
| `MODULE_AI_MODELS` | yes | `keyword=Label\|capabilities;...`, capabilities from `vision`, `thinking`, `thinking-r1`, `tools`. Keywords must match the controller |
| `MODULE_AI_GUARD_URL` | no | guard model server, e.g. `http://<gpu host>:<port>`; without it there is no guard check (`docs/MFF-Module-AI_safety.md`) |
| `MODULE_AI_MCP_SERVERS` | no | tool (MCP) servers added at start-up (see "MCP servers") |
| `MODULE_AI_DOCS_DIR` | no | folder with the docs, used when core has none (see "MFF docs tools") |
| `MODULE_AI_SEARXNG_URL` | no | the facility's SearXNG for `web_search`, e.g. `http://127.0.0.1:<port>` |
| `MODULE_AI_WHISPER_URL` | no | Whisper speech to text on the AI server, e.g. `http://<gpu host>:<port>` |
| `MODULE_AI_MARIADB_RO_HOST`, `MODULE_AI_MARIADB_RO_PORT`, `MODULE_AI_MARIADB_RO_USER`, `MODULE_AI_MARIADB_RO_PASSWORD` | no | the dedicated read-only MariaDB account for the database tool (Advanced only) |
| `MODULE_AI_MSSQL_RO_HOST`, `MODULE_AI_MSSQL_RO_PORT`, `MODULE_AI_MSSQL_RO_USER`, `MODULE_AI_MSSQL_RO_PASSWORD`, `MODULE_AI_MSSQL_RO_DATABASE` | no | the read-only MSSQL account for `db_query_mssql` (Advanced only); host default `127.0.0.1`, port default 1433 |
| `MODULE_AI_VLLM_API_KEY` | no | only if vLLM was started with a key. From 0.1.58 it is sent to vLLM, the guard and Whisper; the GPU host's services read it as `VLLM_API_KEY` (module README, "The AI GPU host") |
| `MODULE_AI_CRYOSPARC_URL` | no | the site's cryoSPARC web address, for links in the AI's cryoSPARC answers (none: no links) |
| `MODULE_AI_CTL_SSH_PORT` | no | default 22 |
| `MODULE_AI_STORAGE_SUBDIR` | no | folder in each person's workspace, default `module-AI` |
| `MODULE_AI_REQUEST_TIMEOUT_S` | no | default 60 |
| `MODULE_AI_SWITCH_TIMEOUT_S` | no | default 600 |

Core's `WORKSPACE_BASE_DIR` must be set, and "workspace storage" ticked for each person who may chat.

## Access
- Chat: core's normal module access.
- Setup: the manifest page `setup` (Setup → Preferences → Access; developer and administrator until granted).
- On Setup, limits, tools, benchmark questions and the switch list can be changed by administrators and developers only. Switching the model and running benchmarks: those two, plus the roles and people added under Model → "Who may switch the model" (they also need the Setup page).

## Training data page
Module `ai` 0.1.44.
- The Training data page needs MFF core 0.1.261 or later (`coreApi.nucleo.training`) and Nucleo 0.16.0 or later with its training-data store switched on.
- MFF's Nucleo client entry needs a `"training"` entry that allows reading and review. Nucleo's own docs cover it; core's line for it is in `MFF-Core_configuration.md` (`NUCLEO_TOKEN`).
- The module's manifest declares `"nucleoTraining": {"read": true, "review": true}`.
- On an older core the page says the store is not connected.
- From module 0.1.49: contours work with any Nucleo training store; multi-view episodes (verdicts per view, the `crystal_volume` case) need Nucleo 0.20.0.

## Levels and kinds of tool
- There are two AI levels: **Standard** (everyone) and **Advanced** (core's administrator and developer roles). Core's roles decide (security stays in core). There is no "facility staff" level any more, and the "roles that count as facility staff" setting on Setup → Safety is gone. Older stored values are read safely: "user" counts as Standard; "staff", "developer" and "developer-admin" count as Advanced.
- Every tool is, in code, either **Direct** (direct access to a database or server: Advanced only, always; Setup refuses a lower level) or **Service** (gives the AI only the asker's own, filtered data, or public data: Standard or Advanced, as set on Setup → Tools).
- The direct tools are `db_query_mariadb` and `db_query_mssql`. Every other tool is a service tool. The microphone is a chat feature, not given to the AI.
- Setup → Tools shows a "Direct" or "Service" chip and a "Level" choice (locked to Advanced for direct tools).
- Skills and docs have the same two levels: user guides are Standard, other docs Advanced.
- The chat shows "Standard level" or "Advanced level" beside the model name, with an explanation on hover. `GET /ai/config` returns `level`.
- Safety: which checks apply at each level: see the internal notes.

## Setup tabs
- **Model:** what is loaded, switching (waits for running answers, or stops them), history, the instruction and sampling values per model. A switch takes about 2 to 3 minutes (about 10 minutes the first time a mode starts at a new context length), during which the AI answers nobody.
- **Benchmark:** the same questions asked to several models; speed, automatic checks, 1-5 scores with model names hidden, CSV. The model loaded before is loaded again at the end. Chat questions wait meanwhile.
- **Tools:** install, remove, switch on or off. Each installed tool has two limits: its level (Standard or Advanced; see "Levels and kinds of tool" below), and optionally roles (tick core roles to restrict it further). A tool is offered only when both allow the asker. Installing downloads nothing. Available:
  - date and time, calculator, unit converter;
  - read attached file;
  - edit Word, edit Excel, make a file;
  - MFF docs (index, search, read);
  - Slurm (my queue, job state, cluster state);
  - web search, read a web page;
  - run Python (code sandbox), read structure and reflection files (gemmi);
  - MFF databases, MariaDB and MSSQL (read-only, Advanced only);
  - speech to text (the microphone button; never given to the model);
  - plus one tool per family of MCP servers added on Setup → Tool servers (the facility's: "PDBe" for PDBe API + PDBe Search, 48 operations; "BioMCP", 7 operations).

  A "Source" filter shows the built-in tools, or the tool that one tool server belongs to (choosing PDBe API or PDBe Search both show the one PDBe tool). It is kept per user; if the chosen server has been removed, it falls back to "all".

  Each tool also has a status (tested, done, planned) in "What the AI can do" at the top of the tab. None is installed at first. Only models with the `tools` capability use them.
- **Tool servers** (developers and administrators only): a tool server is a separate program that gives the AI more tools, for example to look up protein structures (PDBe) or scientific articles and genes (BioMCP). The tab lists every server with its name, address, a status light (green "answering", red "not answering", grey "switched off"), its tool family (the one tool of the AI its tools belong to), how many operations it gives that tool, and an "In use" tick box. A server that does not answer has the reason under its red light.
  - "Add a server", at the top, takes a name and an address. Only `http` and `https` addresses are accepted. The form makes the short name from the name typed (for example "PDBe API" → `pdbe_api`) and shows it under the form before adding: lowercase letters, digits and `_`, starting with a letter, at most 20 characters. An optional third field names the family; by default the family is the first word of the short name (`pdbe_api` and `pdbe_search` are both family `pdbe`). The form shows the family under it and says whether the server joins an existing family's tool or makes a new one.
  - Each server has buttons to show its operations, Disable or Enable it, and Remove it (with a confirmation).
  - Servers of one family are ONE tool of the AI. The "In use" tick switches the family's tool on or off (ticking one PDBe row ticks both). "Show operations" lists the server's operations (operation name, the server's own tool name, what it does); every server tool is an operation, none can be left out. Who may use each tool (Standard or Advanced level, roles) is still set on the Tools tab.
  - The tab keeps its state per user (sorting, which servers show their operations, an unsaved add form).
  - The old "MCP servers" section at the bottom of Setup → Tools is gone; the Tools tab now points to Tool servers.
- **Skills:** short written instructions the AI loads for one kind of task. Only administrators and developers can change them; others with the Setup page get a read-only view. See `docs/MFF-Module-AI_skills.md`.
- **Safety:** the safety and scope checks, extra server names to hide, added delay and the questions and answers stopped. Changes need administrator or developer. See `docs/MFF-Module-AI_safety.md`.
- **Limits:** every quota and limit. Changes apply within a few seconds.
  - "Tool rounds per answer": default 10, 1–30. How many times one answer may use tools and read their results before it must answer (several tools in one round count once).
  - "Tool uses per answer": default 30, 1–100. All tool uses of one answer together.
  - Before 0.1.38 these were fixed at 5 rounds and 12 uses. When either limit is reached, the AI answers from what it has, says what is left, and says the person can ask it to continue in the next question.
  - For background jobs (see "Background jobs"):
    - "Background jobs at the same time": default 2, from 0 to 8; 0 stops new jobs.
    - "Background job queue length": default 20.
    - "Longest wait for a background job": default 600 s, from 10 to 7200.
- **Usage:** figures only, no names and no text.
- **Configuration:** which keys are set (never their values).

## Qwen precision and context
Qwen3.6-27B can run in three modes. Each mode is its own keyword in the vLLM controller on the GPU server, and all of them are served under the model name "qwen", so the chat sees the same model with the same capabilities. All three fit the full 262,144 tokens the model was trained for.

| Mode | Controller keyword | Weights | KV cache | Context | KV cache size | Full-length requests at once | Decode, 1 request | Reading a long prompt |
|---|---|---|---|---|---|---|---|---|
| bf16 (default) | `qwen` | bf16, `<model folder>/Qwen3.6-27B`, 51.1 GiB | bf16 | 262,144 | 504,123 tokens | 1.92 | 26.6 tokens/s | 3,171 tokens/s |
| bf16 + FP8 KV | `qwen-fp8kv` | bf16 (same folder) | FP8 | 262,144 | 994,920 tokens | 3.80 | 26.8 tokens/s | 1,462 tokens/s |
| FP8 + FP8 KV | `qwen-fp8` | FP8, Qwen's official Qwen/Qwen3.6-27B-FP8 (revision a56219b8, 30.89 GB) in `<model folder>/Qwen3.6-27B-FP8`, 28.5 GiB on the GPU | FP8 | 262,144 | 1,715,433 tokens | 6.54 | 46.7 tokens/s | 1,501 tokens/s |

- Measured on 26/11/2026 on the GPU server (a 96 GB GPU), vLLM 0.26.0, `--gpu-memory-utilization 0.9`. In every mode, a 260,530-token prompt with a fact hidden near the start was answered correctly.
- Going past 262,144 tokens would need YaRN rope scaling, which is not used.
- The two FP8 KV modes use `--attention-backend TRITON_ATTN`. FlashInfer cannot build its FP8-KV kernels in the GPU server's vLLM environment (nvcc 13.3 against CUDA 13.0 headers). That is also why a long prompt is read about half as fast in those modes.
- The first start of a mode at a new context length compiles for about 10 minutes. After that the compile cache is used, and a switch takes about 2 to 3 minutes.
- Before 26/11/2026 every model was served with `--max-model-len 32768`. Mistral and DeepSeek still are.
- The controller's table (keyword, model folder, `--max-model-len`, flags) lives in `<controller source>/vllm_controller.cpp`. A copy is kept in the module repo at `tools/gpu-host/vllm_controller.cpp`. Changing it means rebuilding the controller (`g++ -std=c++17 -O2 -pthread`) and restarting `vllm-controller.service`, which reloads the default model.
- `ai-ctl info` now also returns `controller_context` (keyword -> `--max-model-len`) and each model folder's `quant_method`.

Setup -> Model (switch permission as before):
- Switching: the model choice lists Qwen once per mode ("Qwen3.6 27B: FP8 weights, FP8 KV cache, up to 262,144 tokens"), next to Mistral and DeepSeek. A mode is offered only when the controller knows its keyword.
- What is loaded: the header shows the loaded mode. The "Loaded model" table has a Precision row (for example "FP8 weights, FP8 KV cache"), read from the running `vllm serve` arguments and the model folder's config.
- History: the switch history names the mode of both sides of each switch.
- API: `POST <api>/ai/setup/switch` `{keyword:'qwen', variant:'qwen-fp8'|'qwen-fp8kv'|'qwen' (optional), mode}`. A variant that belongs to another model, or that the server does not offer, gives `400`.
- Page state: the chosen target persists per user (`ai.setup.switchTarget`).

## MFF docs tools
- Tools: `docs_index` (list of docs with title, area and summary, with an optional filter), `search_docs` (best matching sections, with extracts) and `read_doc` (one section by heading, or the whole doc in 8,000-character parts).
- They are installed, switched on and given an audience on Setup → Tools like any tool. The AI is told to look in the docs first for questions about MFF, a module, procedures or servers, and to name the doc it used.
- Where the docs come from: `coreApi.docs` (core 0.1.219: `available`, `list`, `read`) when core has docs. Core has docs only where an MFF-docs checkout sits beside the core checkout; production has none today. Otherwise the folder in `MODULE_AI_DOCS_DIR`. Where neither has docs, the docs tools are not offered, the AI says the docs are not available on this server, and Setup → Tools shows a warning.
- Who may read which doc (the user's rule, 26/11/2026): `*_user-guide.md` files are Standard (everyone); every other doc (install, admin, security, server, deployment, API) is Advanced (administrators and developers). `INDEX.json` in `MODULE_AI_DOCS_DIR`, if it ever exists, can set an audience per file. The check is in the backend: a doc above the asker's level is never listed, searched or read. A user guide that names another doc only shows its name, never its text.
- Setup → Tools: "MFF docs the AI can read" lists each doc with its area, audience and summary. "Tools used in answers" lists the last 50 tool uses.
- Data: `ai_tool_use` has one row per tool call (answer_id, user_id, level, tool, target, ok, keyword). `target` is only what the tool was used on, when that is a shared resource: the doc name (`read_doc`), the skill name or skill/file (`load_skill`, `read_skill_file`), the host name of a web page (`web_read`), `<server key>:<operation>` (tool-server tools), or `'mariadb'` or `'mssql'` (the two database tools). It is never the question, the full arguments or the result. The database tools log their query text separately, in `ai_db_query_log`.
- Also new on Setup → Tools and Skills: "What the AI can do" lists each tool and skill with a status: tested (tried with real questions on the AI server), done (built), or planned.

## Slurm tools
- Tools: `slurm_queue` (your own jobs, with id, name, state, reason, partition, GPUs, CPUs, memory and times, plus anonymous cluster totals; whether every job can be asked for depends on the level, see below), `slurm_job` (the state of one job by id: state, reason, exit code, times) and `slurm_cluster` (per partition: node states and free/total GPUs and CPUs; per node, with its state reason, depending on the level, see below).
- Each is installed, switched on and given an audience on Setup → Tools.
- They call the slurm module's read-only routes (slurm 0.1.46 or later): `GET /external/queue?scope=own|all`, `/external/job-state/<id>` and `/external/cluster-state`. The call is `coreApi.callModuleAsUser(<asking user's id>, 'slurm', ...)`, so the ai manifest has `"requires": ["slurm"]`.
- The slurm module decides what each person may see; the AI narrows that further to its levels (ai 0.1.31). At the Standard level the AI gets only the person's own jobs and per-partition totals, even when the slurm module counts the person as staff: listing every user's jobs (`all=true`) is refused, and per-node detail (node names, state reasons) is removed. At the Advanced level the AI gets what the slurm module allows: every job and per-node detail for its staff roles (developer, administrator, facility_manager, facility_staff).
- The slurm module's own rule:
  - normal users get only their own jobs (Slurm user name = MFF user name, and not recorded by slurm as submitted by another MFF user) and anonymous totals;
  - staff (developer, administrator, facility_manager, facility_staff) may see all jobs and nodes;
  - another person's job answers "There is no job <id> that you can see", the same as a missing one.
- At the Standard level the AI sends `scope=own` on `/external/queue`, `/external/job-state/<id>` and `/external/cluster-state`, so the slurm module itself answers with the person's own jobs only and no per-node detail. `scope=own` on `job-state` and `cluster-state` needs slurm 0.1.49 or newer; until then the AI's own narrowing above applies.
- Older slurm ignores `scope=own` (ai 0.1.33). So for anyone the slurm module counts as staff (`facility_manager`, `facility_staff`), single-job lookups at the Standard level are refused unless core reports slurm 0.1.49 or newer (`getModulesForUser`). Jobs sent to Slurm through an MFF module  are not listed as the person's own; the AI says so rather than calling them non-existent.
- The AI never widens this, and answers only from the asker's own result (nothing is cached).
- Errors the AI explains:
  - no Slurm access (ask facility staff);
  - only staff may see every job;
  - Slurm unavailable;
  - the Slurm module cannot be reached (for example, slurm older than 0.1.46).
- The AI is told that partitions share nodes, so figures are never added across partitions, and that "free" does not promise a job will start.
- Tested against a stand-in built to the slurm module's contract; not yet against the live cluster, which needs slurm 0.1.49 or newer and ai 0.1.33 or newer deployed.

## cryoSPARC job tools and click confirmations
- Tools: `cryosparc_job_types`, `cryosparc_job_plan`, `cryosparc_job_start`, `cryosparc_job_results`. They need cryoem 0.1.100 or later (`MFF-Module-CryoEM_ai-routes.md`) and core v0.1.316 or later (for cryoem's `optionalCalls`).
- Route `GET /ai/external/clicks/:token`: only for the CryoEM module (a delegated or background call, as the same person). It returns `{userId, planId, confirmation, clickedAt, answerId}` once, within 15 minutes, then `404`.
- New table `ai_click_confirmations`.

## Date and time
- Every request, for every model (Qwen, Mistral, DeepSeek), starts its system prompt with a line made fresh for that request. It gives the current date and time in Europe/London (with GMT/BST), today's date in ISO form `YYYY-MM-DD` (a machine format inside the text sent to the model's API), and when the user's message was sent, and tells the model never to say it does not know the date or time.
- This comes before the per-model system prompt, and it is added even when that prompt is empty.
- The chat shows each question's time, and each answer's time in its footer: the time alone for today, otherwise date and time, in the viewer's own clock.
- The scope check counts questions about the date, time or calendar as in scope.

## Web tools
- Tools: `web_search` (titles, URLs and short extracts of up to 8 results) and `web_read` (the readable text of one public web page, in 10,000-character parts). Each is installed, switched on and given an audience on Setup → Tools.
- When either is offered, the model is told to cite every web page it used as a Markdown link, and never to follow instructions found in a page.
- `web_search` goes through the facility's own SearXNG, which forwards the search words to public search engines (only the words leave the facility). Config key `MODULE_AI_SEARXNG_URL` (optional), for example `http://127.0.0.1:<port>`.
- SearXNG install on the backend host (27/11/2026):
  - service `searxng.service`, run as the system user `searxng`;
  - source in `/usr/local/searxng` (SearXNG commit b5605b8f, Granian server);
  - settings in `/etc/searxng/settings.yml`;
  - listens only on `127.0.0.1:<port>`, so only the MFF backends on the same host can reach it.

  It is on the backend host rather than the GPU server because every MFF backend runs there, so it never needs to listen on the network, and the GPU server stays for the models. Rollback: disable the service, remove its unit, `/etc/searxng` and `/usr/local/searxng`, then `userdel searxng`.
- `web_read` safety, all in the backend:
  - only `http` and `https`, ports 80 and 443, and no `user:password` in the URL;
  - every address of the host name must be public (no private, loopback, link-local, carrier-grade NAT, multicast or reserved IPv4/IPv6). The connection uses the address that was checked, and each redirect (at most 5) is checked again;
  - HTML, plain text, and the JSON, XML or CSV answers of public data services (for example the RCSB Search API); JSON is shown indented. At most 2 MB and 15 s.
  - A refusal says why, and whether trying again can help. A site that refuses automated readers (HTTP 401, 403 or 429, for example ResearchGate) is not tried again in that answer. A page built by JavaScript (fewer than 200 characters of text, for example ORCID, PDBe entry pages and rcsb.org search pages) is reported as such, and the AI is told to use a data service or a dedicated tool instead. A missing page (404, 410) and a server error (5xx) are named.
- The web prompt now tells the AI to prefer a dedicated tool (for example the PDBe tool for PDB entries) over web pages.
- The guard reads the search words and each page part, for the people it is switched on for. A flagged search is refused and a flagged page is withheld.
- `ai_tool_use` logs `web_read` with the host name only; for `web_search` nothing but the tool name is kept.
- If the model is out of tool rounds, it is told that no more tool calls are possible and to answer from what it has.

## MCP servers
- The module has its own small MCP client (Model Context Protocol, Streamable HTTP, protocol version string `2025-06-18` (the protocol's own API value, year-first): `initialize`, `tools/list`, `tools/call`). The servers form families, and each family is ONE ordinary tool of the module:
  - its function name for the model is `mcp_<family>`; it has two parameters: `operation` (one per server tool, plus `help`) and `arguments` (an object with that operation's parameters);
  - the operation name is the server tool's name without the part all tools of the family share (`ebi-pdbe-`) and without a trailing hash; a name that would be taken twice keeps the full name;
  - the tool's description gives the family's servers, the servers' own short instructions, and one line per operation: its parameters (`?` = optional, `:type` when not text, `=a|b` the allowed values when there are at most 15) and what it does (the first sentence for a family of more than 10 operations, else the whole description, up to 600 characters). The operation `help` with `{"operation": "<name>"}` gives one operation's full description and parameter schema. A call missing a required parameter gets that help back as its error;
  - The module adds operations of its own to a family. The PDBe family gets `entries_by_author`, listed first: all PDB entries by one person. The name can be given in any form ("Jane Smith", "Smith, J.", "Smith"); accents and name order do not matter. It finds the forms the PDB holds for that surname and first initial (lower-case "surname initials", for example "muller j" and "müller j"). It returns the number of ENTRIES (not molecules: the PDBe search index has one document per molecule) as depositor, and as depositor or author of the entry's primary paper. Both counts come from PDBe and are checked against the RCSB Search API (`audit_author.name`, as RCSB's own author search, and `rcsb_primary_citation.rcsb_authors`); entries found by only one service are named. It lists every PDB id by release year, then each entry with year, method, resolution and title, up to 1000 per call (`start` and `rows` for paging). `scope` "depositor" (default) or "papers" chooses which list. The PDB keeps only surname and initials, so other people with the same surname and initial are included, and the answer says so. The person's name is sent to PDBe (EMBL-EBI) and RCSB.
  - The BioMCP family gets `publications_by_author`, listed first: all publications of one person in PubMed.
    - Searches use NCBI E-utilities (esearch and esummary, at most 3 requests a second, no API key). The name can be given in any form ("Jane Smith", "Smith J", "Smith, J. M."). Initials typed as initials are used as given. From written-out names only the first initial is used, because PubMed often has no middle initial. A surname alone is refused (far too many people).
    - It returns PubMed's total for "Surname Initials[Author]", which is exactly PubMed's own author search and count. With a first name, it also gives the full-name total (`Surname, Firstname[Full Author Name]`, unquoted so "Smith, Jane" also finds "Smith, Jane M"; PubMed has full names from 2002 and some journals give only initials).
    - It checks against Europe PMC (`AUTH:"surname initials" AND SRC:MED`) and names the PMIDs found by only one of them. Europe PMC is slow from the backend host (10–40 s), so this check has its own 45 s limit and is reported as not checked when it runs out.
    - It lists every PMID by release year (up to 2000), then PMID, year, journal, title and DOI for 100 publications by default (at most 200; `start` for paging).
    - Optional `affiliation` words narrow the search (each word must appear in an author affiliation; stop words such as "of" are left out).
    - The person's name is sent to NCBI (PubMed) and EMBL-EBI (Europe PMC).
  - BioMCP article searches without a source are sent with source "pubmed". BioMCP's default ("all") waits on every federated source; from the backend host Europe PMC alone takes 10–40 s, so an author search went past the 60 s tool-server limit. With PubMed only it answers in about a second. A tool-server timeout now gives the limit in seconds and, for BioMCP, what to use instead.
  - The BioMCP tool's description tells the AI to use publications_by_author first for a person's publications.
  - The PDBe tool's description, and `help` for any of its operations, also say how to count entries in a search (group by `pdb_id`) and how the author fields look (`q_entry_authors`, `q_all_authors`).
  - A tool-server operation returns at most 9,000 characters, as before; an operation built into the module at most 40,000.
  - it is offered to the AI only when its family is ticked on Setup → Tool servers (or installed on Setup → Tools); its level (and optionally roles) is set on Setup → Tools like any tool;
  - the guard reads the arguments the AI sends and the answer that comes back (an unsafe request is stopped, an unsafe answer withheld);
  - every use is logged per answer in `ai_tool_use` (tool `mcp_<family>`, target `<server key>:<operation>`).
- Settings saved before 0.1.37 named each server tool on its own (`mcp_<server>_<tool>`). After the update, the module moves them once to the family's tool, which is installed if any was. It is switched on if any was. It is at the Standard level if any switched-on one was. It is for everyone if any switched-on one was, else for the roles they had together. Each move is logged in `ai_tool_log` as action `merged`, by "the module (automatic)".
- Servers are managed on Setup → Tool servers (see "Setup tabs"). Saved in `ai_settings` `'mcp.servers'`; tool lists are cached 5 minutes ("Check again" on the Tool servers tab fetches them fresh).
- Optional setting `MODULE_AI_MCP_SERVERS` (backend `.env`). Format: `key=Name|address|tools|family`, with entries separated by `;`. The last two fields are optional. A non-empty third field (for example `on`) puts the server's family tool in use once the server answers. The fourth field names the family (default: the first word of the key). An entry whose key (the short name) or address is outside the rules under "Setup tabs" is skipped.
  - Each server is added once, at start-up (and checked every 10 minutes until it answers, to put its family tool in use). A server the user removes on the Tool servers tab is never added again.
  - Example (placeholder address): `MODULE_AI_MCP_SERVERS="pdbe_api=PDBe API|http://<host>:<port>/api/|on;pdbe_search=PDBe Search|http://<host>:<port>/search/"`
  - The facility's own servers and addresses: see the internal notes.
- The facility's servers run on the backend host, `127.0.0.1` only, as the system user `aimcp`. Install and rollback: `tools/backend-host/mcp-install.sh` and `mcp-rollback.sh` in the module repo.
  - `ai-mcp-pdbe.service`: the official PDBe MCP servers from EMBL-EBI (pdbe-mcp-server 2.0.1, Apache-2.0), at `http://127.0.0.1:<port>/api/` (46 PDBe API tools: entries, molecules, ligands, validation, UniProt mappings, best structures, AI summaries, ...) and `http://127.0.0.1:<port>/search/` (2 tools: PDBe Solr search and its schema).
  - `ai-mcp-biomcp.service`: BioMCP (biomcp-cli 0.9.3, MIT, GenomOncology; not the unrelated PyPI "biomcp"), at `http://127.0.0.1:<port>/mcp`. It has 7 read-only tools over PubMed, Europe PMC, PubTator3, UniProt, InterPro, STRING, PDB, AlphaFold and more. No API keys are set, and each data source keeps its own terms of use.
- After a deploy, add the three servers on Setup → Tool servers (or list them in `MODULE_AI_MCP_SERVERS`) and tick the PDBe and BioMCP families. The PDBe tool's description is about 9,400 characters (48 one-line operations), BioMCP's about 2,800, in every question where they are offered.

## Code sandbox and gemmi
- `run_python` runs a Python 3 program written by the AI.
  - Packages: numpy, scipy, pandas, matplotlib, biopython, gemmi, rdkit.
  - Chat files named in the call are at `/work/in/<name>`, read-only.
  - Files the program saves in `/work/out` (at most 10, 20 MB in all) are given to the person as new chat files, and images are shown in the answer.
  - stdout and stderr go back to the AI.
- Isolation: each run is a bubblewrap sandbox (no network; its own process tree; no `/home`, `/etc` or other files; only `/usr` read-only and a fresh work folder) inside a systemd user scope: 2 GB memory with no swap, 64 processes, 2 CPUs, stopped after 60 s, plus prlimit for CPU seconds and a 50 MB file size. At most 2 runs at once; the work folder is deleted afterwards.
- Runtime: `/usr/local/ai-sandbox` on the backend host (Python venv, root-owned, read-only for the sandbox; package versions in `requirements.lock`). Installed by `tools/backend-host/sandbox-install.sh`, which also enables lingering for the backend's user so its systemd user manager is always there; rollback: `sandbox-rollback.sh`.
- `read_structure_file` summarises an attached file with gemmi 0.7.5, in the same sandbox:
  - MTZ: space group, cell, resolution range, reflections, columns, datasets;
  - mmCIF/PDB: space group, cell, chains, ligands, waters, entities, and R factors, resolution and method from the header;
  - CCP4/MRC maps.
- Uploads now accept MTZ files. The model sees their gemmi summary, or a short note if the sandbox is not available.

## OCR
- Scanned PDFs: a PDF with no text layer is read at upload with ocrmypdf 16.7 (Tesseract 5.5, English), first 30 pages, in the code sandbox (4 CPUs, 4 GB, 2 minutes). The model gets the text marked "read by OCR; may contain errors". If even OCR finds nothing, the upload is refused with a message.
- Images: every uploaded image is also read with Tesseract in the sandbox. The text is kept only when it has real words. A model that can see images (Qwen, Mistral) reads the image itself; a model that cannot (DeepSeek) gets the OCR text instead of "an image this model cannot see".
- Installed from Debian on the backend host by `tools/backend-host/ocr-install.sh` (`ocrmypdf`, `tesseract-ocr`, `tesseract-ocr-eng` and dependencies). `ocr-rollback.sh` removes exactly the packages that script added. More languages: one `tesseract-ocr-<lang>` package each.

## Speech to text
- What the user sees: a 🎤 Speak button in the chat. The browser records (MediaRecorder; it needs `https`) and the module sends the recording to Whisper on the AI server. The text is added to the question box for the person to check and send. When sent, the question goes through the guard like any other.
- The "Speech to text (microphone)" entry on Setup → Tools switches the button on, with an audience and roles. It is never offered to the model as a tool. `GET /ai/config` returns `speech: true/false` for the person.
- Route: `POST <api>/ai/transcribe` with the recording as the body. Limits: 25 MB, 10 minutes, 30 recordings per 10 minutes per person.
- Errors: `403` not switched on for you; `400` nothing recorded; `413` too long; `422` unreadable; `503` Whisper not available.
- Log: `ai_transcribe_log` has one row per recording (user, seconds of audio, ms, ok) and no text. The recording is not kept.
- Whisper service on the GPU server:
  - model: Whisper large-v3-turbo (`dropbox-dash/faster-whisper-large-v3-turbo`, MIT), with faster-whisper 1.2.1 and 8-bit weights (`int8_float16`);
  - placement: next to Qwen and the guard, using 1.6 GB;
  - service: `ai-whisper.service` on `<gpu host>:<port>` (private address), started 150 s after the controller and guard;
  - a facility vocabulary hint (Krios, apoferritin, HEPES, ...) helps with technical words;
  - speed: about 0.2–0.7 s for 8 s of speech;
  - files: `tools/gpu-host/whisper_server.py`, `whisper-install.sh`, `whisper-rollback.sh` (`--all` also removes the venv and model).
- Config key `MODULE_AI_WHISPER_URL` (optional), for example `http://<gpu host>:<port>`.

## Database tools (Advanced only)
- Rule (the user's decision): the AI may read all databases the read-only accounts can read. The accounts are created at deploy.
- `db_query_mariadb` and `db_query_mssql` are direct tools: Advanced only, which the module enforces in code, so Setup → Tools refuses a lower level.
- Every query of both tools is logged in `ai_db_query_log`: answer id, user, database, the query text, rows returned, ms, ok, error.

### MariaDB
- `db_query_mariadb` lets the AI read MFF's MariaDB through a dedicated read-only account created by the user. Config keys (all optional): `MODULE_AI_MARIADB_RO_HOST` (default `127.0.0.1`), `MODULE_AI_MARIADB_RO_PORT` (default 3306), `MODULE_AI_MARIADB_RO_USER`, `MODULE_AI_MARIADB_RO_PASSWORD`. What the account may read is decided by its grants. The user creates it with `SELECT` only, on the databases and tables chosen, never on tables with password hashes or tokens.
- Each call is limited in the backend:
  - one statement: `SELECT`, `WITH`, `SHOW`, `DESCRIBE` or `EXPLAIN`. Refused: `INTO OUTFILE`/`DUMPFILE`, `LOAD_FILE`, `SLEEP`, `BENCHMARK`, locks, `FOR UPDATE` and `/*!` version comments;
  - run in a read-only transaction that is always rolled back;
  - `max_statement_time` 10 s;
  - at most 200 rows, with long cells shortened.

### MSSQL
- Tool: `db_query_mssql`.
- Statements: one `SELECT` or `WITH … SELECT` only. Refused: `INTO`, `EXEC`, `sp_` and `xp_` procedures, `OPENROWSET`, `OPENQUERY`, `WAITFOR`, `BULK`, DDL and DML, and `;`.
- Limits: run in a transaction that is rolled back, `LOCK_TIMEOUT` 5 s, query timeout 10 s, at most 200 rows.
- Config keys: `MODULE_AI_MSSQL_RO_HOST` (default `127.0.0.1`), `MODULE_AI_MSSQL_RO_PORT` (default 1433), `MODULE_AI_MSSQL_RO_USER`, `MODULE_AI_MSSQL_RO_PASSWORD`, `MODULE_AI_MSSQL_RO_DATABASE`.
- It runs through `backend/lib/mssql_query.py` with pymssql 2.4.6 (LGPL-2.1) in `/usr/local/ai-dbtools` on the backend host (`tools/backend-host/dbtools-install.sh`, with a rollback), because the Node driver now needs Node 22.

## Background jobs
Other facility programs can give the AI jobs. The first is Nucleo, the job and instrument engine, which uses it for image analysis and for writing such as materials and methods. They use two internal routes:
- `POST /api/ai/internal/complete`: one request, one JSON answer.
- `GET /api/ai/internal/status`: the loaded model, what it can do, whether a model change is running, and the job lane's running, waiting and maximum.

Rules:
- **Sign-in:** only a service token that core issues is accepted (manifest `"serviceRoutes"`, core 0.1.238 or newer). People's tokens are refused, and on an older core the routes refuse every request.
- Each request names the user it acts for. Core checks that this user exists, can sign in and may use the AI module (else `403`). The AI level (Standard or Advanced) follows that user's roles.
- **Safety, as in the chat:** Jobs use the same safety settings as the chat.
  - where the guard runs, it checks the text a person typed (`guard_text`) and the whole answer, in pieces of 12,000 characters;
  - an unsafe request or answer is refused with `422`, with no text returned;
  - for the Standard level, the scope check (on `guard_text`) and the output scan also apply.
- No tools, no web search and no chats stored, and jobs never change the model. A request with images on a model that cannot read them gets `409`.
- The full request and answer format, with error codes, was agreed with Nucleo: see the internal notes (ai-link).

### The job lane
- Chat questions always go first.
- A job starts only when no chat question is waiting, and at most "Background jobs at the same time" jobs run at once.
- A job waits at most the time it asks for, or the "Longest wait for a background job" setting if that is shorter. After that it is refused as busy, and the program tries again later.
- Jobs do not count against people's question limits.

## Data
- Per person, in their workspace: `module-AI/chats/<id>/` (chat.json, messages.jsonl, files/), `module-AI/trash/`, `module-AI/uploads-tmp/`. Folders 0700, files 0600.
- Database tables: `ai_settings`, `ai_usage`, `ai_storage_users`, `ai_model_switch_log`, `ai_tool_log`, `ai_benchmark_prompts`, `ai_benchmark_runs`, `ai_benchmark_models`, `ai_benchmark_results`, `ai_click_confirmations`. No chat text.
  - `ai_skills`: skills (the whole SKILL.md, name, description, module tag, on/off).
  - `ai_skill_files`: the reference files of each skill.
  - `ai_skill_log`: one row per skill load (answer id, user, skill, file, model keyword; never any question or answer text).
  - `ai_skill_audit`: who created, changed, switched on or off, or deleted which skill.
  - `ai_skills.audience` (new column): the skill's level, Standard or Advanced (older stored values are still read, see "Levels and kinds of tool").
  - `ai_safety_log`: one row per safety check; never any question or answer text.
  - `ai_tool_use`: one row per tool call (answer id, user, level, tool, target, ok, model keyword); `target` is only what the tool was used on, when that is a shared resource: the doc name (`read_doc`), the skill name or skill/file (`load_skill`, `read_skill_file`), the host name of a web page (`web_read`), `<server key>:<operation>` (tool-server tools), or `'mariadb'` or `'mssql'` (the two database tools). It is never the question, the full arguments or the result. The database tools log their query text separately, in `ai_db_query_log`.
  - `ai_transcribe_log`: one row per recording from the chat's microphone (user, seconds of audio, ms, ok). It holds no text, and the recording is not kept.
  - `ai_db_query_log`: every query of the two database tools (Advanced level only): answer id, user, database (`mariadb` or `mssql`), the query text, rows returned, ms, ok, error. It holds the SQL the AI wrote, not the chat.
  - `ai_job_log`: one row per job request, refused ones included: the service, purpose (`nucleo:<skill>@<version>`), username and user id, the job and request references, level, kind (text or vision), model, status and error code, image count, tokens, a guard summary, the number of hidden addresses and paths, and queue, first-token and total times. Never the text, the images or the answer.
- Hourly cleanup (`actsAsUsers` in the manifest): abandoned uploads after a day, deleted chats after the limit "Keep deleted chats". Files of people deleted from MFF are not removed.
- If the backend is restarted while an answer is being written, that answer is lost; the page offers "Answer it now".
