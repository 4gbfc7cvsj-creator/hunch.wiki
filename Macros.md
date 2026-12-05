# Macros

Type a trigger and a short macro in any text box, and Hunch shows the result after the cursor.
**Tab** puts it in place of what you typed. Settings are in **Settings → Macros**.

```
/5*12          → 60
/10km to mi    → 6.21 mi
/tmrw          → tomorrow's date
/sig           → your signature
Some text /fix → the paragraph with its grammar fixed
/claude what's a good title for this?  → Claude's answer, in a panel
```

Macros work on their own: they need neither Suggestions nor a language model, except the two kinds
that ask a model.

## Using a macro

- Type the trigger (**/** by default), then the macro. When it has a result, the result shows after
  the cursor.
- **Tab** puts the result in, replacing the trigger and what you typed after it.
- **Esc** hides the result.
- Anything else you type after a trigger is left alone, so an app's own slash commands still work.

### The pick list

Type the trigger and the first letters of a name (`/si`) and a small list opens under the caret with
the snippets, model commands and Ask a model entries that match (up to eight). The same list opens for emoji after `:` (see
[Suggestions → Emoji](Suggestions#emoji)).

| Key | Action |
|---|---|
| **↑ / ↓** | Move through the list |
| **Tab** | Put in the highlighted entry |
| **Esc** | Close the list |

Apps that show a list of their own there keep theirs, and Hunch's list stays away.

## Kinds of macro

Each kind has its own switch and trigger under **Settings → Macros → Category**. A trigger is one
symbol; kinds can share one. Give a kind its own to keep it apart, for example `=` for math (`=5+5`) or
`>` for conversions (`>10km to mi`). A trigger can't be a letter, digit or space, `:` (the emoji list)
or a character used in math (`+ - * ( ) . , % ^`).

| Kind | Examples | Result |
|---|---|---|
| **Math** | `/12*7`, `/15% of 80`, `/(3+4)^2`, `/200+10%` | The number |
| **Unit conversion** | `/10km to mi`, `/72f to c`, `/2 cups in ml` | The converted amount and unit |
| **Dates and times** | `/today`, `/tmrw`, `/next fri`, `/+2w`, `/now` | A date or time, in your region's format |
| **Snippets** | `/sig`, `/addr` | Your saved text |
| **Model commands** | `Some text /fix`, `/tldr` | A model's rework of the text before it |
| **Ask a model** | `/claude what's a good title?` | A model's answer to your prompt |

### Date formats

A date or time takes format codes after it: `/today iso`, `/today mmdd`, `/next fri mmmd h:mm`.

| Code | Means |
|---|---|
| `yyyy`, `yy` | Year |
| `m`, `mm` | Month number |
| `mmm`, `mmmm` | Dec, December |
| `d`, `dd` | Day |
| `ddd`, `dddd` | Fri, Friday |
| `h`, `hh` | Hour |
| `mm` | Minutes, right after an hour code or before `ss` (the month anywhere else) |
| `ss` | Seconds |
| `24h` | Use a 24-hour clock |

Codes written together (`mmdd`) follow your region's order. With punctuation (`dd.mm.yyyy`, `h:mm`)
they're used as written.

### Snippets

Text you use often, typed by name: `/sig` puts in your signature. Add them with **Add Snippet…**. A
name is letters, digits, `-` and `_`. Type the first letters of a name to see the rest; Tab takes it.

A snippet's text can hold placeholders:

| Placeholder | Puts in |
|---|---|
| `{date}`, `{time}` | The current date or time. `{date mmdd}` or `{time h:mm}` take the format codes above |
| `{clipboard}` | What you last copied |
| `{cursor}` | Where the cursor ends up after the snippet goes in |

### Model commands

Saved instructions for a model, typed by name after some text. New installs come with four:

| Command | Does |
|---|---|
| `/fix` | Fixes the spelling, grammar and punctuation of the paragraph before it, keeping its wording |
| `/formal` | Rewrites it in a polite, professional tone |
| `/shorter` | Rewrites it about half as long |
| `/tldr` | Adds a one-sentence "TL;DR:" summary of the text above it and what's on screen |

Each command has its own settings (**Edit…**):

| Setting | Choices |
|---|---|
| **Reads** | The paragraph before it, or all the text above it |
| **Also read the screen** | The model also gets what's on screen around the field, as background (for example, to answer the chat you're in). Skipped where screen awareness is off. Off by default |
| **Result** | Replaces that text, or goes in after it |
| **Show the result first** | On: Tab opens the result in a panel, where you can ask for changes, then Insert puts it in. Off: Tab puts the result straight in (the app's Undo takes it back) |
| **Model** | Write for me's model on this Mac, or a model from an online [provider](Models-and-Performance#providers-and-online-models) |

**Restore Built-in Commands** brings back a built-in command you deleted.

### Ask a model

Type the trigger and a model's name, then a prompt, and press **Tab**:
`/claude what's a good title for this?`. The prompt goes to that model exactly as you typed it, with
nothing added: no other text from the box or the screen. The answer opens in a panel, where you can
ask follow-ups, then **Insert** puts it in place of what you typed.

Type the trigger and the name alone, then Tab, to write a longer prompt in the panel. Esc hides the
Ask hint for that prompt.

Add the models to ask under **Settings → Macros → Ask a Model**. Each has a name (what you type after
the trigger) and a model: Write for me's model on this Mac, or one from a
[provider](Models-and-Performance#providers-and-online-models). Models saved by earlier versions
(as Direct Prompts, with a typed prefix) stay off until you turn them on.

## Per app, site and category

Under **Apps & Sites → Suggestions**:

- **Macros**: on or off here.
- **Macro kinds and triggers**: turn single kinds off here, or give a kind its own trigger. Leave a
  trigger empty to use the one from Settings → Macros.

The built-in Terminals category turns macros off. In an app or site set to
[Local only](Apps-Sites-and-Categories#context-and-privacy), model commands and Ask a model use only
models on this Mac.

## Privacy

Math, units, dates and snippets run on your Mac and need no model. A model command or Ask a model
entry that uses an online provider sends its text only when you press Tab on it:

- **Ask a model:** only the prompt you typed after its name.
- **Model commands:** the instruction and the text it reads, plus up to 4,000 characters of screen
  text when *Also read the screen* is on (and screen awareness is on there).

**Settings → Privacy & Data → Privacy** lists every command and model that sends text online. See
[Privacy and Data](Privacy-and-Data#what-leaves-your-mac).
