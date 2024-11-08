# Minimalist shell set up

You can set up skippy-xd along with your favourite panel(s) to set up your favourite minimalist shell!

In the config file, change `panel/allowOverlap` to `false`, so that the exposed windows will not overlap with the paneled windows.

Then, PR https://github.com/felixfung/skippy-xd/pull/127 (work in progress) allows clicking or hovering/typing into the window panel, allowing your minimalist shell. Please help working on this feature.

# Alt-Tab like set up for expose and paging

Expose and paging can be similarly set up as Alt-Tab, e.g. with Super-Tab, Control-Tab, Alt-~`, Alt-1, so that you hold the pivot key to maintain skippy-xd activation, tap your designated key to highlight the next window, and release the pivot key to select.

Simply bind hot keys with `skippy-xd --expose --next` and `skippy-xd --paging --next` and setting `keysPivotExpose` and `keysPivotPaging` in the config file. The `--prev` options can also be set likewise.

The feeling of this usage is very different from the toggling usage. Try it out!

# Mouse quick fire set up

Hot corner (e.g. with `xdotool`) is a good way to use skippy-xd with the mouse. There is another way if your mouse has additional buttons. 

