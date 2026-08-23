# App Switcher for Omarchy

macOS-style app switcher overlay for [Omarchy](https://omarchy.org/). Super+Tab shows open apps as icons at the top of the screen. Tab cycles, Shift+Tab goes back, Enter / click / releasing Super focuses that app — including if it lives on another workspace or monitor.

One icon per app class (Chrome is one slot even with several windows). Alt+Tab still cycles windows. Super+Ctrl+Tab still jumps to the former workspace.

Plugin id: `920four.app-switcher` (overlay). Modeled on `omarchy.emojis` / `omarchy.clipboard`.

## Install

```sh
omarchy plugin add https://github.com/920four4/omarchy-app-switcher.git --enable
```

Omarchy's default Super+Tab is **next workspace**. Unbind it, then bind the switcher in `~/.config/hypr/bindings.lua`:

```lua
hl.unbind("SUPER + TAB")
hl.unbind("SUPER + SHIFT + TAB")
o.bind("SUPER + TAB", "App switcher", "omarchy-shell shell summon 920four.app-switcher '{\"action\":\"next\"}'")
o.bind("SUPER + SHIFT + TAB", "App switcher previous", "omarchy-shell shell summon 920four.app-switcher '{\"action\":\"prev\"}'")
```

Hyprland reloads that file on save. If the bind does not take immediately:

```sh
hyprctl reload
hyprctl configerrors
```

Optional recovery hatch if the strip ever sticks on screen:

```lua
o.bind("SUPER + SHIFT + ESCAPE", "Close app switcher", "omarchy-shell shell hide 920four.app-switcher")
```

## Use

| Shortcut | Action |
|---|---|
| Super+Tab | Open switcher / next app |
| Super+Shift+Tab | Previous app |
| Tab / Right | Next while open |
| Shift+Tab / Left | Previous while open |
| Enter, Space, click, or release Super | Focus that app |
| Esc or click the dimmed scrim | Cancel |

## Why focus waits until the overlay closes

The overlay takes exclusive keyboard while open, so Hyprland cannot focus another window until the strip is gone. Enter/click remembers the window, closes the overlay, then runs:

1. focus that monitor
2. focus that workspace
3. focus that window by address (`hl.dsp.focus`)

That is why apps on another workspace or screen still get you there.

## Remove

```sh
omarchy plugin remove 920four.app-switcher
```

That disables the plugin and deletes the git checkout. It does not edit Hyprland binds. If you added the Super+Tab binds yourself, remove them from `~/.config/hypr/bindings.lua` (and restore next/previous workspace if you still want those on Super+Tab).

## External dependencies

No sudo, no install hooks, no extra packages. Uses Omarchy Shell + Hyprland only.

## Files

| File | Role |
|---|---|
| `manifest.json` | Overlay contract (`keepLoaded`) |
| `AppSwitcher.qml` | Icon strip + exclusive keyboard grab |

Not affiliated with Omarchy / Basecamp. Offered as an external plugin so it can be tried without changing Omarchy defaults.
