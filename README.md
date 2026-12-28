# Drag Afterimage Trail

![Drag Afterimage Trail preview](preview.png)

A Windhawk mod that leaves a fading afterimage trail behind icons, files and other drag images while they are dragged, matching the Pointer Afterimage Motion Blur trail.

## Features

- Captures the real drag picture and draws fading copies along its recent path.
- Works across the desktop, File Explorer, RustyFiles and any other app that uses the Windows drag image helper (Discord, browsers, etc.).
- Optionally hides the real dragged item during very fast movement and shows the trail with a crisp copy of the item in its place, then restores the real item when you slow down or stop.
- Uses cursor sampling between drag-image updates so targets that refresh their drag window slowly still get a smooth trail.
- Includes trail opacity and trail length settings matching the pointer trail.

## Settings

| Setting | Default | Description |
|---|---:|---|
| Trail opacity (%) | 97 | 1-100. How solid the afterimage is right behind the dragged item. |
| Trail length (ms) | 50 | 10-300. How far back in time the afterimage trail reaches. |
| Hide the real dragged item when moving very fast | On | Hides the real drag image while moving fast and shows it again when slowing down or stopping. |
| Hide above speed (cm/s) | 30 | 0-300. 0 hides the item as soon as it starts moving. |

## Installation

1. Install [Windhawk](https://windhawk.net).
2. Open the Windhawk mod catalog and search for **Drag Afterimage Trail**, or open its mod page: <https://windhawk.net/mods/drag-afterimage-trail>.
3. If the mod is not yet visible in the regular catalog, this version is available as a Windhawk external mod from [PR #9103](https://github.com/ramensoftware/windhawk-mods/pull/9103). Use Windhawk 2.0 beta 1 or newer and enable **Show external mods** in Windhawk settings.

The mod source is the single file `drag-afterimage-trail.wh.cpp` in this repository.

## Notes

- Windhawk submission: <https://github.com/ramensoftware/windhawk-mods/pull/9103>
- Latest source version: **0.3.1**

## Credits

Created by NovaTweaking: <https://linktr.ee/NovaTweaking>

Rendering approach adapted from Pointer Afterimage Motion Blur by sidlikesgrapess:
<https://github.com/sidlikesgrapess/CursorMotionBlur>

## License

MIT - see [LICENSE](LICENSE).
