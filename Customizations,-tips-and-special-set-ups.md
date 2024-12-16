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

Of these, `xbindkeys` allows lisp/guile programming, and hence unlimited flexibility in skippy-xd invocation.

### Mouse

If you are heavy on mouse operation, you may find efficiency in activating skippy-xd expose and paging modes with mouse:

- Set up hot corner to trigger skippy-xd. `xdotool` is one simple tool to achieve this.

- Panel applets is one way to trigger skippy-xd from your favourite panel.

- Touchpad swipe and pinch gestures to invoke skippy-xd, for example https://wiki.archlinux.org/title/Touchegg.

# Minimalist shell set up

You can set up skippy-xd along with your favourite panel(s) to set up your favourite minimalist shell!

In the config file, make sure `panel/reserveSpace` is `true`, so that the exposed windows will not overlap with the paneled windows.

Then, PR https://github.com/felixfung/skippy-xd/pull/127 (work in progress) allows clicking or hovering/typing into the window panel, allowing your minimalist shell. Please help working on this feature.

# Config file reloading

Starting version 0.9, skippy-xd allows reloading the config file with a new path!

Use the `--config` and `--config-reload` command line options to specify the config file path, as follows:

- When used with `--start-daemon` option, the daemon reads the config file from the specified path
- When `skippy-xd --config config_path` is invoked, it tells the daemon to reload the config file at the new path. All other options are ignored
- When `skippy-xd --config-reload` is invoked,it tells the daemon to reload the config file at the existing path. All other options are ignored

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

Skippy-xd is activated in one of two modes: toggle or pivot, defaulting to toggle mode.

In toggle mode, skippy-xd is simply activated. A subsequent invocation of skippy-xd leads de-activation without window selection. Hence, invocations toggle skippy-xd on/off.

In pivot mode, a pivot key has to be held for skippy-xd to remain activated. For example, during Alt-Tab, `Alt` is the pivot key, and when it is released, skippy-xd selects the currently highlighted window.

To specify pivot mode, add `--pivot` command line argument. Hence:
```
skippy-xd --switch --pivot --next
skippy-xd --switch --pivot --prev
```

The pivot key is specified in the skippy-xd config file (https://github.com/felixfung/skippy-xd/wiki/Config), specifically these:

```
keysPivotSwitch = Alt_L
keysPivotExpose = 
keysPivotPaging = 
```

## Pivot mode for expose and paging

Expose and paging can be invoked in pivot mode, and thus behave similar to Alt-Tab.

For example, in the config file, do:
```
keysPivotSwitch = Alt_L
keysPivotExpose = Super_L
keysPivotPaging = Control_L
```

and in `.xbindkeysrc`:
```
"skippy-xd --expose --pivot --next"
  Mod4 + Tab

"skippy-xd --paging --pivot --next"
  Control + Tab
```

The feeling of this usage is very different from the toggling usage. Try it out!

## Single key pivot mode

You can also invoke expose and paging with a single key, so that pressing and holding the key keeps skippy-xd activated.

For this, you will need this patched version of `xbindkeys` at https://github.com/felixfung/xbindkeys, which has `xbind-skippy` in place of `xbindkey`, and `skippy-runner` in place of `run-command`. Then in `.xbindkeys.scm`, do:

```
(xbindkey '(Alt Tab) "skippy-xd --switch --pivot --next")
(xbindkey '(Shift Alt Tab) "skippy-xd --switch --pivot --prev")
(xbind-skippy '(Super_L) "skippy-xd --expose --pivot")
(xbind-skippy '(Super_R) "skippy-xd --paging --pivot")
```

Alternatively, use this hack to use vanilla `xbindkeys`:
```
"skippy-xd --expose --pivot && killall xbindkeys && xbindkeys"
  Super_L

"skippy-xd --paging --pivot && killall xbindkeys && xbindkeys"
  Super_R
```

This set up has quickly become my personal favourite. Try it out!

If your pivot key is not a modifier, then it will fire continuously leading to 100% CPU usage. Use `xset -r keycode` to disable key repetition, the keycode can be found from `xev`.

## Mouse pivoting

Hot corner (e.g. with `xdotool`) is a good way to use skippy-xd with the mouse. There is another way if your mouse has additional buttons (e.g. thumb buttons). 

Map your mouse button to the pivot key and set up as above.

Now, you can get a quick expose and paging overview of your desktop with the hold of your mouse button, hover your mouse on the window you want to select, and release the mouse button to select. Click at the desktop to cancel. In the whole operation, your hand needs minimal movement!