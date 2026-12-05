# URL Scheme

Hunch registers `hunch://` links, so Shortcuts, Raycast, Alfred, shell scripts and the like can control
it. From Terminal:

```bash
open "hunch://toggle"
```

Any web page can open a URL scheme, so Hunch parses these links strictly. Anything not listed here is
rejected with a message saying why. A link that would make Hunch read text where it doesn't now, or
change an app's settings, asks you first. Turning things off and pausing run at once.

## Commands

| Link | What it does | Asks first? |
|---|---|---|
| `hunch://toggle` | Global on/off, like the menu bar switch | When it turns Hunch on |
| `hunch://pause?minutes=30` | Pause, then turn back on (up to one day) | When Hunch is currently off |
| `hunch://toggleApp?app=com.apple.Notes&minutes=10` | Turn suggestions off (or back on) in one app for a while. No `app` means the front app; no `minutes` means 5 | When it turns an app back on |
| `hunch://set?suggestions=on&autocorrect=off` | Global feature switches: `suggestions`, `autocorrect`, `dictation`, `autocorrectStrength` (`light`, `balanced`, `strong`) | When it turns something on or changes the strength |
| `hunch://setOverride?app=<bundle id>&<field>=<value>…` | Change per-app settings. Use `domain=<site>` or `category=<name>` instead of `app` | Always |
| `hunch://clearOverride?app=<bundle id>` | Reset an app, site or category to Default | Always |
| `hunch://settings?pane=apps` | Open Settings (see below) | Never |
| `hunch://model?select=<file name>` | Switch the Language Model | |

Booleans accept `true`/`false`, `1`/`0` or `on`/`off`. In `setOverride`, a value of `default` puts that
one setting back to Default.

## setOverride fields

Only switches and choices from a short list can be set by link. Free text (tone, notes, category
names), numbers, Dynamic length, *Start suggesting after* and key combinations stay in Settings.

| Kind | Fields |
|---|---|
| On/off | `enabled`, `midLineEnabled`, `screenContextAllowed`, `learningAllowed`, `personalInfoAllowed`, `autocorrectEnabled`, `fixAutomaticallyAllowed`, `autoCapitalizationAllowed`, `fixesPunctuation`, `fixConfusedWordsAllowed`, `fixesQuotes`, `leavesChatShorthand`, `appliesTextReplacements`, `emoticonEmojiEnabled`, `emojiSearchEnabled`, `macrosEnabled`, `smartQuotesEnabled`, `excludeSearchFields`, `suggestedRepliesAllowed`, `nonBreakingSpaces`, `spaceAsKeyEvent`, `backspaceAfterPaste`, `greySuggestionColorEnabled`, `omitSurfaceContext`, `wakeChromiumAX`, `tabAcceptEnabled` |
| `secureExcluded` | Can only be turned **on**. A link can never lift an app's sensitive marking |
| `insertion` | `unicodeEvents`, `paste`, `pasteMatchStyle` |
| `overlay` | `automatic`, `inline`, `card`, `mirror` |
| `engineOverride` | `local` turns on [Local only](Apps-Sites-and-Categories#context-and-privacy); `default` turns it back off |
| `autocorrectStrength` | `light`, `balanced`, `strong` |
| `length` | `short`, `medium`, `long`, `veryLong`, `ultra` |
| `shellCommandMode` | `automatic`, `always`, `never` |
| `writeShape` | `adaptive`, `email`, `message`, `aiPrompt` |
| `acceptWordKey`, `acceptFullKey` | `shortcuts` or `off` |

Examples:

```bash
open "hunch://setOverride?app=com.tinyspeck.slackmacgap&autocorrectStrength=light&leavesChatShorthand=on"
```

```bash
open "hunch://setOverride?domain=*.example.com&enabled=off"
```

## settings links

`hunch://settings` opens Settings and can point at something in it:

| Parameter | Meaning |
|---|---|
| `pane=` | A pane: `general`, `suggestions`, `dictation`, `autocorrect`, `macros`, `personalization`, `appearance`, `apps`, `shortcuts`, `model`, `privacy` |
| `setting=` | A setting's search anchor, such as `suggestions.length` or `autocorrect.strength` (older anchors such as `general.length` still work). It opens that setting's pane, then scrolls to and highlights the row |
| `select=` / `category=` | An app (bundle ID), site or category to select on the Apps pane |
| `search=` | Text to type into the Settings search |

```bash
open "hunch://settings?setting=autocorrect.strength"
```
