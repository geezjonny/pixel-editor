# Pixel Editor: progress

## 2026-12-07
- Built a kid-friendly pixel editor as one file, `index.html`, with no dependencies or build step.
- Sizes 8, 16, 32, 64, 128, each keeping its own picture in the browser. Pencil, eraser, fill, line, box, circle,
  select, copy/paste, eyedropper, undo/redo, clear, save as PNG.
- Touch layout: swipeable toolbar and colors at the bottom; Filled, Copy and Paste appear at the top when useful.
- Hosted with GitHub Pages from `main`. Meant to be linked, with Pipe Works, from a shell page later.

Test: open `index.html#test`; the tab title reads `PASS`.

### Left to do
- Try on the Fire tablet (Silk): layout, drawing feel, picture kept after reopening, Save button.
- Shell page that links the games.
- Ideas: smaller size picker, fade to show the strips scroll, two-finger zoom for 64 and 128.
