# Dictation

Dictate into any text field. Hunch transcribes on your Mac with whisper.cpp, then has the language
model clean up the transcript: it drops the ums and false starts, follows "no wait, make that…",
adds punctuation, and fits the text to the app you're in. Settings are in **Settings → Dictation**, and the
shortcut is under **Settings → Shortcuts**.

## Using it

- Press **⌘⇧'** (the default on new installs) and speak.
  - **Tap** the shortcut to start, and tap again to stop.
  - Or **hold** it while you speak, and let go to stop.
- **Esc** cancels.
- A small pill near the cursor shows that Hunch is listening, then working. The text pops in at the
  cursor, with the suggestions' effect if **Appearance → In dictation** is on.

If the text can't go into the field (you switched apps, the field is gone), it goes on the
clipboard. The menu bar also has **Paste Last Dictation** and **Paste Last Raw Transcript**. Nothing is
ever lost after recording: if the cleanup fails or drifts too far from what you said, Hunch inserts
the raw transcript instead.

If macOS or another app already uses the shortcut, Settings says so; pick another one.

## Settings

| Setting | What it does | Default |
|---|---|---|
| **Dictation** | The switch for the feature. | On |
| **AI cleanup** | Runs the transcript through the language model before inserting. Off inserts whisper's text as is. | On |
| **Cleanup** | How much the cleanup changes (below). | Standard |
| **Offer Polish** | For a few seconds after the text goes in, the pill offers a polish. Click it, or press the Write for me shortcut, to have [Write for me](Write-for-Me-and-Quick-Replies) polish the paragraphs you dictated into. | On |
| **Learn from fixes** | When you correct a word Hunch dictated, the mishearing is fixed in later dictations. | On |

### Cleanup levels

Every level drops filler words, keeps only the corrected words of a self-correction ("at three, no,
four" → "at four") and turns spoken punctuation ("comma", "new paragraph") into marks.

| Level | Adds |
|---|---|
| **Light** | Punctuation and capitals. Your wording stays as you said it. |
| **Standard** | Light, plus grammar and run-on sentences. |
| **Polished** | Standard, plus smoother phrasing where it's clumsy, keeping your meaning, voice and facts. |

The cleanup also follows where the words go: an email gets email formatting, a chat stays casual, an
AI prompt reads like a prompt. That sets layout, capitals and punctuation, never content.

### Speech models

Choose the speech model in **Settings → Performance & Models → Speech to Text**. All are whisper.cpp
conversions of OpenAI's multilingual Whisper models:

| Model | Size | Notes |
|---|---|---|
| Whisper Tiny | 78 MB | Fastest, least accurate |
| Whisper Base | 148 MB | Fast, rough |
| Whisper Small | 488 MB | Better, slower |
| Whisper Medium | 1.5 GB | Good, slow |
| **Whisper Large v3 Turbo** | 1.6 GB | Accurate and fast: the recommended one |
| Whisper Large v3 | 3.1 GB | Most accurate, slowest |

Speech models are separate files from the Language Model and download into the same models folder.

## Learning from your fixes

After a dictation, Hunch watches the dictated text for a while. If you change "Kristen" to "Kirsten",
it saves a fix: whisper heard *Kristen*, you wrote *Kirsten*. Later transcripts get the replacement
before cleanup, and (with learning on) the word joins your learned words, so whisper and the cleanup
get it as a preferred spelling too.

The fixes are listed in **Settings → Personalization → Learned data → Learned dictation fixes**.
Each one can be turned off or deleted there. Fixes aren't learned in code editors or where learning
is off for the app.

## How it works

1. **Recording.** The microphone records while the shortcut is active, at most up to a fixed limit.
   No audio is kept after transcription. Pressing the shortcut also starts loading the speech model,
   so the load overlaps your speaking.
2. **Transcription.** whisper.cpp runs on the performance cores (leaving the rest to the app you're
   dictating into), with an initial prompt that lists names and terms to spell: your learned words,
   names from the window title and the screen, and a script hint (Traditional Chinese, for example).
3. **Your fixes.** Replace rules learned from earlier corrections are applied.
4. **Cleanup.** The transcript goes to the instruct model with a prompt users never see. It insists
   that the speaker isn't talking to the model, so a dictated question is cleaned up, not answered.
   Reference context (the text before the cursor, the app and field type, your languages, a short
   About me) helps with spelling and fit but may never appear in the output. When the prompt
   is short on room, the context is cut first.
5. **Insert.** The text goes in at the cursor, the pop-in effect plays, and Polish is offered.

The speech model is freed after a few idle minutes. The language model is the same one suggestions
use, so dictation adds no second resident LLM. If you pick an online
[provider](Models-and-Performance#providers-and-online-models) for Write for me, the cleanup uses it
too and sends only what you said, plus your instructions and About me; apps set to Local only keep
the cleanup on your Mac.

The **Dictation Cleanup Context** section under Personalization holds testing switches. Each turns
one context source of the cleanup prompt on or off, for comparing quality and speed. **Privacy & Data
→ Diagnostics → Show timings after each dictation** shows how long each step took.
