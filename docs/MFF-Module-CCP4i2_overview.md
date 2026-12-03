# CCP4i2 module (`ccp4i2`)

Module `ccp4i2`, v0.1.3. CCP4i2 React, the new CCP4i2 web interface (https://github.com/ccp4/ccp4i2), runs in MFF **as the signed-in user**, inside a project.

## Where it is
- A **CCP4i2** tab on the Dashboard, and a CCP4i2 entry in the left menu that opens the same page.
- The project picker sits in the tab row. The page is a viewer page, so it has no padding and can go into Focus mode.
- It has two sub-tabs:
  - **CCP4i2**: the full CCP4i2 app, opened in your CCP4i2 project for the chosen MFF project.
  - **Settings**: your own CCP4i2 server. Administrators (page `admin`) also see the facility setup and everyone's servers.

## Using it
- Everything in CCP4i2's own menus works as in the desktop app: tasks, jobs, reports, file import, the project directory and the Moorhen viewer.
- **Each person has their own CCP4i2.** It runs as their own server account, with its own database and project folders in that account's home. It reads and writes exactly what that account may. How MFF does this: see the internal notes.
- **One CCP4i2 project per MFF project and person.** The first time you open an MFF project, the module makes a CCP4i2 project named after it (for example `P-0001_Example`). The MFF project lists it as an item. CCP4i2 is single-user, so project members do not see each other's CCP4i2 jobs.
- With read-only access, or in an archived project or the Project template, no CCP4i2 project is made. CCP4i2 then opens on your project list.
- Where you were inside CCP4i2 is remembered for each MFF project.
- **Your server** starts when you first open the tab; the first start sets up your CCP4i2 database and takes up to a minute. It stops after a set time without use (default 12 hours), but not while a job is queued or running. Jobs keep running when the server stops. Settings shows its state, start and stop buttons, and its log.
- **Browsers:** Chrome and Edge run the Moorhen viewer inside the MFF page. In other browsers, use "Open in its own tab".
- CCP4i2's own screens show dates in CCP4i2's own format.

## Settings (administrators, page `admin`)
- Checks for the CCP4i2 app, its ccp4i2 backend, the helper, the helper's configuration file and the web server.
- The `.env` keys, each shown as set or not set.
- The idle stop time (0 = never).
- Everyone's running servers, with a Stop button.

## Server setup
1. **`.env`** (core's `App_backend/.env`, then restart the backend). The values: see the internal notes.
   - `MODULE_CCP4I2_APP_DIR`: the unpacked CCP4i2 React desktop app (holds `resources/app.asar`);
   - `MODULE_CCP4I2_CCP4_DIR`: CCP4 10;
   - `MODULE_CCP4I2_BACKEND_DIR`: the folder of ccp4i2 backend versions;
   - optional `MODULE_CCP4I2_HELPER_PATH` and `MODULE_CCP4I2_CACHE_DIR`. The module unpacks `app.asar` in the cache folder, about 1.2 GB per version.
2. **Backend**, once per CCP4i2 version: `scripts/install-backend.sh <CCP4 10> <backend folder> <version>` from the module repo. It installs ccp4i2 and its pinned dependencies into `<backend folder>/<version>` with `pip --target`, so CCP4's own Python is not changed.
3. **Helper**: a small program installed by root, once per helper version, so that each user's server runs as that user. The install commands, its configuration file, the sudo rule it needs and the checks it makes: see the internal notes.
4. **Web server:** CCP4i2 is served on MFF's own address under `<apiBasePath>/ccp4i2/app/`, with no extra port. The web server must pass these response headers through unchanged:
   - `Cross-Origin-Opener-Policy`;
   - `Cross-Origin-Embedder-Policy`;
   - `Document-Isolation-Policy`;
   - `Content-Security-Policy`.

## How it works
- Each user's CCP4i2 server is reached only through MFF's backend. One shared Next.js server, run by the module, serves the app's pages; no user data passes through it.
- Sign-in uses a one-use ticket (valid for 60 seconds) that the MFF page gets and the app frame exchanges for its own session. Signing out of MFF ends it. The details: see the internal notes.
- CCP4i2's web build is made for the root of a site. The module rewrites its root paths so that it works under `/ccp4i2/app/`, and this must be checked again for each new CCP4i2 version.
- Caveats: see the internal notes.

## Updating CCP4i2
1. Unpack the new app and point `MODULE_CCP4I2_APP_DIR` at it.
2. Install its backend version and add that version to the helper's configuration file (see the internal notes).
3. Check the module's path rewriting against the new build.
