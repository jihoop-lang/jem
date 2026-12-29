# Inspect images in a tab

Open a picture with **Ctrl+O** or pass it alongside a text file. From
the workspace root, try

```sh
jem/out/jem gui/examples/hello.png gui/examples/hello.jhp gui/examples/light.png
```

![Jem with an image tab, its dimensions and zoom controls](@/images.png)

## File formats

Jem recognizes PNG, JPEG, GIF, BMP, QOI and static lossless WebP from the
file contents. Each read-only tab keeps its own zoom, pan and playback
state. A checkerboard shows transparency. The file must be a regular file
up to 64 MiB and at most 8,192 pixels per axis. New paths and valid UTF-8
text remain editable even with an image extension.

JPEG, PNG and lossless WebP photos follow their EXIF orientation.
The dimensions in the status bar, fit mode and the 100% view all use the
displayed orientation. Opening a photo leaves the file unchanged.

## Zoom and playback

| Control | Action |
| --- | --- |
| Wheel or + / − | Zoom around the pointer or the center |
| Drag or arrow keys | Pan a zoomed image |
| 0 or F | Fit the image as the window or terminal panel changes size |
| 1 | Show at 100% |
| Space | Pause or resume a GIF, or switch a still image between fit and 100% |

You can also click the controls in the status bar. Hidden animations
stop advancing. Editing commands, extension replacements and saves leave
image files untouched. The [embedded terminal](https://jihoop-lang.github.io/jterm/images/)
shows inline images too. Run `jterm --imgcat hello.png` in the shell with
jterm on PATH.
