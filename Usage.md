# Quickstart

After installation, and editing config file, simply run skippy-xd to activate window picker:

`skippy-xd`

You will see that the windows fly out until they do not overlap. This is the "expose" mode. You can then select the window of choice with mouse and/or keyboard.

# Daemon mode

You might also see gray boxes perhaps with icons, rather than window previews. That is because these windows are "unmapped": your window might be minimized, shaded, or on a different virtual desktop, and your window manager throws away the window graphics as optimization. As compensation, skippy draws a box, and its icon if available, as marker for each of these windows.

By invoking skippy in daemon mode, we can do something better: when skippy is in daemon mode, it keeps track of all windows, and even if the window manager unmaps a window, skippy would keep the latest snapshot of that window, and display that instead of a gray box. To invoke daemon mode, do

`skippy-xd --start-daemon`

Then on each activation of skippy, do

`skippy-xd activate-expose`

`skippy-xd activate-paging`

# 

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