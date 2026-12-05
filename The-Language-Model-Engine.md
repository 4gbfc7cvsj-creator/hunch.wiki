# The Language Model Engine

How Hunch turns the text before your cursor into a few grey words in tens of milliseconds, on a small
local model, without the model sounding like a chatbot. The code is in `HunchPrompt`, `HunchDecode`,
`HunchLlama` and `HunchEngine`.

## The problem

A small model asked to "autocomplete this text" tends to fail in recognizable ways: it answers instead
of continuing ("Sure! Here's…"), talks as an AI ("I am a… language model"), wanders off topic, or
guesses confidently at things it can't know. And it has to run on every pause in typing, without
heating up the Mac. Most of the engine's design follows from those two constraints.

## Prompt framing

Hunch reads the GGUF file's metadata (`general.type`, `general.finetune`, the name, the presence of a
chat template, and the file name as a tie-breaker) to pick one of two framings.

### Instruct models: chat prefill

The prompt is a chat in the model's own template:

1. **User turn:** a short instruction, then the writer's own notes (Writing habits, the tone, the
   app's notes, About me, and learned words that fit right now), then reference text (screen,
   clipboard, text after the cursor, style examples) labeled as reference not to copy. The tone is the
   conversation's own when one is on screen (read on your Mac as casual or formal), else the app's,
   site's or category's, or the style you picked with the style keys.
2. **Turn close.**
3. **Model turn, opened and left open**, with reasoning switched off where the family has a switch.
4. **Your text, as the start of the model's own reply.**

Because your text is pre-filled into the model's turn, the model isn't replying to you: it's halfway
through writing as you, and continues. Hunch writes the chat markers for each model family from the
public template formats, and checks at load that each one tokenizes to a single control token in
that model's vocabulary. If one doesn't, the model falls back to the document framing.

### Base models: document

A short, neutral document header that suits the surface ("an email", "a chat message"), optional notes
about the writer and the piece, a blank line, then your text, last. Nothing Hunch writes into this
prompt mentions AI, assistants or completion of any kind (a unit test enforces this). Words like that
prime a small model to talk about itself.

### Injection safety

Everything that comes from you or the screen is tokenized with special-token parsing **off**. Typing
`<end_of_turn>` into a field is just text. It can never close the frame.

### The budget

Each block has a priority. When the prompt is full, the lowest go first: the clipboard, then the
screen, style examples, the place, the writer, the after-cursor text, the app's instructions, and the
instruction itself last. Your text before the cursor always gets at least 256 tokens, and is cut from
the front, at a word boundary. Budgets are counted with the model's real tokenizer, not estimated
from characters.

Before framing, a redactor runs over everything user-derived and replaces secret-looking strings
(see [Privacy and Data](Privacy-and-Data#secret-redaction)). Only the last characters before the
cursor are kept exactly as typed.

## Token healing

Prompts that end mid-word or with a space confuse models: their tokenizers put the space *inside* the
next word's token (" world"). So Hunch takes the trailing space and any partial word **out** of the
prompt and makes them a **required prefix** for the output:

- `"I am a"` → prompt `"I am"`, required `" a"`
- `"I am a "` → prompt `"I am a"`, required `" "`

While required bytes remain, only tokens that agree with them are allowed. The model picks its own
natural token boundary, and the required bytes are stripped before display. CJK characters are never
part of the healed span (those scripts don't separate words with spaces), and line breaks stay in
the prompt.

## Decoding

**No sampling.** The search is deterministic over the raw log-probabilities. Random sampling makes
suggestions flicker between keystrokes, makes evaluation noisy, and gives no clean confidence score.

- **Masking.** Control tokens and other unusable tokens are masked. End-of-turn means "stop". Newlines
  are masked in single-line fields.
- **Roots.** The search starts from one or a few first-token *roots* and extends each greedily, all
  live branches advanced together in one batched decode per step. Branches are ranked by summed
  log-probability, which favors crisp short completions.
- **Is the word finished?** When you've typed " an", is that the word *an*, or the start of
  *another*? Hunch decodes both options on forked sequences and compares, at the word level, the
  chance that the typed word is complete against the best longer word. This fixes splits like
  "I am an" → " a" + "note".
- **Stopping.** At the length setting's word budget, at a sentence end once the minimum is reached,
  at end-of-turn, or at a token cap. For the longest settings, end-of-turn is held back until the
  minimum length.
- **Alternatives.** When you ask for them (⌥↓), the search runs again with a wider fan-out of first
  tokens and returns the runners-up.

## Confidence

Hunch would rather show nothing than show a bad guess.

- **The floor.** At the start of a word, a suggestion is hidden when the first token's log-probability
  is below the *Suggestion confidence* setting (−1.5 by default), or when the mean over the
  suggestion is too low. The first token's score turned out to be the best predictor of whether a
  suggestion is taken. **Mid-word**, your typed letters force an unlikely start, so only a loose
  safety-net floor applies; those completions are taken as often as confident ones.
- **The trim.** When confidence drops partway through ("booked until the fall" good, ", and I
  wouldn't" bad), the suggestion is cut back at the last clause end before the drop, else at the last
  whole word. A cut never ends on a word that needs what follows it ("into a", "and the").

## Post-processing

Before anything is shown, `HunchText` checks the candidate:

- **Chatbot voice:** it claims to be an AI, bot or assistant ("I'm just a language model"), opens like
  a chat reply ("Sure,", "Here's a", "I can't help") when your text doesn't read like a reply, or
  talks about the task ("the user", "your text"). Always judged in context, so "I am an AI researcher"
  passes. Rejection means nothing is shown. Hunch never shows a substitute.
- **Echoes and copies:** it repeats text already before or after the cursor, copies the screen or a
  style example, or repeats a line of the prompt's own wording.
- **Loops and leaks:** repetition loops, and markup or chat markers leaking into the text.
- **Likely typo:** the word you just typed is misspelled; autocorrect gets the turn instead.
- **Web addresses**, which the model can only guess.
- **Foreign script:** a suggestion is cut at the first letter in a writing system you have no way to
  type (no matching keyboard or language).

## Speed

A suggestion on every pause only works if most of the prompt never has to be read twice.

### KV cache reuse

The model's key/value cache holds the prompt it last read. For each new request, a planner compares
the cached tokens with the new prompt:

| Plan | When |
|---|---|
| **Append** | The new prompt extends the cached one (you typed more). Only the new tokens are decoded. |
| **Trim and append** | They share a prefix (you backspaced, or edited the last word). The tail is cut, the rest decoded. |
| **Shift** | The before-cursor window slid forward in a long document, so the old head is gone but most of what follows is the same, just earlier. The cache is shifted instead of re-read. |
| **Checkpoint** | For hybrid (recurrent) models, which can't cut their running state back. Hunch saves snapshots of that state as it reads the prompt (after every 256-token piece and at every prompt end, within a memory budget) and, to trim, restores the nearest one and re-reads from there. |
| **Cold** | Nothing usable is cached. |

Prompt blocks are ordered from most to least stable (instructions first, your text last), so a
keystroke usually touches only the last few tokens.

What the model supports is **probed at load**, not assumed from its name: Hunch trims, shifts and
restores on a short test prompt and requires the logits to match a cold read (within 1e-2). Models
with sliding-window attention get a full-size window cache so trimming behaves like normal attention.

### Draft and verify

When you type along with a suggestion, the new prompt is the old one plus the start of its own
continuation. Hunch then decodes up to 12 tokens of the previous continuation together with the new
prompt in one batch, and the search consumes them as far as it would have chosen them itself. The
output is identical to a search without the draft; only the number of sequential decodes drops.

### Caches

- **Result cache:** an LRU keyed by everything that determines the output (prompt input, framer,
  decode settings, learned bias). Because decoding is deterministic, backspace-then-retype and
  returning to a field are served without the model.
- **Tokenization cache:** stable prompt blocks are tokenized once per field. The cache is keyed by
  UTF-8 bytes, since two canonically equal spellings can tokenize differently.
- **Logit memo:** raw logits after a token path, kept while some sequence still holds that path.

### Scheduling

- One generation thread with a latest-wins mailbox (see [Architecture](Architecture#threads)).
  Cancellation is checked between decode steps and inside llama.cpp's abort callback, so a stale
  request stops within one decode call.
- **Prewarm:** focusing an allowed field reads its prompt into the cache before you type.
- **Wait for pause** skips requests for keys typed in quick succession.
- **Idle release** after 10 minutes, and at once on a memory-pressure warning.

## Learned bias

On base models, learned words and phrases become a small additive bias on token logits. It's compiled
into a trie and matched against the bytes generated so far, so an entry can only start at a word
boundary and only raises tokens that continue it. Its weight depends on the context the word was
learned in and the app. Instruct models get learned words as prompt notes instead (see
[Personalization](Personalization#how-learning-steers-suggestions)).

## Where the numbers come from

Thresholds such as the confidence floor, the trim, the fan-out and the prompt wording were tuned with
the `hunch-eval` harness on judged suggestions, not picked by hand. See
[Building and Evaluating](Building-and-Evaluating#the-eval-harness).
