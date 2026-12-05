# Getting Started

## Requirements

- An Apple Silicon Mac (M1 or later). Intel Macs aren't supported: llama.cpp would run without Metal
  and be too slow to keep up with typing.
- macOS 26 or later.
- Disk space for a model: about 1 GB for the smallest Language Model, around 5–6 GB for the larger
  ones, plus 0.1–3 GB for a speech model if you use dictation.
- Memory: 8 GB works with a small model. 16 GB or more is comfortable with the recommended ones (see
  [Models and Performance](Models-and-Performance#which-model-to-pick)).

## Installing

The [README](https://github.com/4gbfc7cvsj-creator/hunch#get-started) has the step-by-step install,
both from the DMG and from source. In short:

1. Drag **Hunch** from the DMG to **Applications**.
2. Hunch isn't signed with an Apple Developer ID, so the first launch is blocked. Allow it once in
   **System Settings → Privacy & Security → Open Anyway**, or clear the quarantine flag in Terminal:
   `xattr -dr com.apple.quarantine /Applications/Hunch.app`.
3. Follow the welcome tour.

## Permissions

Hunch asks for each permission when a feature needs it. **System Settings → Privacy & Security**
lists them, and Hunch's **Settings → Privacy & Data → Permissions** shows what each one is used for.

| Permission | Needed for | Without it |
|---|---|---|
| **Accessibility** | Reading the focused text field (its text, caret and position) and inserting text | No suggestions at all |
| **Input Monitoring** | Noticing that you're typing, and catching Tab and the other shortcuts | Suggestions show but can't be accepted |
| **Screen Recording** | Screen Awareness (reading the conversation you're answering), and measuring your typed text so the grey text matches its size and baseline | Ghost text uses the size the app reports, which is sometimes off. No screen context |
| **Microphone** | Dictation only | No dictation |

What these permissions let Hunch see, and what it does with it, is on
[Privacy and Data](Privacy-and-Data).

Hunch keeps its permissions across updates only if each version is signed with the same identity.
The DMG builds are. If you build from source, create the `Hunch Local Signing` certificate first (see
[Building and Evaluating](Building-and-Evaluating#signing)), or macOS treats every build as a new app
and asks again.

## The welcome tour

The tour opens on first launch and starts with a choice:

- **Quick Start** downloads the recommended models for your Mac and sets Hunch up in three short
  steps: a short intro, permissions, and a last page with the keys for taking suggestions and starting
  dictation and an **Open at login** switch. The first page says which models it downloads and how
  big they are.
- **Custom Setup** is the full tour:
  1. **Setup:** the models to download, a short intro, permissions, and whether Hunch opens at login.
  2. **Features:** short practice fields for suggestions, quick replies, autocorrect, Write for me and
     dictation, then a choice of appearance and a page to tell Hunch about yourself (see
     [Personalization](Personalization)).

Either way Hunch recommends a Language Model for your Mac's memory (see
[Models and Performance](Models-and-Performance#which-model-to-pick)) and downloads it into your
models folder. You can reopen the tour any time from **Settings → General → Welcome tour**; it starts
again at the Quick Start / Custom Setup choice.

## The menu bar

Hunch lives in the menu bar (the cat icon by default; you can change it under
[Appearance](Appearance#icons)). The menu has:

- **Hunch: On**: the global switch. While it's off, Hunch reads nothing.
- **Language Model** and **Speech to Text**: switch between the models you have downloaded.
- **Unload Model Now**: frees the model's memory right away. The next suggestion loads it again.
- **Check for Updates…**
- **Paste Last Dictation** and **Paste Last Raw Transcript**, for when a dictation landed in the wrong
  place.
- **Settings…**

The icon changes when Hunch is paused or blocked: Secure Input is on in another app, a permission is
missing, or the models drive is disconnected.

## First steps

- Type in any app: Messages, Mail, Notes, a browser. Grey text appears after a short pause. Press
  **Tab** to take one word, or keep typing to ignore it.
- Press **⇧Tab** with a rough note in a field to open [Write for me](Write-for-Me-and-Quick-Replies).
- Press **⌘⇧'** to [dictate](Dictation) (tap to start and stop, or hold to talk).
- Type **/5*12** and press **Tab** to try a [macro](Macros).
- The first time Hunch suggests or fixes something in a new app, a small card at the corner of the
  text box offers to turn suggestions or autocorrect off there. In a browser the card sets the browser,
  and its sites follow. Open **Settings → Apps & Sites** to change an app later, or tune it per app
  (see [Apps, Sites and Categories](Apps-Sites-and-Categories)).

Apple's own apps (Mail, Notes) may show macOS's inline predictions too, which can overlap Hunch's.
**Settings → General** warns when they're on and links to **Keyboard → Text Input → Show inline
predictive text**, where you can turn them off.

## Updating

**Check for Updates…** in the menu bar or in **Settings → General → Updates** asks GitHub for the
newest release. **Check for updates automatically** (off by default) does that once a day and tells
you when a new version is out. The request carries nothing about you or your writing, and installing
always waits for you.

To update, download the new DMG and drag Hunch over the old copy. Settings, learned data and
permissions stay. The first time Settings opens after an update, a **What's new** sheet sums up the
changes; the full list is on [Updates](Updates).

## Uninstalling

1. Quit Hunch from its menu.
2. Delete `/Applications/Hunch.app`.
3. To remove everything it saved as well, delete:
   - `~/Library/Application Support/Hunch` (settings, per-app settings, the encrypted learned data and its key)
   - `~/Library/Logs/Hunch` (diagnostic logs, if you ever turned them on)
   - your models folder, if you no longer want the model files.
4. Remove Hunch from the lists under **System Settings → Privacy & Security** (Accessibility, Input
   Monitoring, Screen Recording, Microphone).
