---
title: Science
audience: all
updated: 04/12/2026
---

The Science page has three tabs: **Projects**, **Materials** and **Project requests**. Opening a project shows its own tabs: **Overview**, **Items**, **Proteins, complexes & ligands**, **Sharing** and, for those who manage it, **History**. Science remembers the tab, search, sort and the project you had open, also after a reload.

## Projects {#projects}
The list of projects you can see.
- Choose **My projects** (you own them), **Shared with me**, or **All I can see**.
- Search by number, title or owner. Tick **Show archived** to include archived projects.
- Columns: Number, Title, Owner, Items (how many jobs and records other modules have added), Updated, and Your access.
- Every column sorts up or down with its two buttons.

## Creating a project {#create-project}
1. Click **+ New project**. If you do not see it, you need to ask for your first project (see [Project requests](science/science#requests)).
2. Enter a **Title** and, if you like, a **Description**.
3. Under **Share with**, add users or groups now if you want, each as **Read** or **Write (can run jobs)**. Nobody is chosen at first, and you can change this later.
4. Click **Create**. You are the owner.

A half-filled form is kept if you leave the page and come back.

## Inside a project: Overview {#overview}
- Shows the title, description, number, owner, the project's data folder (if your facility has set one up) and when it was created.
- The owner, administrators and developers can **Edit** the title and description, **Archive** the project (it then disappears from pickers but nothing is lost) or **Restore from archive**.
- **Delete project...** is at the bottom, for the owner, administrators and developers. See [Deleting a project](science/science#delete).
- If you only have Read access, you see a note that you can view the project but not add to it.

## Inside a project: Items {#items}
The jobs and records that other modules have added to this project, for example a cryoEM export or a plate.
- Columns: Module, Type, Title, Status, Created by, Updated.
- Click a title to open it in its module. An item from a module you cannot use is shown greyed out.
- In the Project template you see only the items you made.

## Inside a project: Proteins, complexes & ligands {#project-materials}
- Lists the records linked to this project.
- With Write access you can **Add an existing record** from the Materials tab, or **Remove** one from the project. Removing only unlinks it; the record itself stays.
- To make a new record, create it on the **Materials** tab first.

## Inside a project: Sharing {#sharing}
- Shows the owner and everyone the project is shared with, directly or through a group, with their level.
- The owner, administrators and developers can add a user or a group, change a level or remove someone. Each change applies at once and is recorded on the History tab.
- Access adds up: if someone has Read directly and Write through their group, they have Write.
- If removing someone leaves them with no project at all, Science warns you first, because they would then have to ask for a new one.
- **Hand the project over**: the owner can give the project to someone else. You stay on it with Write access.

## Inside a project: History {#history}
Only the owner, administrators and developers see this tab. It lists every change: creation, shares added, changed or removed, hand-overs, renames, description changes, archive, restore and deletion, with when (day/month/year and time) and who. You can search and sort it. Changes made before 03/12/2026 were not recorded.

## Deleting a project {#delete}
1. On the Overview tab, click **Delete project...**.
2. Read the summary of what goes: the project, its shares, its list of items and its links to proteins, complexes and ligands.
3. Type the project number (for example P-0012) and click **Delete for good**. This cannot be undone.

What stays: the protein, complex and ligand records themselves, every module's own data and files, the project's folder and all files in it, and the project's history. The Project template cannot be deleted.

## Materials {#materials}
Your proteins, complexes and ligands, kept once and linked into as many projects as you need.
- Choose **All kinds** or one kind, search by name, UniProt ID or owner, and show **All I can see**, **Mine** or **Public**.
- **+ New record**: choose the Kind, enter a Name and, if you have them, a UniProt ID, a sequence or a SMILES string. Then choose the Visibility and **Save**.
- **Private** records can only be used in your own projects. **Public** records can be found by everyone and used in their projects.
- **Edit** and **Delete** are offered on your own records. A record still used in a project cannot be deleted: remove it from those projects first.
- The **In projects** column says how many projects use the record.

## Project requests {#requests}
Ask for a project when you cannot create one yourself.
1. Under **Request a project**, enter a **Title** and **What is it for?** (a few lines).
2. Optionally choose a **Group** and your **PI**.
3. Click **Send request**. It shows under **My requests** as **Waiting**.
4. When it is decided, you see a note in Science (and an MFF notification). If approved, the project exists with you as its owner. If declined, the note may say why.

You can **Cancel request** while it is still waiting.

## Deciding requests {#deciding}
People who approve projects see **Requests to decide**, and a count on the tab.
- **Approve** creates the project, with the person who asked as its owner.
- **Decline**, optionally with a note to the person.

<!-- staff -->
## For staff {#for-staff}
- Who may approve requests is set in core under Preferences, Access: the page "Approve project requests". Administrators and developers always may.
- Administrators and developers have full access to every project. Facility managers and facility staff have the access they are given, like everyone else, but can create projects without asking.
- An administrator or developer can make one project they own, shared with nobody, their **ALL place**: Overview tab, **Make this my ALL place**. It is renamed "ALL", shown without its number, and cannot be shared, handed over, archived or deleted while it is an ALL place.
- On the Project template, the Sharing tab also offers **Everyone**, to let every user read or write it.
<!-- /staff -->
