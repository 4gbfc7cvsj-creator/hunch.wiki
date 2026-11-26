# Apps, Sites and Categories

Hunch can behave differently in every app and website. **Settings → Apps & Sites** lists the apps and
sites you've typed in, grouped by category. Pick one to change its settings. Use **+** to add one
before you've typed there.

## How settings are layered

For any app or site, each setting comes from the first layer that sets it, top to bottom:

1. **The app's or site's own choice** (what you set on its page).
2. **Its category's settings.**
3. **Hunch's built-in rule** for that app, if it has one.
4. **Your general settings** (Settings → General, Autocorrect, and so on).

A setting left at **Default** follows the layer below, and the picker shows in brackets what that
currently is. A website follows its browser's settings until you change it. Site addresses can be
exact (`example.com`) or cover every subdomain (`*.example.com`).

## Categories

Apps and sites in one category **share what Hunch learned there** (saved sentences, the strength of
learned words) and **follow the category's settings**. Learned data stays filed under each app, so
moving an app to another category is fully reversible.

Hunch puts well-known apps and sites in a built-in category automatically, marked *(automatic)*. You
can move any app, choose **No category**, or create, rename and delete categories of your own.

| Built-in category | What it sets |
|---|---|
| **AI** | Instructions for writing prompts (say exactly what you want, give background, no small talk), replacing *How I write*. Write for me shape: AI prompt. Length: Long. No emoji, no personal info, chat shorthand corrected. |
| **Work** | Instructions for writing to coworkers and clients (complete sentences, courteous, brief), replacing *How I write*. Write for me shape: Email. Length: Long. No emoji, chat shorthand corrected. |
| **Chats** | Instructions for casual texting (short, mostly lowercase, abbreviations, little punctuation), replacing *How I write*. Chat shorthand left alone; no punctuation, capitalization or confused-word fixes. |
| **Private** | No learning, no screen context, no personal info, no emoji, and fixes wait for Tab (nothing is changed automatically). |

Editing a built-in category saves your version, which replaces the preset completely. Removing your
version restores the preset. A category can turn suggestions off for its apps, but never turns them
back on in an app that is off by its built-in rule or your choice.

## Built-in rules

Some apps start with rules of their own:

- **Password managers:** treated as sensitive and off. Hunch doesn't read their fields, and a
  `hunch://` link can't lift that.
- **Code editors** (Xcode, VS Code-family editors, Zed, Sublime Text, Nova, JetBrains IDEs): off
  until you turn them on. Tab is left to the editor, so **→** takes the next word. See
  [Terminals and Code Editors](Terminals-and-Code-Editors).
- **Terminals:** on, reading only AI agent prompts and the shell prompt.
- **Mail:** Tab passes through in the header rows (To, Subject).
- **Chromium-based apps and browsers:** Hunch asks them to turn on their accessibility tree, which they
  keep off until a screen reader asks.
- A few apps where precise text-position queries move focus or scroll: the caret position is estimated
  from the field instead.

## Per-app settings

Every setting below can be set per app, site or category. *Default* follows the layer below.

### Suggestions

| Setting | Notes |
|---|---|
| **Suggestions** | On or off here. |
| **Search fields suggestions** | Block search fields here before any text is read. |
| **Quick replies** | Allow quick replies in this app's empty fields. |
| **Suggestion length**, **Start suggesting after** | As in General. |
| **Accept word with**, **Accept all with** | The Shortcuts key, None, or a key recorded for this app. |
| **Mid-sentence suggestion** | As in General. |
| **Emoticon to emoji**, **Emoji** | `:)` conversion and `:` search. |
| **Smart quotes** | Match the field's quotes (curly or straight), or always use straight quotes (for apps that need plain ASCII). |
| **Suggest shell commands** | Terminals only: Automatic, Always or Never. |
| **Write for me** | The draft shape here. See [Write for Me](Write-for-Me-and-Quick-Replies#shapes). |

### Autocorrect

**Suggest Corrections**, **Autocorrect strength**, **Apply Corrections Automatically**,
**Auto-capitalization**, **Fix punctuation**, **Fix commonly confused words**, **Allow chat
shorthand** and **Apply Text Replacements**. See [Autocorrect](Autocorrect).

### Context and privacy

| Setting | Notes |
|---|---|
| **Allow screen context** | Only matters while Screen Awareness is on in general. |
| **Learning** | Only matters while learning is on in general. |
| **Personal info** | Your name and About me. |

### Instructions

Notes for this app, site or category, sent to the model along with *How I write* ("I write to
customers here; keep it friendly and short"). With **Replace How I write** on, they're used
instead of *How I write*. The built-in categories do that.

### Appearance

| Setting | Notes |
|---|---|
| **Suggestion display** | *Automatic*, *Inline* (grey text right after the caret), *Card* (a small box under the line), or *Mirror the field*: an opaque panel covers the caret's line and redraws your text together with the suggestion, for apps where inline text never lines up. Automatic never picks Mirror. |
| **Look** | Default, or an *Own look*: effect, color and strength just for this app. See [Appearance](Appearance). |
| **Text size**, **Vertical offset** | Advanced manual nudges for apps whose reported font size or baseline stays wrong after automatic calibration. Text size goes from 50% to 200%. Offset is in points, positive moves up. |

### Insertion

| Setting | Notes |
|---|---|
| **Insertion method** | *Type it* (synthetic Unicode key events, the default), *Paste*, or *Paste, match style*. A paste puts your clipboard back afterwards. |
| **Use non-breaking spaces** | For apps that collapse or drop spaces in synthetic key events. |
| **Space as keypress** | For apps that only react to a real Space key. |
| **Backspace after paste** | For apps that add a stray character or newline after a paste. |

The last three are under an *Advanced* disclosure. None is on for any app by default.

## Pausing quickly

- The **Pause in this app** shortcut (unset by default) turns suggestions off in the front app for a
  few minutes. The **Turn Hunch on/off** shortcut flips the global switch.
- **Esc** can be set to pause Hunch in the app until you switch apps (Settings → General → Esc key).
- [`hunch://` links](URL-Scheme) can toggle apps and set overrides from scripts.

## Where it's saved

Per-app, per-site and per-category settings are in
`~/Library/Application Support/Hunch/app-policies.json`. The list of apps and sites you typed in is in
`places.json` next to it. Both hold app IDs, site addresses and settings only, never text you typed.
