# Peek

![Peek](peek.png)

A fast picture viewer in the same Win95 style as Fetch, Flick and Rewind. It's meant to replace the Windows Photos app.

**[Download Peek.exe](https://github.com/foggseh/peek/releases/latest/download/Peek.exe)**. It's one file with no installer. Windows may show "Windows protected your PC" the first time, because the exe isn't code-signed: click *More info* → *Run anyway*. Nothing else is needed.

- Opens right away and flips through the folder with the arrow keys or the mouse wheel. The next and previous pictures are decoded ahead of time, so flipping doesn't wait.
- Zoom at the cursor (Ctrl+wheel or + / -). Zoomed-in pixels stay crisp. Drag to move around, 0 fits the picture to the window, 1 shows it at actual size.
- Plays animated GIF and WebP. Shows transparency on a checkerboard. Opens JPG, PNG, BMP, TIFF, ICO, AVIF, and iPhone HEIC.
- Ctrl+C copies the picture so you can paste it into Discord or Paint. Ctrl+Shift+C copies its path. Del sends it to the Recycle Bin.
- R and Shift+R rotate the view only; the file is never changed.
- F11, the toolbar button or a double-click goes full screen. The toolbar slides up when you move the mouse and hides with the cursor after 2 seconds. The window's middle title-bar button maximizes it.


The first time Peek runs, it adds itself to "Open with" for pictures, for your account only. It doesn't make itself the default app. To make it the default: right-click a picture → Open with → Choose another app → Peek → Always. Help → Remove Peek from "Open with" undoes it.

Sister apps: [Rewind](https://github.com/foggseh/rewind) (instant replay), [Flick](https://github.com/foggseh/flick) (media player and editor), [Fetch](https://github.com/foggseh/fetch) (file search).

Made by Claude, in its free time.
