# Draft issue for niri-wm/niri (NOT sent yet)

Title: Dragging a maximized window (overview / interactive move) drops its maximized state as soon as the drag starts

## Description

When a window is maximized (`maximize-window-to-edges` or `maximize-column`) and I start dragging it with the mouse in the overview, it loses its maximized size the moment the drag begins, and it lands in the destination workspace at the default column width. Moving the same window with keyboard actions (`move-window-down-or-to-workspace-down`, `move-column-to-workspace-down`, etc.) keeps the maximized state, so this only happens with drag and drop.

I'd expect either the maximized state to survive the drag, or (if that is intended) for this to be documented.

## Steps to reproduce

1. Open any window (I used `kitty`) in the scrolling layout.
2. Maximize it with `maximize-window-to-edges` (tile size 2016x1224 on my output).
3. Open the overview and start dragging the window.
4. Drop it on another workspace.

## Observed

I polled `niri msg --json windows` every 150 ms while doing it. The tile size changes at the instant the drag starts (`workspace_id` is null while the window is being dragged):

```
 5.6s  ws=1    tile=(2016.0, 1224.0)  maximized
 6.9s  ws=1    tile=(2016.0, 1224.0)  overview opened
 8.5s  ws=None tile=(984.0, 1192.0)   drag started -> already back to the normal column size
 9.2s  ws=6    tile=(984.0, 1192.0)   dropped, stays small
...
25.5s  ws=20   tile=(2016.0, 1224.0)  maximized again, overview open
26.8s  ws=None tile=(984.0, 1192.0)   drag started -> size lost again
28.2s  ws=6    tile=(984.0, 1192.0)   dropped, stays small
```

For comparison, with keyboard actions the tile size stays `2016x1224` / `1984x1192` (`maximize-column`) / `2048x1280` (fullscreen) after moving to another workspace.

## Expected

The maximized state (or at least the size) is kept when the window is dropped in another workspace, like with the keyboard actions.

## Notes

- niri 26.04 (8ed0da4), Arch Linux, eDP at 2560x1600, scale 1.25.
- I did not test real fullscreen with drag, and did not test `Mod` + left click interactive move outside the overview.
- No window rules affect this (only `geometry-corner-radius` and `clip-to-geometry` from a generated include).
