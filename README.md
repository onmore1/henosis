# Henosis

<p align="center">
  <a href="https://onmore1.github.io/henosis/"><img src="screenshots/carousel.gif" alt="Henosis: your projects with their history and the chat, a friend editing a project, older saves unfolded, joining with a code, settings, and the Dark, Notepad and Binary themes" width="800"></a>
</p>

Make FL Studio beats with a friend on two computers, with no zipping and
sending. You press Ctrl+S, your friend's copy updates by itself. One person
edits at a time, every save is a version you can go back to, and your samples
travel with the project.

Windows 10 and 11. Tested with FL Studio 2025. Free.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E7E52CJS5S)

**[Website](https://onmore1.github.io/henosis/)**

**[How to use it →](docs/guide.md)** (also under **Help** at the bottom of the app).

## Get it

1. Download **[Henosis-Setup.exe](https://github.com/onmore1/henosis/releases/latest/download/Henosis-Setup.exe)**
   (from the [latest release](https://github.com/onmore1/henosis/releases/latest)).
2. Double-click it. Windows may say **"Windows protected your PC"**, because
   the app is new and not code-signed yet: click **More info**, then **Run
   anyway**. Why this happens, and what to do if your antivirus complains:
   [If Windows or your antivirus warns you](#if-windows-or-your-antivirus-warns-you).
3. Henosis installs itself and opens. It goes into your user folder
   (`%LocalAppData%\Programs\Henosis`), with no administrator needed, and
   into the Start menu and Windows Settings, Apps, where you can uninstall
   it. You can delete the file you downloaded.
4. If Windows asks whether Henosis may use your network, click **Allow**.
   (It lets a friend on the same Wi-Fi connect directly; over the internet
   it works either way.)

Already have **Henosis.exe** from an older download? Once it has updated
itself to 0.9.2, a bar at the top offers **Install** (the **?** next to it
says what happens). Or run Henosis-Setup.exe: it takes over from the old
copy.
**Henosis.exe** is still in every release, for running Henosis without
installing it.

There is no account to make. When a new version is out, a bar at the top
offers **Restart now**; Henosis checks it against the release's signature
before installing it. To have new versions installed for you, turn on
**Install updates by themselves** in Settings, Updates. Everyone in a session
should run the same version.

While it runs, Henosis sits in the tray next to the clock. Its dot shows the
state: blue while syncing, amber while you edit in FL Studio, red when it
can't reach the session. The gear in the window's corner opens Settings:
notifications, colours, text size, Start with Windows.

## If Windows or your antivirus warns you

Henosis is new and not code-signed yet, so Windows and antivirus programs
don't trust it yet. You may see one of these:

- **"Windows protected your PC"** (SmartScreen) when you first open it:
  click **More info**, then **Run anyway**.
- **Your antivirus deletes Henosis-Setup.exe or Henosis.exe, moves it to quarantine or calls it
  a threat.** Check that your copy is the real one (below), then restore it
  from quarantine and allow it.
- **Smart App Control** (Windows 11) blocks it, with no **Run anyway**
  button. Smart App Control lets an app that isn't signed run only once
  Microsoft has seen enough people run that exact file, so Henosis can't
  run on those computers until it is signed.

**Check that your copy is the real one:**

1. Download it only from this repository's
   [Releases](https://github.com/onmore1/henosis/releases/latest) page.
2. In PowerShell, in the folder with the file, run
   `Get-FileHash .\Henosis-Setup.exe` (or `.\Henosis.exe`: they are the
   same program, with the same hash). It must match `sha256` in the
   release's
   [latest.json](https://github.com/onmore1/henosis/releases/latest/download/latest.json),
   the same file Henosis's own updater checks against.
3. If you like, upload the file to [VirusTotal](https://www.virustotal.com)
   to see what many scanners say about it.

**Why it happens:**

- **It isn't code-signed.** A code-signing certificate puts a checked
  publisher name on the exe. Without one, SmartScreen can only judge the file
  by how many people have run it, and every new version starts again from
  zero ([Microsoft explains it here](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)).
  A certificate costs money every year; signing is planned.
- **It's written in Go.** Antivirus programs see far fewer Go programs than
  C or C++ ones, and the way a Go program is built confuses them. The Go team
  says these reports are
  ["almost always a false positive"](https://go.dev/doc/faq#virus).
- **What it does looks suspicious to a scanner.** It runs in the background
  with no console window, can start with Windows, opens a network port so a
  friend can connect, talks to a relay on the internet, downloads its own
  updates and replaces itself, and reads and uploads the files in your
  project folders. That is exactly a sync app's job, but scanners that guess
  from behaviour count each of these against an unknown program.

**What keeps you safe:** an update is installed only if it carries the
Henosis signature and its hash matches the release, so nobody else can push
an update to you. Your projects go only to the people in your session, and
the relay can't read them (see
[How you connect](#how-you-connect-and-what-anyone-else-can-see)).

If your antivirus flags Henosis, you can tell its maker it was wrong. For
Microsoft Defender that's
[Submit a file for malware analysis](https://www.microsoft.com/en-us/wdsi/filesubmission).
Please also [open an issue](https://github.com/onmore1/henosis/issues) with
the name the antivirus gave it.

## Make a beat together

**You:**

1. Open Henosis, type your name, press **Start a session**.
2. Press **Copy code** and send it to your friend (Discord, Telegram,
   anything).
3. Press **+ Add project** and pick the folder with your `.flp`, or drag the
   folder onto the window.

**Your friend:** opens Henosis, types their name, pastes the code, presses
**Join your friend**. The project appears in their `Documents\Henosis` folder.

Then just work: open the `.flp` from that folder, make changes, Ctrl+S. While
one of you has the project open, the other sees "is editing" and can ask for
a turn.

The session lives on the computer that started it: that computer has to be on
with Henosis running for the others to sync. Closing the window does not stop
the app; **Quit Henosis** in Settings, Session, or in the tray menu, does.

## How you connect, and what anyone else can see

Henosis first tries to reach your friend's computer directly (same Wi-Fi, or
a private network like Tailscale). When that is not possible, it goes through
the Henosis relay, a small service on Cloudflare that only passes bytes
between the two apps:

- Everything that goes through the relay is **encrypted end to end**
  (AES-256-GCM, with keys made from the invite code). The relay cannot read
  your projects or change them.
- The relay is never told the invite code, only a hash of it, so it cannot
  join your session either.
- Nothing is stored on the relay and nothing is logged.
- Your projects, versions and comments live on the computer that started the
  session, not in a cloud.

Treat the invite code like a password: anyone who has it can join. **Make a
new code** in Settings, Session, locks out anyone with the old one.

The relay runs on Cloudflare's free plan, which has a daily allowance shared
by everyone. If it is used up, the app says so; it resets at midnight UTC,
and friends on the same network or on Tailscale are not affected.

## When something goes wrong

- **"Report a problem"** at the bottom of the window opens a GitHub issue
  with your version filled in. If the app crashed, attach `crash.log` from
  `%AppData%\Henosis`.
- The **Console** (Settings, Advanced, Show the console) shows what the app is doing; **Copy**
  puts it on the clipboard for a report. Invite codes and tokens never appear
  in it.
- The friend cannot connect: check that the host's Henosis is running and
  that you both have the same version.
- Windows or your antivirus warns about the exe: see
  [If Windows or your antivirus warns you](#if-windows-or-your-antivirus-warns-you).

## Everything else

### Taking a project out

Two different things, in each project's ⋯ menu:

- **Stop syncing here** unlinks that folder from this computer. The files stay
  where they are, the project stays in the session, and you can download it
  again later from "In the session, not on this computer".
- **Remove from Henosis** (only on projects you added) takes the project out
  of the session for everyone. Its versions and comments are deleted from the
  server; nobody's files are touched. Your friend's app then says the project
  is no longer available and offers to take it off their list.

### The debug console

Turn it on in Settings, Advanced. It sits at the bottom of the window and shows what the app does as it happens:
every button you press (lines starting with `>`), every upload and download,
when FL Studio opens or closes a project and which window titles it saw, lock
changes, and every error in red.

Drag the strip along its top edge to make it taller or shorter, or press Hide
to put it away; the size and the state are remembered. "show details" adds the
fine grain (each request, timings), and "Copy" puts the whole console on the
clipboard. The same lines go to `%AppData%\Henosis\agent.log`. Tokens and
session codes are never written to either.

### History, notes and comments

The right-hand side of the window shows the history of the project you have
selected (click a project card to switch).

- **Add a note to your next save:** type one and press Set, and the next save is
  recorded under that text, like a commit message. Without a note the app
  describes the change itself ("Changed My Song.flp").
- **Comments:** pick a version, write, Send. Everyone in the session sees them.
- **Restore** brings an older version back as the newest one. Nothing is
  rewritten; the restore is itself a new version.
- Old versions are kept 3 days by default; the project's owner can change that
  in the project's ⋯ menu. Comments disappear together with their version.

### How it behaves

- **Saving:** the app waits until FL Studio has finished writing (about two
  seconds), then uploads. A file is uploaded once however many versions use it.
- **Working together:** when you open a shared project in FL Studio, the app
  takes the project's lock. Your friend sees "you are editing". When you close
  the project, the lock is released.
- **Opening while a friend edits:** you can look around. Your saves stay on
  your computer. When your friend is done, close the project and it updates;
  if you saved in the meantime, your version is kept next to theirs as
  `name (conflict, you, date).flp`.
- **A project open in FL Studio is never changed underneath it.** Updates wait
  until you close the project.
- **A computer that vanished while editing:** its lock expires after 10
  minutes. The owner can also press Break the lock on the project.
- **Solo projects** need no lock and no friend: it is a backup with history,
  and it syncs between your own computers.
- **Samples outside the project folder** are copied next to the `.flp`,
  where FL Studio looks for samples it cannot find at their original place,
  so they travel with the project.
- **Safety:** a missing folder is never treated as "delete everything"; a
  change that removes more than half of the files asks first; files replaced
  by an update are kept 7 days in the hidden `.henosis\trash` folder.
- Not synced: `Backup\` (FL Studio's own backups), temporary files, and
  `.henosis\`.

## Known limits

- Windows only. The app window uses WebView2, which comes with Windows 10 and 11 (without it, Edge or Chrome).
- One person edits a project at a time; a save made while a friend edits is
  kept as a conflict copy, never lost.
- A `.flp` with audio recorded inside it (Edison, Slicex) is uploaded whole
  on every save.
- Not code-signed yet, so Windows and some antivirus programs warn about it
  (see [above](#if-windows-or-your-antivirus-warns-you)).

## Support Henosis

Henosis is free and stays free. If it saves you time, you can buy me a
coffee on Ko-fi:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E7E52CJS5S)

## Screenshots

| | |
|:-:|:-:|
| <img src="screenshots/session.png" alt="Your projects, the history of the selected one, and the chat" width="420"> | <img src="screenshots/editing.png" alt="A project card that says max is editing right now" width="420"> |
| Your projects, their history and the chat | A friend is editing, so the project waits for them |
| <img src="screenshots/history.png" alt="Several saves in a row by one person, unfolded into a list" width="420"> | <img src="screenshots/join.png" alt="The first screen: start a session or join with a code" width="420"> |
| Several saves in a row, unfolded | Start a session or join with a code |
| <img src="screenshots/settings.png" alt="Settings: the invite code, the people in the session and what they may do, updates" width="420"> | <img src="screenshots/theme-dark.png" alt="The window of a friend who is editing, in the Dark theme" width="420"> |
| Settings | Your friend's window while they edit, in Dark |
| <img src="screenshots/theme-notepad.png" alt="The same window in the Notepad theme" width="420"> | <img src="screenshots/theme-binary.png" alt="The same window in the Binary theme" width="420"> |
| Notepad | Binary |

The names, projects and pictures are made up.

## License

See [LICENSE](LICENSE). The fonts that come with the app are listed, with
their licences, in [THIRD-PARTY.md](THIRD-PARTY.md).
