<div align="center">

<img src="docs/readme/icon.png" width="128" alt="ScryTab app icon">

# ScryTab

**Command-Tab, rebuilt for how you actually work.**

A fast, free window switcher for macOS. Every window, filtered your way, one keystroke away.

[![Latest release](https://img.shields.io/github/v/release/Ajanth/scry-tab?label=release)](https://github.com/Ajanth/scry-tab/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Ajanth/scry-tab/total)](https://github.com/Ajanth/scry-tab/releases)
![macOS 11 or later](https://img.shields.io/badge/macOS-11%2B-blue)
[![Licence: GPL-3.0](https://img.shields.io/badge/licence-GPL--3.0-blue)](LICENCE.md)

[**Download for macOS**](https://github.com/Ajanth/scry-tab/releases/latest) ·
[Website](https://scrytab.pages.dev/) ·
[Changelog](changelog.md) ·
[Issues](https://github.com/Ajanth/scry-tab/issues)

<img src="docs/readme/style-titles.png" width="400" alt="Preview of the Titles style: a compact list of Chrome, Finder and Settings with Finder selected">
<img src="docs/readme/style-app-icons.png" width="400" alt="Preview of the App Icons style: a row of large Chrome, Finder and Settings icons with Settings selected">

</div>

macOS switches between *apps*. ScryTab switches between *windows*: press <kbd>⌘</kbd><kbd>Tab</kbd>
and pick the exact window you want, on any Space or screen. It opens instantly, searches as you
type, and shows only the windows each shortcut is set up to show.

## Install

1. [Download the latest `.dmg`](https://github.com/Ajanth/scry-tab/releases/latest).
2. Open it and drag ScryTab to your Applications folder.
3. Launch ScryTab and grant the Accessibility permission when asked.
4. Press <kbd>⌘</kbd><kbd>Tab</kbd>.

Free, with no trial, account, or paid tier. Runs on macOS 11 Big Sur or later, on Apple silicon
and Intel. Signed with a Developer ID and notarized by Apple. Updates are built in: check
manually, or let ScryTab check and install them for you.

## Features

### One shortcut per workflow

Create up to nine shortcuts, each with its own trigger, filters, look, and ordering. By default
<kbd>⌘</kbd><kbd>Tab</kbd> shows windows from every app and <kbd>⌥</kbd><kbd>Tab</kbd> shows the
windows of the current app. Add one for the visible Spaces only, or one for the screen you are
working on.

<img src="docs/readme/settings-controls.png" width="760" alt="Controls settings showing two shortcuts, with filters for applications, Spaces and screens">

Each shortcut can limit windows to the current app or to other apps, to visible or hidden
Spaces, and to one screen. It can show, hide, or move to the end minimized, hidden, fullscreen,
and windowless entries, and sort by recent focus, creation order, or name.

### Focus Sets

Name a group of apps, give it a shortcut such as <kbd>⌘</kbd><kbd>2</kbd>, and open a switcher
that contains only those apps. Press the shortcut again to cycle within the set.

<img src="docs/readme/settings-focus-sets.png" width="760" alt="Focus Sets settings listing two named sets, each with its own shortcut and included applications">

### Search as you type

Press <kbd>S</kbd> while the switcher is open and type. Search covers app names and window
titles, tolerates typos, matches acronyms, and handles CJK text, emoji, and diacritics. Any
shortcut can be set to open straight into search.

### Two styles, previewed live

**Titles** is a compact list for busy workspaces. **App Icons** is a grid of large icons for
quick recognition. Both come in three sizes with light, dark, and system themes, and the
settings show a live preview before you commit. Each shortcut can use a different style.

<img src="docs/readme/settings-appearance.png" width="760" alt="Appearance settings with style, size and theme controls beside a live preview of the switcher">

### And more

- **Close without leaving.** Press <kbd>W</kbd> to close the selected window, or middle-click
  any window in the switcher.
- **Exceptions.** Hide an app, hide windows by title, or have ScryTab ignore its shortcuts
  while a chosen app is in front. Common remote desktop and virtual machine apps are preset to
  be left alone when they are fullscreen.
- **Mouse friendly.** Click to focus, click outside to dismiss, and drag files onto a window.
- **Searchable settings.** Type in the Settings sidebar to jump to any option.
- **Portable settings.** Export, import, or reset your configuration.
- **Optional menu bar icon.** Hide it, and reach Settings by launching ScryTab again.
- **Seven languages.** English, French, German, Japanese, Russian, Simplified Chinese, and
  Spanish.

## Keyboard

These are the defaults while the switcher is open. Apart from the arrow keys, you can change
them in **Settings → Controls**.

| Key | Action |
| --- | --- |
| <kbd>Tab</kbd> | Next window |
| <kbd>⇧</kbd> | Previous window |
| <kbd>←</kbd> <kbd>→</kbd> <kbd>↑</kbd> <kbd>↓</kbd> | Move the selection |
| <kbd>S</kbd> | Search |
| <kbd>W</kbd> | Close the selected window |
| <kbd>Return</kbd>, or release the held modifier | Focus the selected window |
| <kbd>Esc</kbd> | Cancel |

## Permissions and privacy

ScryTab asks for one permission: **Accessibility**, which macOS requires for listing, focusing,
and closing other apps' windows. It never asks for Screen Recording, and it never captures the
contents of your windows.

ScryTab contacts the network only to:

- **Check for updates**, when you ask it to or after you allow automatic checks. The request
  identifies only the app and its version.
- **Send crash reports**, and only if you opt in. ScryTab asks before it enables them.

The feedback form sends nothing by itself: it opens a prefilled issue on GitHub in your
browser, where you decide whether to post it. Usage counts shown in the About pane are stored
on your Mac and are not sent anywhere.

## Command line

With ScryTab running, call its binary to script the switcher:

```bash
/Applications/ScryTab.app/Contents/MacOS/ScryTab --list
```

| Flag | Result |
| --- | --- |
| `--list` | JSON list of window IDs and titles |
| `--detailed-list` | The same list with app, bundle ID, Spaces, state, position, and size |
| `--focus=<id>` | Focus a window by ID |
| `--focusUsingLastFocusOrder=<index>` | Focus a window by how recently it was used; 0 is the current window |
| `--show=<index>` | Open the switcher for one of your shortcuts, counting from 0 |

## FAQ

### I press ⌘Tab and the macOS switcher still appears

ScryTab needs the Accessibility permission to take over the shortcut. Open System Settings →
Privacy & Security → Accessibility and turn ScryTab on.

### Why are there no window thumbnails?

Thumbnails require Screen Recording access to everything on your screen. ScryTab is designed to
work without it.

### I hid the menu bar icon. How do I open Settings?

Launch ScryTab again from Applications or Spotlight, and Settings opens.

### Is ScryTab on the Mac App Store?

No, and it will not be. It is distributed here and on the [website](https://scrytab.pages.dev/).

### How do I uninstall it?

Open Settings → General and choose Uninstall ScryTab…

## Build from source

```bash
git clone https://github.com/Ajanth/scry-tab.git
cd scry-tab
scripts/codesign/setup_local.sh
xcodebuild -project scry-tab.xcodeproj -scheme Debug -configuration Debug -derivedDataPath DerivedData
```

`setup_local.sh` creates a local self-signed certificate so macOS keeps the Accessibility
permission between builds.

## Feedback and contributing

This is the canonical source and release repository. Bug reports and suggestions are welcome in
the [issue tracker](https://github.com/Ajanth/scry-tab/issues) or through the feedback form in
the app, which opens a GitHub issue. The project is maintainer-led and does not accept
unsolicited pull requests; see [contributing](docs/contributing.md) for the policy.

## Licence

ScryTab is free software, released under the [GNU General Public License v3.0](LICENCE.md).

ScryTab has been substantially rewritten. It retains portions derived from
[AltTab](https://github.com/lwouis/alt-tab-macos), also licensed under the GPL-3.0.
Development of ScryTab began in 2026; release dates and changes are recorded in
[changelog.md](changelog.md). See
[docs/contributors.md](docs/contributors.md) for the complete contributor record,
and [docs/acknowledgments.md](docs/acknowledgments.md) for third-party components.

ScryTab comes with ABSOLUTELY NO WARRANTY. You are welcome to redistribute it under the
terms of the GPL-3.0.

### Source code

The complete Corresponding Source for every released binary is published alongside that
release at [GitHub Releases](https://github.com/Ajanth/scry-tab/releases). The full development
history is available in this repository. The GPL-3.0 grants you the right to study, modify,
and redistribute the binaries and source you receive.

### Name and logo

The ScryTab name and icon identify the official ScryTab distribution. The GPL covers the software
copyright; it does not authorize a modified build to be misrepresented as an official ScryTab
release or as endorsed by the ScryTab maintainer. Modified distributions must be clearly
identified.
