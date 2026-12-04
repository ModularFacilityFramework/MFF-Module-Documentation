---
title: Fleet
audience: all
updated: 04/12/2026
---

Fleet shows how the facility's computers and storage are doing, and lets people with the right access update, restart and set up the Linux ones.

## What you can do {#what-you-can-do}
- See every machine at a glance, with a traffic light and the reason for it.
- Open one machine to see what it is, how it is doing now and how it was used over the last days.
- Run an update, a restart or an NVIDIA driver installation on a Linux machine, if you have that access.
- Look up who ran what, and with what result.

## How to start {#how-to-start}
1. Open Fleet from the left menu.
2. Start on **Summary**. Machines with problems come first in each group.
3. Click a machine card, or its tab at the top, to see the details.

What you see depends on your access. If Fleet says you have no access to any page, ask an administrator.

## The pages {#pages}
Fleet has a row of pages at the top (Summary, Action log, Settings, Page Access) and below it one tab per machine. You only see the ones you have access to. Fleet remembers the page you were on. The **?** icons on a page open the help for it.

## The traffic light {#traffic-light}
Each light has its own colour, shape and word. A machine takes the colour of its worst check.

| Light | Meaning |
|---|---|
| **OK** | All checks are within their limits. |
| **WARNING** | Something needs attention soon, for example updates waiting or a disc filling up. |
| **CRITICAL** | Something is wrong now, for example a failed disc in a RAID array or a failed service. |
| **DOWN** | The machine gives no answer at all. |
| **UNKNOWN** | Fleet has no current information. |
| **SHUT DOWN** | The machine is off on purpose. It is not checked. |

Fleet reads the machines only while someone has a Fleet page open. An old reading that got no answer shows as UNKNOWN, not DOWN.
