## common
- refresh: Reads the machines again now. Nothing on them is changed.

## summary
- status: OK, WARNING, CRITICAL, DOWN, UNKNOWN or SHUT DOWN. A machine takes the colour of its worst check.
- group: The kind of machine: server, GPU node, storage, workstation, switch or other.
- reason: Why the light is not OK.
- cpu: How busy the processors are. Above 100% means more work is waiting than there are processor threads.
- memory: Share of the working memory in use.
- diskOs: How full the system discs are.
- diskCache: How full the discs for temporary files are.
- diskData: How full the data storage is. It is shown but never raises a warning.
- gpu: Number of graphics cards and how busy the busiest one is.
- updates: Number of software updates waiting to be installed.
- reboot: Whether the machine needs a restart to finish an update.
- uptime: Time since the machine was last started.
- speed: Speed of the network connection Fleet uses to reach the machine.
- read: When the values shown were read.

## machine
- light: The traffic light of this check.
- collect_now: Reads the machine's hardware details again. Nothing on it is changed.
- reboot_name: Type the machine's name exactly, so that the wrong machine is not restarted.
- status: Running, Succeeded, Failed, Refused or Result unknown.
- exit: A number from the command. 0 means it finished without an error.
- account: An account on that machine that is allowed to administer it. This is not your MFF login.
- password: The password of that account on the machine. It is not saved.
- root_password: Only needed if the account is not allowed to administer the machine by itself.

## log
- status: Running, Succeeded, Failed, Refused or Result unknown.
- exit: A number from the command. 0 means it finished without an error.

## settings
- name: The machine's name.
- nickname: A friendlier name, shown with the machine's real name.
- address: The network address or name Fleet uses to reach the machine.
- os: What the machine is. Fleet only logs in to Linux machines.
- group: The section the machine is listed under on the Summary.
- network: Which of the facility's networks the machine is on.
- expectedHostname: The name the machine should report. Leave empty if it is the same as the name.
- muninAddress: Only if the usage monitoring answers at another address than the machine.
- muninName: Only if the usage graphs are kept under another name.
- nfsExports: The shared folders this storage device offers. Leave empty to use those the Linux machines use.
- uncheckedNote: Say why nobody has checked this entry yet. Such a machine is never shown red while it answers.
- checked: Whether a person has checked this entry.
- notes: Shown to the person confirming an action, so write warnings here.
- hasNvidia: Tick if the machine has an NVIDIA graphics card, so that a missing one is noticed.
- enabled: Untick to stop checking the machine.
- shutDown: Tick for a machine that is off on purpose. It is grey, not checked and has no buttons.
- verification: Whether Fleet has confirmed this is the right machine. Its buttons stay off until then.
