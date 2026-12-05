# Apps, Sites and Categories

Hunch can behave differently in every app and website. **Settings → Apps & Sites** shows the apps
and sites you've typed in as an icon grid, with categories as folders (or as a list, if you switch
the view). Search by name, click one to change its settings, and drag an app into a category. Use
**+** to add an app, site or category before you've typed there. Website icons are fetched only when
you ask for them.

## New apps

With **Settings → General → Add apps automatically** on (the default), apps you start typing in get
suggestions and autocorrect at once. The first time Hunch suggests or fixes something in a new app, a
small card at the corner of the text box offers to turn either off there, and links to the app's
page. In a browser the card sets the browser, and its sites follow it (there's no card per site).

With it off, new apps without a category start with everything off until you switch something on in
Apps & Sites.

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
| **AI** | Tone: plain and direct, no greeting or small talk. Notes: you're writing prompts for an AI model and say exactly what you want. Write for me shape: AI prompt. Length: Long. No emoji, no personal info, chat shorthand corrected. |
| **Work** | Tone: clear and professional, complete sentences, courteous. Write for me shape: Email. Length: Long. No emoji, chat shorthand corrected. |
| **Chats** | Tone (for chats with no clear tone of their own): friendly and natural, light punctuation. Chat shorthand left alone; no punctuation, capitalization or confused-word fixes. |
| **Terminals** | Terminal apps. Agent prompts get the AI category's tone, notes and shape. No shell command suggestions, no autocorrect, no macros, no emoji, no personal info. Length: Long. |
| **Private** | No learning, no screen context, no personal info, no emoji, and fixes wait for Tab (nothing is changed automatically). |

The built-in tones and notes are starting points written to suit anyone; edit them to fit you.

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
- **Terminals:** in the Terminals category, reading only AI agent prompts (and, if you turn shell
  commands on, the shell prompt).
- **Mail:** Tab passes through in the header rows (To, Subject).
- **Chromium-based apps and browsers:** Hunch asks them to turn on their accessibility tree, which they
  keep off until a screen reader asks.
- **Google Docs and Slides:** need Docs' braille support on (Tools → Accessibility) and screen context.
  Gmail's Smart Compose is left alone, and Sheets stays quiet while you type a formula.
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
| **Suggestion length**, **Dynamic length**, **Start suggesting after** | As in Settings → Suggestions. |
| **Accept word with**, **Accept all with** | The Shortcuts key, None, or a key recorded for this app. |
| **Mid-sentence suggestion** | As in General. |
| **Emoticon to emoji**, **Emoji** | `:)` conversion and `:` search. |
| **Macros**, **Macro kinds and triggers** | Macros on or off here, single kinds off, or a kind's own trigger. See [Macros](Macros#per-app-site-and-category). |
| **Smart quotes** | Match the field's quotes (curly or straight), or always use straight quotes (for apps that need plain ASCII). |
| **Suggest shell commands** | Terminals only: Automatic, Always or Never. |
| **Write for me** | The draft shape here. See [Write for Me](Write-for-Me-and-Quick-Replies#shapes). |

### Autocorrect

**Suggest Corrections**, **Autocorrect strength**, **Apply Corrections Automatically**,
**Auto-capitalization**, **Fix punctuation**, **Fix commonly confused words**, **Fix quotes**,
**Allow chat shorthand** and **Apply Text Replacements**. See [Autocorrect](Autocorrect).

### Context and privacy

| Setting | Notes |
|---|---|
| **Local only** | Text typed here never goes to an online model or another server. Suggestions, autocorrect, Write for me, dictation cleanup and quick replies use only Hunch's own model on this Mac, and macros (Ask a model, model commands) only models on this Mac. Where no model is on this Mac, those features don't work here. |
| **Allow screen context** | Only matters while Screen Awareness is on in general. |
| **Learning** | Only matters while learning is on in general. |
| **Personal info** | Your name and About me. |

### Tone and notes

| Setting | Notes |
|---|---|
| **Tone** | How it should sound here when no conversation is on screen ("Clear and professional"). In a chat or an email thread, Hunch matches the conversation's own tone instead, and the [style keys](Suggestions#tone-and-styles) change it for the moment. |
| **Notes** | What you write here and for whom: names, projects, jargon ("Here I write to clients about our mobile app"). Added to About me, Writing habits and the tone; never replaces them. |

Earlier versions had one *Instructions* box that could replace *How I write*. Tone and notes now add to
your [Writing habits](Personalization#about-me) instead.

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
