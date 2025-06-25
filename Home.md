Welcome to the Dexterity wiki! If you have any questions, please reach out in the [discord](https://discord.gg/yx9hUByTzq) server!

# Commands list

Dexterity's main command is /dex, with aliases /d and /dexterity. To access any command, a player first needs to have the `dexterity.command` permission.

Each command can have parameters and flags. Parameters are formatted as `key=value` when typing the command, and a flag is simply typed as-is. For example, to reset the rotation of a display to 20 degrees yaw and 40 degrees pitch, you could use `/d rotate -reset yaw=20 pitch=40`. The order is irrelevant when typing in flags and parameters. If there is a command argument that is typed without the name of a parameter, its position will be used to determine what the value represents. For example, just typing `/d rotate 20` will increase the selection's yaw by 20 degrees, because no other flags or parameters are sent. Flags and parameters are shown in the tab list when you type the command.

| Command & Aliases | Permission | Description | Flags | Parameters |
| - | - | - | - | - |
| /d align | dexterity.command.move | Align the selection to the nearest whole block | `-center`: Align by the selection's center instead of its corner<br>`-x`/`-y`/`-z`: Restrict the alignment to an axis | None |
| /d axis \<show \| set \| off\> | dexterity.command.axis | Show or set the internal axes of a selection (Advanced) | None | None |
| /d clone | dexterity.command.clone | Copy a display or selection and move it elsewhere | `-nofollow`: Do not move the clone with the player<br>`-merge`: Merge the clone to the previous selection when finished | None |
| /d command \<add \| list \| remove\><br>/d cmd | dexterity.command.cmd<br>dexterity.command.cmd.console | Add or remove commands to run when a saved display is clicked | `-player`/`-p`: Have the player run the command<br>`-left_only`/`-l`: Execute only with left-click<br>`-right_only`/`-r`: Execute only with right-click | `permission`: Optional additional permission required by player |
| /d consolidate [material] | dexterity.command.consolidate | Combine adjacent block displays to reduce the number of entities used | None | None |
| /d convert<br>/d conv | dexterity.command.convert | Convert the blocks in the selected region to block displays | None | None |
| /d deconvert<br>/d restore | dexterity.command.deconvert | Convert the selected block displays back into blocks | None | None |
| /d deselect<br>/d desel<br>/d clear | dexterity.command | Clear the selected locations | None | None |
| /d glow \<color\> | dexterity.command.glow | Set the glow color for the selection | None | None |
| /d help<br>/d ? | dexterity.command | Show a list of all commands | None | `page`: Page number |
| /d highlight<br>/d h | dexterity.command.highlight | Temporarily highlight the selection | None | None |
| /d info<br>/d i | dexterity.command | Show the number of entities in selection | `-scale`: Show display's scale data | None |
| /d item | dexterity.command.item | Set the item you are holding to represent the display, where the whole display can be placed like a block. | None | None |
| /d list | dexterity.command.list | Show a list of all saved displays | None | `page`: Page number |
| /d mask \<material\> | dexterity.command | Only select a specified type | `-none`: Disable the mask | None |
| /d merge \<parent\> | dexterity.command.merge | Merge the selection into a saved display | None | None |
| /d move<br>/d m | dexterity.command.move | Translate a display or selection to a new location | `-here`: Teleport to your location<br>`-continuous`: Do not round to the nearest block | `x`/`y`/`z`: Displacement in x, y, or z axis respectively<br>`rx`/`ry`/`rz`: Displacement in direction relative to selection's rotational axes<br>`up`/`east`/`north`/<br>`down`/`west`/`south`: Displacement in cardinal direction respectively |
| /d label \<name\><br>/d save<br>/d name<br>/d rename<br>/d unlabel<br>/d unsave | dexterity.command.label | Label or un-label a display | None | None |
| /d owner<br>/d owners | dexterity.command.owner | List or edit the players that own a display | None | None |
| /d pos1<br>/d pos2 | dexterity.command | Set position 1 or position 2 to your location | None | None |
| /d recenter | dexterity.command.recenter | Set the center of rotation to your location. | `-continuous`: Do not round to the nearest block | None |
| /d redo | dexterity.command | Redo an undone edit | None | `count`: The number of edits to redo |
| /d reload | dexterity.admin | Reload the config and language values | None | None |
| /d remove [label]<br>/d rm | dexterity.command.remove | Delete a display or selection | None | None |
| /d replace \<from\> \<to\><br> /d rep | dexterity.command.replace | Replace a block type in selection | None | None |
| /d rotate \<y\> [pitch] [roll] [yaw] [x] [z]<br>/d r | dexterity.command.rotate | Rotate a display or selection | `-set`: Set to the entered rotation instead of aggregation<br>`-reset`: Reset to zero rotation | `pitch`/`yaw`/`roll`: Rotate around a relative axis in degrees<br>`x`/`y`/`z`: Rotate around an absolute axis in degrees |
| /d scale [size]<br>/d s | dexterity.command.scale | Set the size of the display or selection | `-set`: Reset to the entered scale | `x`/`y`/`z`: Skew the scale for a particular (relative) axis |
| /d schematic \<import\|export><br>/d schem | dexterity.command.schem<br>dexterity.command.schem.import<br>dexterity.command.schem.export | Load or save a pre-built display | `-overwrite`: Replace any existing file when exporting | `author`: Set a username to be credited for the work |
| /d seat<br>/d sittable | dexterity.command.seat | Toggle ability to sit on a saved display | None | `y_offset`: Y axis seat offset from display's center |
| /d select \<label\><br>/d sel | dexterity.command | Select a named display | None | None |
| /d tile [count]<br>/d stack | dexterity.command.tile | Clone a selection a set number of times and arrange each in a line described by x, y, and z. | None | `count`: The number of clones to add to the selection<br>`x`/`y`/`z`: Positional difference for each new clone<br>`rx`/`ry`/`rz`: Positional difference for each clone in the direction relative to selection's rotational axes |
| /d undo<br>/d u | dexterity.command | Undo the last edit | None | `count`: The number of edits to undo |
| /d unsave [display] | dexterity.command.label | Convert a saved display into normal block displays | None | None |
| /d wand<br><img width="600"> | dexterity.command.wand | Get a Dexterity wand that only selects block displays | None | None |

# Permissions

| Permission | Description |
| - | - |
| `dexterity.click` | Required for the engine to calculate whether a player clicked a display (such as if there are commands attached to it) |
| `dexterity.maxvolume.#` | Replace `#` with a number to set a maximum volume or entity count that is lower than the configured maximum limit. |
| `dexterity.nocmddelay` | Exempt from the cooldown on the main /d command |
| `dexterity.select.unowned` | Ability to select or edit a display that the player does not own |
| `dexterity.build` | Ability to place or break a block display and click with the w/e wand. |
| `dexterity.admin` | Access to debug commands, config reload, and other actions for administrators |

# API

Dexterity has a built-in API that can do everything the commands can do and beyond. To get started, access the API instance with:

```
DexterityAPI dexterity = Dexterity.getAPI();
```

Generally, it is recommended to use the in-game commands to build your Dexterity displays, then use `/d label <name>` to give them a name. You can then use `DexterityAPI#getDisplay(String label)` to get a `DexterityDisplay` that you can then manipulate or add animations to. Note that the API is in beta and may have major changes between updates.

See the javadocs [here](https://standardproton.github.io/dexterity_wiki/me/c7dev/dexterity/api/DexterityAPI.html)!

### Debugging Commands: (Warning: There is no /d undo for any of these)

`/d debug:centers`: Temporarily place a marker to show the calculated center of each entity in the selection

`/d debug:testnear`: Test the click functionality by placing a marker at the surface of a block display that you are looking at

`/d debug:kill`: Force-remove block display entities within a radius (Warning: No /d undo)

`/d debug:removetransformation`: Set the translation transformation to zero, different than the convention used by Dexterity (do not use unless you know what you what you are doing - use the command below to recover)

`/d debug:resettransformation`: Restore the transformation convention used by Dexterity. This can be used to set up block displays that were edited/created by other plugins or vanilla commands. This will not change the display visually, but will exchange vanilla transformation rotations for entity yaw/pitch and reset the translation so that each block display is centered.