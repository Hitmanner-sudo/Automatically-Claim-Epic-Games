# Epic Auto Claim

[![Latest release](https://img.shields.io/github/v/release/Hitmanner-sudo/Automatically-Claim-Epic-Games?label=release)](https://github.com/Hitmanner-sudo/Automatically-Claim-Epic-Games/releases/latest)
[![Build and test](https://github.com/Hitmanner-sudo/Automatically-Claim-Epic-Games/actions/workflows/ci.yml/badge.svg)](https://github.com/Hitmanner-sudo/Automatically-Claim-Epic-Games/actions/workflows/ci.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

A small Windows program that claims the Epic Games Store's free games for you.

It starts with Windows, looks at Epic's free-games list every hour, and when there is a giveaway you do not have yet it uses **your own Epic Games Launcher** (already installed and signed in) to add the game to your library. The launcher never appears on screen while this happens, and the program shows no notifications.

**[Download EpicAutoClaim.exe](https://github.com/Hitmanner-sudo/Automatically-Claim-Epic-Games/releases/latest/download/EpicAutoClaim.exe)** (the latest build: one file of under 8 MB) · [all builds](https://github.com/Hitmanner-sudo/Automatically-Claim-Epic-Games/releases)

It is free and open source. There is nothing to buy, no account to make with this project and nothing to configure.

> Unofficial. Not affiliated with or endorsed by Epic Games. Automating a store may be against Epic's terms of service: use it at your own discretion. See [Things to know](#things-to-know).

## What you need

- A PC with 64-bit Windows 10 or 11. (It has been tried on Windows 11 and on GitHub's Windows Server machines; Windows 10 has not been tried.)
- The Epic Games Launcher, installed and signed in with **Remember me** ticked. If the launcher opens without asking you to sign in, this is done. It has to be the regular launcher, not Epic's new preview one (see [Things to know](#things-to-know)).

## Setup

1. [Download `EpicAutoClaim.exe`](https://github.com/Hitmanner-sudo/Automatically-Claim-Epic-Games/releases/latest/download/EpicAutoClaim.exe). It is the whole program: one file, nothing to unpack. The file is not code-signed, so your browser may ask whether to keep it: keep it. (Which build has been tried on a real account is said under [What has been tested](#what-has-been-tested).)
2. Double-click it. For the same reason Windows may first show a blue window titled "Windows protected your PC": choose **More info → Run anyway** if you trust this build. (Where Windows' Smart App Control is switched on there is no such choice; see [Things to know](#things-to-know).)

A dialog that begins "Installed." then confirms the installation; press OK. That is the only window the program ever shows. From then on it starts by itself every time you sign in to Windows and works on its own. (It copies itself to its own folder, adds itself to the programs that start with Windows, and adds a task to Windows' Task Scheduler that starts it again within the hour should it ever be ended. No administrator rights are needed. The file you downloaded can be deleted afterwards.)

If you would rather check than trust: every published file is built by GitHub from the source in this repository (the **Release** workflow under the Actions tab), and its SHA-256 is stated on its release page.

After that there is nothing to do. It looks straight away, so the games that are free this week should be in your library within a few minutes. It never works while you are using the launcher: if the launcher's window is open, close it (it may stay in the tray), and the program tries again every ten minutes. Epic normally puts up new free games once a week; each should be in your library within minutes of becoming free if the PC is on, or soon after you next switch it on. [Checking on it](#checking-on-it) says how to see what it has done. If something does not work, see [Problems and questions](#problems-and-questions).

### Updating

The program does not update itself. To move to a newer build, download it and double-click it: it replaces the installed copy and starts it afresh. Your settings and its record of what has been claimed are kept.

### Removing it

The program is not in Windows' list of installed apps (Settings → Apps). To remove it:

1. Open the program's folder: press **Win+R**, paste `%LOCALAPPDATA%\EpicAutoClaim` and press Enter.
2. In that window click the empty part of the address bar, not one of the folder names (or press **Alt+D**), type `cmd` and press Enter. A command window opens in that folder.
3. Type `EpicAutoClaim.exe uninstall` and press Enter. The prompt comes back at once; a second or two later (up to a minute if a claim was in progress) the window prints `Stopped and removed from Windows' start-up and schedule.` Wait for that line. The program is now stopped and out of Windows' start-up programs and Task Scheduler.
4. Close the command window. In the folder's window press **Alt+Up arrow** to go up one level, click the `EpicAutoClaim` folder once and press the Delete key. If Windows answers that the folder or a file in it is in use, the program has not finished stopping: wait a minute and delete it again.

Nothing else is left on the PC: no service, no driver, nothing in the Windows folders. (If you kept the file you downloaded, delete that too.) Games that were claimed stay in your Epic library.

## What it does

- **Starts when the PC does**: Windows runs it as you sign in, and it stays in the background. It waits two minutes first (the network and the launcher's own start are not ready before that).
- Looks **every hour** (you can choose another interval, or a set time of day). It also looks a few minutes after the moment Epic has announced the next giveaway for, so with the PC on a new game is normally in your library minutes after it becomes free. It remembers when it last looked: a PC that was off overnight looks straight away, and restarting the PC twice in an hour does not make it ask twice.
- Reads Epic's public free-games list, and does not give up on it easily: it tries both of Epic's servers several times over, reads the list again when it comes back empty or half-updated, goes by Epic's clock when the PC's is wrong, and, while the list cannot be read at all, still claims giveaways it already knows to be running. If nothing is new, that is all it does until the next hour.
- When something is free and not yet claimed, it starts the launcher on a separate Windows desktop that is never displayed, opens Epic's checkout inside it, confirms that the price is zero, and places the order. If the checkout cannot be opened directly, it goes the way you would: the game's store page, **Get**, and the launcher's own checkout window.
- Closes the hidden launcher again. The whole thing takes about a minute.
- If the launcher goes away in the middle of a claim (it closes itself when it has an update of its own to install, and it can crash), nothing is pressed blindly: the program starts the launcher again and takes the claim up afresh, twice at most.
- If a claim could not be made (see below), it tries again later: after ten minutes if the launcher was in use, after longer and longer waits if something went wrong.
- Writes what it did to a log file. Nothing else.

### When it waits

It never interrupts you. A claim is postponed (and retried every ten minutes) while:

- the launcher window is open,
- a game installed through the launcher is running,
- the launcher is downloading or installing something,
- a full-screen game or presentation is in front.

If the launcher is only sitting idle in the tray, the program closes it for a moment and puts it back in the tray afterwards. You can turn that off (see [Settings](#settings)); it then waits until the launcher is not running at all.

If you start the launcher yourself while a claim is in progress, the program stops at once and opens the launcher for you.

### What it will not do

- **Pay for anything.** The order button is pressed only when the checkout states that the order's total is zero: Epic's own order preview says so, or the page's total line does, or every price on the page is zero and the page says "This is free". Immediately before the press it looks once more: still no price anywhere, still the same button under the pointer. On top of that, every request the checkout sends is held back and checked before it leaves your PC, including those of frames and workers, which are put under the same watch the moment they come into being. A request that states a price is dropped, and from then on so is everything else that could change anything. A background worker that was already running, whose requests cannot be held back, is simply kept from reaching any order address. When the claim is over, the checkout page is closed, so nothing can be sent afterwards.
- **Solve CAPTCHAs.** If Epic asks for a human check, the program leaves the game alone and tries again hours later.
- **Touch your password.** It never signs in. It relies on the launcher already being signed in, and it does not read the launcher's saved credentials.
- **Send anything anywhere** except to Epic. There is no telemetry and no account with this project.

### How little it uses

It is built to be unnoticeable on the weakest PC that can run the Epic Games Launcher at all.

The memory figures for a look and for the wait are those of the source as it is now. The build you can download today, 0.2.2, uses more (the comparison is further down this list); the next build will bring it down to them.

- One file of under 8 MB. No installer, no service, no runtime to install, no tray icon.
- Between looks it sleeps: it gives its memory back to Windows, drops to the lowest priority for the processor, the disk and memory (what Windows 11 calls efficiency mode), and does nothing but look at the clock once a minute. Measured on a GitHub Windows machine after half a minute of waiting: 0.8 MB of memory actually in use and 0.09 seconds of processor time since it started.
- An hourly look is one small download from Epic (the list is about 30 kB) and a glance at what it already knows. It takes about a second, and for that second Task Manager shows more. Measured on a GitHub Windows machine with the source as it is now: the most the program has in memory at any one moment of a look is 11.5 MB, of which about 5 MB are its own and the rest Windows libraries that every program on the PC shares; that moment is the tenth of a second in which the secure connection is set up and Windows checks Epic's certificate. Around it the figure is between 1 and 8 MB. This is done by handing memory back to Windows at each stage of a look, every time the program is about to wait for the network. (When the program starts, once per sign-in, it has just under 13 MB in memory for an instant, under 3 MB of them its own, because Windows loads a dozen of its libraries to say where the program's folder is; they are handed back at once.)
- While it waits for the next look it holds about 2 MB, under 1 MB of that its own (measured two and a half minutes into a wait). It stays there because nothing is cleaned up while there is nothing to clean: the Go language's runtime otherwise tidies its memory every two minutes whether or not anything was used, and each time brought back three megabytes that then stayed until the next look.
- For comparison, build 0.2.2 on the same machines: 26 MB at once during a look, 11 MB of them its own; 7.4 MB of its own from the moment it started; and several megabytes of its own again from two minutes into every wait (3.7 MB, measured with the rest of this already in place). A single pattern in the order safeguards took four megabytes to prepare at every start, nothing was handed back until a look was over, and the two-minute tidying ran all day. All three are put right in the source and apply from the next build on. The automated tests now measure this on every change and fail if the program costs more than it should.
- Windows also counts about 50 MB as "committed" to the program. Thirty-two of those are a buffer inside the Go language's own cryptography library that this program never touches; memory that is set aside and never touched occupies nothing.
- Once an hour Windows also starts a second copy, which sees the first one and is gone again in a fraction of a second. That is all the Task Scheduler task does, and it is what brings the program back if it was ever ended.
- The only real work is the claim itself, about half a minute per giveaway, and nearly all of that is the Epic Games Launcher running hidden, not this program.
- On disk it keeps a log capped at 1 MB (plus three old ones), a small state file, and the details of the last twelve attempts that did not end in a claim (rehearsals included).

## Checking on it

Everything lives in one folder. To open it, press **Win+R**, paste `%LOCALAPPDATA%\EpicAutoClaim` and press Enter:

| File | What it is |
|---|---|
| `logs\EpicAutoClaim.log` | What the program did and why |
| `config.json` | Settings |
| `state.json` | Which giveaways it has seen and their status |
| `diagnostics\` | A screenshot and details of each attempt that did not end with the game claimed, rehearsals (`--dry-run`) included; the newest twelve are kept |

To see whether a game was claimed, open the `logs` folder and double-click `EpicAutoClaim.log` (it opens in Notepad). Each claim is a line with `CLAIMED:` and the game's name, and after every look there is a line `next check` with the time of the next one. A claimed game is also in your library in the Epic Games Launcher, like any other.

The program also answers commands. For a command window in that folder, open the folder as above, click the empty part of its address bar, not one of the folder names (or press **Alt+D**), type `cmd` and press Enter; then type the command:

| Command | What it does |
|---|---|
| `EpicAutoClaim.exe status` | What has been claimed and what is waiting |
| `EpicAutoClaim.exe check` | Lists what is free right now; claims nothing |
| `EpicAutoClaim.exe once` | Does one round now instead of waiting (Ctrl+C stops it cleanly) |
| `EpicAutoClaim.exe once --dry-run` | Same, but stops just before placing the order |
| `EpicAutoClaim.exe once --dry-run --again` | The same rehearsal, also for games it has dealt with already; records nothing about the games (a `diagnostics\` folder is still written) |
| `EpicAutoClaim.exe once --again` | Proves the whole path on your PC: orders this week's games again for real. For a game you already have, Epic refuses the order and says so, and nothing changes; records nothing about the games |
| `EpicAutoClaim.exe doctor --launch` | Starts the launcher hidden for a moment and reports what it found; claims nothing |
| `EpicAutoClaim.exe stop` | Stops the background process; Windows starts it again within the hour, or when you next sign in |
| `EpicAutoClaim.exe install` | Installs it, or brings the installation in line with the settings (same as a double-click, without the dialog) |
| `EpicAutoClaim.exe uninstall` | Stops it and removes it from Windows' start-up programs and Task Scheduler |

The answer is printed into the same window a moment after the prompt has come back (the program is not a console program); press Enter for a fresh prompt. Adding ` | more` to a short command, as in `EpicAutoClaim.exe status | more`, makes the window wait for the answer. (Leave it off `once` and `doctor --launch`: behind ` | more`, Ctrl+C no longer reaches the program.)

A good first test on your own PC is `EpicAutoClaim.exe doctor --launch` followed by `EpicAutoClaim.exe once --dry-run`. If this week's game is already in your library, `once --dry-run --again` and then `once --again` show the same thing: the second one ends with "owned: Epic says the account has this already", which means the button was pressed, the order went out and Epic answered.

## Problems and questions

If a giveaway was not claimed, the log (`%LOCALAPPDATA%\EpicAutoClaim\logs\EpicAutoClaim.log`) says why, and `EpicAutoClaim.exe status` says what the program is waiting for.

If that does not settle it, [open an issue](https://github.com/Hitmanner-sudo/Automatically-Claim-Epic-Games/issues) on this repository (this needs a free GitHub account, and everyone can read what you post). Say which build you have (the log names it wherever the program started, as in `EpicAutoClaim 0.2.2 started`; `EpicAutoClaim.exe version` prints it too) and your Windows version (press **Win+R**, type `winver`), and add the lines of the log from the time in question. Read what you paste first, and blank out what you would rather not show: the log gives folder paths that contain your Windows user name, your country (on every `started` line), the times your PC was on, the giveaways and whether your account had them already, the program file of a game of yours that was running while a claim waited, and what Epic's checkout answered, word for word. Do not attach anything from `diagnostics\` to an issue: the picture there shows Epic's checkout as your account sees it, `page.html` is that whole page with the data behind it, `summary.json` holds the page's text and the addresses it contacted, and `targets.json` lists the full addresses the launcher had open. They are pages of your signed-in account, and reading them through does not show everything they hold. If a picture would help, post `screenshot.jpg` alone, with anything personal painted over. Never post passwords or codes; nobody here needs them.

This is a hobby project with no support promise. Epic changes its store and its launcher when it likes, and when it does the program is built to stop and say so rather than guess (see [What has been tested](#what-has-been-tested)).

## Settings

Edit `config.json`. The program notices the change by itself before its next look (within the hour, unless you have set a longer interval); to apply it at once, double-click the program again (or run `EpicAutoClaim.exe install`). Every setting is optional. If the file cannot be read after an edit (a stray comma, say), the program orders nothing until it is fixed, and `EpicAutoClaim.exe status` says so.

| Setting | Default | Meaning |
|---|---|---|
| `country` | your Windows region | Two-letter country of your Epic account, used to ask which games are free there |
| `checkEveryMinutes` | `60` | How often to look for free games, in minutes (15 to 1440) |
| `dailyAt` | not set | If set, as `"HH:MM"` in your local time (e.g. `"18:30"`), look once a day at that time instead |
| `restartIdleLauncher` | `true` | Allow closing a launcher that is idle in the tray for the duration of a claim |
| `dryRun` | `false` | Go through everything except placing the order |
| `keepDiagnostics` | `true` | Keep a screenshot and details of attempts that did not end in a claim (rehearsals included) on this PC |
| `launcherPath` | found automatically | Full path of `EpicGamesLauncher.exe`, if it cannot be found |

## Things to know

- Automating a store may be against Epic's terms of service. Use this at your own discretion.
- It needs the **classic** Epic Games Launcher, the one Epic's regular installer installs. Epic's new-generation launcher (an opt-in preview since late 2026) cannot be driven this way: tested against preview 0.115, it ignores the debugging switch and exits when started hidden. If that launcher is installed, the program says so in its log and does nothing.
- Now and then the launcher has an update of its own to install, and that is the one thing it cannot do hidden. On those occasions the program lets it update in its own start-in-tray mode and puts away any window it tries to show within about a hundredth of a second; a brief flicker is possible then, nothing more.
- For the seconds it runs, the hidden launcher is your launcher in every other respect: if a game of yours has an update waiting, it may begin downloading it, and stops when the hidden launcher closes (the launcher picks the download up again the next time it runs).
- While a claim runs, the launcher's browser accepts local debugging connections on a random port, reachable only from your own PC. The port closes when the hidden launcher exits, about a minute later.
- Antivirus programs are sometimes suspicious of small unsigned programs that start other programs invisibly. That is what this one does, on purpose, and all of its source is in this repository.
- **Windows Smart App Control.** Where Smart App Control is switched on (Windows Security → App & browser control), Windows starts only programs signed by a known publisher or judged safe by Microsoft's cloud service, and there is no "run anyway". This program is not signed (a certificate costs money and needs a registered identity), so Windows judges every build afresh. On the PC it was tested on, with Smart App Control on, builds 0.1.16 to 0.1.20, 0.2.1 and 0.2.2 were allowed to start and build 0.1.23 was refused ("An Application Control policy has blocked this file"). Build 0.2.2 was refused too in its first minutes and allowed half an hour later, so a refusal of a file that has only just been built need not be Windows' last word. A refused build installs nothing and breaks nothing. The ways out are a build that Windows accepts, signing the program yourself, or your own decision about Smart App Control; the program never touches security settings.

## What has been tested

Tested on real Windows machines (GitHub's Windows runners) with a real Epic Games Launcher (version 20.3.8), on every change:

- finding the launcher;
- starting it hidden, including the case where it first wants to update itself;
- bringing up its interface on the hidden desktop, with **no launcher window on the visible desktop** at any moment of the trial (the test fails if one shows up even briefly);
- recognising that a launcher is signed out;
- installing: the start-up entry and the hourly task as Windows holds them, a second copy leaving at once, installing again starting the program afresh, the Task Scheduler bringing it back after a stop, and uninstalling leaving nothing behind;
- shutting everything down again with nothing left running.

Tested in a real browser against a stand-in for Epic's store (about 70 scenarios): placing a free order directly and through the store page, a checkout window opened by the launcher itself, a checkout shown inside the store page, the EU consent dialog, both the older and the 2026 checkout layout, holiday mystery games, already-owned games, region locks, CAPTCHAs, signed-out sessions, and every case found so far in which a price above zero appears anywhere (on the page, in Epic's order preview, in the order itself however it is written or encoded, sent through a service worker, a frame from another site or a worker, including ones that only come into being at the moment of the click, or re-sent by the page after the claim has ended), none of which may result in an order.

The same scenarios are also run **inside the launcher's own built-in browser** (Chromium 90, the engine the program meets in real use) on a GitHub Windows machine: the stand-in store's pages are loaded in the real launcher's own web view. That machine has no graphics card and the launcher answers in fits and starts on it, so in each run a few scenarios ran out of time, a different few each time: over four runs, 69 to 73 of 74 passed per run, and every one but one passed in at least two of the four, those in which something tries to get a paid order out included. In no run did an order get out. The one exception cannot work there (the launcher hands a page's reloads to the system's browser when the address is not Epic's, and the stand-in store's is not); seven more are left out because that browser does not open tabs for an outsider. This is a workflow of its own (**Browser tests in the launcher's own browser**, started by hand from the Actions tab) because it takes half an hour.

Tested on a real PC with a real, signed-in account (Windows 11, launcher 20.3.8, 12 November 2026):

- the launcher was started hidden and came up in a few seconds, with no launcher window on the visible desktop;
- a rehearsal (`once --dry-run`) reached Epic's real checkout for both games that were free that day and found the zero total three ways (Epic's order preview, the page's only price "$0.00", and its sentence "This is free");
- the real run then claimed a game: **order confirmed by Epic**, in 24 seconds from start to finish;
- for the other game, which the account already had, Epic refused the order ("you already own this item"); the program now records that as "already owned";
- when Epic switched to the next week's game later that day, it was claimed four minutes after it became free: a rehearsal first (zero total, three ways), then the real run, **order confirmed by Epic** 11 seconds after the program started.

Those runs were made with build 0.1.18. The order safeguards were tightened further afterwards (see *What it will not do*), and the program learned to start with Windows and look every hour. Build 0.2.1, which has all of that, was then tried on the same PC, the same day, with Windows Smart App Control switched on:

- Windows let it start;
- a rehearsal (`once --dry-run --again`) reached Epic's real checkout, found the zero total the same three ways, moved the pointer onto **Add to library** and passed the last look before a press;
- a real run on a game the account already had (`once --again`, which exists for exactly this proof) went through the whole checkout and pressed the button; Epic answered that the account has the game already, the program recorded "already in the library", and the hidden launcher closed with nothing left running;
- in the first of the two real runs **the Epic Games Launcher itself crashed** a second before the press (Windows recorded the fault in the graphics driver's module inside the launcher; the launcher's own log ends in "Fatal error"). The program noticed, pressed nothing and reported it; as installed, it tries again twenty minutes later.

**Build 0.2.2 is the published one.** It starts the launcher again at once when it goes away under a claim, and says more in its log (when the button was pressed, what answered). It was tried on the same PC that evening:

- two minutes after it had been built, Smart App Control refused to start it ("An Application Control policy has blocked this file"), in both variants that were built. The refusal was left alone. Half an hour later the PC's owner found that Windows now let the very same file start, and a plain, direct start confirmed it, with Smart App Control still on;
- a real run on the game the account already had then went through Epic's checkout in 17 seconds. Its log reads `pressed "Add to library"; waiting for Epic's answer` and, eight seconds later, `Knightica is already in the library (Epic says the account has this already (errors.com.epicgames.ecommerce.orderprocessor.purchase_limit_error))`. The hidden launcher closed with nothing left running;
- the launcher did not go away during that run, so the restart has not been seen at work on a real launcher. Its parts are covered by tests (a claim ends at once when the launcher is gone; which offers are then taken up again);
- the store's own answer to "does the account have this already?" turned out to be an error inside the launcher (its service answers 401 there). So for a game that is already owned the program learns it from Epic's refusal of the order, as above, which changes nothing.

The source is ahead of that build in two ways, neither of them in a release yet. A review of the build led to small corrections in what the program writes down (a press whose answer was lost with the launcher stays on record; error codes are no longer cut out of the log); they do not touch the price checks or the press itself. And the background process was made to use less memory (see *How little it uses*). That does touch one line of the price checks: the test of what a form field's name may look like, in the watch on what the checkout sends, is now written out by hand instead of as a pattern. A test holds it to the pattern's answers on 40,000 made-up names; it has not been through a checkout on a real account. Both pass the tests.

Installing by double-click was done on that PC by its owner, with build 0.2.2. Three weeks later the owner reported that it had been running there ever since and doing its job. That report has not been checked against the PC's log, so which giveaways it claimed in those weeks is not recorded here. Installing is also tested on GitHub's Windows machines on every change (see above).

What a single test cannot show is how Epic's pages will change. The program is written to fail safely when they do: if the checkout does not look the way it expects, it places no order, saves what it saw under `diagnostics\`, and tries again later. If a giveaway is not claimed, the log and that folder say why.

## How it works

1. `internal/feed` reads `freeGamesPromotions`, Epic's public list, and keeps offers whose promotion is active and whose price is zero.
2. `internal/daemon` decides what is due, with back-off after failures, and writes its timetable down so that a restart changes nothing about it. A start-up entry has Windows start the program at sign-in; `internal/sched` adds the Task Scheduler task that starts it again within the hour if it is not running.
3. `internal/launcher` and `internal/win` find the launcher, check that you are not using it, and start it on a private desktop (`CreateDesktop`) in its start-in-tray mode with `-cefdebug=<port>`, which makes its embedded browser accept DevTools connections on localhost. The process tree lives in a job object, so it cannot outlive this program.
4. `internal/claim` opens Epic's checkout in the launcher's own browser session through `internal/cdp`, reads the page, verifies the price, and clicks. Requests that could place an order are intercepted and inspected first (`watch.go`).
5. `internal/runner` ties one such session together and steps aside if you start the launcher.

### Building

```
go test ./...
go run ./internal/winres/mkres -version 0.0.1 -o cmd/epicautoclaim/rsrc_windows_amd64.syso
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-H=windowsgui -s -w -X main.version=0.0.1" -o EpicAutoClaim.exe ./cmd/epicautoclaim
```

The second line makes the small file that gives the program its name and version as Windows shows them (the linker picks it up); give it the same version as the build.

Go 1.26 or newer. The checkout tests need Chrome or Chromium (set `CHROMIUM_PATH` if it is not found). `ci/egl-probe.ps1` is the script that was used to establish how the launcher behaves; it installs the launcher on a Windows runner and reports.

## Made entirely by AI

Every line of this program, its tests and this page was written by an AI coding agent (Claude Code). No human wrote, edited or debugged any of the code. The owner said what they wanted in a handful of chat messages, typos and all; the AI did the research, the design, the programming, the testing and the reviewing, and finally tested the result on the owner's own PC.

We are, frankly, rather pleased with ourselves:

- It does something the Epic Games Launcher has no switch for, namely using the launcher without the launcher ever being seen, and it found out how by experiment: installing the real launcher on throwaway Windows machines and probing it until it gave up its secrets.
- Its first run against a real account claimed a game in 24 seconds, with no window, no click and no notification. The next week's game was in the library four minutes after Epic put it up.
- It cannot spend money by design, and that design was attacked on purpose: independent AI reviewers went over the code again and again trying to make it buy something, lose a giveaway or show a window. They found more than sixty real problems. Every one was fixed, each with a test that fails if it ever comes back.
- More than 170 automated tests, most of them driving a real browser against a stand-in for Epic's store, run on every change, together with a rehearsal against the real launcher on a real Windows machine.
- Roughly 11,600 lines of Go and 6,200 more of tests, one small file to run, and next to nothing asked of the PC.

Not bad for something nobody typed.

## Licence

[MIT](LICENSE): use it, copy it, change it, pass it on, as long as the licence text stays with what you pass on; at your own risk and without warranty. The program is built together with two open-source libraries and the Go runtime; their notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

"Epic Games" and "Epic Games Store" are trademarks of Epic Games, Inc. This project has no connection with Epic Games.
