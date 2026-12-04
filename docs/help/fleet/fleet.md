---
title: Using the Fleet pages
audience: all
updated: 04/12/2026
---

Fleet has a row of pages at the top (Summary, Action log, Settings, Page Access) and below it one tab per machine. You only see the ones you have access to. Fleet remembers the page you were on.

## Summary {#summary}
All machines, grouped into Servers, GPU nodes, Storage, Workstations, Switches and Other.

- The **counters** show how many machines have each light. Click one to show only those machines; click it again, or **Show all**, to see everything.
- **Table view** and **Card view** switch between a sortable table and cards. In the table, use the two arrows in a column heading to sort.
- **Refresh all** reads every machine again now. The text next to it shows the progress.
- **Refresh** on a card reads that machine only. The card shows when it was read.

The page also updates by itself about once a minute while it is open.

## A machine's tab {#machine}
At the top: the name, the light with its reason, the address, how long the machine has been running and when it last answered. **Refresh** reads it again now.

- **Identity card**: what the machine is (system, processors, memory, discs, RAID, graphics cards, network ports). It is collected once a day. **Collect now** collects it again.
- **Health**: read every 12 seconds while the tab is open. It has gauges, the connected network port and a list of checks with the reading and its limit.
- **Usage**: graphs for 24 hours, 7 days or 30 days.
- **Action history**: what has been run on this machine. **Show** opens the output of a run.

Click a section title to fold it away or open it again.

## The action buttons {#actions}
Linux machines have buttons labelled with exactly what they run. They need access to the machine tabs.

1. Check that nobody is relying on the machine, and read its notes.
2. Press the button. A window asks you to confirm.
3. For a restart, also type the machine's name.
4. Press **Run it**. The output appears on the tab while it runs. You can leave the page and come back.

- **Update**: installs the waiting updates without asking questions. It may remove packages. After a kernel or driver update, programs using the graphics card may stop until a restart.
- **Reboot**: restarts the machine. Everything running on it stops at once.
- **Install NVIDIA driver**: shown only on machines with an NVIDIA graphics card. It installs NVIDIA's latest driver and never restarts the machine; the result says whether a restart is needed. A job that starts using the graphics card during the installation may fail, so hold back jobs first.

If the buttons are greyed out, the reason is written under them.

## Join fleet {#join-fleet}
A green **Join fleet** button appears when a Linux machine does not have Fleet's current software: for example a new or reinstalled machine, or after Fleet has been updated. It installs the software and sets up the usage graphs. You need access to both the machine tabs and Settings.

Before you start, the machine needs:
- Debian or Ubuntu, switched on, with remote login by password available;
- an account that is allowed to administer it (if the account cannot, also the administrator password);
- access to its software updates.

Steps:
1. Press **Join fleet**. Fleet says why it is offered and reads the machine's security key.
2. If Fleet does not know the key, compare it on the machine itself with the one shown, then tick the box. Do not tick it without comparing.
3. Enter the account name and password, then press **Install and join**.
4. Follow the output. It ends with the result, including a line for Munin (the usage graphs).

The passwords are used for this run only and are not saved. Running Join fleet again is safe.

## Action log {#action-log}
Every update, restart, driver installation and Join fleet run, including refused ones.

- The box at the top filters by machine, person, command or result.
- **Show** opens the output of a run. **Close output** closes it.
- **Refresh** reloads the list. The newest 1000 runs are shown.

Results: **Running**, **Succeeded**, **Failed**, **Refused** (it was not started) and **Result unknown** (Fleet could not tell how it ended; check the machine).

## Settings {#settings}
The list of machines and the limits of the traffic light. Only people given the Settings page see it.

- **Add machine** and **Edit**: name, nickname, address, type, section, notes and a few options. **Save** keeps the changes; **Discard** drops them. An unsaved form is kept if you leave the page.
- **Discs**: choose whether each disc is for the system (OS), temporary files (Cache) or data (Data storage). Only OS and Cache discs raise a warning when they fill up. A change is saved at once.
- **Verify**: see the next section.
- **Remove**: takes a machine off the list. Its action log is kept.
- **Traffic-light limits**: change the numbers at which a light turns amber or red, then **Save limits**. **Use defaults** puts the standard values back.

## Verifying a machine {#verify}
The buttons of a machine stay off until it is verified, so that Fleet only runs things on the right machine. Many machines are verified automatically. A person is needed when Fleet has no record of the machine's security key, or when the key or the machine's name has changed. Such a machine shows a red warning.

1. Find out why it changed, for example a reinstall. If nobody knows, ask for help before accepting.
2. In Settings, open **Verify** for the machine.
3. Compare the key shown with the one on the machine itself.
4. Accept it only if they are the same.

<!-- staff -->
## Page Access {#page-access}
Administrators and developers choose which roles see which Fleet page: Summary, Machine tabs, Action log and Settings. Tick the boxes and press **Save**.

- A role with **Machine tabs** can also run the action buttons.
- A role with **Settings** can change machine addresses and accept security keys.
- Join fleet needs both.
- Administrators and developers always have every page.
<!-- /staff -->
