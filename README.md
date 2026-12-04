# Stick Brawl Studio

A frame-by-frame stick figure fight animator that runs in the browser, on a tablet, phone or computer.
Open `index.html` to use it. There's nothing to install.

## What it does
- **Pose by dragging joints.** Each limb bends around its parent joint. Drag the red hip dot to move a fighter.
- **Easy limbs (IK).** Drag a hand or foot and the elbow or knee bends to follow.
- **Quick poses.** Stand, Guard, Punch, Kick, Block, Jump, Hit, Down and Win, plus flip, spin and copy/paste pose.
- **Fighters.** Add as many as you like. Each has its own color, size, line width and head size, plus a weapon: sword, energy blade, staff or spear.
- **Timeline.** Add, delete and reorder frames. Onion skin shows the previous frame as a ghost.
- **Tweening.** Fill in smooth in-between frames between two poses automatically.
- **Impact effects.** Bursts, comic text (POW!, K.O.!), slashes, dust, speed lines and dizzy stars. Frames can also get camera shake and a white flash.
- **Scenes.** Paper, sky, dusk, night and dojo backgrounds.
- **Export** to an animated GIF or a video (MP4 or WebM).
- **Saving.** Work autosaves in the browser. You can also save and open project files, and undo or redo up to 150 steps.

## Camera and editor zoom
- **Editor zoom** (the + and − buttons on the stage, pinching, or the scroll wheel) only changes your working view, so you can pose small details. Drag an empty spot to pan. **Fit** resets the view.
- **Camera** (Camera tab): set the camera's position, zoom and tilt on each key frame. Between keys it glides with its own easing (Even, Smooth, Speed up, Slow down), or **Cut** jumps straight to the next shot. Playback, the film strip and exports all show the camera's view. Tap the camera icon (or press C) to look through the camera while you work.

## Built around the principles of animation
You pose the **key frames**. The app draws the **in-betweens** from settings in the **Motion** tab, and you can change those settings at any time:
- **Timing:** the number of in-betweens per move, and how long to hold any frame.
- **Slow in & slow out:** Even, Smooth, Speed up, Slow down or Snap, with a spacing chart.
- **Arcs:** bend a fighter's travel path, and turn on motion paths to check every joint.
- **Follow-through & overlap:** hands, feet, head and weapon drag behind the body. One button adds a follow-through and settle after a key.
- **Anticipation:** one button adds a wind-up key before a move.
- **Squash & stretch:** squash or stretch each pose, plus automatic stretch on fast moves.
- **Exaggeration:** push or soften a pose.

## Film strip
- **Sections:** tap **Section** to start a named section at a key frame. Tap a section's header to hide or show it. Press and hold the header (or double-click it) to rename or remove it.
- **Keys only** hides the in-betweens. A label like "+4" on a key counts its hidden in-betweens.
- **Select**, then tap frames to pick several. On a computer you can also Shift-click or Ctrl-click. **Copy**, **Paste**, **Delete** and Ctrl+D (duplicate) work on the picked key frames, and keep their in-betweens and motion settings. Copied frames also paste into other projects.

## Shortcuts
Space plays or pauses. ← and → step through frames. N adds a key frame. P toggles motion paths. C looks through the camera. + and − zoom the editor, and 0 resets it. Ctrl+Z undoes and Ctrl+Shift+Z redoes. Ctrl+C, Ctrl+V and Ctrl+D copy, paste and duplicate frames. Ctrl+A picks every frame and Esc clears the picks. Delete removes the selected effect or the picked frames.

## Releasing an update
Bump `APP_VERSION` in `index.html` and `version` in `version.json` to the same new value. Older copies then show an "Update" bar.
