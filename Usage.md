# Quickstart

You have installed skippy-xd! Simply run `skippy-xd` to activate window picker:

```skippy-xd```

You will see that the windows fly out until they do not overlap. This is the "expose" mode. You can then select the window of choice with mouse and/or keyboard.

# Daemon mode

You might also see gray boxes perhaps with icons, rather than window previews. That is because these windows are "unmapped": your window might be minimized, shaded, or on a different virtual desktop, and your window manager throws away the window graphics as optimization. As compensation, skippy draws a box, and its icon if available, as marker for each of these windows.

By invoking skippy in daemon mode, we can do something better: when skippy is in daemon mode, it keeps track of all windows, and even if the window manager unmaps a window, skippy would keep the latest snapshot of that window, and display that instead of a gray box. To invoke daemon mode, do

`skippy-xd --start-daemon`

Then on each activation of skippy, connect to the daemon by doing

`skippy-xd --expose`

## Gray boxes in daemon mode

Hey, why do some windows still show as gray boxes?

The window needs to be mapped (unminimized or otherwise shown graphically) while skippy is running in daemon mode to be able to show its latest snapshot. Thus, one good strategy is to start skippy as daemon when you start your X session.

But hey, sometimes the windows *still* show as gray boxes!

It is probably some issue with your window manager, xlib or X compositing... when the window is refreshed 1-2 times the snapshot should show properly.

# Different metaphors of skippy

Skippy is kind of a 3 in 1, in that it allows 3 different "metaphors": switch, expose, paging.

```
skippy-xd --switch --pivot --next
skippy-xd --expose
skippy-xd --paging
```

Switch is the good-old alt-tab, allowing live-preview of windows, arranged based on window last-used ordering.

![](https://github.com/felixfung/skippy-xd-gifs/blob/main/switch.gif)

Expose arranges the windows so that they do not overlap, and gives the user a quick visual overview of their windows, which allow quick window selection.

![](https://github.com/felixfung/skippy-xd-gifs/blob/main/expose.gif)

Paging shows all virtual desktops and their windows in an overview mode, and the user selects the virtual desktop with mouse and/or keyboard.

![](https://github.com/felixfung/skippy-xd-gifs/blob/main/paging.gif)

In addition, the 3 metaphors has these hard-coded behaviour:

behaviour | alt-tab | expose | paging
-- | -- | -- | --
layout | always XD | user config | always grid
prev/next ordering | always row-row | always column-column | always row-row
animation | never animation | user config | user config
virtual desktop filtering | user config | user config | all desktops

It is possible to set up expose and paging with toggling on/off behaviour as well as behaviour similar to Alt-Tab. See next section for set up.

# Set up

Now that you have tried the awesome features of skippy-xd, time to set up for real for daily usage! There are 2 places to set up: set up triggers to your liking in your environments to launch skippy-xd, and set up skippy-xd config file to specify skippy-xd behaviour and also mouse/key uses after skippy-xd is launched.

To set up hot keys to link your environment to launch skippy-xd, see for example https://wiki.archlinux.org/title/keyboard_shortcuts#Customization, https://wiki.archlinux.org/title/Xbindkeys.

You can also set up short cuts from your favourite panels to trigger skippy-xd.

`xdotool` is one tool to set up hot corner to trigger skippy-xd.

To set up your own skippy-xd config file, see https://github.com/felixfung/skippy-xd/wiki/Config.

For Alt-Tab and similar set up, *both* hot key and *also* the config file needs to be set up. See https://github.com/felixfung/skippy-xd/wiki/Config#alt-tab-setup.

# Troubleshooting

## Some windows are not showing, or showing extra windows, or the window z-order is wrong

Try different clientList in the config file. See https://github.com/felixfung/skippy-xd/wiki/Config#client-list.

## Skippy-xd is not activating!

Check your config file on `keysPivotSwitch`, `keysPivotExpose`, `keysPivotPaging`. If they have non-empty entries, then skippy-xd will only activate if one of the keys is held. This is for the purpose of the `Alt` in `Alt-Tab`.

# skippy-xd --help

```
Usage: skippy-xd [command]

The available commands are:

  [no command]        - activate expose once without daemon.
  --help              - show this message.
  -S                  - enable debugging logs.

  --config            - read configuration file from path.
  --config-reload     - reload configuration file from the previous path.

  --start-daemon      - runs as daemon mode.
  --stop-daemon       - terminates skippy-xd daemon.

  --switch            - connects to daemon and activate switch.
  --expose            - connects to daemon and activate expose.
  --paging            - connects to daemon and activate paging.

  --prev              - focus on the previous window.
  --next              - focus on the next window.
```