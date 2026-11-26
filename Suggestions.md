# Suggestions

Suggestions are the grey text Hunch draws after your cursor as you type. This page covers how to use
them and the settings in **Settings → General → Suggestions**. The internals are on
[The Language Model Engine](The-Language-Model-Engine).

## Taking a suggestion

| Key | What it does |
|---|---|
| **Tab** | Takes the next word. Press again for the next one. |
| Keep typing | Hunch follows along: while what you type matches the grey text, the rest stays. When it stops matching, a new suggestion is fetched. |
| **Esc** | Hides the suggestion. A second Esc goes to the app. |
| **⌥↓ / ⌥↑** | Shows the next or previous alternative, when there are any. |
| **⌃⌥⇧→ / ⌃⌥⇧←** | Redoes the suggestion in the next or previous [suggestion style](#suggestion-styles). |

You can also set **Accept whole suggestion** and **Suggest now** keys (both unset by default) in
**Settings → Shortcuts**. The full list is on [Keyboard Shortcuts](Keyboard-Shortcuts).

Hunch only takes over a key while a suggestion is on screen. The rest of the time Tab, Esc and the
arrows go to the app as usual. Some apps need Tab themselves, so Hunch uses another key there: Mail's
header rows, code editors (**→** takes a word) and terminal shell prompts (**→** and **⌥→**). Each
app or site can have its own accept keys (see [Apps, Sites and Categories](Apps-Sites-and-Categories)).

## Settings

| Setting | What it does | Default |
|---|---|---|
| **Suggestions** | The switch for inline suggestions. Autocorrect, Write for me and dictation each have their own switch and work without it. | On |
| **Mid-sentence suggestion** | Also suggests when the cursor is inside existing text, not just at its end. | On |
| **Suggestion length** | Short (1–2 words), Medium (2–4), Long (4–7), Very long (7–10), Ultra (10–15). A sentence end stops the suggestion once it has the minimum. | Medium |
| **Start suggesting after** | How many words the line must have before anything is suggested (1–5). Hunch completes what you're writing; it doesn't propose what to start with. | 2 |
| **Wait for pause** | How long typing has to pause before Hunch asks the model. A short wait skips keys typed in quick succession and saves GPU and battery. A suggestion that still matches what you type stays without waiting. | 50 ms |
| **Quick replies** | Reply ideas in empty chat fields. See [Write for Me and Quick Replies](Write-for-Me-and-Quick-Replies#quick-replies). | On |
| **Stream suggestions** | Shows the first words while the rest is still being written. The finished suggestion can still change or remove them. | On |
| **Suggestion confidence** | How sure the model must be of the next word before a suggestion shows at the start of a word. Higher hides more unsure guesses; Off shows them all. Completions of a word you're typing aren't affected. | Standard |
| **Trailing space** | Taking the last word also types the space after it. | Off |
| **Include trailing punctuation** | Taking a word also takes the punctuation right after it. | Off |
| **Esc key** | *Dismiss it*, *Dismiss and pause briefly*, or *Turn off until I switch apps*. | Dismiss it |

Per-app overrides exist for length, *Start suggesting after*, mid-sentence suggestions and the
accept keys.

### When no suggestion appears

Hunch would rather show nothing than show something wrong. It stays quiet when:

- the model isn't confident enough (the confidence floor);
- the word you just typed looks misspelled, so a completion would build on a typo (autocorrect
  offers the fix instead);
- the suggestion sounds like a chatbot ("Sure, here's…", "As an AI…") rather than like you;
- the suggestion repeats text already before or after the cursor, copies the screen, or would type
  a web address;
- the field is a password or other sensitive field, Secure Input is on, or it's a search field and
  you blocked search fields for that app;
- the app or site is turned off in **Apps & Sites**, or the line has fewer words than *Start
  suggesting after*.

Press the **Suggest now** shortcut (if you set one) to ask anyway when typing wasn't detected.

## Suggestion styles

**Settings → Personalization → About me → Suggestion styles** holds a few named styles: short sets
of instructions (and optionally a length) such as *Formal* or *Playful*. With a suggestion on screen,
**⌃⌥⇧→** redoes it in the next enabled style and **⌃⌥⇧←** in the previous one. A small tag near the
cursor shows the style in use. The style stays for the rest of that text box. Stepping past the last
style returns to the app's own instructions.

Suggestions show only a few words, so a style's wording has to make a difference right away. Write
strong, direct instructions.

## Alternatives

When the model had other good candidates for the same spot, **⌥↓** and **⌥↑** step through them.
Hunch fetches them only when you ask, so they cost nothing otherwise. When there are none, the keys
go to the app.

## Emoji

Under **Settings → General → Suggestions**:

- **Emoji suggestions:** type `:` and a few letters (`:fire`, `:thu`) to get emoji that match. Search
  covers shortcode aliases, English names and the emoji names macOS has for your other languages.
- **Emoticons:** `:)`, `<3` and friends turn into their emoji.
- **Skin tone**, **Also offer yellow**, and **People** (gender-neutral, female or male) set which
  variant is inserted.

Emoji search and emoticons can be switched off per app or category. The built-in AI, Work and
Private categories turn them off.

## Languages

Hunch suggests in whatever language you're writing, as far as the model knows it. It uses your
macOS preferred languages and the current input source to pick spellings and scripts. For Chinese it
follows the script you type: Traditional stays Traditional. Suggestions work with input methods
(Chinese, Japanese, Korean): Hunch waits until the composition is committed.

## How a suggestion is made

In short (the details are on [Architecture](Architecture) and
[The Language Model Engine](The-Language-Model-Engine)):

1. Hunch reads the field through Accessibility: the text before and after the cursor, the caret's
   position on screen, and the font. Password and other sensitive fields are rejected before any text
   is read.
2. It builds a prompt with your text, the [context](Personalization) you allowed (About me, the app's
   instructions, screen text, the clipboard), and a description of where you are writing (a chat, an
   email, an AI prompt).
3. The local model continues the text. The search is deterministic, with no random sampling: the
   same text gives the same suggestion, so it doesn't flicker between keystrokes.
4. The result is checked (confidence, typos, chatbot voice, repeats) and trimmed where the model's
   confidence drops off.
5. Hunch draws it in a click-through overlay, in the app's own font and color, right after the
   cursor.
