---
title: Facility settings
audience: all
updated: 04/12/2026
---

The facility part of the **Settings** sub-tab of CCP4i2. Only people given the module's `admin` page (on the Access page) see it.

## Facility settings {#facility-settings}
Below **Your CCP4i2**, the Settings sub-tab shows three more parts: **Facility setup**, **Settings in core's .env** and **Running servers**.

## Facility setup {#facility-setup}
Each part CCP4i2 needs on the server is marked **OK** or **Missing**, with the reason:
- **CCP4i2 app**: the CCP4i2 program, with its version and the server version it needs.
- **ccp4i2 backend**: the server part of CCP4i2, installed once for each CCP4i2 version.
- **Helper**: the small program that starts each person's CCP4i2 as their own account.
- **The helper's settings file**: it must be set up correctly and list this CCP4i2 version.
- **Web server**: the part that serves CCP4i2's pages. It starts the first time someone opens CCP4i2. After a new CCP4i2 version it first unpacks the program, which takes a few minutes.

The permission that lets MFF start servers cannot be checked here. Starting a server proves it.

## Idle stop {#idle-stop}
**Stop a server after this many hours without use (0 = never)**: type a number from 0 to 720 and click **Save**. A server is never stopped while one of its jobs is queued or running.

## Settings in core's .env {#env-settings}
Each setting the module reads from the server's configuration, shown as **set** or **not set**. The values themselves are not shown. The person who installs MFF sets them.

## Running servers {#running-servers}
Everyone's CCP4i2 server: the person, its state, version, start time and last use. You can sort every column.
- **Stop** stops that person's server. Their jobs keep running, and their server starts again when they next open CCP4i2.

## If something is Missing {#missing}
How to install and update CCP4i2 is in the module's README and the facility's own install notes. Ask the person who installs MFF.
