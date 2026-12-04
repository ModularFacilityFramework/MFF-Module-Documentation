---
title: Tips for fields and columns
audience: all
updated: 04/12/2026
---

## common
- light: The traffic light shows the worst check of the machine. The reason is written next to it.
- refresh: Reads the machine again now. Nothing on the machine is changed.
- sort: Use the two arrows in a column heading to sort the table up or down.

## fleet
- summary.status: OK, WARNING, CRITICAL, DOWN, UNKNOWN or SHUT DOWN.
- summary.group: The kind of machine: server, GPU node, storage, workstation, switch or other.
- summary.reason: Why the light is not OK.
- summary.load: How busy the processors are. Above 100% means more work is waiting than there are processor threads.
- summary.memory: Share of the working memory in use.
- summary.disk_os: How full the system discs are.
- summary.disk_cache: How full the discs for temporary files are.
- summary.disk_data: How full the data storage is. It is shown but never raises a warning.
- summary.gpus: Number of graphics cards and how busy the busiest one is.
- summary.updates: Number of software updates waiting to be installed.
- summary.reboot: Whether the machine needs a restart to finish an update.
- summary.uptime: Time since the machine was last started.
- summary.port_speed: Speed of the network connection Fleet uses to reach the machine.
- summary.read_at: When the values shown were read.
- machine.last_seen: The last time the machine answered.
- machine.collect_now: Reads the machine's hardware details again.
- machine.reboot_name: Type the machine's name exactly, so that the wrong machine is not restarted.
- join.account: An account on that machine that is allowed to administer it. This is not your MFF login.
- join.password: The password of that account on the machine. It is not saved.
- join.root_password: Only needed if the account is not allowed to administer the machine by itself.
- log.exit_code: A number from the command. 0 means it finished without an error.
- log.result: Running, Succeeded, Failed, Refused or Result unknown.
- settings.nickname: A friendlier name, shown with the machine's real name.
- settings.address: The network address or name Fleet uses to reach the machine.
- settings.type: What the machine is. Fleet only logs in to Linux machines.
- settings.section: The group the machine is listed under on the Summary.
- settings.expected_hostname: The name the machine should report. Leave empty if it is the same as the name.
- settings.not_checked: Say why nobody has checked this entry yet. Such a machine is never shown red while it answers.
- settings.notes: Shown to the person confirming an action, so write warnings here.
- settings.monitored: Untick to stop checking the machine.
- settings.shut_down: Tick for a machine that is off on purpose. It is grey, not checked and has no buttons.
