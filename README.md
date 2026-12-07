# rex-pixels

Draws an image in the [Rex](https://www.superlogical.com/rex) terminal using
panes as pixels. Each pane's background is set to one pixel's color, and the
panes are arranged in a grid of windows on screen.

```sh
./rex-pixels photo.jpg                    # 16 columns, rows from the aspect ratio
./rex-pixels photo.jpg --cols 24          # more detail (more windows)
./rex-pixels photo.jpg --cols 8           # one window, no window moves
./rex-pixels photo.jpg --detach           # draw, exit, and leave the picture up
./rex-pixels --restore                    # close every picture, restore Rex's settings
```

The script keeps running while the picture is up. Press Ctrl+C in its pane to
close the picture and restore Rex's settings. Ctrl+C during drawing, or closing
the script's pane, does the same.

Run it from a Rex pane on macOS. It is a single Python 3 script that uses only
the standard library and calls these command-line tools:

- `rex`, the Rex CLI, to create windows and run client actions
- `sips`, to read and resize the image
- `osascript`, to control Rex's windows through System Events
- `defaults`, to read Rex's current settings

## Options

| Option | What it does |
| --- | --- |
| `--cols N`, `--rows N` | Grid size. If you give one, the other is set from the image's aspect ratio. Defaults to 16 columns. |
| `--tabs` | Leave the tiles as tabs in one app window instead of giving each its own window. |
| `--keep-settings` | Don't hide the toolbar or switch to compact panes. |
| `--detach` | Exit once the picture is drawn and leave it up. Clear it later with `--restore`. |
| `--restore` | Close all the pictures and restore the settings the script changed. |
| `-s SESSION` | Rex session (or a block in it) to draw in. Defaults to `$REX_BLOCK`, the pane you run it from. |

## How it works

### 1. Shrink the image

The script reads the image size with `sips -g pixelWidth -g pixelHeight`, then
resizes it to the grid size with `sips -s format bmp -z ROWS COLS` into a
temporary directory. Any format `sips` reads works, including HEIC, PNG, and
JPEG.

The script parses the BMP file with Python's `struct` module. It reads the
pixel data offset, width, height, and bit depth from the header, accepts 24- or
32-bit images, skips the padding at the end of each row (rows are padded to 4
bytes), and flips the rows when the file is stored bottom-up. Each pixel becomes
a hex color string such as `3a7bd5`.

### 2. Make each pixel a pane

Each pixel is a pane running `/bin/sh -c` with a short command. The pixel's
color and tile name are passed in the `PIXEL_COLOR` and `PIXEL_TITLE`
environment variables. The pane is a Rex shell block
(`com.superlogical.terminal.shell`) with `shell: none`, so Rex runs the command
directly without starting the user's login shell.

The command prints these escape sequences with `printf`:

| Sequence | Effect |
| --- | --- |
| `ESC [?1049h` | Switch to the alternate screen. |
| `OSC 2 ; TITLE BEL` | Set the pane title to the tile name, such as `photo 1,2`. |
| `OSC 11 ; #RRGGBB BEL` | Set the pane's default background color. |
| `ESC [?25l` | Hide the cursor. |
| `ESC [2J` | Clear the screen. |

It then runs `stty -echo -icanon` so keypresses don't print, and
`exec sleep 2147483647` to keep the pane open.

`OSC 11` is the xterm sequence for setting the default background color, and
Rex applies it to that pane only. Rex's `set_theme` block method can't be used
instead: Rex applies theme changes from the CLI only when the caller owns the
pane, and the Rex app owns every visible pane.

The alternate screen is needed because Rex fills a pane's padding with the
program's background color only while a full-screen program is running.
Without it, each pixel has a border in the theme's background color.

### 3. Build each window in one call

A Rex window can have at most 64 panes, so the script cuts the image into tiles of
at most 8×8 pixels. It splits the rows and columns into the fewest near-equal
runs of 8 or fewer, so a 20-column image becomes tiles of 7, 7, and 6 columns.
A 16×16 image becomes four tiles named `photo 1,1` to `photo 2,2`.

Each tile is created with one call to the Rex server's `session.new_window`
method. The script pipes a JSON request to `rex api call -s SESSION
session.new_window -`. The request has a `window_label` and a `layout` tree.
Each node in the tree is a `split` with a `direction`, a `ratio`, and `before`
and `after` children. The script splits the tile's columns in half
horizontally, recursively, until each branch is one column, then splits each
column vertically the same way. The ratio at each split is the size of the
first half divided by the total, such as `0.5` for 8 columns or `0.333…` for 3,
so every pane comes out the same size.

One call per tile is faster than 64 `rex split` calls and gives an even grid.
If any pane fails to start, Rex removes the whole window. The call returns the
new `window_id`, which the script records for cleanup.

### 4. Give each tile its own app window

A Rex window is a tab, and an app window shows one tab at a time. To show every
tile at once, the script moves each tile into its own macOS window.

Rex's `client.tab.move_to_new_window` action takes no argument. It moves the
tab that is selected in the front app window, and the CLI has no reliable way
to select a tab. The script selects the tab through the macOS Accessibility API
instead, using JavaScript for Automation (`osascript -l JavaScript`) to script
the System Events app. For each tile:

1. It raises each Rex app window in turn with the `AXRaise` action and looks
   for a group whose Accessibility description is `Tabs`. Each tab in that
   group is a radio button whose description is the tab's name. If the toolbar
   is hidden, it clicks **View → Reveal Toolbar** in Rex's menu bar and looks
   again.
2. It presses the matching tab button with `AXPress`.
3. It checks the front window's title with AppleScript, polling for up to 2
   seconds. The title must be the tile name or start with `TILE - `. If it
   doesn't match, the script leaves the tile as a tab so it can't move the
   wrong one.
4. It runs `rex do client.tab.move_to_new_window`.
5. It finds the new app window by comparing each window's `AXIdentifier`
   attribute (such as `session-AppWindow-N`) with a list taken before the move.
   It doesn't use window titles to find windows, because your main window can
   show the same tab and have the same title.

After all tiles are moved, the script selects the tab your main window was
showing before it started.

### 5. Lay out the windows

The script gets each display's usable area from `NSScreen.visibleFrame`,
through the JavaScript for Automation bridge to AppKit
(`ObjC.import("AppKit")`). It converts each frame from AppKit's bottom-left
origin to the top-left origin that System Events uses.

It picks the display where the grid has the largest pixels, sets the pixel
size to the smaller of `width / cols` and `height / rows`, and centers the grid
on that display. It sets each tile window's `size` and `position` through
System Events, finding the window by `AXIdentifier`, and retries up to three
times if the window isn't found or moves. It then raises all the tile windows.

Rex sometimes moves other windows during these steps. Before it starts, the
script records the position and size of every Rex window, and at the end it
puts back any that changed.

### 6. Hide the toolbar and pane gaps

The script changes two Rex settings. They apply to all of Rex, not just the
picture.

| Setting | Preference key | Client action | Value while a picture is up |
| --- | --- | --- | --- |
| Toolbar Behavior | `Workspace.toolbarBehavior` | `client.setting.interface.toolbar.auto_hide_toolbar` | `hidden` (removes the tab bar) |
| Pane Style | `Workspace.paneDensity` | `client.setting.interface.panes.density` | `compact` (removes the gaps and rounded corners between panes) |

The script reads your current values with
`defaults read com.superlogical.rex KEY` and saves them in
`~/.cache/rex-pixels/state.json`. It sets new values with
`rex do ACTION value=VALUE`. It doesn't read settings through the client
actions, because calling one without `value=` switches the setting to its next
option.

The state file also lists every tile window the script creates. Each window is
added as soon as `session.new_window` returns it, so `--restore` can clean up a
picture even if the script crashed partway through.

The script installs handlers for `SIGTERM` and `SIGHUP` that act like Ctrl+C,
then waits with `signal.pause()`. When it stops, it closes its own windows with
`rex window close`. If no other picture is still up, it also restores the saved
settings and deletes the state file. `--restore` does the same for every
window in the file.

If another picture is already up and the toolbar is hidden, the script restores
the toolbar setting while it moves tiles, because it needs the tab buttons, and
hides the toolbar again at the end.

## Setup

- **Accessibility:** open System Settings → Privacy & Security → Accessibility,
  turn on **Rex**, then restart Rex. Scripts in a Rex pane run as Rex, so Rex
  needs the permission. Without it, the script leaves the tiles as tabs (the
  same as `--tabs`). A picture of 8×8 or smaller still fits in one window.
- **Client actions:** moving tabs and changing settings use Rex's client
  actions, so the Rex app must be running.

## Limits

- **Pixel shape:** a Rex window can't be narrower than 720 px, so tiles can
  overlap slightly, and window edges and shadows show where tiles meet.
- **Speed:** each tile takes several seconds to move and check. A 16×16 picture
  (four windows) takes about 35 seconds.
- **Failed moves:** Rex sometimes refuses a move with "isn't available here
  right now". The script then leaves that tile as a tab and prints a message.
- **Rex updates:** the tab-selection step depends on how Rex's tab bar appears
  to Accessibility (a group named `Tabs` with one radio button per tab), so a
  Rex update could break it. A `window_id` argument on
  `client.tab.move_to_new_window` would remove the need for that step.
