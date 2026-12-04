---
title: Using Moorhen
audience: all
updated: 04/12/2026
---

The Moorhen page has two tabs: **Moorhen**, where you work, and **Settings**.

## The Moorhen tab {#moorhen-tab}
Pick a project with the **Project** button at the top, and Moorhen opens in it at once. Choosing another project opens a fresh Moorhen in that project. Moorhen remembers the last project you chose.

While Moorhen starts, one line under the bars says what it is doing, for example "Starting Coot (WebAssembly, about 40 MB the first time)…". The line goes away when Moorhen is ready.

While Moorhen is open, MFF does not reload the page by itself after an update, so you do not lose unsaved work.

## Opening files from the server {#open-from-server}
1. In Moorhen, open the **File** menu and choose **Open from server…**.
2. Under **Folder**, pick where to look: your home folder, the facility's shared folders, or your own extra folders (see [Your own extra folders](moorhen/moorhen#my-folders)).
3. Click a folder to go into it. Click a name in the path above the list to go back up.
4. Click a file to open it. Moorhen opens models (.pdb, .ent, .cif, .mmcif), maps (.map, .mrc, .ccp4) and reflection files (.mtz), also when gzipped (.gz).

The list shows only folders and these files. Names in grey are files your account may not read. Hidden files (names starting with a dot) are not shown. A folder shows at most 2000 entries.

The folder you opened last is remembered: it is where **Save to server…** saves.

## Saving a model to the server {#save-to-server}
1. First open the folder you want to save in with **File > Open from server…** (you do not have to open a file).
2. Choose **File > Save to server…**.
3. Pick the **Model**, the **Format** (mmCIF or PDB) and type a **File name**.
4. Click **Save**. The line under the button shows where the file was saved and its size.

The file is new and owned by your server account. If a file with that name already exists, nothing is replaced: choose another name. A file name may use letters, digits, dots, hyphens and underscores, and ends in .cif or .pdb. A model can be up to 200 MB.

## Automatic backups {#backups}
Moorhen saves backups of your session as you work. In MFF these are kept on the server, for you and for this project, so you can restore them later from Moorhen's own backup menu, even on another computer. Backups for one project can use up to 1 GB; remove old ones in Moorhen when it is full.

## Browsers {#browsers}
Moorhen needs a feature that only Chrome, Edge and other Chromium browsers allow inside a page. In Firefox or Safari the Moorhen tab shows one link, **Open Moorhen in its own tab**. Moorhen works fully in that tab.

## The Settings tab {#settings-tab}

### The Moorhen version you use {#build}
**Moorhen build you use** chooses between:
- **Facility default**: the version the facility has chosen (normally Stable).
- **Stable**: the released Moorhen version.
- **Dev**: the newest test version of Moorhen, with new features that may not be finished.

The choice is yours alone and is kept. The Moorhen tab opens with it the next time.

### Your own extra folders {#my-folders}
Besides your home folder and the facility's shared folders, you can add up to 10 folders of your own, for example a group data folder. Type one full folder path per line (starting with /), then click **Save my folders**. **Discard changes** puts back what was saved. Moorhen only shows the folders your server account may open.

### Your Moorhen work in projects that are gone {#gone-projects}
If a project is deleted, or is no longer shared with you, your Moorhen work in it is listed here, marked "(project deleted)": the models you saved, how many sessions you had, and the backups kept for it. Your files on the server are never touched. This section shows only when there is something to list.

<!-- staff -->
### Facility settings {#facility-settings}
Shown to Moorhen administrators only.
- **Default build**: the Moorhen version everyone gets unless they choose their own. Click **Save**.
- The table below shows the server settings that the server administrator sets when installing the module: whether server files work, the shared folders, and the monomer library. They are read-only here. "not configured" means the setting has not been made, and that part of Moorhen is off.
<!-- /staff -->

## If something goes wrong {#problems}
- **"Choose a project above to open Moorhen in it."**: pick a project with the **Project** button.
- **"You cannot open this project."**: you no longer have access to it. Ask the project's owner.
- **"This project is no longer available (deleted, or no longer shared with you)…"**: the project was deleted or unshared. Your files are untouched; your earlier work is listed on the Settings tab.
- **"This project is read-only for you, so models cannot be saved from it."**: you can open files but not save in this project. Ask the owner for write access, or work in your own project.
- **"Moorhen cannot be opened while viewing as someone else."**: this happens while an administrator views MFF as another user. Go back to your own view.
- **"Server files are not configured on this server"** or **"The server does not let MFF open your files yet…"**: server files are not set up for you yet. Ask the facility staff. You can still use Moorhen with its own Open menu from your computer.
- **"No server folder is available to you."**: your account may not open any of the folders. Ask the facility staff, or add a folder of your own in Settings.
- **"This Moorhen window has ended. Open the Moorhen tab again."** or **"This link has expired."**: you signed out, or the window is more than 8 hours old. Open the Moorhen tab again. Restore your work from Moorhen's backups if needed.
- **"The Moorhen page did not start within 20 s"** or **"Moorhen is still not ready after 3 minutes"**: reload the page. If it keeps happening, tell the facility staff and give them the message.
- **"Moorhen backups for this project are over 1 GB; remove old ones first."**: delete old backups in Moorhen's backup menu.
