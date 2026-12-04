---
title: The Doppio page
audience: all
updated: 04/12/2026
---

Here you start and stop your own Doppio and work in it. The page has two tabs: **Doppio** and **Doppio setup**.

## Before you start {#before-you-start}
- You need the Doppio module and your own account on the facility's server. See [what you need](doppio/overview#what-you-need).
- For help while you work, press a **?** button, or open the **Help** tab.

## Linking your account, once {#linking}
This shows that the account on the server is yours.
1. The Doppio page shows a command. Sign in to the server as yourself and open a terminal.
2. Run the command, then press **Check again** on the Doppio page.
3. **Start Doppio** can then be used.

Run only the command shown on your own Doppio page, never one that somebody sends you.

## Starting and stopping {#start-and-stop}
1. Press **Start Doppio**. Starting can take a minute or two.
2. When the page says "Doppio is running.", Doppio appears below, with the time it was started.
3. When you have finished, press **Stop Doppio** and confirm. Jobs that Doppio has already started keep running.

Closing the page or signing out of MFF does not stop Doppio.

## Working in Doppio {#working}
- The screen below the buttons is Doppio itself, with your projects, jobs and results.
- **Reload Doppio** loads Doppio's screen again. Anything you typed there and did not save is lost.
- For more room, use MFF's Focus mode: click outside Doppio, then press F. Press Esc to leave it.
- Moorhen, Doppio's 3D viewer, does not work here yet.
- Some job reports may appear without all their pictures or data.
- Dates are shown as day/month/year. Downloaded files and some job reports keep dates as the programs wrote them.

## Opening Doppio in its own tab {#new-tab}
**Open Doppio in a new tab** gives Doppio a whole browser tab. If that tab stops answering, for example after a long pause or after you signed out, go back to the Doppio page in MFF and open it again.

## When Doppio stops by itself {#stopping}
- After a long time without use: 12 hours, unless the facility has chosen another time. It is not stopped while a job it started on the server is still running.
- When the server or MFF is restarted, including after an update. This can also end jobs running on the server itself. Jobs sent to a cluster queue are not affected.
- When you no longer have the Doppio module.

Press **Start Doppio** to start it again.

## When MFF is updated {#updates}
While Doppio is shown, MFF does not reload the page by itself. It shows a notice with **Reload now** instead. Save your work in Doppio before you press it.

## If something goes wrong {#problems}
- "Doppio cannot be started or opened on this server yet", or a message that Doppio is not set up: tell facility staff.
- A message that there is no account with your name, or that MFF is not allowed to run Doppio for you: ask facility staff.
- "Doppio did not start.": press **Start Doppio** again. If it fails again, send facility staff the message shown under the buttons.
- The Doppio screen stays blank or stops answering: press **Reload Doppio**.
- "Before the first start, link your account": follow [linking your account](doppio/doppio#linking).
- A message that a file or folder must be changeable by you alone: run `chmod go-w` on the file or folder it names, or ask facility staff.
- "Missing, invalid or expired ticket", "Open Doppio from its start page" or "Doppio is not running": go back to the Doppio page in MFF.

## Doppio setup {#setup}
The **Doppio setup** tab explains how Doppio is run. Most users do not need to change anything there.

<!-- staff -->
## Setup for staff {#setup-staff}
- **Who can use Doppio** is set in Setup → Preferences → Modules → Access.
- **Stop an unused Doppio** (developers only) sets how long Doppio may be unused before it is stopped. Choose the time and press **Save**. **Discard changes** drops an unsaved choice.
- **Page access** is a table of ticks by role. Only developers and administrators can change and save it; others see it read-only. Who can use and start Doppio is set in the module's Access screen.
- Doppio cannot be started, stopped or opened while you view MFF as another user.
<!-- /staff -->
