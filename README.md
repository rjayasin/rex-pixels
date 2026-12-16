# rex-pixels

Draws an image in the [Rex](https://www.superlogical.com/rex) terminal using
panes as pixels. Each pane's background is set to one pixel's color, and the
panes are arranged in a grid of windows on screen.

![rex-pixels drawing the Mona Lisa in a grid of Rex windows](demo.webp)

*Drawing a 16×24 picture with 384 panes, sped up 4×.*

```sh
./rex-pixels photo.jpg                    # the most detail your display, Rex, and macOS allow
./rex-pixels photo.jpg --overlap          # more detail, but the windows overlap
./rex-pixels photo.jpg --cols 16          # 16 columns, rows from the aspect ratio
./rex-pixels photo.jpg --cols 8           # one window
./rex-pixels photo.jpg --detach           # draw, exit, and leave the picture up
./rex-pixels --restore                    # close every picture, restore Rex's settings
```

The script keeps running while the picture is up. Press Ctrl+C in its pane to
close the picture and restore Rex's settings. Ctrl+C during drawing, or closing
the script's pane, does the same.

Run it from a Rex pane on macOS. It is a single Python 3 script that uses only
the standard library and calls these command-line tools:

- `rex`, the Rex CLI, to run Lua scripts, server methods, and client actions
- `sips`, to read and resize the image
- `osascript`, to control Rex's windows through System Events
- `defaults`, to read Rex's current settings
- `sysctl` and `ps`, to read the limits on pseudo-terminals and panes

## Options

| Option | What it does |
| --- | --- |
| `--cols N`, `--rows N` | Grid size. If you give one, the other is set from the image's aspect ratio. Defaults to the most detailed grid that fits, or to 16 columns with `--tabs`. |
| `--overlap` | Overlap the tile windows so pixels can be smaller. Clicking a window then covers part of its neighbors. |
| `--tabs` | Leave the tiles as tabs in one app window instead of giving each its own window. |
| `--keep-settings` | Don't hide the toolbar or switch to compact panes. |
| `--detach` | Exit once the picture is drawn and leave it up. Clear it later with `--restore`. |
| `--restore` | Close all the pictures and restore the settings the script changed. |
| `-s SESSION` | With `--tabs`, the Rex session (or a block in it) to create the tabs in. Defaults to `$REX_BLOCK`, the pane you run it from. |

## How it works

### 1. Find the most detail that fits

Without `--cols` or `--rows`, the script looks for the grid with the most
pixels. It reads these limits each time it runs:

| Limit | Where it comes from | Usual value |
| --- | --- | --- |
| Pseudo-terminals | `sysctl kern.tty.ptmx_max`, minus the `/dev/ttysNNN` devices in use | 511 |
| Panes per window | `--max-panes` in the Rex server's command line | 64 |
| Panes and sessions in total | `--max-blocks` and `--max-sessions`, minus what's open | 1024 and 64 |
| Display area | `NSScreen.visibleFrame` | |
| Smallest window | Measured: Rex won't go smaller | 480×481 px |

Every pane uses a pseudo-terminal, even after its program exits. The script
leaves 8 free for other programs. It tries grids from the most pixels down,
skips those whose shape is more than 4% off the image's, and takes the first one
that can be cut into tiles (step 3). On a 1512×949 display that gives 23×15 for
a 3:2 photo, or 26×17 with `--overlap`.

On a small display the smallest window size is the limit that matters. On a
large one, or with `--overlap`, it's usually pseudo-terminals. When `--overlap`
or more pseudo-terminals would allow a bigger grid, the script says so. This
raises the limit until you restart your Mac:

```sh
sudo sysctl -w kern.tty.ptmx_max=999
```

The script then reads the image size with `sips -g pixelWidth -g pixelHeight`,
and resizes it to the grid size with `sips -s format bmp -z ROWS COLS` into a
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

### 3. Cut the image into tiles

By default a Rex window (a tab) can have at most 64 panes, so the script cuts
the image into tiles, one per window. It splits the columns into a number of
near-equal runs and the rows likewise, so 20 columns in 3 runs become tiles of
7, 6, and 7 columns. It also tries making every run but the last just long
enough for a window. The tiles are named `photo 1,1`, `photo 1,2`, and so on.
With `--tabs`, the tiles are 8×8 or smaller.

The windows sit side by side, so you can click them and rearrange their panes
without covering the rest of the picture. Every window must be at least Rex's
smallest size, which keeps pixels at about 60 px or more. Only the last row and
column can be smaller than a window. They're padded on the right and bottom with
black filler panes, which lie outside the picture, often off the edge of the
display.

With `--overlap`, every tile can be padded, so pixels can be smaller. The next
tiles sit on top of the filler. Every tile that has a neighbor gets at least one
strip of filler, in the color of the pixels at the next window's rounded
corners, which makes those corners look square.

Filler has to come in pixel-sized steps. Rex has a minimum pane size (about
167×120 px at 14 pt), and when a window's panes can't all have it, Rex spaces
them evenly and ignores the layout's ratios. That makes an even grid of any
size possible, but a filler strip 3 pixels wide has to be 3 panes. Each of
those panes runs the full height or width of the strip, so it costs 3 panes, not
3 per row.

Of the splits that keep every window within the pane limit, the script picks
the one with the shortest seams between windows and the least filler showing.

Each tile's panes are described by one `layout` tree, the format the Rex
server's `session.new_window` method takes. Each node in the tree is either a
`block` (one pane) or a `split` with a `direction`, a `ratio`, and `before` and
`after` children. The script splits the tile's columns in half horizontally,
recursively, until each branch is one column, then splits each column
vertically the same way. The ratio at each split is the size of the first half
divided by the total, such as `0.5` for 8 columns or `0.333…` for 3, so every
pane comes out the same size. One `session.new_window` call creates the whole
tile, which is faster than 64 `rex split` calls and gives an even grid.

### 4. Open a window for each tile

The script runs Rex's Lua scripting engine with `rex do -e SCRIPT` to talk to
the server and the Rex app in one process. Lua scripts call server methods with
`rex.call` and ask the app to perform its own actions with
`rex.client.queue`.

For each tile, a Lua script:

1. Lists the sessions with `session.list`.
2. Queues the app's `client.window.new` action. This opens a new macOS window
   on a new session that runs your login shell.
3. Polls `session.list` every 20 ms until the new session appears.
4. Labels the new session with the tile name using `session.set_label`, so the
   window's title ends in ` - photo 1,2`.

Each tile gets its own session because a Rex app window shows one session's
active tab. Creating the tile in a session of its own makes it show up in that
session's window without selecting anything. Rex's tab-selection action,
`session.select`, acts on whichever app window has focus, so using it would
risk changing your main window.

Right after each window opens, the script uses the macOS Accessibility API to
move it. It runs JavaScript for Automation (`osascript -l JavaScript`) against
the System Events app. It finds the window whose title ends in the tile name,
sets its `size` and `position`, and raises your original window with the
`AXRaise` action so keystrokes, such as Ctrl+C, still go to the script. When the
picture fits beside your terminal (see the next step), the windows don't cover
it. When it doesn't, each new window covers your terminal for about 0.3 seconds
before it moves behind, because a new macOS window always opens in front.

The script finds windows by title. Rex's `AXIdentifier` values (such as
`session-AppWindow-2`) can't be used, because Rex reassigns them when windows
close.

### 5. Choose where the picture goes

The script gets each display's usable area from `NSScreen.visibleFrame`,
through the JavaScript for Automation bridge to AppKit
(`ObjC.import("AppKit")`). It converts each frame from AppKit's bottom-left
origin to the top-left origin that System Events uses.

It picks the display that contains most of the front Rex window, which is the
window you ran the script from.

The most detailed picture always uses the whole display. With `--cols` or
`--rows`, the script also considers the strips of the display to the left of,
to the right of, above, and below your window, as long as the picture would be
at least 60% as big there as on the whole display. It picks the place that:

1. Leaves the least of the picture off the display.
2. Then, doesn't cover your terminal.
3. Then, has the largest pixels.

Beside your terminal, you can watch the tiles fill. When the picture covers
your terminal, the windows stay behind it until the end.

The largest pixel size that fits an area is the smaller of `width / cols` and
`height / rows`. If the windows would be too small at that size, the script
makes the pixels just big enough, and the picture runs off the display. It
warns you when that happens.

The script centers the grid in the chosen area. It computes each window's edges from the
grid, rounding each edge once, so neighboring tiles line up. The windows
are placed before they're filled, so Rex lays out each tile's panes once, at
their final size.

Before it starts, the script records the title, position, and size of every
Rex window. Rex sometimes moves other windows when new ones open, so the script
puts back any window whose title is unique and whose frame changed.

### 6. Fill the tiles

Each tile is filled by another Lua script, which:

1. Attaches to the tile's session with `session.attach`.
2. Calls `session.new_window` with the tile's layout, creating all its panes.
3. Closes the session's shell tab with `session.close_window`, so the tile is
   the only tab left and the window shows it.

The script runs up to four of these at once in Python threads
(`concurrent.futures.ThreadPoolExecutor`) and prints each tile as it finishes.
Running them in parallel is about 25% faster than one at a time.

After the server has created the panes, the Rex app still has to draw them,
which takes about 40 ms per pane. The script waits for that by making one more
Accessibility call, which System Events can't answer until Rex is free. Then it
brings Rex to the front and raises the tile windows in order, so with
`--overlap` each one covers its neighbors' filler.

### 7. Hide the toolbar and pane gaps

The script changes two Rex settings before it opens the tile windows. They apply to
all of Rex, not just the picture.

| Setting | Preference key | Client action | Value while a picture is up |
| --- | --- | --- | --- |
| Toolbar Behavior | `Workspace.toolbarBehavior` | `client.setting.interface.toolbar.auto_hide_toolbar` | `hidden` (removes the tab bar) |
| Pane Style | `Workspace.paneDensity` | `client.setting.interface.panes.density` | `compact` (removes the gaps and rounded corners between panes) |

Changing them before the panes exist saves Rex from laying out every pane a
second time.

The script reads your current values with
`defaults read com.superlogical.rex KEY` and saves them in
`rex-pixels-state.json`, next to the script (Git ignores it). It sets new
values with `rex -C APP do ACTION value=VALUE`. It doesn't read settings through the client
actions, because calling one without `value=` switches the setting to its next
option.

### 8. Clean up

The state file also lists each tile's session and name. Each one is added as
soon as its window opens, so `--restore` can clean up a picture even if the
script crashed partway through.

The script installs handlers for `SIGTERM` and `SIGHUP` that act like Ctrl+C,
then waits with `signal.pause()`. When it stops, it closes each tile window:
it raises the window with `AXRaise` and runs `rex do client.window.close`,
which closes the focused window. It can't press the window's close button,
because a hidden toolbar removes it. Ending a session doesn't close its window
(the window switches to another session), so the script closes the windows
first and then ends the tile sessions with `rex kill`. If no other picture is
still up, it also restores the saved settings and deletes the state file.
`--restore` does the same for every picture in the file.

### 9. Survive a Rex restart

The Rex server runs separately from the app, so if you quit Rex while a
picture is up, the script and the tile sessions keep running. After you open
Rex again, the server can list the old app's connection alongside the new one
for a while. A client action that doesn't name an app then fails because the
target is ambiguous. So the script names one with `rex -C`: it lists the
clients with `rex client ls --json` and picks the app with the latest
`connected_at`. If no app is connected, it waits up to 5 seconds for one.

Cleanup keeps going when a step fails. It prints the first line of the error
and moves on. Ending sessions only needs the server, so it works even with the
app closed. Settings it couldn't restore stay in the state file, and the script
tells you to run `./rex-pixels --restore` once Rex is open. Once cleanup has
started, the script ignores Ctrl+C, `SIGTERM`, and `SIGHUP`, so a second
interrupt can't stop it partway.

With `--tabs`, or when the script can't use Accessibility, it creates the tiles
as tabs in your session (`session.new_window` with `focus: false`), switches to
the first one with `session.focus_window` when they're all done, and closes
them with `rex window close`.

## Setup

- **Accessibility:** open System Settings → Privacy & Security → Accessibility,
  turn on **Rex**, then restart Rex. Scripts in a Rex pane run as Rex, so Rex
  needs the permission. Without it, the script makes the tiles tabs (the same as
  `--tabs`).
- **Client actions:** opening windows and changing settings use Rex's client
  actions, so the Rex app must be running.

## Limits

- **Speed:** a 23×15 picture (350 panes, six windows) takes about 28 seconds.
  Much of that is the Rex app drawing the panes, which the script can't speed
  up. The server takes about 18 ms to create each pane, whatever the pane runs.
- **Size:** pseudo-terminals are shared with every other terminal you have open.
  A picture near the limit leaves few free, so opening many more terminals
  fails. Use `--cols` for a smaller picture.
- **Seams:** window edges and shadows show where tiles meet.
- **More panes per window:** if you start the Rex server with a higher
  `--max-panes`, the script uses bigger tiles with fewer seams. Restarting the
  server ends everything running in it. A second server doesn't help, because
  the Rex app doesn't connect to a host with a `unix://` address.
- **Sessions:** while a picture is up, each tile appears as a session in Rex's
  session list.
