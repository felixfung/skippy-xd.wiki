Youtube video provides a walkthrough of the config file: https://youtu.be/lS33Z2s8xrs

# Basic app usage

This is some hard-coded differences between the 3 app metaphors:

behaviour | switch | expose | paging
-- | -- | -- | --
layout | always XD | user config | always grid
prev/next ordering | always row-row | always column-column | always row-row
animation | never animation | user config | user config
virtual desktop filtering | user config | user config | all desktops

# Sample config file

```
# Copy this to ~/.config/skippy-xd/skippy-xd.rc and edit it to your liking
#
# File Syntax:
# Comments must be on their own seperate lines that start with a #
#
# colors can be anything XAllocNamedColor can handle
# (like "black" or "#000000")
#
# fonts are Xft font descriptions
#
# booleans are "true" or anything but "true" (-> false)
#
# opacity is an integer in the range of 0-255
#

# For system config options, stop and then start new skippy daemon
# To reload config options
# All other config options can be reloaded on the fly
# With skippy-xd --config-reload

[system]

# File path of skippy-xd pipe daemon communication
pipePath = /tmp/skippy-xd-fifo

# Frequency to update pixmaps
updateFreq = 60.0

# This queries the list of windows
# Depending on your window manager, you may want to choose between
# XQueryTree, _NET_CLIENT_LIST, _WIN_CLIENT_LIST
# If you see missing windows, or windows that you did not expect,
# Try a different option
clientList = XQueryTree

# when compositors such as picom are not used
# turn on pseudo-transparency
pseudoTrans = true

[layout]

# Wait time before displaying switch previews
switchWaitDuration = 100

# Set = 0 to switch off animations
# For switch, there is never animation
animationDuration = 200

# Relative minimal distance between windows
distance = 50

# exposeLayout=xd uses the same layout as switcher, maximizing screen estate
# exposeLayout=boxy tends to preserve window positions, thus guiding the eye more
exposeLayout = boxy

# Whether to show the window bigger than its original size
allowUpscale = false

[filter]

# in multi-monitor setting, whether to filter windows by monitor
showOnlyCurrentMonitor = false

# Choose whether to show shadow windows:
# windows that are minimized, shaded, or on other virtual desktops
showShadow = true

# For switch and expose,
# Whether to limit window select on current virtual desktop
# Or allow window selection on all virtual desktops
# Paging always show all desktops
switchShowAllDesktops = false
exposeShowAllDesktops = false

[display]

# Shows _NET_WM_WINDOW_TYPE_DESKTOP windows
# which are usually wallpaper/background related
showDesktop = true

# Background when skippy-xd is activated
# To display background wallpaper:
#   background = /home/richard/screenshots/256.png
# For tinted background:
#   background = #00000055
# For transparent background:
#   background = None
background = #00000055

# During paging mode, preserve original desktop appearance
# From the background being applied
preservePages = true

# Move the mouse cursor when skippy is activated
movePointer = false

# Whether to display window frames
includeFrame = true

# Show window previews with rounded corners,
# with corner radius in pixels
cornerRadius = 5

# Icon parameters
showIconsOnThumbnails = true
preferredIconSize = 48

# Box display when live preview is not available
# Format: [left|mid|right] [left|mid|right] [COLOR|#FFFFFFFF]
iconFillSpec = mid mid #333333
# Box display when live preview is not available, and icon is not available
# Format: [COLOR|#FFFFFFFF]
fillSpec = #333333

[normal]
tint = black
tintOpacity = 0
opacity = 255

[highlight]
tint = #444444
tintOpacity = 50
opacity = 255

[shadow]
tint = #040404
tintOpacity = 0
opacity = 160

[panel]
show = true
backgroundTinting = true
allowOverlap = true

[tooltip]
show = true
showDesktop = false
showMonitor = false
offsetX = 0
offsetY = -5
width = 0.8
border = #ffffff
background = #404040
opacity = 128
text = #ffffff
textShadow = black
font = fixed-11:weight=bold

[bindings]

# key* = is a list of valid XWindows KeySym identifiers, case
# sensitive and <space> seperated list. Run the program 'xev' to find them.

keysUp = Up
keysDown = Down
keysLeft = Left
keysRight = Right

keysSelect = Return space
keysCancel = Escape
keysNext = n
keysPrev = p

keysIconify = 1
keysShade = 2
keysClose = 3

# The "pivot" keys are the Alt in Alt-Tab
# The key has to be held for skippy-xd to activate
# And when the key is released, skippy-xd selects the highlighted window.
# If there are no entries to the pivot key,
# The behaviour is to toggle skippy-xd activation
# And no keys need to be held or released
keysPivotSwitch = Alt_L
keysPivotExpose = 
keysPivotPaging = 

# mouse button bindings, options include
# "no": do nothing
# "focus": select window
# "iconify": minimize window
# "shade-ewmh": toggle window shade
# "close-icccm": close window with ICCCM method
# "close-ewmh": lcose window with EWMH method
# "destroy": forcefully destroy window
# "keysPrev": focus on previous window
# "keysNext": focus on next window

miwMouse1 = focus
miwMouse2 = close-ewmh
miwMouse3 = iconify
miwMouse4 = keysNext
miwMouse5 = keysPrev
```

## Client List

This option specifies how/what skippy-xd queries xlib or the window manager, regarding the list of windows, in order of z-order.

If you see that skippy-xd is displaying windows that you do not expect to see, or that skippy-xd is missing windows, or the z-order is wrong, please try XQueryTree, _NET_CLIENT_LIST, or _WIN_CLIENT_LIST.

Please see https://github.com/felixfung/skippy-xd/wiki/Adoption#compatible-desktop-environmentswindow-managers for known solutions in your environment.

## Pseudo transparency

If you use standalone X compositors such as picom, skippy-xd can use these compositors to handle transparency. Otherwise, turn on pseudoTrans option for pseudo transparency. Some compositors, e.g. KDE compositor, are not compatible with skippy-xd transparency and requires using pseudo transparency.

## Normal/Highlight/Shadow

Display options for different windows. Highlighted window is the one to he selected. Shadow window are those that are "unmapped": those that are minimized, shaded, or on different virtual desktops, as managed by your window manager.

## Panel

Starting version 0.8.0, skippy-xd can show panels, or docked windows! All windows of type `_NET_WM_WINDOW_TYPE_DOCK` can be shown.

You may tint the panels with `backgroundTinting`, to be use in conjunction with the `background` tinting colour.

By default, the paneled windows may be partially hidden behind other displayed windows. Disable `allowOverlap` so panels would not be hidden.

To show `conky` as a panel (non-desktop) window, set in conky config `own_window_type = 'desktop'`, and execute
```
xprop -id $(xdotool search --class conky) -f _NET_WM_WINDOW_TYPE 32a -set _NET_WM_WINDOW_TYPE _NET_WM_WINDOW_TYPE_DOCK &
```

## Tooltip

Starting version 0.8.0, skippy-xd supports tooltip to show the window name of all displayed window.

For options `showDesktop` and `showMonitor`, there are potential bugs, probably on X11, leading to crash.

## Bindings

Configure keyboard keys to change highlighted windows (e.g. highlight the window left of current one), as well as mouse click actions (e.g. select that window).

Multiple key entries can be set up for each action, separated by space ` `.

See the sample config file on valid key options and modifiers. Alternatively use `xev` program for valid key options and modifiers. This is case sensitive.

# Alt-Tab setup

If you want to set up Alt-Tab to trigger switch (and Shift-Alt-Tab to trigger switch-prev), set up via your environmental hot keys, map `Alt-Tab` to `skippy-xd --switch --next` and `Shift-Alt-Tab` to `skippy-xd --switch --prev`. In the skippy-xd config file, set `keysPivotSwitch` to `Alt_L` (and optionally also `Alt_R`).

Expose and paging can be similar set up (e.g. Super-Tab, Control-Tab, Alt-\`, Alt-1) by binding hot keys with `skippy-xd --expose --next` and `skippy-xd --paging --next` and setting `keysPivotExpose` and `keysPivotPaging`. The `--prev` key can also be set. The feeling of this usage is very different from the toggling usage. Try it out!

# Minimalist shell

You can set up skippy-xd along with your favourite panel(s) to set up your favourite minimalist shell!

To set up, do:

To show `conky` as a panel (non-desktop) window, set in conky config `own_window_type = 'desktop'`, and modify your panel window class to _NET_WM_WINDOW_TYPE_DOCK by executing
```
xprop -id $(xdotool search --class YOUR_PANEL) -f _NET_WM_WINDOW_TYPE 32a -set _NET_WM_WINDOW_TYPE _NET_WM_WINDOW_TYPE_DOCK &
```

Then in the config file, change `panel/allowOverlap` to `false`.

Then, PR https://github.com/felixfung/skippy-xd/pull/127 (work in progress) allows clicking or hovering/typing into the window panel, allowing your minimalist shell.