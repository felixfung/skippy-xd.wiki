# Some windows are not showing, or showing extra windows, or the window z-order is wrong

Try different clientList in the config file. See https://github.com/felixfung/skippy-xd/wiki/Config#client-list.

# Skippy-xd is not activating!

Check your config file on `keysPivotSwitch`, `keysPivotExpose`, `keysPivotPaging`. If they have non-empty entries, then skippy-xd will only activate if one of the keys is held. This is for the purpose of the `Alt` in `Alt-Tab`.