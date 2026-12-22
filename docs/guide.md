# How to use Henosis

Henosis keeps one FL Studio project in sync between you and your friends. You
press Ctrl+S; everyone else's copy updates by itself. One person edits at a
time, every save becomes a version you can go back to, and your samples travel
with the project.

- [Start](#start)
- [The window](#the-window)
- [Working together](#working-together)
- [History, notes and comments](#history-notes-and-comments)
- [Settings](#settings)
- [When something goes wrong](#when-something-goes-wrong)
- [Questions](#questions)

## Start

**On the computer that keeps the projects (usually yours):**

1. Open Henosis. Click your name at the top right (**Click here to change**)
   to set the name and picture your friends will see.
2. Press **Start a session**.
3. Press **Copy code** in the strip at the top and send the code to your
   friends (Discord, Telegram, anything).
4. Press **+ Add project** and pick the folder that holds your `.flp`, or drag
   the folder onto the window. Projects found in your FL Studio projects folder
   are offered as buttons under the list; one click adds them.

**Your friend:** opens Henosis, sets their name the same way, presses **Join
with a code**, pastes the code and presses **Join**. Your projects appear in their `Documents\Henosis` folder.

The session lives on the computer that
started it, so that computer has to be on with Henosis running for the others
to sync. Closing the window does not stop the app; it keeps running in the
tray next to the clock.

**Coming back:** the session on your computer is listed under **Your
sessions**; press **Open**. Use the same name as before to come back as
yourself. **Start a new session** sets the old one aside (nothing is deleted).

**Connect with a server address and a token** (under the code box) is only for
people who run their own Henosis server. With an invite code you never need it.

## Deleting a session

On the first screen, the trash can next to *Open* deletes the session this
computer keeps: everyone in it, every version, the comments and the chat.
A window asks first; Cancel is the default. Your project folders and files
stay where they are. To get there from inside a session, use Settings →
Session → **Leave the session**.

## The window

Henosis opens in a window of its own (with WebView2, which comes with
Windows 10 and 11). Links open in your browser. Right-click in a text box
for Cut, Copy, Paste and Select all. Closing the window puts Henosis in
the tray, where it keeps syncing; the tray icon opens it again.

- **The strip at the top** says how sync is going, who is in the session (with
  their pictures), how you are connected, and, on the host, the invite code.
  Press anyone's picture to see it big.
- **Chat**, under the history on the right: messages to everyone in the
  session. Press Enter to send. A friend's message also shows as a
  notification when the window is in the background.
- **Each project** is a row: its light, its name, what is happening, and one
  button. **Open** opens it in FL Studio. **Send** and **Update** show up only
  when you turned automatic sending or downloading off and something is waiting.
- **⋯** next to a project holds everything else:
  - *Send every save by itself* / *Download new versions by themselves*: turn
    these off to decide yourself when your saves go out or new versions come in.
  - Send changes now, Update now, Sync now.
  - Show in File Explorer, Mute notifications.
  - Rename… (for everyone; the project's owner, and whoever the host lets).
  - Keep old versions… (how many days; the project's owner and the host).
  - **Stop syncing here**: unlinks the folder on this computer. Your files
    stay, the project stays in the session, and you can download it again from
    *Not on this computer*.
  - **Remove from Henosis** (owner only): takes the project out of the session
    for everyone. Its versions and comments are deleted from the server;
    nobody's files are touched.
- **Lights:** green up to date, orange you are editing, blue syncing, yellow
  something is waiting for you, red a problem.

## Working together

- **Opening a project** in FL Studio makes you the editor. The others see
  "*you* is editing" and their copy updates with every Ctrl+S you make.
- **Closing it** in FL Studio (or opening another project) hands the project
  back.
- **Ask for it:** while someone edits, press **Ask *name* for it**. They get a
  notification. You get in line; when they close the project it is kept for the
  first in line for a minute, and you get **Your turn**.
- **Let *name* edit:** the editor can hand the project over without closing
  FL Studio. **Take the project back** undoes it.
- **Saving while someone else edits:** your save stays on your computer. When
  they are done, close the project; it updates, and your version is kept next
  to theirs as `Song (conflict, you, date time).flp` and sent to everyone, so
  nothing is lost. Listen to both and delete the one you don't need.
- **A computer that vanished while editing:** its lock runs out after 10
  minutes. The project's owner can also press **Break the lock**; the person
  who had it is told and can press **Take the project back** later.
- A project open in FL Studio is never changed underneath it. New versions
  wait until you close it.
- **Samples** used from outside the project folder are copied next to the
  `.flp` (FL Studio looks there), so they reach your friends too. A sample
  nobody has (deleted, or from a computer that isn't in the session) is
  listed on the project; FL Studio plays the project without it.

## History, notes and comments

The column on the right shows the history of the selected project (click a
project to switch).

- **Add a note to your next save:** the next version gets your text instead
  of the app's description ("Changed Night Drive.flp"), like a commit message.
  Most people never need it.
- Several saves in a row by one person show as one entry: the newest, with
  "*N* earlier saves by *name*" under it. Press it to see them all.
- **Comment:** pick a version, write, Send. Everyone in the session sees it.
- **Delete** (if the host lets you) takes an older save and its comments out
  of the history for everyone. It asks first. The newest save, the project
  as it is now, can't be deleted.
- **Restore** brings an older version back as the newest one. Nothing is
  rewritten; the restore is a new version itself. Close the project in FL
  Studio first.
- Old versions are kept 3 days unless the owner changes it. Comments go
  together with their version.

## Settings

The gear in the corner.

- **Your picture:** choose a picture (or click your name on the first screen);
  everyone sees it next to your saves and comments. It is shrunk to a small
  square, kept on your computer, and goes with you into every session.
- **Session:** the full invite code, **Make a new code** (the old code stops
  working for new people), the people in the session, **Stop the session**,
  **Leave the session**, **Quit Henosis**. The host can **Remove** someone,
  for a name made by mistake or a friend who left; their saves stay in the
  history. **What friends may do:** the host ticks, for each friend, *Add
  projects* (on unless the host turns it off), *Rename projects*, *Delete
  saves* and *Invite people* (a friend who may invite gets **Copy invite
  code** in the strip at the top). Saving, restoring, commenting and
  chatting are for everyone. *Other ways to connect* holds the addresses friends reach you on
  and adding one by hand (a public IP or a domain, if you forwarded port
  8787).
- **Updates:** Henosis looks for a new version when it starts, when you open
  its window, and every 3 hours. When one is out, a bar at the top offers
  **Restart now** and a notification tells you. Turn on *Install updates by
  themselves* and Henosis installs them a few seconds after a save that is
  being sent has gone (FL Studio can stay open), or, with *Wait until I
  close FL Studio*, only when no project is open. Everyone in a session
  should run the same version.
- **Notifications:** which ones you want, and whether they show while the
  window is in front. Mute a single project from its ⋯ menu.
- **Appearance:** colours (Mono, black and white, unless you pick another),
  text size, and **Animations** (turn them off and nothing in the window
  moves).
- **This computer:** **Install** (when Henosis still runs from the file you
  downloaded) and start with Windows.
- **Advanced:** your own relay, and the console (a strip at the bottom with
  everything the app does, for when something goes wrong).

## When something goes wrong

- **Report a problem** (bottom of the window) opens a GitHub issue with your
  version filled in. If the app crashed, attach `crash.log` from
  `%AppData%\Henosis`.
- **The console** (Settings, Advanced) shows every button press, upload,
  download and lock change; **Copy** puts it on the clipboard. Invite codes
  and tokens never appear in it. The same lines are in
  `%AppData%\Henosis\agent.log`.
- **A friend can't connect:** check that the host's Henosis is running and
  that you all run the same version.
- **"Windows protected your PC"** on first start: click **More info**, then
  **Run anyway**. The app isn't code-signed yet.
- **Uninstalling:** Windows Settings, Apps, Installed apps, Henosis,
  **Uninstall**. Your projects, their history and your settings stay on the
  computer, so installing again picks up where you left off.
- **Antivirus flags the exe, or Smart App Control blocks it:** see
  [If Windows or your antivirus warns you](../README.md#if-windows-or-your-antivirus-warns-you)
  for why, and how to check that your copy is the real one.

## Questions

**Where are my projects stored?** Your own folders stay where they are. The
versions live on the computer that started the session (Settings, Session
shows where). Nothing is stored in a cloud.

**Who can see my music?** Only the people in your session. When friends can't
reach you directly, the traffic goes through the Henosis relay encrypted end
to end; the relay can't read it and keeps nothing. Treat the invite code like
a password.

**Does it work alone?** Yes: a project only you use is a backup with history,
and it syncs between your own computers.

**What isn't synced?** FL Studio's own `Backup\` folder, temporary files, and
the hidden `.henosis\` folder (which keeps replaced files for 7 days).
