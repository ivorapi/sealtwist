RapiTwist 1.7.1 for WoW Forever (interface 16001)

Left-click the minimap button or type /rapitwist to open settings.
Click First or Second's seal name to cycle through the seals. Picking the
other slot's seal exchanges them. Click its echo goal to cycle from 1 to 3.
Choose Apply and reload UI outside combat to save the pair and activate it.
Closing the panel discards unapplied seal changes.

Empty segments are dim slate. Filled segments are cyan for First and violet for Second. Both sides fill together.
HIT is visible only while the active seal needs another echo. At the goal, the arcs, SWAP and destination name turn mint green toward the lower goal
or coral toward the higher goal. With equal goals, coral means return to First. Only the two selected seals appear. Command (3) and Righteousness
(1) are the defaults. Fury, Justice, Light and Wisdom also support echo goals.
Crusader and Martyrdom display their active name with a manual timing label.
A seal that your character has not learned can be selected for later use.

Right-click the minimap button outside combat and drag the tracker to move it.
Drag the minimap button itself to reposition the button.
Use Size and Opacity to adjust the display.

/st or /rapitwist       Open settings.
/st unlock              Move the tracker outside combat.
/st lock                Finish positioning.
/st scale 1.2           Set scale (0.6 to 2).
/st combat              Show only in combat with a selected seal active.
/st always              Also show outside combat with a selected seal active.
/st hide or /st show    Hide or show the tracker.
/st reset               Restore appearance, visibility and position defaults.
/st debug               Print version and tracker status.

Outside combat, hover the center of the macro button and enter /st glow. A click-through glow marks this position only when the active seal reaches its echo goal. Repeat after moving the button. Use /st glow off to remove it.

The HUD displays the remaining duration of the active seal. Outside combat, /st sync Seals updates the plain two-seal macro named Seals in place. The sequence restarts after 30 seconds without pressing the macro. Hold Shift while pressing it to restart early, provided the modified key is available. The macro timeout is independent of the aura timer.
