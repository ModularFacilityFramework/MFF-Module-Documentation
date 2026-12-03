# AI module: who the AI is (Setup -> Identity)

Module `ai` 0.1.55. A text placed in the system prompt of every chat, for every model, **before** the model's own prompt.

## What the text says
- Who the AI is: the facility's assistant inside MFF, acting only with the person's rights.
- Its field: structural biology at large, meaning cryo-EM, MX, biophysics, protein production, modelling, data processing and validation, papers, grants, materials and methods, ideas, and the facility and MFF.
- To decline anything else in one sentence.
- To say where each fact comes from, and never to invent results, PDB codes or citations.
- The order of work: a skill, then the module's tools, then the docs, then the database (read-only, last).

## Who edits it
- Administrators and developers edit it on Setup -> Identity.
- Every save is a **version** (table `ai_identity_versions`). The default text becomes version 1.
- Any version can be shown and restored. "Back to the default" is available.
- The unsaved draft is kept per user.

## Developers and administrators
For developers and administrators one line is added: their field also covers MFF's code, servers, databases and any computing question. Chit-chat is still declined.

## Standard users
For standard users, the existing scope check (`MFF-Module-AI_safety.md`) still refuses off-topic questions before the model sees them.

See `MFF-Module-AI_skills.md` for skills, which come first in the order of work.
