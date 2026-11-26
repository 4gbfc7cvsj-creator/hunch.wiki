# Autocorrect

Hunch's autocorrect fixes slips as you type, in any app. It combines the macOS spell checker, a model
of keyboard slips, what it learned about your own typos, and (from Balanced up) the language model,
which reads the sentence to decide what you meant. Settings are in **Settings → Autocorrect**.

Autocorrect works on its own: it runs at full quality with Suggestions switched off.

## Two ways to fix

| Setting | Behavior | Default |
|---|---|---|
| **Suggest Corrections** | When the last word is misspelled, Hunch shows it struck through with the fix in grey. **Tab** applies the fix. | On |
| **Apply Corrections Automatically** | Hunch fixes a misspelled word as soon as you finish it (with a space or punctuation). **Backspace** right after puts back what you typed. | On |

A fixed word gets a faint underline for as long as it can still be changed.

### Undoing and catching up

| Shortcut | Default | What it does |
|---|---|---|
| **Undo a fix** | ⌃⇧Z | Puts back what you typed for the newest fix still in the field. Press again for the one before. |
| **Fix a missed word** | ⌥Tab | A fix was shown but you typed past it: applies it in place, and the cursor stays where it is. |

Both keys go to the app unless there's a fix waiting.

If you undo a fix and keep the word (type on after it, delete the fix and retype your word, or send
the message with it), Hunch takes that as a no. Twice for the same word, and it is learned as a real
word and never fixed again. An accidental undo (backspacing past the word to rephrase) doesn't
count.

## Strength

| Strength | What it does |
|---|---|
| **Light** | Only the obvious fixes the system spell checker is sure of, one per word ("teh" → "the"). Never uses the language model, so it costs nothing extra. |
| **Balanced** (default) | Spelling fixes, with the model choosing between likely words and catching slips that are real words ("form" for "from"). |
| **Strong** | Everything in Balanced. When you pause, the model also rereads the sentence you're writing and fixes missing or doubled words and grammar slips, keeping your wording. |

**Reread after a pause of** sets how long Strong waits (0.5–3 s). Finishing a sentence starts a reread
right away. Strong needs **Apply Corrections Automatically**, since the reread changes text by
itself. Without it, Strong acts as Balanced.

In [Dynamic Power Mode](Models-and-Performance#dynamic-power-mode)'s Efficiency state, autocorrect
acts as Light.

## Customizations

| Setting | What it fixes | Default |
|---|---|---|
| **Auto-capitalization** | "THe" → "The", "tHIS" → "This", "i" → "I", "monday" → "Monday", "iphone" → "iPhone" | On (off in Chats) |
| **Fix punctuation** | Missing apostrophes ("dont" → "don't"), a space before punctuation, no space after a full stop, doubled spaces | On (off in Chats) |
| **Fix commonly confused words** | their/there/they're, your/you're, its/it's, then/than and a few more, only when the sentence clearly calls for the other word | On (off in Chats) |
| **Allow chat shorthand** | Leaves "u", "thx", "idk", "gonna" as typed where the app allows it (on in Chats). Off: shorthand is corrected everywhere. | On |

Per app, site or category you can also change the strength, both fix modes, and **Apply Text
Replacements**: Hunch types your macOS Text Replacements in apps that don't apply them
themselves. Your replacement shortcuts are never treated as typos. See
[Apps, Sites and Categories](Apps-Sites-and-Categories).

## What it never touches

- Code and terminals: no capital or punctuation fixes in code buffers and shell commands.
- Web addresses, email addresses, file paths, @mentions, #tags and secret-looking tokens.
- Words you added or Hunch learned (**Settings → Personalization → Learned data → Learned words**).
- Text you didn't just type: fixes only look at the words you're typing now. The Strong reread looks
  only at sentences of the paragraph you're in that it hasn't checked yet.
- Anything when you press Return or Send. What you saw is what goes out; there's no last-second
  rewrite.

## How it works

1. **Finding slips.** Every finished word is checked once, in order, even when you type faster than
   Hunch reads the field. The system spell checker (in the language you're typing) flags it and
   proposes candidates. Hunch adds its own: one- and two-slip edits, a fuzzy search for long garbled
   words ("pucntioans" → "punctuations"), and words you often mistype.
2. **Weighing them as keyboard slips.** Each candidate gets a slip cost. A neighboring key costs
   less than a distant one, a doubled or neighboring extra key less than any extra key, and a moved
   space or apostrophe little. Swaps that come with two keys pressed almost together are likelier
   slips too.
3. **Asking the model** (Balanced and Strong). When more than one fix is plausible, or a real word
   looks wrong in context, the model scores each candidate in the sentence. A word whose fix depends
   on what comes next ("weather or whether") waits, together with the words after it, until the
   sentence gives enough to decide. Then the model chooses for the whole stretch at once.
4. **Learning your slips.** A fix you kept three times makes the word a "trouble word". From then on
   Hunch recognizes more garbled spellings of it. They're listed under **Learned data → Often
   mistyped**.
5. **Strong's reread.** At a pause the model gets the unchecked sentences and is asked for the
   fewest changes that fix real mistakes. The fixes Hunch made earlier carry a confidence, so the
   reread knows which of them may be revised.

Everything runs on the local model. Autocorrect doesn't need screen context or learning, but uses
learned words when learning is on.
