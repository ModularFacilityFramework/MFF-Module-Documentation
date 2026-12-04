---
title: CCP4i2 tab
audience: all
updated: 04/12/2026
---

The CCP4i2 tab shows CCP4i2 for the MFF project you chose, and lets you look after your own CCP4i2 server. It has two sub-tabs: **CCP4i2** and **Settings**.

## Before you start {#before-you-start}
- You need your own account on the facility server. If you do not have one, ask facility staff.
- To get a CCP4i2 project for an MFF project, you need to be able to write in that MFF project.

## The CCP4i2 sub-tab {#ccp4i2-tab}
1. Choose an MFF project in the project picker.
2. The message "Starting your CCP4i2..." shows while your server starts. It counts the seconds. The first start sets up your CCP4i2 database and can take a minute.
3. CCP4i2 opens in your CCP4i2 project for this MFF project.
4. Use CCP4i2's own menus to make jobs, import files, run tasks and read reports, as in the desktop program.

MFF remembers where you were inside CCP4i2 for each MFF project, and opens there next time.

### Open in its own tab {#open-in-own-tab}
The **Open in its own tab** button at the right of the sub-tab row opens the same CCP4i2 in a separate browser tab, at the page you are on. Use it for more room, or when the 3D viewer does not work inside the MFF page.

### The Moorhen 3D viewer {#moorhen}
- In Chrome and Edge the Moorhen viewer works inside the MFF page.
- In other browsers a message says the viewer needs CCP4i2 in its own tab. Click **Open in its own tab**.

### Projects you cannot write in {#read-only-projects}
MFF does not make a CCP4i2 project when:
- you have read-only access to the MFF project;
- the MFF project is archived;
- you chose the Project template.

A message at the top says which one it is. CCP4i2 then opens on your list of CCP4i2 projects, and you can still open your other projects from there.

## The Settings sub-tab {#settings-tab}
**Your CCP4i2** shows your own server:
- **State**: `running`, `starting`, `stopped` or `error`.
- **CCP4i2 version**: the version of CCP4i2 the facility runs.
- **Started** and **Last used**: when your server started and when you last used it.

Buttons:
- **Start**: starts your server. You do not normally need it: opening the CCP4i2 sub-tab starts it for you.
- **Stop**: stops your server. If jobs are still running or queued, MFF asks first. Stopping the server **does not stop your jobs**: they carry on, and you see their progress again when the server runs.
- **Show log** / **Hide log**: what your server wrote while it ran. Useful when it does not start; staff may ask you for it.

Your server stops by itself after a set time without use (the text above the table says how long), but never while a job is queued or running.

## If something goes wrong {#problems}
- **"There is no server account named ..."**: you have no facility server account that CCP4i2 can use. Ask facility staff.
- **"... is a system account and cannot run CCP4i2"**: your account is a special account that cannot run CCP4i2. Ask facility staff.
- **"CCP4i2 is not set up ..."**: CCP4i2 is not fully installed on the server yet. Ask facility staff.
- **"CCP4i2 did not start within 5 minutes"**: open **Settings**, click **Show log**, and send what it says to facility staff. Then click **Try again**.
- **"Not available while viewing as another user"**: staff using "view as" cannot open or start someone else's CCP4i2.
- **The page asks to sign in again, or stays blank after a long break**: choose the project again, or reload the page. MFF signs CCP4i2 in again for you.
- **Dates inside CCP4i2 look different from the rest of MFF**: CCP4i2's own screens show dates in their own way.

<!-- staff -->
## For staff {#for-staff}
People with the module's `admin` page also see these parts in **Settings**:
- **Facility setup**: each part CCP4i2 needs (the CCP4i2 app, its backend, the helper, the helper's settings file and the web server), each marked **OK** or **Missing** with the reason. The permission that lets MFF start servers is only proved by starting one.
- **Stop a server after this many hours without use**: 0 means never. Type a number from 0 to 720 and click **Save**.
- **Settings in core's .env**: each setting the module reads, shown as **set** or **not set**. The values are not shown.
- **Running servers**: everyone's CCP4i2 server, with its state, version, start time and last use. **Stop** stops that person's server (their jobs keep running).

How to install and update CCP4i2 is in the module's README and the facility's own install notes.
<!-- /staff -->
