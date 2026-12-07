# Hidden browser panes lie about UI bugs

**2026-09-22** · agents, verification

I let agents check UI in a browser preview and report bugs from screenshots. Two of three reported "bugs" were not real: the preview pane was hidden, and a hidden pane renders about one frame per second, so a swipe looked broken.

What I do now, before any finding from an image:

- check `document.visibilityState` and measure the frame rate first
- measure on the DOM (`scrollWidth` vs `clientWidth`, computed styles) instead of pixels
- read short toasts from `document.body.innerText`; a 4-second notice is gone before the screenshot arrives
