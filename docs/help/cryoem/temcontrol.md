---
title: TemControl
audience: staff
updated: 04/12/2026
---

Remote control of the microscope: see whether it is connected, take control, send a command and follow the replies. This is a first version; the microscope's own controls come later.

## Before you start {#before-you-start}
- You need access to TemControl.
- A **SIMULATED** badge means you are talking to a simulator, not the real microscope.
- The person at the microscope always comes first and can take control back at any time.

## What to do {#what-to-do}
1. Check the light at the top: green means connected, amber means the instrument is offline, red means no connection.
2. Press **Take control**.
3. Choose a command, give its arguments if it has any (as JSON, in curly brackets) and press **Send**.
4. Follow the answer under **Replies and events**. **Show** opens a whole entry.
5. Press **Release control** when you have finished.

## Control {#control}
- Leaving the page gives control up.
- After 10 minutes without using the page, your control is no longer renewed. Move the mouse to keep it.
- If you close or reload the page, control runs out within two minutes unless the page comes back to it.
- Commands of yours that were waiting are cancelled when your control ends.

## If something goes wrong {#problems}
- **Send** is greyed: the reason is written beside it, for example that you have no control.
- "It is not known whether the command was sent": check the list before you send it again.
- **Not set up** or **No connection**: tell facility staff.
