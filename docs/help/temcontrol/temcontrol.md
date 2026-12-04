---
title: The TemControl page
audience: all
updated: 04/12/2026
---

The page has four parts, from top to bottom: the connection, control, sending a command, and the list of replies and events.

## Before you start {#before-you-start}
- Access to TemControl, given by facility staff.
- Training on the microscope. Commands sent from here act on the real instrument, unless the page shows **SIMULATED**.

## The connection {#connection}
The light at the top says whether MFF can reach the microscope:
- **Green, "Connected: … is online":** everything works.
- **Amber, "… is offline":** the instrument service answers, but the TemControl program at the microscope is not connected. The page says when it was last seen.
- **Red:** no connection. The message under it says why (for example "The MFF server does not answer").
- **Grey, "Not set up":** TemControl has not been set up on this MFF yet. Tell facility staff.
- **Grey, "Set up two-factor sign-in to use TemControl":** MFF needs two-factor sign-in on your account first. Set it up, then reload the page.

A **SIMULATED** badge means you are connected to a practice microscope: nothing you send reaches the real instrument. The line under the light names the instrument you are connected to.

## Control {#control}
The Control box says who has control now:
- **Nobody has remote control.** Press **Take control** to have it.
- **You have control (until …).** You can send any command. The time is when it ends if it is not renewed.
- **Someone else has control (until …).** You can still read, but not change anything. Wait until they release it.
- **Local operator has control.** The person at the microscope is using it. Nobody can control it from MFF until they give it back.

While you have control:
- MFF renews it every 30 seconds while you use the page (mouse, keyboard or touch).
- After **10 minutes without use** it is no longer renewed, and you see a warning. Move the mouse to keep it. Otherwise it ends by itself about two minutes later.
- **Leaving the page releases it.** Signing out of MFF releases it too.
- A reload keeps it: the page finds your control again.
- If the person at the microscope takes control back, or your control runs out, the page tells you. Commands of yours that were still waiting are cancelled.

Press **Release control** as soon as you have finished.

## Sending a command {#send-a-command}
1. **Command:** choose one from the list. The list holds the commands the microscope offers. Under the arguments you see what the command does, which arguments it takes, and whether it **needs control**.
2. **Arguments:** type them as JSON, in curly brackets, for example `{"value": 5000}`. Leave the box empty for a command without arguments. MFF keeps what you typed for each command until you send it or clear it.
3. Press **Send**. The button is grey, with the reason next to it, while the command cannot be sent: no connection, the microscope is offline, no command chosen, control needed, or arguments that are not valid JSON.
4. "Nucleo accepted … as …" means the command was handed over to the microscope. Its progress and result appear in the list below.

Each press sends the command **once**. MFF never sends it again by itself.

## Replies and events {#replies-and-events}
The live list of what happens at the microscope, newest first: the commands sent (by anyone), the microscope's replies, its events, changes of control, the program connecting and disconnecting, and regular snapshots of the microscope's state.
- **Show:** which kinds of entries to list. The default, "All but state snapshots", hides the snapshots that arrive every few seconds. Choose **State** to see them.
- **Search:** finds entries by type, command or details.
- Sort any column with its two arrows. "No." is the order in which entries arrived.
- **Show** on a row opens the whole entry; **Hide** closes it.
- The list keeps the latest 500 entries and the latest 20 state snapshots.

## If something goes wrong {#problems}
- **"Take control first."** The command changes the microscope. Press Take control, then send.
- **"Local operator has control. The command was not sent."** The person at the microscope is using it. Wait, or talk to them.
- **"You do not have control, so the command was not sent."** Your control ended (it ran out, or was released). Take control again.
- **"It is not known whether the command was sent: check the list below before sending it again."** MFF lost the answer. Look for your command in the list before you press Send again, so that it does not run twice.
- **"Not used for 10 minutes: your control is no longer renewed."** Move the mouse or press a key to keep control.
- **"The list is not updating"**: the list stopped following the microscope. It starts again by itself when the connection is back.
- **"Nucleo started a new stream: the list was read again."** The instrument service restarted. Nothing is lost on the microscope; the list starts again from what the service has.
- **"Some entries are missing"**: the list was away too long and the service no longer had them.
- **"You do not have access to TemControl."** Ask facility staff for access.
- **"Set up two-factor sign-in to use TemControl."** Set up two-factor sign-in for your MFF account, then reload the page.

<!-- staff -->
## For staff {#for-staff}
- Access is the page **TemControl** of the TemControl module. Give it at Setup → Preferences → Access. Access given to the old TemControl tab of CryoEM (before 03/12/2026) does not carry over.
- The settings are `MODULE_TEMCONTROL_NUCLEO_URL` and `MODULE_TEMCONTROL_NUCLEO_INSTRUMENT` in core's settings file, then restart the backend. Without an instrument name the page uses the practice microscope (SIMULATED).
- Control is held by the instrument service (Nucleo 0.22.0 or later). It decides who holds control, for how long (two minutes unless set otherwise), and refuses commands from anyone else.
- Every command sent is logged on the MFF server with the user's name and the command's request number.
<!-- /staff -->
