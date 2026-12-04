## common
- project: The MFF project. You get one CCP4i2 project of your own for each MFF project.

## ccp4i2
- open_own_tab: Opens this CCP4i2 in a separate browser tab, at the page you are on. Use it for the 3D viewer outside Chrome and Edge.
- moorhen_notice: The Moorhen 3D viewer needs CCP4i2 in its own tab in this browser. Chrome and Edge run it inside MFF.
- starting: Your own CCP4i2 server is starting. The first start sets up your CCP4i2 database and can take a minute.
- read_only_notice: No CCP4i2 project is made for read-only, archived or template projects. Your other CCP4i2 projects are still there.
- server_state: running, starting, stopped or error. An error shows its reason next to it.
- version: The CCP4i2 version the facility runs, and the version of its server part.
- started: When your CCP4i2 server last started.
- last_used: When you last used your CCP4i2. It stops by itself after a set time without use.
- start: Starts your CCP4i2 server. Opening the CCP4i2 sub-tab starts it for you anyway.
- stop: Stops your CCP4i2 server. Running jobs carry on; you see their progress again when it runs.
- log: What your CCP4i2 server wrote. Send it to facility staff when CCP4i2 does not start.
- setup_checks (staff): Each part CCP4i2 needs on the server, OK or Missing with the reason.
- idle_hours (staff): Hours without use before a server stops by itself, 0 to 720. 0 means never. Never while a job runs.
- env_keys (staff): The module's settings in core's .env, shown as set or not set. Values are not shown.
- servers_person (staff): The MFF user whose CCP4i2 server this is.
- servers_state (staff): running, starting or error.
- servers_version (staff): The CCP4i2 server version that person's server runs.
- servers_started (staff): When that server started.
- servers_last_used (staff): When that person last used CCP4i2.
- servers_stop (staff): Stops that person's server. Their jobs keep running.
