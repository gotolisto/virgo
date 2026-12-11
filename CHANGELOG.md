# Changelog

Every version of Tray Translator and what it changed, newest first. The app shows this file in its
**What's new** window, and the section for a version becomes its GitHub release notes.

Versions follow [semantic versioning](https://semver.org/) (MAJOR.MINOR.PATCH): new features raise MINOR
(0.2.0 → 0.3.0), fixes on their own raise PATCH (0.2.0 → 0.2.1). The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

**Rule for every change:** add a line under *Unreleased* in the same pull request. To release, see
"Versions and releasing" in the README.

## [Unreleased]

## [0.3.0] - 2026-12-11

### Added
- **AI actions.** Select text, press a shortcut of your own twice (for example Alt+C+C), and Claude rewrites
  the selection in place following your instruction, such as "polish this text" or "polish it and return
  it in Spanish". Set up the Claude API key, the model and the actions under Settings → *AI actions
  (Claude)*. Two examples are included, switched off until you turn them on.
- **Spanish (Latin America).** A new language choice, next to Spanish, so translations read as Mexican and
  Latin American Spanish instead of Spain Spanish. Choose it as Language A or B, or add it under *More
  languages*, then pick it in the popup header (shown as **ES-LA**). It uses DeepL's Latin American
  Spanish; Google has no such variant and still writes plain Spanish. If you already use Spanish, switch
  to *Spanish (Latin America)* in Settings.

### Changed
- The example AI action "Polish in Spanish" now returns Mexican Spanish. New installs get this; if you
  already have the action, edit its instruction under Settings → *AI actions (Claude)* and replace
  "Spanish" with "Mexican Spanish".
- Releases no longer include `TrayTranslator-win-Portable.zip`. Download `TrayTranslator-win-Setup.exe` to
  install; the zip was a second, 80 MB copy of the app that nothing needed.

## [0.2.2] - 2026-11-18

### Fixed
- With "Replace the selected text automatically" on, translating text that cannot be edited (for example
  on a web page) showed nothing. The app now checks whether the selection can be replaced and, when it
  cannot, shows the translation in the popup instead.
- The popup no longer offers **Replace** for text that cannot be edited.

## [0.2.1] - 2026-11-18

### Changed
- When Google's daily limit is reached (a limit you can set in the Google Cloud console to stay inside the
  free allowance), the app switches to DeepL until the limit resets at midnight US Pacific time, says
  "Switched to DeepL" once, and then goes back to Google. Before, the popup only said "Try again".
- If both engines are out, the popup says when Google resumes, in your local time.

## [0.2.0] - 2026-11-16

The first published release.

### Added
- **Replace** button in the popup: swaps the selected text in the original window for the translation,
  then puts your copied text back on the clipboard.
- Setting to replace automatically on Ctrl+C+C, with no popup. The popup still appears for errors, or
  when the window does not accept the paste.
- Language menu in the popup header: translate the same text into Language A, Language B or any extra
  language ticked in Settings. The pick applies to that popup only.
- **What's new** window, from the tray menu and About, listing every version and its changes. After an
  update, a notification links to it.

### Fixed
- The Windows release build, which stopped at package restore with a newer .NET SDK.

## [0.1.0] - 2026-11-15

The first build, not published as a release.

### Added
- Translate the selected text with Ctrl+C+C in any app. The popup opens next to the cursor, stays inside
  the screen, and closes on Esc or when it loses focus.
- Two languages, English and Spanish by default. Text in either is translated into the other; anything
  else goes into the first language. Detection runs locally.
- DeepL API Free and Google Cloud Translation, with your own keys. When one runs out of its monthly
  allowance the other takes over, and the popup says so once.
- Google is stopped at 480,000 characters a month by default, because Google bills past its free
  allowance. "Allow paid usage" lifts the limit.
- Popup with a swap button, Copy, and clear messages for no connection, a bad key, rate limits and
  exhausted allowances.
- Tray menu with Settings, Pause hotkey, characters used this month, Check for updates, About and Quit.
- Settings window, and a first-run window that asks for the languages and tests a key.
- API keys stored encrypted with Windows DPAPI for the current user.
- Start with Windows, light and dark theme following Windows, a single running copy.
- Per-user installer with automatic updates from GitHub Releases.
