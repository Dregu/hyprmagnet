# hyprmagnet

Hyprland plugin with some smart mouse hooks, for Hyprland 0.53+.

1. move mouse events from just outside a tiled window (i.e. from outer gaps and borders) to just inside the window, to click browser tabs and scrollbars without having to aim inside the window
2. smarter warp to nearby monitors when bonking non-intersecting monitor edges

```
┌─────────────────────────────────────────────────────────┬──────────────────────────────┐
│            1. you can click up here (the gap)           │                              │
│    ┌───────────┬───────────┬───────────┬───────────┐    │                              │
│    │  browser  │  tab      │ another   │ one       │    │  even if your other monitor  │
│    ├───────────┴───────────┴───────────┴───────────┤    │     is way up over there     │
│    │     ^ even though the tabs are down here      │    │                              │
│    │                                               │    │→ to get here                 │
│    │                                               │    ├──────────────────────────────┘
│    │                                               │    │
│    │                                               │    │
│    └───────────────────────────────────────────────┘    │
│                             2. or move your mouse here →│
└─────────────────────────────────────────────────────────┘
```

```lua
-- (1) Magnetic gaps are enabled per window with dynamic tag magnet
hl.window_rule{ match = { class = 'firefox|codium' }, tag = '+magnet' }

hl.config{
  plugin = {
    magnet = {
      edge  = 'tr', -- (1) Window edges to enable on, any combo of t/b/l/r (default: t)
      pad   = 3,    -- Pad inside the window if your tabs aren't quite at the edge (default: 0)

      warp  = 'ig', -- (2) Warp flags when bonking monitor edges, any combo of i/g/r (default: none)
                    -- i: warp to nearest intersection
                    -- g: cross gaps in monitor layout
                    -- r: warp over monitor reserved areas
                    -- Order matters; ig prefers intersecting monitors and gi prefers gaps
      delay = 50    -- Cooldown between monitor warps, ms (default: 50)
    }
  }
}
```
