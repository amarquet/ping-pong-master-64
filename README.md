# Ping Pong Master 64

A table tennis game built to Commodore 64 limits, playable in the browser.

**Play it:** https://amarquet.github.io/ping-pong-master-64/

**Also here: the 3D version**, in the style of the Nintendo 64, with low-polygon players, a moving camera, sampled music and an announcer: https://amarquet.github.io/ping-pong-master-64/n64/

## What it emulates

- 320x200 screen with a border, the 16-colour palette
- Multicolour bitmap graphics: at most 3 colours plus the background in each 4x8 cell
- 8 hardware sprites for the bats, ball and shadow, with sprite priority behind the net
- Three sound voices (pulse, sawtooth, triangle, noise) with a shared filter
- 4-bit sampled speech
- A 50 Hz frame clock

## Controls

| Action | Keys | Mouse |
|---|---|---|
| Move bat | O / P or arrow keys | Move the pointer |
| Step in / back | Q / A | Move the pointer |
| Serve | Space | Click |
| Smash | Hold Space while hitting | Hold the button while hitting |
| Pause | H | |
| Menu | Esc | |
| Reboot | R | |

First to 11, win by two. Serve changes every two points.

The whole game is a single `index.html` with no dependencies.
