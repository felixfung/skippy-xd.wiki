# Basic app usage

This is some hard-coded differences between the 3 app metaphors:

behaviour | switch | expose | paging
-- | -- | -- | --
layout | always XD | user config | always grid
prev/next ordering | always row-row | always column-column | always row-row
animation | never animation | user config | user config
virtual desktop filtering | user config | user config | all desktops

## Pseudo transparency

If you use standalone X compositors such as picom, skippy-xd can use these compositors to handle transparency. Otherwise, turn on pseudoTrans option for pseudo transparency. Some compositors, e.g. KDE compositor, are not compatible with skippy-xd transparency and requires using pseudo transparency.

## Virtual desktop filtering

skippy-xd allows config option on whether to show windows only on current virtual desktop, or on all virtual desktops. For paging, all windows on all virtual desktops are always shown. For switch and expose, `switchShowAllDesktops` and `exposeShowAllDesktops` are config options to enable/disable filtering.

## Layout

For expose, two layouts are available: 

`exposeLayout=xd` uses the same layout as switch, maximizing screen estate.

`exposeLayout=boxy` tends to preserve window positions, thus guiding the eye more.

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

[system]

# File path of skippy-xd pipe daemon communication
pipePath = /tmp/skippy-xd-fifo

# Frequency to update pixmaps
updateFreq = 60.0

# Depending on your window manager, you may want to choose between
# XQueryTree, _NET_CLIENT_LIST, _WIN_CLIENT_LIST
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

# Background picture when skippy-xd is activated
# Picture specification:
#   [WIDTHxHEIGHT] [orig|scale|scalek|tile] [left|mid|right] [left|mid|right]
#   [COLOR|#FFFFFFFF] [PATH]
# Examples:
#   background = 500x400 tile right mid #FF0000 /home/richard/screenshots/256.png
#   background = orig mid mid #FF000080
background =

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

# Display when live preview is not available
fillSpec = orig mid mid #333333
iconFillSpec = orig mid mid #333333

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

[bindings]

# key* = is a list of valid XWindows KeySym identifiers, case
# sensitive and <space> seperated list. Run the program 'xev' to find them.

keysUp = Up w
keysDown = Down s
keysLeft = Left a
keysRight = Right d

keysSelect = Return space
keysCancel = Escape BackSpace x q
keysNext = n f
keysPrev = p b

keysIconify = 1
keysShade = 2
keysClose = 3

keysPivotSwitch = Alt_L
keysPivotExpose = Super_L
keysPivotPaging = Control_L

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

[tooltip]
show = true
offsetX = 0
offsetY = 5
border = #ffffff
background = #404040
opacity = 128
text = #ffffff
textShadow = black
font = fixed-11:weight=bold
```


## General

This section deals with generic configurations, which deals with window filtering, layout, display options.

## Xinerama

Skippy-xd supports multimonitor through xinerama.

## Normal/Highlight/Shadow

Display options for different windows. Highlighted window is the one to he selected. Shadow window are those that are "unmapped": those that are minimized, shaded, or on different virtual desktops, as managed by your window manager.

## Tooltip

Skippy-xd supports tooltip to show the window name of the highlighted window.

## Bindings

Configure keyboard keys to change highlighted windows (e.g. highlight the window left of current one), as well as mouse click actions (e.g. select that window).

Multiple key entries can be set up for each action, separated by space ` `.

See the sample config file on valid key options and modifiers. Alternatively use `xev` program for valid key options and modifiers. This is case sensitive.

## Alt-Tab setup

If you want to set up Alt-Tab to trigger switch (and Shift-Alt-Tab to trigger switch-prev), set up via your environmental hot keys, map `Alt-Tab` to `skippy-xd --switch` and `Shift-Alt-Tab` to `skippy-xd --switch-prev`. In the skippy-xd config file, set `keysPivotSwitch` to `Alt_L` (and optionally also `Alt_R`).