# CMP_Notes

![](https://i.imgur.com/kC6GNGB.png)

This script allows scripters to display notifications/notes easily on the overlay (see [OverlayTextSet](https://github.com/reyandme/kam_remake/wiki/MissionScriptsDynamicActions)). When adding notes the system makes sure that the note count never goes beyond a set number. The oldest note will automatically be removed when a note is added while the note count already hits the cap. Notes are also periodically removed from oldest to newest with set time intervals.

This component script is of no use without another script that makes use of it, and as such does not support any commands. When a script needs to add a note you can make use of the `AddNote(aPlayer, aText)` function.

Some functions have a "manual" version which does not update the overlay automatically after you call the function. Instead you need to update the overlay manually using the `UpdateOverlay(aPlayer)` function. This can useful for improving performance when adding/removing multiple notes in a single tick. Updating the overlay is an expensive process and without the manual versions you would have to update it for every note you add/remove.

## Functions

Function | Description | Parameters&nbsp;&nbsp;&nbsp;| Returns
--- | --- | --- | ---
AddNote | <sub>Adds a note to the specified player. When you set -1 as the player it will add the note to all the players.</sub> | <sub>aPlayer : Integer<br/> aText : AnsiString</sub>
AddNoteManual | <sub>Same as AddNote(), but it doesn't update the overlay automatically, which needs to be done manually by using UpdateOverlay().</sub> | <sub>aPlayer : Integer<br/> aText : AnsiString</sub>
RemoveNote | <sub>Removes the oldest currently active note for the specified player. When you set -1 as the player it will remove the oldest note of all the players.</sub> | <sub>aPlayer : Integer</sub>
RemoveNoteManual | <sub>Same as RemoveNote(), but it doesn't update the overlay automatically, which needs to be done manually by using UpdateOverlay().</sub> | <sub>aPlayer : Integer</sub>
SetOverlayText | <sub>Sets what text should be displayed above the notes in the overlay as a header.</sub> | <sub>aPlayer : Integer<br/> aText : AnsiString</sub>
SetOverlayTextManual | <sub>Same as SetOverlayText(), but it doesn't update the overlay automatically, which needs to be done manually by using UpdateOverlay().</sub> | <sub>aPlayer : Integer<br/> aText : AnsiString</sub>
UpdateOverlay | <sub>Updates the overlay to make sure that the newest notes and header data is being displayed. This function should only be called in conjunction with "Manual" functions.</sub>