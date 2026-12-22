# Changelog

The release workflow takes the notes for a version from the section below.

## 0.9.7

### New

- **A star in the corner.** Mono, Dark, Light, Teal and Notepad have the
  outline of the Henosis star in the bottom right corner, faint, turning
  very slowly. It stands still when animations are off.
- **A breathing star in the retro themes.** Binary (pixels, on the first
  screen), Film (ring dots), Dot matrix (round dots, new) and Dither
  (checkered pixels, new) have a star made of particles in the bottom
  right corner that pulses slowly from the middle outward: its particles
  shrink and grow back, once every six seconds. It stands still when
  animations are off.

### Removed

- **The Sketch colours.** If you used them, Henosis switches to Mono; pick
  any other colours in Settings, Appearance. The app is a little smaller
  without Sketch's two fonts.

## 0.9.6

### Changed

- **New versions show up sooner.** Henosis looks for one a few seconds
  after it starts, every time you open its window (from the tray, the
  Start menu or a notification), and every 3 hours while it runs (every 6
  before). If it is offline when it looks, it tries again 10 minutes later
  instead of hours later.

## 0.9.5

### Changed

- **Updates wait for you by default.** When a new version is out, a bar at
  the top says so, with **Restart now**, and a notification tells you (if
  "An update is ready to install" is on in Settings, Notifications). Nothing
  restarts by itself any more unless you turn on **Install updates by
  themselves** in Settings, Updates. This applies to everyone: the old
  automatic default is not carried over.

- **No scrollbar on the window.** The page still scrolls with the mouse
  wheel, the keyboard or a touchpad; boxes that scroll inside it get a
  thin bar in the theme's colours.

### Fixed

- **Check now** said "You have the newest version" when a newer one had
  just been found. It now says which version is out, and whether it
  installs itself or waits for Restart now.

## 0.9.4

### New

- **The spinning logo has motion blur.** The faster it spins, the longer
  the smear behind it.

### Fixed

- In Mono, the ⋯ menu of the selected project showed its actions in grey,
  as if they were unavailable, and its switches in capitals. They read
  normally now, in every colour theme.

## 0.9.3

### New

- **The app is called Henosis now, in plain letters.** Type "henosis" in the
  Start menu or in Windows Settings, Apps, to find it, no accents needed.
  An installed copy renames its Start menu entry and its entry in Apps by
  itself when it updates.
- **Henosis has a window of its own.** It used to open in a borderless Edge
  window; now it is a real Henosis window (drawn by WebView2, which comes
  with Windows 10 and 11), with the Henosis icon in the taskbar. No browser
  menus, no "View page source" or developer tools, and browser shortcuts
  like printing do nothing. Links still open in your browser. Text boxes
  have their own right-click menu: Cut, Copy, Paste, Select all. Closing
  the window frees its memory; syncing carries on in the tray as before.
  On a computer without WebView2, Henosis opens in Edge or Chrome like
  before.
- **Mono is the default look.** Black and white, in IBM Plex Mono. If you
  never picked colours, Henosis now looks like this; Dark and the others
  are a click away in Settings, Appearance, and a theme you picked stays.
- **Small animations.** The logo spins in when Henosis opens and spins when
  you press it (press it again and again and it spins faster and faster);
  the + turns on Start a session and the key wobbles in its lock on Join
  with a code; the gear turns and Settings rises into place. A project's
  light pings when a save is sent or a friend's change arrives, new chat
  messages rise in, Copy code turns into "✓ Copied" for a moment, a
  deleted save folds away, someone who joins pops into the strip at the
  top, and the update bar drops in. Settings, Appearance, has an
  **Animations** switch to turn them all off; nothing moves either if
  Windows is set to reduce animations.
- **The host decides what everyone may do.** In Settings, Session, the host
  ticks for each friend: **Add projects**, **Rename projects**, **Delete
  saves** and **Invite people**, with a **?** that explains each. Friends
  see in their own Settings what they may do. Until the host changes
  anything, friends keep what they could always do: add projects. Saving,
  restoring, commenting and chatting are for everyone.
- **Delete a save.** Those the host lets (and the host) get **Delete** next
  to older saves in the history. It asks first, then takes the save and its
  comments out of the history for everyone. The newest save, the project as
  it is now, cannot be deleted.
- **Rename a project** from its ⋯ menu, for everyone in the session. Its
  folders keep their names. The project's owner can, and so can those the
  host lets.
- **Friends can invite.** Someone the host lets invite people gets **Copy
  invite code** in the strip at the top.
- **Updates no longer wait for FL Studio by default.** An update restarts
  Henosis right away, a few seconds after a save in progress has been sent:
  FL Studio stays open and your turn to edit outlasts the restart. Settings,
  Updates, has **Wait until I close FL Studio** for the careful way, with a
  **?** that weighs the two.

### Fixed

- A **?** explanation near the edge of the window no longer runs off it.
- The button that confirms deleting something is easy to read in every
  colour theme: it looks like Cancel, in red.

## 0.9.2

### New

- **Six retro colours** in Settings, Appearance, after old computers:
  **Mono** (white, thin black lines, one mono font), **Notepad** (old
  Windows windows with title bars, in the dark), **Dot matrix** (dotted
  lines and letters made of dots), **Binary** (black, a pixel star, ones and
  zeros), **Dither** (one bit: black on grey, pixel fonts, checkered
  shadows, pictures in dots) and **Film** (black ink on a clear sheet, the
  star in halftone rings, double frames, pixel capitals). Their fonts come
  inside the app.
- **An installer.** Releases now come with **Henosis-Setup.exe**: run it and
  Henosis installs itself for your Windows account and opens. No
  administrator needed. It goes into your user folder
  (`%LocalAppData%\Programs\Henosis`), the Start menu and Windows Settings,
  Apps. It is the same program as Henosis.exe (same SHA-256), which stays
  for updates and for running Henosis without installing.
- **Install from the app.** For copies downloaded before there was an
  installer: while Henosis runs from the file you downloaded, a bar offers
  **Install**, with a **?** next to it that says what happens and why.
  Henosis restarts from its new place in a few seconds, with your session,
  projects and settings as they were. **Not now** hides the bar; Settings,
  This computer, still has **Install**.
- **Uninstall** from Windows Settings, Apps, like any other app. Your
  projects, their history and your settings stay. Once installed, starting
  a downloaded Henosis.exe or the installer again opens the installed one,
  updating it first if the download is newer.
- **Updates say when they happen.** When a new version is out, a bar says
  so. With nothing open in FL Studio, **Restart now** updates right away.
  With a project open, Henosis asks first and restarts by itself as soon as
  you close it, after your last save is sent.
- **The logo takes you back.** Pressing the Henosis logo or name leaves the
  session, like **Leave the session** in Settings, after asking, and shows
  the first screen.
- **Support us.** A green button with a heart on the first screen and at
  the top of Settings opens the Ko-fi page, for anyone who wants to chip in.

### Faster

- **Saves arrive in about a second and a half** instead of about 7
  (measured with three apps). Each app now keeps one question open with
  the session, "tell me when anything changes", and the session answers the
  moment a save, a new project or a chat message comes in, also through the
  relay. And when FL Studio has finished writing a project (the file
  reaches the length it says it has), Henosis sends it after half a second
  instead of waiting 2 seconds to be sure.
- **Quieter when nothing happens.** While news arrives this way, the
  regular checks slow down to a safety net, so an idle session sends far
  fewer requests, also through the relay. With a host still on 0.9.1,
  everything works as before.

### Fixed

- **Updating by hand no longer cuts into your work.** Pressing the button
  to update used to restart Henosis at once, even with a project open in
  FL Studio. It now waits until you close the project and your last save
  is sent.

## 0.9.1

- **A new relay address.** The relay built into the app moved to
  `henosis-relay.henosis.workers.dev`. Settings now calls it "the built-in
  relay" instead of showing the address. Update to keep using the relay:
  older versions can still connect on the same network or over Tailscale.
- **Sketch colours.** A fourth look in Settings, Appearance, drawn by hand:
  black ink on white paper with orange marker, boxes and
  buttons outlined by a pen line that wobbles a little, headings in a marker
  font, and faint doodles drifting slowly behind. The fonts (Permanent Marker
  and Patrick Hand) come inside the app.
- **Files named like Windows devices are refused**, as Windows itself
  would: `COM¹`, `LPT³.wav`, `CON .wav` (with a space), `CONIN$`. Found by the
  new tests running on Windows.
- **Tests run on Windows** on every change, next to Linux, with fuzzing of
  everything that comes from another computer. See `docs/testing.md`.

## 0.9.0

- **History that follows the session.** Several saves in a row by one
  person show as one entry with the earlier ones folded under it (press to
  see them all), and the list updates as soon as a save is sent or arrives.
- **Delete a session.** The trash can next to *Open* on the first screen
  deletes the session this computer keeps (its people, versions, comments
  and chat), after a window that asks first. Project files stay.
- **Chat.** Message everyone in the session from the window; a friend's
  message shows as a notification too.
- **Bigger pictures.** Press anyone's picture to see it big. Pictures are
  kept sharper (256 pixels).
- **One computer, one person.** Joining a session again from the same
  computer gives you your own account back (renamed, if you typed another
  name) instead of adding a new person. The host can remove people from
  Settings → Session.
- **The same people everywhere.** The strip lists everyone in the session,
  as the session's host knows them, on every computer. A computer that joins
  a friend's session stops hosting its own.
- **Samples in a project's subfolders** (like the recordings in `Audio`) are
  no longer reported missing when a friend saved the project.
- **A calmer window.** One slim strip for the session, projects as single
  rows with one button each, everything else in each project's ⋯ menu or in
  Settings → Session. The history sits in a narrow column, and the note for
  your next save is folded away until you want it.
- **A new first screen.** The logo, your name and picture (click to change),
  two big buttons to start or join a session, and your sessions underneath.
- **Profile pictures.** Choose one on the first screen or in Settings → Your picture; everyone sees
  it next to your saves and comments. No picture? Your initial on a colour of
  your own.
- **Help** at the bottom of the window opens the user guide.
- **Updates install themselves.** When a new version is out, Henosis
  downloads it, checks it against the release's signature, and restarts as
  the new version once no project is open in FL Studio and nothing is
  syncing. A version that fails to start is rolled back. You can turn this
  off in Settings and install with one button instead.
- **Tray icon.** Henosis sits in the notification area while it runs. Its
  dot shows what is going on (blue syncing, amber editing, red offline), and
  its menu opens the window, toggles Start with Windows, or quits.
- **Notifications** for the moments that matter: a friend's save arrived,
  it's your turn to edit, someone asks for the project you have open, a
  conflict copy was made, someone joined your session. The first time,
  Henosis asks which ones you want; each kind and each project can be
  turned off later.
- **Settings** (the gear in the corner): updates, notifications, colours,
  text size up to 130%, Start with Windows and the relay, in one place.
- **A line for the project.** Press Ask while someone edits and you get in
  line. When they close it, the project is kept for the first in line for a
  minute, so "Your turn" really is yours. The person editing sees everyone
  waiting.
- **Clearer notifications.** Several versions at once are one note with every
  version's note in it, conflict copies are named as such, and muted
  projects stay quiet, even later.
- The debug console is hidden; turn it on in Settings → Advanced. Every
  button press is numbered in it, with its result and how long it took.
- Fixed: changes you made (a new sample, a save while offline) could be
  marked as sent when a friend's version arrived, and only went out five
  minutes later.
- Fixed: with auto-send off, closing FL Studio kept the project locked.
- Fixed: when the owner freed a lock, the holder's app took it straight
  back. The holder is now told and presses Take to edit again.
- A restore keeps your note ("Restored v20 (alice): back to the old drums").
- Starting an older copy of Henosis by mistake no longer replaces a newer
  one that is running.

## 0.8.1

The first version for everyone: download it, double-click, connect.

- **Works out of the box.** The Henosis relay is built in, so a friend
  anywhere connects with just the invite code, no Tailscale and no setup.
- **Encrypted end to end.** Everything that passes through the relay is
  encrypted with keys made from the invite code, and the relay is only told a
  hash of the code. It can neither read your projects nor join your session.
  Both of you need 0.8.1 or newer to connect through the relay.
- **Tells you when there is a new version**, with a Download button.
- **Report a problem** at the bottom of the window opens a GitHub issue with
  your version filled in, in your default browser (the Download button too).
- **Clearer errors when joining**: the app says whether the relay is out of
  its daily allowance, your friend runs another version, or nobody is there.
- The relay carries many more people on the same free plan: waiting
  connections are renewed every 10 minutes instead of 2, dead ones are found
  by their missing ping answers, data goes in larger pieces, and a relay that
  is down or full is retried less and less often instead of every 3 seconds.
- **A new download always takes over** from the copy already running. It used
  to give up when the running copy was slow to answer (its friend's computer
  gone), and the old version kept running.
- The window no longer freezes for up to 20 seconds when the session's
  computer cannot be reached.
- `HENOSIS_FORCE_RELAY=1` makes the app skip direct addresses when joining,
  to test the relay from one network.

## 0.7.5

- **The logo is the app's icon**: on Henosis.exe in File Explorer, on the
  window, and on its taskbar button.
- After an update, an open Henosis window reloads by itself, so it shows the
  new version instead of the old one until it is reopened.

## 0.7.3

- **No more endless "a newer version arrived first".** A project folder that
  was synced in an earlier session kept that session's sync state, so when a
  project of the same name in a new session used the same folder, Henosis
  retried every few seconds and never synced. The old state is now set aside;
  nothing is lost, and a file that differs is kept as a conflict copy.

## 0.7.2

- **Samples are found by name**, like FL Studio does, when the path stored
  in the project no longer matches the folders on disk (a pack re-extracted
  or renamed after you used it). Such a sample used to count as missing, so
  it never travelled with the project.

## 0.7.1

- **A new session starts clean.** "Start a new session" is now the main
  button on the start screen (and what Enter does). The session already on
  the computer is listed underneath, with who is in it, if you want to
  continue it instead.
- **Joining a session starts clean too.** Projects from a session you were in
  before no longer follow you in as "No longer available"; their folders and
  files stay where they are.
- **Samples travel by themselves.** A sample a project uses from elsewhere on
  your computer (a pack in Downloads, say) is copied next to the project file,
  where FL Studio looks for it, and sent with the project. No button to
  remember. A sample that is only on your friend's computer shows as "not on
  this computer yet" and arrives once Henosis runs there.
- **A screen while connecting** says what is happening: looking for your
  friend's computer, going through the relay, signing you in.
- When you start a session, the window says what Windows' network question
  means. Allow is best; Cancel still works, through the relay.
- If Henosis ever crashes, the reason is written to
  `%AppData%\Henosis\crash.log`.

## 0.7.0

Download **Henosis.exe** and double-click it.

- **Connect from anywhere.** Your friend no longer needs to be on your Wi-Fi
  or on Tailscale. When no direct address works, the two apps meet through a
  small relay on Cloudflare. Nothing to set up: paste the code and press Join.
  Your friend's bar says whether you are connected directly or through the
  relay.
- **A calmer window.** The session is a bar across the top: whether
  everything is synced, who is in, how you are connected, and the invite code
  with a copy button. Each project shows its status and one main button,
  **Open in FL Studio**; the rest (show in File Explorer, sync now, stop
  syncing, remove) is in its ⋯ menu.
- **Send and update by hand.** Turn off Auto-send or Auto-update on a project
  and its **Send changes** or **Update now** button appears next to it.
- **Three color themes**: dark, light and teal, from the dots at the top
  right. The window remembers your pick.
- The console is a one-line strip at the bottom that shows what the app last
  did and counts new errors. Click it to open the full log.

## 0.5.0

Download **Henosis.exe** and double-click it.

- **One way to add a project.** Press **Add a project** and pick the folder
  that holds the `.flp`, or drag that folder onto the window from File
  Explorer. A browser never tells a page where a folder is on disk, so the app
  looks for it under your Documents, Desktop, Downloads and the rest of your
  home folder, matching the folder's name against the files inside it. It is
  linked where it really lives, never copied — except a lone `.flp` sitting in
  your FL Studio projects folder, which gets a folder of its own.
- A folder it cannot find, or something that is not a project, says so instead
  of guessing. The path box is still there under "Paste a path instead".

## 0.4.0

Download **Henosis.exe** and double-click it. That is the whole app: the sync,
the server and the window are inside it. The zip is the same thing plus the
command-line tools, the Linux server and the source.

Set up a session: type your name, press **Start a session**, press **Copy
code** and send the code to your friend. They open Henosis, type their name,
paste the code, press **Join**. Projects then appear on both computers by
themselves.

New in this version:

- **Remove from Henosis** takes a project out of the session for everyone;
  nobody's files are deleted. It is separate from **Stop syncing here**, which
  only unlinks the folder on your own computer.
- The debug console can be dragged taller or shorter, and remembers its size.
- Clearer first screen, help text and tooltips; the example folder path no
  longer loses its backslashes.

Fixed in 0.3.1, after testing on a real Windows machine:

- A session runs on port 8787 instead of a random one.
- Starting a session with a name that already exists on your own computer
  signs you back in instead of refusing it.
- The `.henosis` folder inside a project is hidden again.

Verified on Windows 11 with FL Studio 2025: opening a project is detected and
takes the lock, Ctrl+S uploads within seconds, and closing FL Studio releases
the lock.
