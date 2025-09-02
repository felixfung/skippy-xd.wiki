The skippy-xd config file offers many customization options for your use.

The default location for the config file is `~/.config/skippy-xd/skippy-xd.rc`. This can be changed, see next section.

Youtube video provides a walkthrough of the config file:

[![Skippy-xd config file!](https://img.youtube.com/vi/Ct2pEx551TQ/mqdefault.jpg)](https://youtu.be/Ct2pEx551TQ)

HOWEVER, THIS WIKI IS MORE UP TO DATE THAN THE YOUTUBE VIDEO!

# Config file reloading

Starting version 0.6.0, skippy-xd allows reloading the config file, and starting version 0.9.0, skippy-xd allows reloading the config file with a new path!

Use the `--config` and `--config-reload` command line options to specify the config file path, as follows:

- When used with `--start-daemon` option, the daemon reads the config file from the specified path
- When `skippy-xd --config config_path` is invoked, it tells the daemon to reload the config file at the new path
- When `skippy-xd --config-reload` is invoked, it tells the daemon to reload the config file at the existing path
- `skippy-xd --config` and `skippy-xd --config-reload` may be used in conjunction with skippy-xd invocation to achieve immediate effect, e.g. `skippy-xd --config config_path --expose`.

# Sample config file

```
# Copy this to ~/.config/skippy-xd/skippy-xd.rc and edit it to your liking
#
# File Syntax:
# Comments must be on their own seperate lines that start with a #
#
# Colors can be anything XAllocNamedColor can handle
# (Like "black" or "#000000")
#
# Fonts are Xft font descriptions
#
# Booleans are "true" or anything but "true" (-> false)
#
# Opacity is an integer in the range of 0-255
#

# To reload system config options, stop and then start new skippy daemon
# All other config options can be reloaded on the fly
# With skippy-xd --config or skippy-xd --config-reload

[system]

# When focus is stolen off skippy-xd
# E.g. a window is newly created during skippy-xd activation
# Focus back on skippy-xd
enforceFocus = true

# File path for client-to-daemon communication
daemonPath = /tmp/skippy-xd-fifo

# File path for daemon-to-client communication
clientPath = /tmp/skippy-xd-fofi

# Frequency to update pixmaps
updateFreq = 60.0

# This queries the list of windows
# Depending on your window manager, you may want to choose between
# XQueryTree, _NET_CLIENT_LIST, _WIN_CLIENT_LIST
# If you see missing windows, extra windows, or even crashes,
# Try a different option
clientList = _NET_CLIENT_LIST

# When compositors such as picom are not used
# Turn on pseudo-transparency
pseudoTrans = true

[layout]

# xd: row-to-row layout
# cosmos: position preserving layout
switchLayout = xd
exposeLayout = cosmos

# Wait time before displaying switch previews
# Set = 0 to veto live previews completely
switchWaitDuration = 100

# Enable to cycle through all virtual desktops
switchCycleDesktops = false
exposeCycleDesktops = false

# Relative minimal distance between windows
distance = 50

# Whether to show the window bigger than its original size
allowUpscale = false

[display]

# Set = 0 to switch off animations
animationDuration = 200

# Animation refresh rate in fps
animationRefresh = 60

# Background when skippy-xd is activated
# To display background wallpaper:
#   background = /home/richard/screenshots/256.png
# For tinted background:
#   background = #00000055
# For transparent background:
#   background = None
background = #00000055

# During paging, do not apply background to individual desktops
preservePages = true

# Reposition the mouse cursor per focus updates
movePointer = false

# Whether to display window frames
includeFrame = true

# Show window previews with rounded corners
cornerRadius = 0

# Icons on live previews
icon = true
iconPlace = left left
iconSize = 48

# Windows that were never shown before
[filler]
tint = #333333
iconPlace = mid mid
iconSize = 48

# Windows that are not filler, highlight, shadow, multiselect
[normal]
tint = black
tintOpacity = 0
opacity = 255

# Currently highlighted window
[highlight]
tint = #444444
tintOpacity = 50
opacity = 255

# Unmapped windows: minimized, shaded, not in current virtual desktop
[shadow]
tint = #040404
tintOpacity = 0
opacity = 160

# Highlighted in multi-select mode
[multiselect]
tint = #3376BB
tintOpacity = 50
opacity = 255

# Windows of type _NET_WM_WINDOW_TYPE_DOCK
[panel]
show = true
backgroundTinting = true
reserveSpace = true

# Windows of type _NET_WM_WINDOW_TYPE_DESKTOP
[desktop]
show = true
backgroundTinting = true

# Label per display window
[label]
show = true
option = windowClass
offsetX = 0
offsetY = -5
width = 0.8
border = #0e0e0e
background = #202020
backgroundHighlight = #666666
opacity = 128
text = white
textShadow = black
font = fixed-11:weight=bold

[filter]

# Filter windows by Xinerama monitor
showOnlyCurrentMonitor = false

# Display only windows on the current XScreen
showOnlyCurrentScreen = true

# Choose whether to show shadow windows:
# Windows that are minimized, shaded, or on other virtual desktops
showShadow = true

# Choose whether to always display sticky windows
# Switch shows sticky windows regardless of configuration
showSticky = true

# Whether to limit window select on current virtual desktop
switchShowAllDesktops = false
exposeShowAllDesktops = false

# When false, filter logic will be reset per invocation
persistentFiltering = false

[bindings]

# After this time, pivot "locks" into toggle mode
# And the pivot key no longer needs to be held
# Set to 0 to disable pivot locking
pivotLockingTime = 0

# key* = is a list of valid XWindows KeySym identifiers,
# Case sensitive and <space> seperated list.
# Run the program 'xev' to find them.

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

# Mouse button bindings, options include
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

If you see that skippy-xd is displaying windows that you do not expect to see, or that skippy-xd is missing windows, or the z-order is wrong, or even crashes, please try `XQueryTree`, `_NET_CLIENT_LIST`, or `_WIN_CLIENT_LIST`.

Please see https://github.com/felixfung/skippy-xd/wiki/Adoption#compatible-desktop-environmentswindow-managers for known solutions in your environment.

## Pseudo transparency

If you use standalone X compositors such as picom, skippy-xd can use these compositors to handle transparency. Otherwise, turn on pseudoTrans option for pseudo transparency.

In general, pseudo transparency consumes less resources and gives smoother skippy-xd animation, whereas real transparency offered by picom or similar may offer more visual cues during animation.

Some compositors, e.g. KDE compositor, are not compatible with skippy-xd transparency and requires using pseudo transparency.

## Layout

Control the windowing layout for switch and expose with `switchLayout` and `exposeLayout`.

For switch, when switch layout is `xd` (default), there is no animation; when switch layout is `cosmos`, there is animation.

For expose, there is always animation.

For paging, there is no option for layout.

For switch, the time for live preview to show is controlled by `switchWaitDuration`. Turn off live preview entirely by setting it to 0.

When `switchCycleDesktops` or `exposeCycleDesktops` are true, switch or expose would cycle through virtual desktops.

## Display

With `animationRefresh`, you can control the animation FPS.

With `animationDuration`, you can control the animation speed, in milliseconds.

`Background` option allows you to control the background when skippy-xd is activated. You have option to choose a wallpaper, tint (default), or leaving the background unchanged.

## Filler/Normal/Highlight/Shadow/Multiselect

Display options for different windows.

Highlighted windows are the one to he selected.

Shadow windows are those that are "unmapped": those that are minimized, shaded, or on different virtual desktops, as managed by your window manager.

Filler windows are those never seen since the start of skippy-xd daemon, and are displayed as boxes with icons.

All other windows are normal.

Starting version 0.10.2, the multi-select command parameter option allows selecting multiple windows, allowing extensive scripting possibilities. The `multiselect` config section controls the appearance of the multi-selected windows.

## Panel and desktop windows

Starting version 0.8.0, skippy-xd can show panels, of type `_NET_WM_WINDOW_TYPE_DOCK`, controlled in the `panel` section.

And starting version 0.9.0, desktop windows of type `_NET_WM_WINDOW_TYPE_DESKTOP` can be shown, controlled in the `desktop` section.

You may tint these windows with the `backgroundTinting` option, to be use in conjunction with the `background`, so that they are tinted together with the background.

For panels, setting `reserveSpace = true` would constrain the active desktop geometry within the panels. Desktop windows do not offer this option.

## Label

Previously called "tooltip", it is renamed as "label".

Starting version 0.8.0, skippy-xd supports label to show the window name of all displayed window.

Starting version 0.10.3, label has option to display window class or window title.

## Filtering

skipy-xd has the ability to filter which windows to display for windows selection.

Possibilities include filtering through monitors, virtual desktops, window status, window class.

When you apply filters, enabling `exposeShowAllDesktops` may become valuable for your use case. This is particularly true if you are invoking skippy-xd through your custom script.

By default, the filtering is reversed after each invocation. To keep the filter persistent, enable the `filter/persistentFiltering` config option.

## Bindings

Configure keyboard keys to change highlighted windows (e.g. highlight the window left of current one), as well as mouse click actions (e.g. select that window).

Multiple key entries can be set up for each action, separated by space ` `.

See the sample config file on valid key options and modifiers. Alternatively use `xev` program for valid key options and modifiers. This is case sensitive.
