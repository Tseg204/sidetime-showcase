# Sidetime

A calm, personal stopwatch for iPhone. Pick a task, press Start, press Stop, and see where your time went.

Built for one person tracking study, focus or side-project time. Everything stays on the phone: no account, no sync, no tracking.

> The code is in a private repo. This page shows what the app does, how it looks, and how it was made. The data in the screenshots is made up.

<p align="center">
  <img src="screenshots/01-today-light.png" width="250" alt="Today: a running timer for Side project with a curved seconds ruler, and the list of tasks tracked today">
  &nbsp;
  <img src="screenshots/02-history-day-light.png" width="250" alt="History, Day view: a connected timeline with one card per entry and a gap with an Add time button">
  &nbsp;
  <img src="screenshots/03-history-week-light.png" width="250" alt="History, Week view: a stacked bar chart of the week, one colour per task">
</p>

## Why

It started as a simple stopwatch I wanted next to me while studying or working on personal projects. The iPhone Clock app counts up, then forgets everything when you reset it. Most time trackers go the other way: accounts, teams, billing, or Pomodoro timers that cut you off mid-thought.

I wanted something in the middle: a quiet stopwatch that remembers your sessions and lays them out cleanly so you can look back at your day and week. It is built for one person tracking study, side projects or personal goals, not teams or client work.

I built a web version first, then ran into a real problem: I forgot to stop a timer because a web app cannot show on the lock screen. Rebuilding it as a native iOS app fixed that with a Live Activity and a lock-screen Stop button.

## What it does

**One timer.** Pick a task, press Start. The time shows as one big `h:mm:ss` with a curved ruler of seconds gliding past a fixed needle. Press Stop and it rolls back to zero. Only one timer can run at a time.

**Today.** The running task, today's total, and one card of task rows. Tap a row to see its entries.

**History, Day.** A week strip to jump between days, then a connected timeline: start and end times on the left, one card per entry, and a bar that shows each entry against the longest one that day. Gaps are drawn as a dashed line with an **Add time** button. Very short entries fold into one card. Swipe sideways to move a day.

**History, Week.** A stacked bar chart of the week, a "By task" card with a share bar for each task, and a "Days" card. Tap a day to see its list.

**Tasks.** 18 colours and a catalogue of icons. The icon follows the name until you pick your own (type "Gym" and you get a dumbbell). Archive or delete with one tap, and an Undo toast. Shake the phone to undo too.

**Live Activity.** While a timer runs, the lock screen and the Dynamic Island show the task and the time, with a Stop button. Stop it without opening the app.

**Forgotten-timer reminder.** If a timer runs longer than a limit you choose, a "Still tracking …?" notification arrives, even when the app is closed. It has its own Stop button.

**Wallpapers that colour the app.** Pick a picture for light mode and one for dark. Today, History and Tasks fade from the sharp picture into a soft blur. The app finds the picture's main colour and tints its buttons, lines and highlights to match, keeping the same contrast for every colour.

**Backup.** Export everything as a JSON file and import it back. A bad file is checked first and rejected before anything changes.

<p align="center">
  <img src="screenshots/04-tasks-light.png" width="250" alt="Tasks: search or add box, and a card of active tasks with coloured icons">
  &nbsp;
  <img src="screenshots/00-welcome-light.png" width="250" alt="The welcome sheet with the app icon and three short steps">
</p>

### Dark mode

<p align="center">
  <img src="screenshots/05-today-dark.png" width="250" alt="Today in dark mode, with the night wallpaper">
  &nbsp;
  <img src="screenshots/06-history-dark.png" width="250" alt="History day timeline in dark mode">
  &nbsp;
  <img src="screenshots/07-live-activity.png" width="250" alt="Live Activity on the lock screen: task, count-up time and a round Stop button">
</p>

## Status

Working on my own iPhone. It is not on the App Store.

iPhone only, iOS 26.

## Tech

- **SwiftUI**, iOS 26 with Liquid Glass tabs and sheets. No third-party packages.
- **A plain-Swift "brain".** All the rules (time maths, overlaps, the forgotten-timer guess, backup) live in a separate Swift package with no UI code. It keeps 100% line coverage and runs its tests in three time zones, because "today" means something different in each.
- **SwiftData** for storage, hidden behind repository interfaces. Screens never touch the database models. The same contract tests run against an in-memory version and the real one.
- **Never hard-delete.** Every record has ids, UTC millisecond times and `deletedAt`. A running timer is just an entry with no end. Days are split at local midnight when shown.
- **Live Activity and widget extension** share the same database through an App Group. The count uses iOS's own timer text, so the app never pushes updates every second.
- **Versioned backups.** Each backup file carries a schema version, and older files are upgraded on import. The test suite imports a real old export and writes it back byte for byte.
- **Smooth by design.** The timer is one `Canvas` driven by the clock. Pages never redraw every second, and looping animations are drawn from the clock, not with `repeatForever`. I checked motion by recording the Simulator, not from single screenshots.
- **Tests:** about 190 unit tests (Swift Testing) for the brain and storage, plus UI tests (XCUITest) that tap through the main screens on an empty in-memory database.

## How it was made

I'm learning how software gets made: planning, design, testing and shipping. I built Sidetime with **Claude Code**, an AI coding assistant, which wrote the Swift code. My part was the product: what the app does, what to cut, how it looks and feels, and checking every screen on my own phone.

How we worked:

- **Plan first, one milestone at a time.** Each milestone ended with all checks green, the app running in the Simulator, a commit and a short summary. Then we stopped and waited for my OK.
- **Mockups before code.** New looks (the day timeline, the timer, the wallpaper blur) were drawn on a design canvas first. I picked one, and only then was it built.
- **Quality over quantity.** Features that did not earn their place were removed, like a floating "running timer" bar over the tabs.
- **Show, don't describe.** When a guess missed, I shared a reference picture instead of arguing in words.

Some decisions I made along the way:

- **Small seconds beside the time were tried and dropped.** One big solid number reads better at a glance.
- **No + button on Today and Tasks.** Starting a timer and adding a task have one clear place each.
- **Everything local.** No account and no sync keeps it private and fast, at the cost of no second device. The backup file covers moving phones.

## Credits

All names, tasks and times in the screenshots are sample data made for this page.
