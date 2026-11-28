# RapiTwist

A visual seal-twisting tracker for paladins in **WoW Forever (interface 16001)**. Choose two seals and an echo goal for each. Each echo fills a matching segment on the left and right of the character. A blue **HIT** cue stays below the character while the active seal needs another echo. At the goal, the arcs, **SWAP**, and destination name turn mint green toward the lower echo goal or coral toward the higher goal. With equal goals, coral means return to First. Right-click the minimap button to position both arcs together.

## Set up your pair

1. Open the minimap button or type `/rapitwist`.
2. Click the seal name in **First** or **Second** to cycle through choices. Picking the other slot's seal exchanges the pair. Click **Echo goal** in each row to cycle through one, two or three stacks.
3. Choose **Apply and reload UI** outside combat. Closing the panel discards pending seal edits.

Command, Righteousness, Fury, Justice, Light and Wisdom use the player's native echo auras. Crusader and Martyrdom display their active state with **Manual** timing. Empty segments are dim slate. Earned echoes are cyan in the first slot and violet in the second. Upgrading to the side-arc layout centers the tracker once. The default pair is Command at three echoes and Righteousness at one.

## Installation

Download [RapiTwist-1.7.1.zip](https://github.com/ivorapi/sealtwist/releases/download/v1.7.1/RapiTwist-1.7.1.zip). Extract the `RapiTwist` folder into `World of Warcraft/_forever_/Interface/AddOns/`. Enable RapiTwist in the addon list. Use `/reload` after updating from 1.3.0.

When upgrading from SealTwist Visual 1.2.x, close WoW and move the old `SealTwistVisual` addon folder out of `Interface/AddOns`. To keep its settings, copy `WTF/Account/<account>/SavedVariables/SealTwistVisual.lua` to `RapiTwist.lua` in the same directory and rename the initial variable from `SealTwistVisualDB` to `RapiTwistDB`. Keep your existing RapiTwist settings file if present.

## Controls

Right-click the minimap button to move the tracker outside combat. Drag the minimap button to reposition it. The settings panel includes size, opacity and visibility controls. [All commands](RapiTwist/README.txt)

## Development

The addon uses Blizzard's native aura containers. The Lua tests simulate the client and exercise seal selection, stack thresholds, alerts and positioning. From the repository root, using Node.js 22, npm and PowerShell 7:

```sh
npm ci
npm test
pwsh -File scripts/package.ps1
```

The installable ZIP is written to `dist/`. [Changelog](CHANGELOG.md) · [MIT license](LICENSE)

Outside combat, hover the center of the macro button and enter /st glow. A click-through glow marks this position only when the active seal reaches its echo goal. Repeat after moving the button. Use /st glow off to remove it.

The HUD displays the remaining duration of the active seal. Outside combat, /st sync Seals updates the plain two-seal macro named Seals in place. The sequence restarts after 30 seconds without pressing the macro. Hold Shift while pressing it to restart early, provided the modified key is available. The macro timeout is independent of the aura timer.
