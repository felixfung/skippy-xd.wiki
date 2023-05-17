# Quickstart

After installation, and editing config file, simply run skippy-xd to activate window picker:

`skippy-xd`

You will see that the windows fly out until they do not overlap. This is the "expose" mode. You can then select the window of choice with mouse and/or keyboard.

# Daemon mode

You might also see gray boxes perhaps with icons, rather than window previews. That is because these windows are "unmapped": your window might be minimized, shaded, or on a different virtual desktop, and your window manager throws away the window graphics as optimization. As compensation, skippy draws a box, and its icon if available, as marker for each of these windows.

By invoking skippy in daemon mode, we can do something better: when skippy is in daemon mode, it keeps track of all windows, and even if the window manager unmaps a window, skippy would keep the latest snapshot of that window, and display that instead of a gray box. To invoke daemon mode, do

`skippy-xd --start-daemon`

Then on each activation of skippy, connect to the daemon by doing

`skippy-xd activate-expose`

# Different modes of skippy

Skippy allows 3 modes/layouts: switcher, expose, paging. 

```
skippy-xd activate-switcher
skippy-xd activate-expose
skippy-xd activate-paging
```

Switcher is the good-old alt-tab, allowing live-preview of windows, arranged left-to-right, top-to-bottom.

Expose arranges the windows so that they do not overlap, and gives the user a quick visual overview of their windows, which allow quick window selection.

Paging shows all virtual desktops and their windows in an overview mode, and the user selects the virtual desktop with mouse and/or keyboard.

For philosophy/debate, see https://github.com/dreamcat4/skippy-xd/issues/70#issuecomment-1496835260.

Currently the paging mode is incomplete, and the entry points to the modes will be properly written after that. For now, to invoke paging, do

`skippy-xd activate-paging`

To invoke expose, duplicate the config file, replace layout=boxy, sortByColumn=true, then

```
cp [config_to_use] ~/.config/skippy/skippy-xd.rc
skippy-xd --config-reload
skippy-xd --activate-expose
```

To invoke switcher, duplicate the config file, replace layout=xd, sortByColumn=false, then

```
cp [config_to_use] ~/.config/skippy/skippy-xd.rc
skippy-xd --config-reload
skippy-xd --activate-expose
```

Sorry for the inconvenience.

# skippy-xd --help

```
Usage: skippy-xd [command]

The available commands are:
  [no command]        - activate expose once without daemon.
  --config-reload     - reload configuration file; currently the file path must 
  --config            - read the specified configuration file.
  --start-daemon      - starts the daemon running.
  --stop-daemon       - stops the daemon running.
  --activate-expose   - connects to daemon and activate expose.
  --toggle-expose     - connects to daemon and toggle expose.
  --activate-paging   - connects to daemon and activate paging.
  --toggle-paging     - connects to daemon and toggle paging.
  --deactivate        - connects to daemon and deactivate expose or paging.
  --prev              - focus window to previous.
  --next              - focus window to next.

  --help              - show this message.
  -S                  - enable debugging logs.
```