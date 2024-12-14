# Full configurations

Skippy-xd set up consists of triggering skippy-xd with your favourite environments and apps, and setting up the skippy-xd config file. The former triggers skippy-xd activation, the latter specifies the behaviour during activation.

## Config file

For full details of the skippy-xd config file, see https://github.com/felixfung/skippy-xd/wiki/Config.

## Environment set up

Skippy-xd operations always allow both keyboard and mouse. Here are some ideas how to activate skippy-xd with either:

### Keyboard

For simplest set up, simply use your favourite hot key app for these bindings:

```
Alt Tab => skippy-xd --switch --pivot --next
Shift Alt Tab => skippy-xd --switch --pivot --prev
F11 => skippy-xd --expose
F12 => skippy-xd --paging
```

For example, for `xbindkeys`, the `.xbindkeysrc` would be
```
"skippy-xd --switch --pivot --next"
  Alt + Tab

"skippy-xd --switch --pivot --prev"
  Alt + Shift + Tab

"skippy-xd --expose"
  F11

"skippy-xd --paging"
  F12
```

For further examples, see https://wiki.archlinux.org/title/keyboard_shortcuts#Customization, https://wiki.archlinux.org/title/Xbindkeys.

### Mouse

If you are heavy on mouse operation, you may find efficiency in activating skippy-xd expose and paging modes with mouse:

- Set up hot corner to trigger skippy-xd. `xdotool` is one simple tool to achieve this.

- Panel applets is one way to trigger skippy-xd from your favourite panel.

# Minimalist shell set up

You can set up skippy-xd along with your favourite panel(s) to set up your favourite minimalist shell!

In the config file, make sure `panel/reserveSpace` is `true`, so that the exposed windows will not overlap with the paneled windows.

Then, PR https://github.com/felixfung/skippy-xd/pull/127 (work in progress) allows clicking or hovering/typing into the window panel, allowing your minimalist shell. Please help working on this feature.

# Config file reloading

Starting version 0.9, skippy-xd allows reloading the config file with a new path!

Use the `--config` command line option to specify the config file path, with these rules:

- When used with `--start-daemon` option, the daemon reads the config file from the specified path
- When `skippy-xd --config config_path` is launched, it tells the daemon to reload the config path. All other options are ignored

# Window class filtering

Starting version 0.9, skippy-xd allows showing only certain window classes!

Trigger skippy-xd with the `--wm-class` command line option. For example, this would show only XTerm windows, filtering away all other windows:

```
skippy-xd --expose --window-class XTerm
```

The C regex rules allow shortcuts like this one:

```
skippy-xd --expose --window-class XT
```

Use `xdotool` to filter for currently highlighted window class:

```
skippy-xd --expose --wm-class $(xdotool getwindowclassname $(xdotool getactivewindow))
```

By default, the filtering is reversed after each invocation. To keep the filter persistent, enable the `filter/persistentFiltering` config option.

# Pivot mode

Skippy-xd is activated in one of two modes: toggling or pivot, defaulting to toggle mode.

In toggle mode, skippy-xd is simply activated. A subsequent invocation of skippy-xd leads de-activation without window selection. Hence, invocations toggle skippy-xd on/off.

In pivot mode, a pivot key has to be held for skippy-xd to remain activated. For example, during Alt-Tab, `Alt` is the pivot key, and when it is released, skippy-xd selects the currently highlighted window.

To specify pivot mode, add `--pivot` command line argument. Hence:
```
skippy-xd --switch --pivot --next
skippy-xd --switch --pivot --prev
```

The pivot key is specified in the skippy-xd config file (See https://github.com/felixfung/skippy-xd/wiki/Config), specifically these:

```
keysPivotSwitch = Alt_L
keysPivotExpose = 
keysPivotPaging = 
```

## Pivot mode for expose and paging

Expose and paging can be similarly set up as Alt-Tab, e.g. with Super-Tab, Control-Tab, Alt-~, Alt-1, so that you hold the pivot key to maintain skippy-xd activation, tap your designated key to highlight the next window, and release the pivot key to select.

Simply bind hot keys with `skippy-xd --expose --next` and `skippy-xd --paging --next` and setting `keysPivotExpose` and `keysPivotPaging` in the config file. The `--prev` options can also be set likewise.

The feeling of this usage is very different from the toggling usage. Try it out!

# Mouse quick fire set up

Hot corner (e.g. with `xdotool`) is a good way to use skippy-xd with the mouse. There is another way if your mouse has additional buttons (e.g. buttons 6/7). 

Map your mouse button to an unused keyboard key. Then set that key as the pivot key as well as skippy-xd activation hot key, without the `--next` flag.

Now, you can get a quick expose and paging overview of your desktop with the hold of your mouse button, hover your mouse on the window you want to select, and release the mouse button to select. Alternatively release the mouse button while the mouse is pointed at the desktop to cancel. In the whole operation, your hand does not need to leave the mouse!