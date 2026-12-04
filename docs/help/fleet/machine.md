---
title: A machine's tab
audience: all
updated: 04/12/2026
---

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
