---
title: Changelog
description: Product updates, release highlights, and upgrade notes for tterminal.
---

# Changelog

Notable changes to tterminal, written for the people who use it: what changed,
why it matters, and whether you need to do anything after updating.

## v0.2.18

*December 2026.* Servers stop on force-quit, and Laravel output looks right
again

- **Servers stop even when tterminal is force-quit.** If the app crashed or
  was force-quit, the dev servers it started (Next.js, Laravel, Flutter and
  terminals' processes) used to keep running, holding their ports, until you
  opened tterminal again. A small watchdog now stops them the moment the app
  goes away, however it goes away.
- **Terminals no longer pretend to be an AI agent.** When tterminal was
  started from an AI agent's session (for example Claude Code), its
  terminals inherited that agent's markers, and tools that check for agents
  changed their output: Laravel's artisan and Prompts commands came out plain,
  with no boxes or colors. Those markers are now dropped at launch.

## v0.2.17

*December 2026.* Laravel's colored badges read again on a light terminal

- **Colored badges read again on a light terminal.** Laravel's ` INFO `,
  ` DONE ` and ` FAIL ` badges (and any white-on-color output) showed dark grey
  text on a light terminal. White now stays white on colored blocks in the
  Slate Sky Light, Inkwell Paper and GitHub Light themes, and plain white text
  on the white page is still darkened automatically so it stays readable.

## v0.2.16

*December 2026.* Fixes 0.2.15 closing immediately on launch

- **The app opens again.** 0.2.15 quit the moment it started, because it
  looked for its Git library in a Homebrew folder instead of carrying its
  own. The Git library is now built into the app, so it no longer depends on
  anything installed on your Mac.

## v0.2.15

*December 2026.* Agent worktrees are watch-only, Rust and Go kits, a new
start page, and merges wait for your OK

- **Worktrees an agent makes no longer start your stack.** When an agent
  (Claude or Codex) makes its own worktree (to cherry-pick or test something on the side), the
  row under your project now opens the live agent view, showing what that
  agent is doing, instead of installing dependencies and starting the dev
  server as if it were a new branch of yours. This covers worktrees made in
  an agent's scratch folder too, not only subagent worktrees, and Codex's
  worktrees as well as Claude's: the view reads either agent's session log
  to show its commands, edits and messages. Right-click →
  *Adopt* still turns one into a normal workspace.
- **Laravel for Rust and Laravel for Go.** Apps made with Laravel's new Rust
  and Go frameworks get their own Stack kit: `laravel dev` starts the server,
  queue worker and Vite when you open the project, and ⌘J has Migrate,
  Routes, Build assets and the rest. Health checks the code with clippy or
  `go vet`, runs `cargo test` or `go test`, and checks formatting, after each
  agent turn and before a pull request, the same way it does for your other
  stacks. When Laravel Herd serves the app (a parked or linked folder, or
  a Herd proxy to its port), the Stack card and ⌘J O open its `.test`
  domain. New project can create them too (it needs the new Laravel
  installer from laravel.com).
- **Rust and Go projects.** Any Cargo or Go project now gets the same Health
  checks (clippy or `go vet`, tests, formatting), a Run button for
  `cargo run` / `go run .` (it doesn't start on its own), and Build and Tidy
  shortcuts. New project has plain Rust and Go starters as well.
- **Projects open on a clean start page, not the Plan.** Opening a project,
  or closing its last tab, now shows a centered page with **Terminal**,
  **Claude** and **Codex** (press T, C or X) and *Run a command…* (⌘J).
  The Plan and Messages tabs are still there and open when you click them.
- **The Orchestrator is gone; shipping is open to every agent.** The **+**
  menu's *Orchestrator* row and its role in Project settings › Agents are
  removed. Any Claude or Codex agent running in your project can now check a
  feature's status, run its checks, open its pull request, and merge or
  archive it. An agent never merges on its own: a **Merge** dialog opens
  in the app and nothing merges until you click it. Asking for a new
  feature branch always opens the New feature dialog for you to confirm.

## v0.2.14

*December 2026.* See and switch branches from the Stack panel.

- **See and switch branches from the Stack panel.** Click the branch name at
  the top of the Stack panel (*⎇ main*) to see your other branches, newest
  first, with their last commit, plus the ones that exist only on GitHub.
  Click one to switch to it. A branch you're working on as a feature opens
  that feature instead. If you have uncommitted changes, tterminal asks you
  to commit or stash them first, so nothing gets carried over by surprise.
  *Fetch* checks GitHub for branches pushed from elsewhere.

## v0.2.13

*December 2026.* Group projects into collections in the sidebar, and a
calmer Laravel Health card.

- **Collections in the sidebar.** Group related projects, like a product's
  website, app and admin, or a folder of packages, into a collection: the
  new folder button at the bottom of the sidebar opens a dialog where you
  name it and tick its projects. Each collection shows
  its running projects first and folds the rest into one *N inactive* row.
  Click a collection's chevron to fold it to one line, which still shows a
  dot for each running project. Drag a collection to reorder it, drag a
  project under a collection to move it there, or use *Move to collection*
  on a project's row. Double-click a collection's name to edit it, and an
  empty one offers *add projects*. *From a folder…* in the dialog adds every
  project inside a folder (say `~/Sites/Packages`) in one
  go: anything with git, a project file such as `package.json` or
  `requirements.txt`, or code files of its own, while folders of only images
  or data are skipped. Until you make a collection, the sidebar looks as it did.
- **Laravel's Health card is back to its core checks.** The Env keys,
  Failed jobs and Scheduler rows are gone, along with their switches in
  Project settings › Stack: Health shows Migrations, Tests and Pint again.
  Opening a project no longer reads `.env`, `queue:failed` or
  `schedule:list`. `env_keys`, `failed_jobs` or `schedule` entries left in a
  project's config are ignored.
- **Removing a project no longer reloads the window.** Removing the project
  you had open used to blank the window behind a loading screen and rebuild
  everything; tterminal now switches to your next project in place.
- **Tests no longer turn red after a commit.** When an agent committed its
  work, the tests that run after its turn found no changed files to test, and
  Health showed Tests as *didn't finish · exit 0* in place of the passing
  result. A run that tests nothing now leaves the last result as it was.

## v0.2.12

*December 2026.* Firebase, device tools and link checks for Flutter apps;
failed jobs, scheduler and .env keys for Laravel; History tab is back

- **Tell your simulators apart.** The device list showed every simulator
  as *iPhone 18 Pro*. Each one now shows its iOS version (*iOS 27.2*), and
  says *in use by* and the project's name when another project's app runs
  on it, so you can pick a free one.

- **Health stops asking to send what's already fixed.** After an agent's
  turn, the line at the top of Health kept offering *Send to Claude* even
  when you had fixed the failures and every row was green. It now drops each
  failure once that check passes again, and disappears when nothing is left.

- **Find out why a link opens Safari instead of your app.** In *Open a
  link…*, an `https` link gets a *Check setup* button. It checks that your
  app claims the domain, that the domain serves its link file, that the file
  names your app (with the right team) and opens that path, and, on iOS,
  that Apple's copy of the file matches. Each problem comes with the fix.

- **Failed jobs, the scheduler and missing .env keys for Laravel.** Health
  in the Stack tab has three new rows. *Failed jobs* turns red when queue
  jobs fail, lists the newest with Retry and Forget, and can hand them to
  your agent; it checks again after each agent turn. *Scheduler* lists your
  scheduled tasks with when each runs next, and *Run now* runs one at once.
  *Env keys* names the keys in `.env.example` that your `.env` is missing.
  Each can be switched off or rescheduled in Project settings › Stack. They
  read your app's state, so they never run with the checks before a pull
  request, and checking them never runs a task or retries a job.

- **Device tools for Flutter apps.** The wrench on a running device opens a
  link in the app (test deep links), switches the app to Arabic or English,
  sets a clean 9:41 status bar for screenshots, resets permissions, or gives
  the app a fresh start. Works on iOS simulators and Android devices.

- **Test pushes on the iOS simulator, and plain-language reasons.** On an
  iPhone simulator, *Send a test push* now goes straight to the simulator,
  so it works even without an FCM token or Firebase. That route checks how
  your app shows a notification, not real delivery: test that on an Android
  emulator or a real iPhone, where the push goes through Firebase. When a Firebase button
  is off, the device card now says why: the app doesn't use App Check, has
  no debug provider, or never prints its FCM token.

- **Firebase without the Console.** When a Flutter app prints its App
  Check debug token, the key button on the device now offers *Register in
  Firebase*: tterminal adds the token to the right Firebase app, named after
  the device and the day. The bell button sends a test push (title, body,
  deep link) to the device's FCM token, and Android devices get a switch for
  Analytics DebugView. tterminal uses your existing `firebase login`, and
  agents can do the same through two new MCP tools.

- **See what was committed, without leaving tterminal.** The review card at
  the top of the Stack tab now lists every commit you're about to push or
  review, not just three: *Show all* expands the list and marks the ones
  you already reviewed. Click any commit to open its changes as a tab.

- **A History tab is back.** Column 3 has a third tab, History, with the
  workspace's commits newest first: a feature's own commits since its base,
  or the whole history on the main checkout. Commits you haven't pushed sit
  at the top, the rest are grouped by day, and releases show their version.
  Filter by message, load older commits 50 at a time, and click one to see
  its changes. `⌘3` now cycles Stack → Changes → History.

- **Fixing a merge conflict takes you back to Merge.** After an agent
  resolved a conflict on a feature with an open pull request, the card could
  start over at Checks and offer *Create pull request* again, with no way to
  reach Merge. Now the feature remembers its PR: once the fix is pushed and
  GitHub says it merges cleanly, the card goes straight back to *Merge*.
  *Update from main* on a feature with a pull request now also pushes the
  updated branch, so Merge merges what you see. Features already stuck this
  way recover the next time you open them, and a PR closed on GitHub lets
  you open a new one.

- **The review card's buttons stay inside the card.** In a narrow column,
  *Create pull request* could stick out past the card's edge. Now the
  smaller button beside it shortens its label instead.

## v0.2.11

*November 2026.* Agents redraw properly when you return to them, and light
mode and colors are fixed throughout.

- **Agents look whole when you come back to them.** After a long session,
  returning to a Claude or Codex pane could show it with the prompt box's
  borders and the footer missing until you restarted the agent. tterminal
  now asks the agent to redraw its full screen when the pane is shown again.

- **Terminals follow light and dark mode.** The default terminal colors are
  now *Follow app theme*: a dark slate terminal in dark mode and a white one
  in light mode, switching when the app does. Before, the default was a black
  terminal even in light mode. If you had picked *Inkwell OLED* on purpose,
  choose it again in Settings › Terminal. Dim grey text, find highlights and
  the active pane tab are also easier to read on every theme.

- **Light mode looks right from the first frame.** tterminal no longer
  flashes dark before switching to light at startup. The window's title bar,
  dropdown menus and scrollbars follow the theme you picked in tterminal
  rather than the macOS setting, dialogs and menus sit above the page in
  light mode instead of below it, and changing the theme updates every open
  window at once.

- **Easier-to-read colors throughout.** Secondary text, placeholders, status
  labels and badges, buttons and toggles now meet standard contrast in both
  light and dark mode.

## v0.2.10

*November 2026.* A fix for tterminal closing itself when you open the
lid, and removing a Flutter device from the Stack tab.

- **No more crash when you open the lid.** tterminal could close itself a
  second or two after the Mac woke up, taking your terminals with it. It
  happened when a window reloaded while it was still waiting on the app, and
  that case is now handled safely. If anything in the app ever does fail
  unexpectedly, it now ends only the part that failed instead of the whole
  app, and the cause is written to `~/Library/Logs/tterminal/panic.log`.

- **Remove a Flutter device and pick another.** Each device on the Stack
  tab's Services card now has an × that stops the app there and takes the
  device off the card. If it was the device *Run* used last, *Run* asks you
  to pick a device again instead of reopening the same simulator.

## v0.2.9

*November 2026.* Watch Claude's subagents work live, fixes for a crash
while agents edit files and a blank window after sleep, and a broad security
and reliability pass.

- **Safer development profiling.** The local report endpoint rejects foreign
  web pages, invalid JSON, and oversized reports, and handles file errors safely.

- **Updated native security dependencies.** Git bindings, TLS validation,
  compression, XML parsing, and runtime dependencies have received available
  security fixes.

- **Updated development tools.** Patched frontend build and test dependencies
  remove known advisories in Vite, Vitest, PostCSS, and their dependencies.

- **Lighter Activity inspection.** Expanding a terminal's process tree reads
  only those processes instead of first sampling the whole machine.

- **Cancelling project setup stays cancelled.** Cancellation waits for an
  active preparation step, then removes the unfinished project and skips later
  setup stages instead of continuing into Git or reporting success.

- **Less code at startup.** The Changes editor and syntax languages now load
  when you first open Changes, reducing the initial JavaScript download.

- **Feature status stays current.** Review badges, repository state, and
  archived feature details update reliably. Changes arriving during a refresh
  are picked up afterward, and closed projects stay out of the sidebar.

- **MCP connections stay within your Mac account.** Both ends verify the
  connecting account before exchanging requests. Socket cleanup also preserves
  unrelated files and other accounts' sockets.

- **Safer API credential storage.** Replacing the local API token now repairs
  permissive file permissions and avoids writing through symlinks or exposing
  a partially saved token.

- **Local CLI traffic stays local.** The `tterminal` CLI bypasses shell proxy
  settings and refuses redirects, keeping its API token and terminal traffic
  on the local connection.

- **Reliable simultaneous saves.** Concurrent state saves use separate private
  temporary files, preventing partial state or failed saves when agents and the
  app save at the same time.

- **Bounded terminal buffering.** Heavy terminal and installer output now
  slows its producer when delivery falls behind, keeping queued output from
  growing without limit while preserving every byte and the final output.

- **Watch a Claude subagent work.** When Claude sends a helper agent off to
  work in its own worktree, that row now says *agent* in the sidebar, and
  opening it shows the agent live instead of an empty workspace: its task,
  what it's doing right now, its newest edit typing itself out under a
  moving cursor, and a feed of every file it read or changed and every
  command it ran. When it finishes you get a summary of what it changed,
  and the row leaves the sidebar once the agent cleans up its worktree.

- **Fixed a sudden crash while agents edit files.** Counting changed lines
  could take the whole app down when an agent or a build rewrote a file at
  the same moment. Those counts and the Changes diffs are now read in a
  separate git process, so a race only skips one refresh.

- **No more blank window after sleep.** Coming back to a Mac that slept
  (seen on a nearly empty battery) could leave the window showing nothing
  but its background. tterminal now checks the window when you return or
  focus it, repaints it, and reloads it if it doesn't answer. Your
  terminals and agents keep running through the reload.

## v0.2.8

*November 2026.* One chat that runs your features for you, a Stop button
for a whole project, and a cleaner + menu.

- **The Orchestrator: one chat that runs your features.** On a project's
  main checkout, press **+** › *Orchestrator* (or ⌘T then O) and tell it
  what you want built.
  - **It makes the branches.** Once you agree on the work it creates the
    feature branches itself, no dialog, and you stay in the chat. They show
    up under your project as usual, each with an agent already working.
  - **It talks to the agents.** Feature agents bring their questions to the
    Orchestrator; it answers what it can and brings you only what it
    can't decide, saying which branch is asking.
  - **It ships.** When an agent reports done, it runs the checks, sends any
    failures back to be fixed, and opens the pull request. It always asks
    you in the chat before merging, then archives the merged branch.
  - Pick which agent plays it, and its model, in Project settings ›
    Agents › Orchestrator. Unset, it's your Implementer.
- **Stop a whole project from the sidebar.** Hover a project that has
  something running and click ■ *Stop project*: every agent, terminal,
  command and dev server in the project and its features stops, along with
  the Stack's dev command and any Flutter app. Your feature branches stay.
- **A simpler + menu.** Terminal first, then a divider and the agents:
  Orchestrator, Claude, Codex, every row the same height. Claude and Codex
  start straight away on their usual model; the model and effort pickers
  are gone. The menu's dividers now show in dark mode too.
- **Timeline is gone** from the + menu and from the project row's hover
  actions.

## v0.2.7

*November 2026.* Start a new project without leaving tterminal, and an
*Add project* that no longer freezes the app.

- **New project.** *✦ New* at the bottom of the sidebar (or *create a new
  one from a template* on the welcome screen) makes a project for you:
  Laravel, Flutter, Next.js, Python (uv), Tauri, an empty folder, or your
  own command. Pick where it goes and a name, and tterminal runs the
  framework's own installer.
  - **Its questions become cards.** Starter kit, testing framework,
    package manager… each question the installer asks shows up as a card
    you answer with a click or the arrow keys, in whatever order and
    wording the installer uses today. Nothing is hard-coded, so a question
    Laravel adds next month shows up too. You can always type into the
    installer's own output instead.
  - **Answers are remembered.** Tick *Save this answer* and the next
    project from that template answers it for you; the dialog lists what it
    will answer, and ✕ forgets one.
  - **Ready to work.** Git is set up on your branch with a first commit
    (the installer's own commit is kept when it makes one), and the project
    opens in its workspace with its dev server already starting.
  - **Nothing half-made.** Closing the dialog or pressing *Stop* while the
    installer runs asks first. Stopping, or an installer that fails,
    removes everything it made so *Try again* starts fresh; a failure keeps
    the installer's output so you can see why.
- **Add project no longer freezes the app.** On macOS 27, opening the folder
  picker (*Add project* in the sidebar, the welcome screen or ⌘O) could hang
  the whole window, especially while a terminal was busy, until you
  force-quit. The *Save output* panel had the same problem. Both open
  normally now.

## v0.2.6

*November 2026.* A real Logs page, Stack cards that fit the sidebar, and a
few fixes for things that got in the way.

- **Logs is a proper viewer now.** The Logs button opens one full page with
  a tab per process (server, queue, vite, each Flutter device…) and an *All*
  tab that interleaves them in the order they arrived. Each line has its
  time, errors stand out in red with *Copy* and *Send to agent* (the error
  and its stack trace), and long stack traces fold after six frames. Find
  with ⌘F, show *Errors only*, toggle wrapping, copy what's shown or clear
  the screen. Links open in your browser and `file:line` references open
  the file in your editor. It follows new output until you scroll up, then
  offers *Jump to latest*.
- **Stack cards fit the sidebar.** Device and service names no longer get
  cut to "iPh…": each card has a header with the name and status, its
  details below, and the controls in a row of their own. A stopped service
  folds to a single line.
- **Remove a Flutter screenshot.** Hover a device's screenshot and press ×
  to clear it from the card.
- **Running clocks keep counting.** A running test's timer no longer
  restarts from zero when you switch to another project and come back.
- **Cleaner Health rows.** The *PR* tag next to each check's name is gone;
  Ship still waits on the same checks.

## v0.2.5

*November 2026.* A calmer, more premium Stack tab: one spinner per run,
Health rows that line up, the same ▶ ■ ↻ controls on every stack, and a
Next card that shows the commits or files it's about to act on.

- **One spinner per run in Stack.** Running tests used to light up a
  spinner in the Health header, another beside it, one on the Next card
  and one on the agent's turn. Now only the row that's actually running
  moves: a slim ring with *Running tests…*, what it covers and a live
  timer. Headers stay still and say what's running, folded cards show a
  thin sweeping line, checks waiting their turn read *up next*, and the
  Next card fills a progress bar while the PR checks run. Pulsing dots
  are gone too, and the cards have a cleaner finish.
- **Health reads at a glance.** Every check is one tidy row: its name,
  then the result in colour (*3 passed*, *2 errors*, *up to date*) with
  the details after it, and a *Run* button in the same place on every row,
  including a *Check* button for migrations that are up to date. The card's
  status (*all passing*) now sits next to the title, and *Run all* is a
  proper button, so you can tell the two apart. The tests bar and the
  separate *Run all tests* button are gone.
- **One set of run controls everywhere.** Services, checks, actions and
  the dev server all use the same ▶ play, ■ stop and ↻ restart icons
  instead of a mix of *Start*, *Run*, *Stop* and *Restart* buttons. The dev
  server's controls sit once, in its header (no more second Stop / Restart
  row under it). The Services card gets *Start all* / *Stop all* next to
  its title, like Health's *Run all*. Commands such as *Build assets* now
  show a terminal icon instead of a play icon.
- **A calmer Next card.** It now shows the commits it's about to review,
  push or open a pull request with, then one button bar: the main action
  (*Push*, *Create pull request*) on the right and the optional move
  (*Review with Claude*) with ⋯ on the left, so the next step no longer
  sits in a row of look-alike buttons.
- **Logs sits with the dev server's controls, and every lane opens.** The
  *Logs* button moved from the bar under the dev card up to its header,
  next to restart and stop. On the Dev page, quiet lanes no longer fold
  into thin strips: every process's column opens expanded.
- **Every stack looks the same.** The Flutter app card now matches the
  dev server card: the device, its status, then *Logs* and ⚡ hot reload,
  ↻ hot restart and ■ stop in its header, instead of a separate *Hot
  reload* / *Restart* row and a *Logs* button in the bottom bar. *Run on
  your device* uses the same ▶ button, the Dev page's header uses ↻ ■ ▶
  too, and a Tauri rebuild shows one spinner instead of two.
- **The commit step shows what you're committing.** When you have
  uncommitted changes, the Next card now lists the first changed files with
  their +/− counts above *Commit all*, the same way it lists the commits
  before a review or push.

## v0.2.4

*October 2026.* Health without the extra bar: each check's row shows its
own progress and live output. The agent review before a pull request is
optional, and the Next card's ⋯ menu no longer gets cut off.

- **No more before-PR bar in Health.** The "Before-PR checks passed on
  this commit" / "New commit since…" bar is gone. Each PR check's row shows
  its own spinner, ✓ or ✕, the running row shows its latest two lines of
  output underneath, a failed row has *View* for its output and *Fix*,
  and the Next card still tells you when a new commit needs the checks
  again.
- **Agent review before a pull request, when you want it.** Once the PR
  checks pass, the Next card shows *Create pull request* with *Review with
  Claude* (or your Reviewer) beside it. Review first if you like, or go
  straight to the PR: it no longer stops to ask about unreviewed commits.
- **The Next card's ⋯ menu fits in the window.** It now opens aligned to the
  right edge of its button and measures itself, so long items like *Review
  3 commits with Claude* are no longer cut off at the edge of the window.
  Shared sidebar, pane, and file menus keep the same 8px gap from the window
  edges, including when opened near the top.

## v0.2.3

*October 2026.* Agents that open a feature branch for you (with your OK),
a Health card that lists each check once and agrees with itself, and one
button style across the app.

- **Agents can start a feature branch for you.** Tell an agent "make this a
  feature" (or let it suggest one) and it opens the New feature dialog
  already filled in: name, base branch, template, plan, and a handoff
  message with everything you discussed. Edit anything, press *Create*, and
  the worktree is set up and an agent starts in it with the handoff, so you
  continue the work there. The agent can ask for Claude or Codex with a
  model and effort, and the dialog shows that choice for you to keep or
  change. Once the new agent is running, the first one gets its ID so it can
  keep talking to it. *Cancel* tells the agent you said no. Agents use the
  new `feature_start` MCP tool; nothing is created without your click.
- **A tidier Health card.** Each check is one row with its name on top and
  what it ran on underneath, so nothing wraps into broken lines in the
  narrow column. The before-PR run is now a single line above the rows
  (running, new commit since it ran, what failed) instead of a second list
  of the same checks, and its results fill the rows themselves, so the
  banner and the rows never disagree. The card only says "all passing" when
  every check has actually run.
- **One button style everywhere.** Buttons now come in two sizes: small
  inside panels and cards, and a step larger in dialogs and settings. Only
  the main action of a card or dialog is filled; everything else is
  outlined or plain text. The oversized Start dev, Restart / Stop and Hot
  reload buttons and the mixed-size dialog footers are gone, and Approve is
  no longer solid green.

## v0.2.2

*October 2026.* A simpler Stack tab with one "Next" step, branches that
open an agent for you, ideas in the plan that start their own branch, and
dev logs side by side.

### The Stack tab

- **Workflow became one "Next" card.** Column 3 is now *Stack* and
  *Changes*. Stack starts with a card that says the one thing to do now
  ("Commit 3 changed files", "Review 2 commits, then push", "Tests fails, so
  no PR yet", "Create pull request") and gives you that button. Everything
  you need only sometimes (Pull, Push, review again, update from main,
  archive…) is in its ⋯ menu. When there's nothing to do it just says
  "Up to date with origin". A new branch says "Nothing to ship yet" instead
  of showing disabled buttons. *Commit all* moved to the Changes tab, and
  Health tags the checks that must pass before a pull request with **PR**.
  `⌘3` now switches between the two tabs.
- **Stack cards collapse.** Services, Health, Actions, Open, Routes and
  Detected fold down to one line with a status dot: green when everything
  runs or passes, amber when only part of it does, red when it's stopped or
  failing. The line still says the count ("2 of 2 running"). A card that
  turns red opens on its own once, so a crash or a failing test is never
  hidden. What's open is remembered per project.
- **Check results in one place.** The "Claude finished" card is gone. After
  an agent's turn, Health leads with one line ("Claude finished · checked 4
  changed files") above the same rows it always shows, with *Send to Claude*
  when something failed. The checks run before a pull request show their
  rows in Health too. Error lines a turn left in the logs show on Services.
  If a turn fails while you're looking elsewhere, you get one toast; a clean
  turn just turns Health green.
- **The Stack tab waits for a new branch.** While a branch is still setting
  up or installing, its services, checks and actions are blurred and can't
  be clicked, and each card says what it's waiting for. `⌘J` tells you the
  same instead of opening. Links stay clickable.

### Branches and agents

- **New branches open an agent for you.** The new-feature dialog has
  *Start Claude when the branch is ready* (your project's Implementer) and
  what it gets: your idea sent, your idea in its input for you to send, or
  nothing. Once the branch's setup has finished, the agent opens in the
  worktree. It's a normal agent that stays open when it's done, ready for
  follow-ups. Your choice is remembered per project; untick the first box
  to create a branch without an agent.
- **Start building an idea from the plan.** Write ideas as phases in your
  project's plan. Each one gets a **Start building** button: it opens the
  new-branch dialog already filled in from the phase, and asks what Claude
  should get: the phase sent so it starts right away, the phase typed into
  its input for you to edit and send, or nothing. The new branch's plan gets
  the phase and its steps, and the idea in your project plan shows the
  branch it's being built on, with **Open**. Once the branch is merged, the
  phase counts as done.
- **New branches start their dev server by themselves.** When a workspace
  is missing `vendor` or `node_modules` (a fresh branch) and its dev server
  starts on open, the Stack tab installs the dependencies first and then
  starts the server — no more *Install*, then *Start*. Meanwhile the dev
  card is covered by a placeholder saying what it waits for (the branch
  setup, the install, then the start), with nothing to click. If the
  install fails, its output stays on the card and automatic startup waits,
  even if the install left partial dependency folders behind. **Retry
  install** stays available in that case; after a successful retry the
  pending checks run and the server starts.

### Dev page

- **Dev logs side by side.** The Dev page now shows each process (server,
  queue, logs, vite…) in its own column, using the full height, instead of
  short stacked rows. A lane with errors gets more room, and a quiet one
  like vite folds into a thin strip you can click to open. A Columns / Rows
  switch in the page header is remembered per project, and a narrow window
  shows rows by itself.

### Changed

- **Commands are easier to spot.** A running command (a dev or build
  server) and a terminal now get the same size tile as Claude and Codex
  in the tab bar and the sidebar, with a play or prompt icon, instead of
  a small faint arrow.

### Fixed

- **Clear in Messages clears everything.** A message that had been stuck as
  "queued" or "waiting for reply" for a long time (its agent long gone)
  survived every Clear. Clear now keeps only replies sent within the last
  hour, which can still arrive. Clear also asks in a proper dialog now,
  with how many messages it hides, instead of squeezing "Clear all?" into
  the filter row.

## v0.2.1

*October 2026.* A Tauri kit, one list of checks, and a simpler New tab.

### Stack kits

- **Tauri.** Open a Tauri project and the Stack tab knows it: *Run app*
  (`⌘J R`) starts `tauri dev` and shows the build as it goes (crates
  compiled, rebuilding after a Rust edit, window open). Compile errors and
  panics come with file and line and *Send to agent*. Health runs clippy,
  tsc, ESLint, `cargo test` and `cargo fmt --check`; after an agent turn only
  the checks for what changed run. Actions build the release `.app` and
  `.dmg`, regenerate ts-rs bindings, make icons, and start iOS or Android dev.
  The app doesn't start when you open the project, because the first Rust
  build takes minutes.

### Changed

- **A simpler New tab.** The `+` now sits right after Plan and Messages and
  stays there however many tabs you open. Its menu has Terminal, Claude,
  Codex, Timeline, the three grids and *Run a command…*, each with a single
  key: `⌘T` then `C` opens Claude. Saved commands moved out of this menu;
  they're in the Stack tab and `⌘J`.
- **One list of checks.** Stack › Health now holds every check. Switch on
  *Before a pull request* for a check (lint, typecheck and tests are on by
  default) and the Workflow tab's Checks stage runs it on the whole project.
  If a check already passed on that commit with nothing uncommitted, it isn't
  run again and shows *from Health*. Checks you had under Project settings ›
  Worktrees keep running; *Move to Stack* there puts them in Health.
- **New tabs open beside you.** Whatever you open goes right after the tab
  you're in, not at the end of the strip.

## v0.2.0

*October 2026.* tterminal starts a new version line here: 0.2.0 is the
starting point, and each release counts up from it until 1.0, the version we
call stable.

This release turns tterminal into a workspace that knows your stack. Open a
Laravel, Flutter, Next.js or Python project and the dev server, the checks and
the commands you run every day are one click — or one key — away. The window is
lighter too: browsing, editing files and reading history now happen in the
tools you already use.

> **Updating from 1.1.x:** download 0.2.0 from the website once. The built-in
> updater only moves to higher version numbers, so it won't offer 0.2.0 to a
> 1.1.x install. From 0.2.0 on, updates arrive in the app as before.

### Stack kits

- **Laravel.** Opening a Laravel project starts `php artisan dev` (or your
  `composer run dev` on older apps), unless a tab already runs one. Every
  process — server, queue, logs, vite — is listed from the moment it starts,
  with its URL and error count. Pending migrations come with a Migrate
  button; test failures show file and line, *Send to agent* and *Re-run
  failed*. Missing `vendor` or `node_modules`? It offers to install them.
- **Your Herd domain, first.** When Laravel Herd serves the project (a linked
  site or a parked folder), the site link opens its domain
  (`https://shop.test`) instead of `localhost`.
- **Flutter.** *Run on* the device you used last, or pick a device, simulator
  or emulator (it boots first). While the app runs: hot reload, hot restart,
  a screenshot, logs per device, and copy the Firebase App Check debug token
  or the FCM token. Run on several devices at once. Health shows `dart
  analyze` problems, tests and formatting. Ready-made actions build the
  Android App Bundle or APK, the iOS IPA or web, and handle packages and pods.
- **Next.js.** The dev server starts with your package manager; compile and
  runtime errors show with file and line and *Send to agent*. Your routes are
  listed — a click opens the page, and `/orders/[id]` asks for the id.
  TypeScript and ESLint run after each agent turn; Vitest or Jest on demand.
  Monorepos: pick which Next app runs.
- **Python.** Django, FastAPI and Flask, with uv, Poetry, pipenv or a
  `.venv`. The dev server starts in the project's environment (with a Celery
  worker when you use Celery). Tracebacks show the exception and the line in
  your code. Migrations (Django or Alembic), Ruff after each agent turn, mypy
  or pyright and pytest on demand.
- **Checks after every agent turn.** When Claude or Codex finishes changing
  files, tterminal runs the project's checks on what changed — tests,
  formatting, type checks, or a hot reload and a screenshot for Flutter — and
  shows the result with *Send to agent* and *View changes*. Nothing goes to
  the agent unless you click.
- **⌘J, then one letter.** The routine commands from anywhere, including a
  focused terminal: restart the dev server, run tests, migrate, typecheck,
  build, open the site. Rebind it in App Settings › Keybindings.

### The Stack tab

- **Stack · Workflow · Changes.** The right-hand column now leads with Stack:
  everything that runs in the workspace, in three groups — *Services* keep
  running, *Health* checks pass or fail, *Actions* run when you ask.
- **Project settings › Stack.** One place for what starts when you open a
  project, what runs after each agent turn, and whether a new feature branch
  starts its dev server once it's set up. Every command — the kit's and yours
  — in one list per group: switch it on or off, drag to reorder, edit it, or
  reset a kit command. *Add a command* searches what the project already has
  (`php artisan` commands, composer and package.json scripts, Makefile
  targets) so you pick instead of typing.
- **First-open setup.** The first time you open a project with a kit, four
  short questions set it up; *Use defaults* skips them.

### Messages

- **Messages per branch, and Clear.** Each feature branch's Messages tab lists
  only what its own agents sent and received. *Clear* empties a tab when
  you're done (replies still on their way stay).

### Reliability

- **No leftover dev servers.** Dev servers and anything started in a terminal
  tab are stopped when you close the tab, when its shell exits, and — if
  tterminal ever stops unexpectedly — the next time it opens. Your servers
  keep their usual ports.
- **No more "address already in use" loops.** `php artisan serve` gets a free
  port when others are taken (a `SERVER_PORT` in your `.env` still wins).
- **Restart without the flicker.** Restarting keeps every process and its
  output on screen until each one is back.

### Changed

- **Browser settings are now Links.** Project settings › *Links* holds the
  project's URLs (site, admin, Telescope, Mailpit, docs) and the browser they
  open in. Your existing shortcuts are kept.

### Removed

- **The built-in browser and Share.** Pages open in your own browser.
- **The built-in file editor and the Files tab.** Files open in your own
  editor (*Open in editor* wherever a path is shown).
- **The History tab.** Use `git log`, your editor or GitHub for history.
- **The menu bar item.** CPU and RAM stay in the app's header.

Saved browser, editor and commit tabs are dropped when you update.
