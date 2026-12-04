## common
- simulated: A practice microscope. Nothing you send reaches the real instrument.

## temcontrol
- connection: Green: connected and online. Amber: the microscope program is offline. Red: no connection. Grey: not set up yet.
- instrument: The name of the microscope MFF is connected to.
- control: Who has remote control now: you, someone else, the person at the microscope, or nobody.
- take_control: Gives you remote control, if nobody has it. Only one person at a time can have it.
- release_control: Gives control up so someone else can use the microscope. Leaving the page or signing out does this too.
- idle_warning: After 10 minutes without use your control is no longer renewed. Move the mouse to keep it.
- command: The commands the microscope offers. Under the arguments you see what it does and whether it needs control.
- arguments: The command's arguments as JSON, for example {"value": 5000}. Leave empty for none. Kept per command until sent.
- send: Sends the command once. It is grey, with the reason next to it, while the command cannot be sent.
- show: Which kinds of entries the list shows. The default hides the state snapshots that come every few seconds.
- search: Finds entries by type, command or details.
- time: When the entry arrived. Entries from earlier days show the date too.
- seq: The order in which entries arrived.
- type: command, reply, event, state, agent (the microscope program connecting) or lease (a change of control).
- command_column: The command name and its number, the same on every entry of that command.
- details: A one-line summary. Press Show to read the whole entry.
- entry: Opens or closes the whole entry.
