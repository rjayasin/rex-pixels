# rex-pixels

Draws an image in the [Rex](https://www.superlogical.com/rex) terminal using
panes as pixels. Each pane's background is set to one pixel's color, and the
panes are arranged in a grid of windows on screen.

```sh
./rex-pixels photo.jpg                    # 16 columns, rows from the aspect ratio
./rex-pixels photo.jpg --cols 24          # more detail (more windows)
./rex-pixels photo.jpg --cols 8           # one window, no window shuffling
./rex-pixels photo.jpg --detach           # draw, exit, and leave the picture up
./rex-pixels --restore                    # close every picture, put Rex's settings back
```

The script keeps running while the picture is up. Press Ctrl+C in its pane to
close the picture and put Rex's settings back. The same happens if you press
Ctrl+C while it's still drawing, or if its pane is closed.

Run it from a Rex pane on macOS. The script uses only the Python standard library
and the macOS `sips` command.

## Options

| Option | What it does |
| --- | --- |
| `--cols N`, `--rows N` | Grid size. Give one and the other follows the image's aspect ratio. Defaults to 16 columns. |
| `--tabs` | Leave the tiles as tabs in one app window instead of giving each its own window. |
| `--keep-settings` | Don't hide the toolbar or switch to compact panes. |
| `--detach` | Exit once the picture is drawn and leave it up. Clear it later with `--restore`. |
| `--restore` | Close all the pictures and put back the settings the script changed. |
| `-s SESSION` | Rex session (or a block in it) to draw in. Defaults to the pane you run it from. |

## How it works

### 1. Shrink the image

`sips` resizes the image to the grid size and saves it as a BMP file, which the
script reads directly. Any format `sips` reads works, including HEIC, PNG, and
JPEG.

### 2. Make each pixel a pane

Each pixel is a terminal pane running a tiny shell script. The script:

- switches to the alternate screen (`ESC [?1049h`), like a full-screen editor;
- sets the pane's title to the tile name, such as `photo 1,2` (`OSC 2`);
- sets the pane's default background to the pixel's color (`OSC 11`);
- hides the cursor, clears the screen, turns off echo, and sleeps forever.

`OSC 11` is the standard xterm code for "set the default background color", and
Rex applies it to that one pane. Rex also has a `set_theme` block method that
sounds like it should do this. It doesn't work here: changes from the CLI only
take effect when the caller owns the pane, and the Rex app owns every visible
pane.

The alternate screen matters because Rex only fills a pane's padding with the
program's background when a full-screen program is running. Without it, each
pixel has a border of theme color around it.

### 3. Build each window in one call

A Rex window holds at most 64 panes, so the image is cut into tiles of up to
8×8 pixels. A 16×16 image becomes four tiles named `photo 1,1` to `photo 2,2`.

Each tile is created with one call to the server's `session.new_window` method
(`rex api call session.new_window`). The call takes the whole grid as a layout
tree of halving splits with exact fractional ratios. That's faster than 64
`rex split` calls and gives an even grid. It's also all-or-nothing: if any pane
fails to start, Rex removes the whole window.

### 4. Give each tile its own app window

A Rex "window" is a tab, and an app window shows one tab at a time. To show
every tile at once, each tile has to be moved into its own macOS window. Rex has
a "Move Tab to New Window" client action, but it takes no argument: it moves
whichever tab is selected in the front app window. The CLI can't reliably choose
that tab, so the script uses macOS Accessibility (System Events, via `osascript`):

1. It goes through Rex's app windows, reveals each toolbar, and finds the tab
   button whose name matches the tile.
2. It clicks that tab, then checks that the front window's title is the tile.
   If it isn't, the tile stays a tab rather than risk moving the wrong one.
3. It runs `rex do client.tab.move_to_new_window`.
4. It finds the new app window by its Accessibility ID (`session-AppWindow-N`),
   never by title. A title isn't unique: your main window can be showing the
   same tab.

When all tiles are moved, it switches your main window back to the tab it was
showing.

### 5. Lay out the windows

The script picks the display where the grid comes out largest, works out a
square pixel size that fits, and sizes and places each tile window by its ID.
It then brings the tile windows to the front.

Rex can move windows the script didn't touch during these steps, and it doesn't
happen every run. So the script records every existing window's position and
size before it starts, and puts back any that changed at the end.

### 6. Hide the chrome

Two Rex settings change the look. They apply to all of Rex, not just the
picture:

| Setting | While a picture is up | Why |
| --- | --- | --- |
| Toolbar Behavior | `hidden` | Removes the tab bar at the top of each window. |
| Pane Style | `compact` | Removes the gaps and rounded corners between panes. |

Before changing them, the script reads your current values from Rex's
preferences (`defaults read com.superlogical.rex`) and saves them in
`~/.cache/rex-pixels/state.json`. It also records each window there as soon as
it's created, so a picture can always be cleaned up.

On Ctrl+C (or `SIGTERM`/`SIGHUP`), the script closes its own windows. When no
other picture is still up, it also sets the saved values back and deletes the
file. `--restore` does the same for every picture in the file, which is how you
clear a `--detach` picture or one left behind by a crash.

The script never reads settings through the `client.setting.*` actions: calling
one of those without `value=` switches the setting to its next option.

If a picture is already up and the toolbar is hidden, the next run shows the
toolbar while it moves tiles, because it needs the tab buttons, and hides it
again at the end.

## Setup

- **Accessibility:** System Settings → Privacy & Security → Accessibility → turn
  on **Rex**, then restart Rex. Scripts in a Rex pane run as Rex, so Rex is the
  app that needs the permission. Without it, the script leaves the tiles as tabs
  (the same as `--tabs`), and a picture of 8×8 or smaller still fits in one
  window.
- **Client actions:** moving tabs and changing settings use Rex's client
  actions, so the Rex app has to be running.

## Limits

- **Pixel shape:** a Rex window can't be narrower than 720 px, so tiles can
  overlap a little, and the window edges and shadows show where tiles meet.
- **Speed:** each tile takes several seconds to move and check. A 16×16 picture
  (four windows) takes about 35 seconds.
- **Moving tiles can fail:** Rex sometimes refuses a move with "isn't available
  here right now". When that happens the tile is left as a tab and the script
  says so.
- **Fragile:** the tab-clicking step depends on how Rex's tab bar looks to
  Accessibility (a group named "Tabs" holding one button per tab), so a Rex
  update could break it. A `window_id` argument on
  `client.tab.move_to_new_window` would make that step unnecessary.
