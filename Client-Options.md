Redstone Multimeter's client-side options can be accessed through the hotkey (defaults to `O`) or through the Mod Menu modmenu. They are stored in `/.minecraft/config/redstone_multimeter/options.txt`. As of [v1.4.0](https://github.com/SpaceWalkerRS/redstone-multimeter-fabric/releases/tag/v1.4) the following options are available:

### Redstone Multimeter
* Numbered Meter Names (default `true`): Add a number at the end of meter names that increments with each meter you add.
* Shifty Meters (default `true`): Use the shift key to control whether a new meter is movable or not.
* Auto Random Ticks (default `true`): Automatically enable the 'random_tick' event type when placing a meter on a block that accepts random ticks.
* Create Group On Join (default `true`): Automatically create a new meter group upon joining a world or server.
* Default Meter Group (default ""): The name of the meter group that is created upon joining a world or server. If this field is left blank your username is used.

### HUD
* Horizontal Screen Position (default `0`): The horizontal position of the HUD on the screen, as a percentage of the screen width.
* Vertical Screen Position (default `0`): The vertical position of the HUD on the screen, as a percantage of the screen height.
* Horizontal Directionality (default `Left-to-Right`): The direction along which the events are drawn.
* Vertical Directionality (default `Top-to-Bottom`): The direction along which meters are listed.
* History (default `60`): The number of ticks displayed in the primary overview.
* Selected Column (default `44`): The column of the main overview that highlights the tick that is selected for showing sub-tick events in the secondary overview.
* Hide Highlight (default `true`): Hide the highlight around the selected tick when the HUD is not paused.
* Pause Indicator (default `false`): Display a little play/pause indicator underneath the HUD.
* Opacity (default `100`)
* Auto Pause (default `true`): Automatically pause the HUD when opening the Multimeter screen.
* Auto Unpause (default `true`): Automatically unpause the HUD when closing the Multimeter screen.

### Log Printer
* Print Old Logs (default `false`): Print old logs when activating the printer.
* Maximum Runtime (default `-1`): The limit of how long the printer can run, in ticks. The printer will automatically stop when reaching this number. Entering a value of -1 will remove the limit entirely.

### Miscellaneous
* Scroll Speed (default `7`): The scroll speed in Redstone Multimeter related GUIs.
* Version Warning (default `true`): Send a warning message in chat when you join a server that has a different version of Redstone Multimeter installed.