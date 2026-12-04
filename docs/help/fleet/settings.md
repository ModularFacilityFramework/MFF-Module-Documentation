---
title: Settings
audience: all
updated: 04/12/2026
---

The list of machines and the limits of the traffic light. Only people given the Settings page see it.

## Machines {#machines}
- **Add machine** and **Edit**: name, nickname, address, type, section, notes and a few options. **Save** keeps the changes; **Discard** drops them. An unsaved form is kept if you leave the page.

## Disc roles {#discs}
- **Discs**: choose whether each disc is for the system (OS), temporary files (Cache) or data (Data storage). Only OS and Cache discs raise a warning when they fill up. A change is saved at once.

## Other buttons {#other}
- **Verify**: see Verifying a machine below.
- **Remove**: takes a machine off the list. Its action log is kept.

## Traffic-light limits {#limits}
- Change the numbers at which a light turns amber or red, then **Save limits**. **Use defaults** puts the standard values back.

## Verifying a machine {#verify}
The buttons of a machine stay off until it is verified, so that Fleet only runs things on the right machine. Many machines are verified automatically. A person is needed when Fleet has no record of the machine's security key, or when the key or the machine's name has changed. Such a machine shows a red warning.

1. Find out why it changed, for example a reinstall. If nobody knows, ask for help before accepting.
2. In Settings, open **Verify** for the machine.
3. Compare the key shown with the one on the machine itself.
4. Accept it only if they are the same.
