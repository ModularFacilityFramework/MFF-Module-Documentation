# Administrator Guide

This guide explains how administrators manage users, roles, and system configuration.

## Admin Responsibilities
- Approve/activate newly registered users
- Assign and manage roles (`developer`, `administrator`, `facility_manager`, `facility_staff`, `facility_superuser`, `facility_user`)
- Monitor system health and logs
- Configure environment and security settings

## Managing Users

### Users screen (Setup → Users)
- Each user has a Type badge: **Standard** or **No login**.
- The lists are Pending Approval, Active and Inactive.
- A self-registration appears under Pending Approval (it is inactive with `registration_pending` set). Use **Approve** or **Reject**; both only exist for pending registrations and clear the pending flag. "Inactive" no longer means "pending approval". A registration that matches a no-login record is handled differently: see "Merging a registration into a no-login record" below.
- The edit form has **Status** (Active/Inactive, for every account) and **Account type**.
- **Make inactive** replaces "Archive".
- The user receives an email notification on status change.

### User drop-downs and lists of people
Every list of people (Users tables, recipient lists, group PIs, search, exports) is sorted by first name, then last name. Drop-downs and recipient lists show "First Last (username)".

### Account types
- **Standard** accounts can log in (login, refresh and password reset work only for standard accounts, and login only when the account is also active).
- **No login** accounts are contacts/records: unusable password, no MFA, never log in, but still active/inactive, and can be a group member and a PI.
- Changing No login → Standard needs a password (8+ characters, with an upper-case letter, a lower-case letter and a digit).
- Changing Standard → No login removes the user's password and MFA and signs them out everywhere.

### Creating a no-login user
Setup → Users has a green **+ Create No-Login User** button (developer and administrator only). It opens the form "Create No-Login User", for a person who only needs a record: a PhD student, supervisor or PI. The person has no password, cannot sign in or reset a password, and is never sent an email. They can be put in groups, be group PIs, and be picked by modules (for example the finance PI and supervisor pickers).
- **Required:** username, first name, last name, email. Username and email must be unique, case-insensitively. The form checks the loaded list as you type, and the server answers a duplicate with an error.
- **Optional:** group, job position, university/affiliation, company, faculty, institute, building, room, phone, profile link, LinkedIn link, group website. The status defaults to active.
- To let the person sign in later, edit the user, set Account type to Standard and give a password (see above).

### Merging a registration into a no-login record
Core v0.1.222. Merging is for developers and administrators only.

A person who already has a no-login record registers with their real username and email. In Pending Approval the row says "Matches no-login record #id (username)" and offers **Approve & merge…** and **Reject** (no plain Approve or Edit). Rejecting removes only the request; the record is unchanged.

**Approve & merge…** is also on other pending rows (for example an earlier duplicate `name_1`). **Merge into record…** is on inactive login accounts that never logged in.

Steps:
1. Choose the record to keep: pick a suggestion (each shows its reasons) or search all no-login records.
2. Read the preview. It has a table of fields; where the two differ, choose which value to keep (the default is the record's). It also shows what is kept, moved and removed, and any warnings.
3. Tick "same person".
4. Confirm.

Result:
- The record keeps its id, group, PI links and job position. It takes the registration's password and two-factor setup and becomes a login account. The duplicate row is removed.
- Two login accounts are never merged.
- Only a developer can approve a merge that gives the developer role.
- Workspace files of the removed id are not moved (the preview warns about this).
- If the approval email fails, the screen says so.

**Merge log**, at the bottom of the screen, lists who did it, when, and which records. An open merge screen is still there after leaving or reloading the page, but the "same person" tick is not kept.

### Groups screen
- A group can have **several PIs**, exactly one of them primary. PIs are chosen from users (no-login accounts can be PIs). The PI selector offers only users whose job position is PI, so set a user's Job position to PI in Setup → Users first. PIs already linked to a group stay shown even if their position is not PI. The group's PI name and email are a copy of the primary PI; a group with no linked PI keeps free text.
- In the group form, choosing a PI in the "Add a PI" list adds them immediately; there is no separate Add button. Pick the primary PI with the radio button.
- PIs already linked to a group are kept and stay editable whatever their job position. New picks are limited to users whose job position is PI. A PI removed during the edit can be put back.
- If nobody has the job position PI, the form says so: set a user's Job position to PI in Setup → Users first.
- If a PI cannot be stored, the page shows "the PI ... was not saved" and keeps the form open.
- A group needs only a name; PIs are optional.

### Job positions and statistics
- The Users edit form has a "Job position" select. Positions come from the `setup_job_positions` table (see `docs/MFF-Core_db-schema.md`).
- Users & Groups has a "Statistics" tab: Groups Distribution and Job Roles Distribution. Click a group slice to filter the Job Roles pie; click it again, or press Reset, to show everyone.

### Roles
- Role assignments are stored in `setup_user_roles` (a `role_id` foreign key into `setup_roles` — not a free-text column)
- `administrator` is the default elevated role; `developer` acts as a break-glass superuser, bypassing all `checkRole()` checks (configured via `SUPERUSER_ROLE` in `.env` — empty by default)
- To change a user's role, update `setup_user_roles` via an admin UI (if available) or directly in the database, referencing the existing `setup_roles.id`

## Projects
Core v0.1.227. Shown only when a projects module such as Science is installed.

A person needs a project before starting project work: one they can write in that is not archived and is not the Project template.

- **Giving a project at approval** (administrators and developers): when you approve a registration, or use Approve & merge, you can in the same step create a new project for the person and/or give them read or write access to existing projects. This is optional. The account is approved first; if the project step fails the account stays approved and you can try the step again.
- **Who can create projects:** administrators and developers always, plus anyone the projects module names as creating directly (core v0.1.271). Others only if they already have a project, the setting "People who already have a project may create more projects" is on (Users & Groups, on by default) and the projects module allows it. A person without a project cannot create one: they use "Request a project" in the banner.

## Password Reset and MFA
- Password reset tokens are short-lived and one-time use
- MFA (two-factor sign-in) is required for every account in standard deployments; there is nothing to enable per user. It is not used in predetermined mode.

## Files and Preferences
- Uploaded files are stored under the uploads directory defined by `UPLOAD_DIR_NAME`
- Preferences allow users to configure logos and UI options; admins may need to assist users with selecting organization assets

## Configuration and Environment
Set variables in the backend `.env` file:
- `BACKEND_PORT` and `API_BASE_PATH`
- Database: `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
- Uploads: `UPLOAD_DIR_NAME`, `UPLOADS_BASE_PATH`, `PUBLIC_UPLOAD_DIR_NAME`
- Email: `SMTP_*`, `FROM_EMAIL`, `MAIL_ADMIN_EMAIL`
- Auth: `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, expiration values
- Security: `CORS_ORIGINS`, `DATA_ENCRYPTION_KEY`, `ENABLE_METRICS`, `SUPERUSER_ROLE`

## Installing modules

On Setup → Preferences → Modules, "Available to install" lists every repo of the `ModularFacilityFramework` organisation whose default branch has a valid `module.manifest.json` with an `id`, whatever the repo is called. Repos without a usable manifest are listed in the line "Other repos in the organisation (no usable module.manifest.json ...)" and named in the backend log. The list is cached for 10 minutes; Install refreshes it. If two repos declare the same id, each is listed with its repo name and a "duplicate id" flag; they share one folder, so only one of them can be installed. (Needs `GITHUB_TOKEN`, see `docs/MFF-Core_configuration.md`.)

A module may limit itself to certain accounts. It is then hidden from other users, developers and administrators included, but it stays on Setup → Preferences → Modules so it can still be updated or removed; the Modules and Access screens mark it with a warning.

## Updating all modules

On Setup → Preferences → Modules, the **Update all** button (developer and administrator only) sits above the per-module buttons. Clicking it starts at once, with no confirmation dialog. The progress area shows each module being updated with its version change and commit count (for example "1.0.0 → 1.1.0, 3 new commits"). A module is updated when it has new commits or its last update is unfinished (a failed step, mismatched packages, a site built before the module's current code, or a backend that has an older version loaded or could not load it); a retry installs dependencies again and runs one build and restart, even with nothing to pull, and the single Update button does the same. Such modules are listed in a red panel with reasons and the badge "Update failed - retry needed". If nothing needs updating, a short note says every installed module is already up to date (and names any module that could not be checked) and no job starts. Otherwise one background job backs up the databases, pulls the code (required modules first), syncs the schema, then builds the frontend once and restarts the backend once, only if something changed. A module that fails is reported with its step and message while the others carry on. The progress stays on the page, survives a reload, and is not closed automatically when a module failed. Details: `docs/MFF-Core_module-install-finalize.md`, "Update all".

The in-app help and the shared docs come from the separate `MFF-docs` checkout, which core does not update: pull it yourself ("Shared documentation" in `MFF-Core_dev-setup.md`).

## Open pages after an update

From core v0.1.266, open MFF pages reload themselves after an update; a page that has to wait shows a notice with **Reload now**. Pages opened before that version need one reload by hand. A deployment set up earlier also needs one web server setting, added by hand ("Cache setting for `index.html`" in `MFF-Core_dev-setup.md`). Details: "Open pages reload themselves" in `MFF-Core_module-install-finalize.md`.

## Monitoring and Logs
- Structured logs are emitted via pino
- Health endpoint: `GET /api/health`
- Optional metrics: `GET /api/metrics` (when enabled)

## Backups (recommended)
- Schedule database backups (mysqldump/mariadb-dump)
- Periodically back up the uploads directory
- Test restore procedures regularly

## Common Admin Tasks
- Reset a user’s status to active after verification
- Revoke refresh tokens for a compromised account
- Rotate JWT secrets and reissue tokens
- Update allowed CORS origins when frontend URL changes
