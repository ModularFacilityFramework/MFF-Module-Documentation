---
title: TemControl
audience: all
updated: 04/12/2026
---

TemControl lets you watch and control the facility's transmission electron microscope (TEM) from MFF, through the TemControl program on the microscope computer. Today the page is a first version: it shows the connection, who has control, a form to send one command, and a live list of what the microscope replies and reports. TemControl's own screens will come later.

## Where to find it {#where-to-find-it}
- Open **CryoEM**, then the **TemControl** sub-tab.
- You see it only if facility staff have given you access to TemControl. Ask them if you do not see it.
- The page fills the screen (Focus mode), like the 3D viewer pages.

## How it works {#how-it-works}
- MFF never talks to the microscope directly. It passes your requests to the facility's instrument service, which passes them to the TemControl program at the microscope.
- **The person at the microscope always comes first.** They can take control back at any time, and then nobody can send commands from MFF until they give it back.
- Only one person at a time has remote control. Reading the microscope's state needs no control; changing anything does.

## How to start {#how-to-start}
1. Open the TemControl sub-tab and check the light at the top is green ("Connected").
2. Press **Take control** if you need to change something. See [Control](temcontrol/temcontrol#control).
3. Choose a command, fill in its arguments, and press **Send**. See [Sending a command](temcontrol/temcontrol#send-a-command).
4. Watch the result in **Replies and events** at the bottom of the page.
5. Press **Release control** when you have finished, so that someone else can use the microscope.

MFF remembers your chosen command, your unsent arguments, the list filter, the search text, the sort order and the entries you opened, also after a reload.
