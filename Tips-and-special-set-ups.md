# Minimalist shell

You can set up skippy-xd along with your favourite panel(s) to set up your favourite minimalist shell!

In the config file, change `panel/allowOverlap` to `false`, so that the exposed windows will not overlap with the paneled windows.

Then, PR https://github.com/felixfung/skippy-xd/pull/127 (work in progress) allows clicking or hovering/typing into the window panel, allowing your minimalist shell. Please help working on this feature.

# Alt-Tab like setup for expose and paging

If you want to set up Alt-Tab to trigger switch (and Shift-Alt-Tab to trigger switch-prev), set up via your environmental hot keys, map `Alt-Tab` to `skippy-xd --switch --next` and `Shift-Alt-Tab` to `skippy-xd --switch --prev`. In the skippy-xd config file, set `keysPivotSwitch` to `Alt_L` (and optionally also `Alt_R`).

Expose and paging can be similarly set up as Alt-Tab, e.g. with Super-Tab, Control-Tab, Alt-~`, Alt-1, so that you hold the pivot key to maintain skippy-xd activation, tap your designated key to highlight the next window, and release the pivot key to select.

Simply bind hot keys with `skippy-xd --expose --next` and `skippy-xd --paging --next` and setting `keysPivotExpose` and `keysPivotPaging` in the config file. The `--prev` options can also be set likewise.

The feeling of this usage is very different from the toggling usage. Try it out!