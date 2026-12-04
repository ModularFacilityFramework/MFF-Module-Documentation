---
title: The Desktop page
audience: staff
updated: 04/12/2026
---

## Opening the desktop {#top}
The **Open Remote Desktop** button opens your desktop in a new browser tab. Below it are two tabs: **Configuration** and **Health**. The page remembers which tab you were on.

## Configuration {#configuration}
These settings apply to desktops you open from now on. A desktop already open does not change.

- **Connection to open:** the desktop to go to directly, or "Guacamole's own start page", where you choose one yourself.
- **Hours a desktop sign-in lasts:** 1 to 8, normally 8.
- **Seconds to watch for the first full frame:** 10 to 120, normally 30. This only affects the timings on the Health tab.

Click **Save** to keep a change, or **Discard changes** to drop it. Unsaved changes are kept if you leave the page, and are marked "not saved yet".

The lower box, **Set on the server**, is for information only. Whoever runs the server changes those values.

## Health {#health}
Use this tab when the desktop is slow or will not open.

### Chain status {#chain-status}
Shows whether each part needed for a remote desktop is working: **OK** or **problem**. **Test Guacamole sign-in** checks that MFF can sign in to the remote desktop service and counts the connections available. A test result is reused for a minute.

### Connections {#connections}
Lists your own recent connections with the time taken by each step. The slowest step is highlighted. Choose to show 10, 25, 50 or 100, and sort any column with its two sort buttons. The list updates by itself.

The steps, in order:

1. **MFF sign-in:** MFF checks who you are.
2. **Guacamole page:** the new tab loads the remote desktop program.
3. **Guacamole token:** MFF signs in to the remote desktop service for you.
4. **Open tunnel:** the connection is started. Time spent choosing from a list counts here.
5. **guacd:** the service gets ready.
6. **RDP/xrdp connect:** until the first picture arrives.
7. **Attach + first frame:** until the desktop is drawn. This one is an estimate.

The **Result** column says:

- **connected:** it worked.
- **connected, HTTP tunnel:** it worked using the slower fallback route, so the last two steps cannot be timed.
- **failed** or **closed before a picture:** the desktop did not appear.
- **interrupted:** timing stopped early, for example because the tab was reloaded.
- **tab loading**, **waiting for guacd**, **waiting for a picture**, **measuring:** still in progress.

The **Type** column says "new tab" or "reconnect".

### Details and logs {#details}
Click **Details** on a row to see each step explained, when the picture arrived, and the server's log lines from that time. **Read again** reloads the logs. A log marked as unreadable needs a permission set by whoever runs the server. Send them the connection's date and time when you report a problem.
