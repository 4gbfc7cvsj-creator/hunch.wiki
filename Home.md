Welcome to the Hunch wiki. The [README](https://github.com/4gbfc7cvsj-creator/hunch#readme) gives the
short tour. This wiki is the manual. It covers every feature and setting, and where it helps, how the
feature works inside.

Hunch is a macOS menu bar app. It watches the text field you're typing in, through the Accessibility
API, and asks a language model on your Mac how the text goes on. It draws the answer in grey at your
cursor. Autocorrect, Write for me, quick replies and dictation run on the same local model, and
macros put in math, conversions, dates and snippets with Tab.

## Using Hunch

| Page | What's in it |
|---|---|
| [Getting Started](Getting-Started) | Install, permissions, the welcome tour, updating, uninstalling |
| [Suggestions](Suggestions) | Accepting words, length, timing, alternatives, tone and styles, emoji |
| [Autocorrect](Autocorrect) | Light, Balanced and Strong, automatic fixes, undoing a fix, quotes |
| [Write for Me and Quick Replies](Write-for-Me-and-Quick-Replies) | Drafting and polishing with ⇧Tab, suggested replies in chats |
| [Dictation](Dictation) | Speech to text, cleanup levels, learning from your fixes |
| [Macros](Macros) | `/` macros: math, units, dates, snippets, model commands, Ask a model |
| [Personalization](Personalization) | About me, Writing habits, screen and clipboard context, what Hunch learns |
| [Apps, Sites and Categories](Apps-Sites-and-Categories) | Per-app settings, categories, tone and notes, Local only, display and insertion options |
| [Terminals and Code Editors](Terminals-and-Code-Editors) | Shell commands, AI agent prompts, editors |
| [Appearance](Appearance) | Pop-in effects, color, app and menu bar icons |
| [Models and Performance](Models-and-Performance) | Choosing models, the models folder, Dynamic Power Mode, providers and online models |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Every shortcut and its default |
| [Privacy and Data](Privacy-and-Data) | What Hunch reads, what it keeps, where, and how to delete it |
| [URL Scheme](URL-Scheme) | `hunch://` links for Shortcuts, Raycast and scripts |
| [Troubleshooting](Troubleshooting) | Common problems and diagnostics |

## How it works

| Page | What's in it |
|---|---|
| [Architecture](Architecture) | Modules, threads, and one keystroke's path through the app |
| [The Language Model Engine](The-Language-Model-Engine) | Prompt framing, constrained decoding, confidence, KV cache reuse |
| [Building and Evaluating](Building-and-Evaluating) | Building from source, tests, and the `hunch-eval` harness |

## At a glance

- **Local by default.** Models run through llama.cpp (text) and whisper.cpp (speech) on Apple Silicon
  with Metal. Nothing you type is sent anywhere unless you add an online
  [provider](Models-and-Performance#providers-and-online-models) yourself and pick it for a feature,
  and the **Local only** switch keeps chosen apps and sites on your Mac even then.
- **Requirements:** an Apple Silicon Mac, macOS 26 or later, and a few GB of disk for a model.
- **License:** MIT.
