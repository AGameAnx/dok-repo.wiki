# Usage
This page explains how to use the mods features.

## Commands
Use commands in a multiplayer lobby once everyone has joined the lobby (calling any of the these commands with `<name>` being `none` will clear the layout or patch.)

| Command                    | Description
| -------------------------- | -----------------------
| **/layout &lt;name&gt;**   | load a map layout from the More Maps repository called &lt;name&gt;
| **/l &lt;name&gt;**        | alias for **/layout &lt;name&gt;**
| **/layoutpb &lt;name&gt;** | load a specific map layout from `https://pastebin.com/raw/<name>`
| **/l &lt;name&gt;**        | alias for **/lpb &lt;name&gt;**
| **/patch &lt;name&gt;**    | load a patch from the More Maps repository called <name>
| **/p &lt;name&gt;**        | alias for **/patch &lt;name&gt;**
| **/patchpb &lt;name&gt;**  | load a specific subsystem patch from `https://pastebin.com/raw/<name>`
| **/ppb &lt;name&gt;**      | alias for **/patchpb &lt;name&gt;**
| **/bundle &lt;name&gt;**   | alias for **/l &lt;name&gt; /p &lt;name&gt;**
| **/b &lt;name&gt;**        | alias for **/bundle &lt;name&gt;**
| **/clear**                 | clear both the layout and patch data
| **/zoom**                  | see how much extra zoom all players in the lobby have
| **/check**                 | see what version, layout and patch all players in the lobby have
| **/c**                     | alias for **/check**
| **/praise**                | praise the great maker
| **/repo**                  | show the list of existing layouts and patches
| **/layouts**               | show the list of existing layouts
| **/ls**                    | alias for **/layouts**
| **/patches**               | show the list of exiting patches
| **/ps**                    | alias for **/patches**
| **/help**                  | show the help page

## Settings
__Zoom:__
The value in `Data/Managed/settings/zoom.txt` is the amount to increase the max zoom by. 
The default is 0 meaning your zoom is the same as vanilla. For reference, your vanilla max zoom is 1500.
You have to restart the game to update this setting.

__Enemy Sensors:__
`Data/Managed/settings/enemy-sensors.txt` either turns on or off the red enemy sensors. Must say `on` to turn them on, anything else will turn them off. If you get pink sensors everywhere, change this to `off`.
The default for Mac is `off` since its most common on Mac. `on` is default for PC.
You have to restart the game to update this setting.

## Replays
To share replays, share the `.dokreplay` and the `.dokreplayx` file with the same name.
The `.dokreplayx` file contains the layout and patch used on the map so that replays have the required information to work.

## Map Names
Map names now have the format of `<map name> [<min players>,<max players>]`.
For example, `Kalash Site [2,6]` means that the map can be played with any number between 2 and 6 players.
The map will change depending in the number of players so that you may play a 1v1, 2v2 or 3v3 without having extra resource patches (unless there are uneven teams).
Team mode maps may only know if a 1v1, 2v2 or 3v3 is being played whereas a FFA map knows the exact number of players.
If, for example, a 3v1 is played a team mode map will see it as a 3v3 hence the player on their own still gets 3 player's patches.
