<p align="center">
  <img src="icon.png" width="128" height="128" alt="Sendit Commander icon">
</p>

<h1 align="center">Sendit Commander</h1>

<p align="center">
  <a href="https://github.com/AlucardBlack/sendit-commander-releases/releases/latest"><b>Download</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/AlucardBlack/sendit-commander-releases/releases">All releases</a>
  &nbsp;·&nbsp; <a href="SECURITY.md">Security</a>
</p>

Are you tired of Finder and miss those days when you were super productive with a classic
two-pane commander? Well, here's the solution.

Sendit Commander is a two-pane file manager for macOS, Windows and Linux. I built it because I
kept pressing F5 in Finder and nothing happened. It does what you remember: two folders next to
each other, F5 copies, F6 moves, and you rarely touch the mouse. It also does a few things the
old ones never did, mostly because I shoot a lot of photos and got tired of opening Lightroom
just to throw away the blurry ones.

There is a free edition and a paid one. Free has no time limit and no account. It is a whole file
manager: two panes, SFTP and FTP servers, folder sync and a terminal. The paid edition adds the
extras listed further down.

## New in 0.7.0

- **Send photos straight into DaVinci Resolve** (paid, Photography mode). With Resolve Studio
  open, the files and folders you send land in the open project's Media Pool, on Mac and
  Windows. Turn on Preferences → System → General → External scripting using: Local in Resolve.
  Without it, the app falls back to the Workspace → Scripts menu, now on Windows too.
- **Delete shows progress.** The Delete dialog has a progress bar and names each item as it
  goes, so a big delete no longer looks frozen. On Windows, deleting a folder for good fills the
  bar file by file.
- **Turn off the blur behind popups.** Settings → Appearance → "Blur panes behind popups", or the
  "Blur panes" box in the Copy/Move and New folder dialogs. Off, the panes stay readable while
  you type a name or a destination.
- **Transfers wait their turn per drive.** Two copies to or from the same drive no longer run at
  once and slow each other down. Copies between different drives, servers or shares still run
  side by side. Hover a job in the Transfers panel to read its whole path.
- **Network shares (SMB) are safer.** Viewing RAW photos or HEIC thumbnails on a share can no
  longer freeze the whole app until a restart. NEF thumbnails there load much faster, and
  ratings and picks on a share work on a Mac.
- **Ratings land in the right order.** A slow rating on a share no longer undoes a newer one.
  Clearing the stars on a JPEG now sticks, also when the rating came from an old `.xmp` file.
- **Cleaner RAW at 100%.** No more red and green colour speckle when you zoom in on a RAW.

## New in 0.6.0

- **SFTP, FTP, folder sync and the terminal are free now.** WebDAV, S3 and Google Drive stay in
  the paid edition.
- **A real duplicate finder window** (paid). Pick drives and folders, set a size and file types,
  and watch the progress. Then tick the copies and move them to the Trash. One copy of each file
  always stays, and nothing is deleted for good.
- **Send to Telegram shows progress.** It runs in the transfers queue with a progress bar, Cancel
  and Retry.
- **Copy to a phone** shows one progress bar for the whole batch. If writing to the phone is off,
  the app tells you which setting to turn on.
- **Eject says why it failed.** On a Mac the message names the app that is using the drive. A tab
  on an ejected drive goes back to its own base folder, not to your home folder.
- **A tidier top bar.** The toolbar and the hidden-window chips now sit in the title bar, so the
  file lists get more room. Toolbar buttons can be icons.
- **Folder size in the status bar,** counted by itself on your own disks.
- **A folder you cannot open no longer throws you out.** The pane stays where it was and tells
  you why.
- **Quick View** shows `.nfo` and `.diz` files with their DOS art, and reads longer text files.
- **Nikon `.nev` video** shows as video with a picture and a capture date, and card import
  brings it in.
- **E-books and comics** show a book icon and sort together, and Find files can look for them by
  kind. There is no book reader built in yet.
- **More commands for the command palette,** for Quick View video and Markdown. Bind them to keys in Settings → Keys.

## What it does

**The basics.** Two panes with tabs, history and a list of favourite folders. F2 renames, F3
views, F4 edits, F5 copies, F6 moves, F7 makes a folder, F8 deletes. You can change any key. If
you forget one, `Cmd/Ctrl+Shift+P` opens a list of every command and you type a few letters.

**Copy and move.** They run in a queue in the background, so you can keep working. You can
pause the queue, or tell it to finish the current file and stop. If the app quits in the middle,
it offers to carry on next time.

**Renaming.** Batch Rename shows the new names before it changes anything, and it has undo. If a
photo has a RAW file, a JPEG and an `.xmp` file, the three are renamed together.

**Archives.** `.zip`, `.tar`, `.tar.gz`, `.7z` and `.rar` open like folders. You can also change
what is inside a zip: add files, delete them, rename them, set a password. RAR and 7z can only be
read.

**Looking at files.** F3 opens pictures with zoom, pan and rotate, including a real 100% view.
RAW files open at once and get sharper as you zoom in. Text files open in a small editor with
syntax colours and find and replace. A folder can be shown as a detailed list, a compact list,
thumbnails, or a photo grid. On a Mac, Quick Look, Share and "Open with" work too.

**Finding files.** `Alt+F7` searches by name, by text inside the file, by size and by date. You
can combine them. There is also a quick filter for the folder you are in.

**Everything else.** Select by pattern, compare two folders, folder sizes, checksums, file
attributes, your own toolbar, your own columns, colours per file type, light and dark themes,
your own commands. You can save all your settings to one file and load it on another computer.
The app updates itself when you say so.

## Free and paid

| | Free | Full |
|---|:---:|:---:|
| Two panes, tabs, favourites, history | ✓ | ✓ |
| Copy, move, delete, rename, Batch Rename | ✓ | ✓ |
| Archives | ✓ | ✓ |
| Viewer, editor, checksums | ✓ | ✓ |
| Find files by name and content | ✓ | ✓ |
| Themes, toolbar, columns, keys, your own commands | ✓ | ✓ |
| Updates | ✓ | ✓ |
| Servers: SFTP (macOS and Linux), FTP | ✓ | ✓ |
| Servers: WebDAV, S3, Google Drive | | ✓ |
| Android phones over USB | | ✓ |
| Synchronize two folders | ✓ | ✓ |
| Duplicate finder | | ✓ |
| Terminal inside each pane | ✓ | ✓ |
| Compare two files side by side | | ✓ |
| Photography mode | | ✓ |
| Extra search: camera and lens filters, search inside archives, indexed folders, plain-words search | | ✓ |
| Send to Telegram | | ✓ |
| Hardware controller, Steam Deck and controller link | | ✓ |

On the free edition you can still see the paid features in the menus, and you can set up any
server. WebDAV, S3 and Google Drive stop at the Connect button.


### Photography mode

This is the part I use most. After a shoot I point one pane at the memory card and go through
the pictures with the keyboard: `1` to `5` for stars, `P` to keep, `X` to reject. The ratings are
written in XMP, the same format Lightroom reads, so nothing is lost when I open the keepers
there later.

A RAW file and its JPEG count as one photo. Reject one and the other goes with it. You can filter
by rating, collect the picks from several folders into one list, import from a card with your own
folder names, and send the selection to another app with a hotkey. I use that for DaVinci Resolve.

### Buying the full edition

Open Settings → License. You will see a Machine ID. Send it with your purchase and you get a key
back. Paste the key in the same place and the paid features turn on. No restart.

A key works on one computer. If you get a new computer, ask for a new key. The app never
contacts a server to check the license. Updates are included for good.

## Installing

Get the installer from the
[releases page](https://github.com/AlucardBlack/sendit-commander-releases/releases/latest).

On a **Mac** (Apple Silicon), open the `.dmg` and drag the app to Applications. I have not paid
Apple for notarization yet, so the first launch is blocked. Try to open the app once, then go to
System Settings → Privacy & Security, scroll down, and click "Open Anyway" next to Sendit
Commander. You only do this once. After that the app updates itself without asking again.

On **Windows**, run the `.exe` or the `.msi`. The installer is not signed yet, so SmartScreen
will warn you. Click "More info", then "Run anyway".

On **Linux** there is an `.AppImage`, a `.deb` and an `.rpm`.

I work on a Mac, so that version gets the most testing. Windows and Linux work, but expect more
rough edges there. If something breaks, tell me.

Passwords for servers are kept in the system keychain, not in a settings file.

## About this page

The source code is in a private repository. This one holds the downloads and the file the app
reads to find updates. Every update is signed, and the app refuses a file that does not match.

All rights reserved. To report a security problem, see [SECURITY.md](SECURITY.md).
