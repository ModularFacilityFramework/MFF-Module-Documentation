---
title: Questions and answers
audience: all
updated: 04/12/2026
---

## Why is a machine grey (UNKNOWN)? {#grey}
Fleet has no current information. It may not have been read yet, the monitoring software may not answer, it may be a type Fleet cannot check (such as Windows), or nobody has confirmed the entry yet. Read the reason next to the light and press **Refresh**.

## A machine is DOWN. What now? {#down}
DOWN means it gives no answer at all. Check that it is switched on and connected. If it was switched off on purpose, someone with Settings can tick **Shut down on purpose**.

## Why is it WARNING when it works normally? {#warning}
Often updates are waiting or a restart is needed. The reason next to the light says which, and the list of checks on the machine's tab shows each reading with its limit.

## Why is a disc nearly full but the light still green? {#data-disc}
Data storage never raises a warning. Only system (OS) and temporary (Cache) discs do.

## Why are the buttons greyed out? {#buttons-off}
The reason is written under them. For example: the machine is not verified, it is marked as shut down, it is not a Linux machine, or another action is running on it.

## I cannot see Settings, or Join fleet is greyed out {#access}
Your role does not include it. Ask an administrator.

## Why is there no NVIDIA driver button? {#nvidia}
It appears only where Fleet has found an NVIDIA graphics card. If the machine has one, press **Collect now** on its identity card. If the button is greyed out, the reason is written under it.

## There are no usage graphs {#graphs}
The graphs come from the facility's monitoring system. A new machine needs a little while before it has data. If Fleet says the history stopped on a date, tell the person who looks after the machines.

## Does opening Fleet change anything on a machine? {#safe}
No. Looking and pressing Refresh only read. Only the action buttons and Join fleet change a machine, and they ask first.

## Can Fleet manage Windows computers? {#windows}
Not yet.
