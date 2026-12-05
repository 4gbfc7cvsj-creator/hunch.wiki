# Architecture

Hunch is one Swift package: a set of small modules, the `HunchApp` executable, and the `hunch-eval`
harness. It has no Xcode project; `scripts/build-app.sh` builds the package and bundles it into
`Hunch.app`. llama.cpp and whisper.cpp come in as pinned prebuilt XCFrameworks.

This page follows one keystroke through the app. Model internals are on
[The Language Model Engine](The-Language-Model-Engine).

## Modules

`HunchCore` holds the shared value types and protocols, and every other module depends only on it plus
what it really needs. The *pure* modules use Foundation alone and are covered by fast unit tests with
no model, window or permission involved.

| Module | Kind | Responsibility |
|---|---|---|
| **HunchCore** | contract | Value types and cross-module protocols: contexts, requests, settings, policies, the secret sanitizer |
| **HunchPolicy** | pure | Per-app policy layering, built-in rules, categories, the secure gate's rules |
| **HunchPrompt** | pure | Prompt framers (instruct and base), token budgets, token healing, redaction |
| **HunchDecode** | pure | Search over log-probabilities, the confidence floor and trim, KV reuse planning |
| **HunchText** | pure | Post-processing, autocorrect (slip costs, candidates, punctuation, capitals), dictation text rules |
| **HunchSession** | pure | The suggestion state machine: typing through, accepting words, anchors |
| **HunchModels** | I/O | Models folder, GGUF header inspection, catalog, recommender, downloads, Hugging Face search |
| **HunchLlama** | I/O | llama.cpp runtime: the generation thread, model host, sessions, KV cache and checkpoints |
| **HunchWhisper** | I/O | whisper.cpp speech to text |
| **HunchEngine** | I/O | The local completion engine, writer and rewriter, the result cache |
| **HunchEndpoint** | I/O | The HTTP engine for providers and model servers (OpenAI-style streaming), and what may be sent to an online one |
| **HunchFocus** | I/O | Accessibility: focus tracking, reading fields, caret geometry, terminals, editors |
| **HunchInput** | I/O | Keyboard event taps, the acceptance arbiter, text insertion, the pasteboard |
| **HunchOverlay** | I/O | The ghost window, effects, the Write for me panel, quick replies bubble, dictation pill |
| **HunchScreen** | I/O | Screen capture, OCR, chat layout analysis, text calibration |
| **HunchHistory** | I/O | Learning: outcome tracking, vocabulary, phrases, style sentences, the encrypted store |
| **HunchEmoji** | pure | `:` emoji search and emoticons |
| **HunchMacros** | pure | [Macros](Macros): finding a trigger before the caret, math, unit conversion, dates, the pick list |
| **HunchShell** | I/O | Shell history, command checks, the login shell's environment |
| **HunchSettingsStore** | I/O | `settings.json`, file watching, the Settings search index |
| **HunchApp** | app | AppDelegate, the coordinators that wire everything, Settings, onboarding, dictation |

## Threads

| Thread | Owns | Why separate |
|---|---|---|
| **Main** | The `SuggestionCoordinator`, the session state, overlay windows, Settings | AppKit |
| **AX thread** | Focus tracking and every Accessibility call | AX calls can block for a long time on a busy app. They must never freeze the UI or the keyboard |
| **Event tap thread** | The keyboard taps | Has to answer "consume this key or pass it?" in microseconds |
| **Generation executor** | The llama.cpp model, context and KV cache | `llama_decode` blocks for 10–100 ms. A Swift actor would starve the cooperative thread pool |

The executor has a **latest-wins mailbox**: a queued request is replaced by a newer one and never runs,
and a running one is cancelled between decode steps. Typing fast therefore never builds up a queue
of stale work.

## One keystroke

1. **The key.** The event tap sees a key press. It notes "typing activity" and nudges the AX poll to its
   fast rate. Text isn't taken from key events: the field's Accessibility value is the source of
   truth.
2. **The read.** An Accessibility notification (or the next poll) reports the change. The field goes
   through the [secure gate](Privacy-and-Data#what-hunch-never-reads); only with its pass can the
   context reader read the text around the caret, the caret's screen rectangle and the font.
3. **Type-through.** If the new text is the old text plus characters the visible ghost starts with,
   the session simply trims the ghost and redraws, with no model call at all. A refill starts in the
   background when only a word or two remain.
4. **The request.** Otherwise the coordinator builds a request with a new ID, which supersedes the
   older ones. It waits *Wait for pause* if set, then asks the engine router: the result cache first,
   then the local engine or a provider's model.
5. **Generation.** On the executor: frame the prompt, tokenize, reuse as much of the KV cache as still
   matches, run the constrained search. Partial results stream back with the request ID.
6. **Checks.** The post-processor accepts or suppresses the result (and says why). The coordinator
   then checks that the request is still the latest, the field and its content still match, and the
   gate still passes. Anything stale is dropped.
7. **Display.** The overlay draws the ghost after the caret.
8. **Accepting.** While a ghost is visible, the coordinator publishes a snapshot to the **acceptance
   arbiter**. When Tab arrives, the tap thread reads that snapshot synchronously: is it fresh, is it
   the same field, is Secure Input off? Then it consumes the key or lets it through. If anything is in
   doubt it lets the key through (fail open), so Tab never goes missing in the app.
9. **Insertion.** The accepted words are typed as synthetic Unicode key events (in chunks, a couple of
   ms apart), or pasted for apps that need it. Every event Hunch posts carries a private marker, so
   its own taps ignore it and insertion never feeds back into the pipeline. After inserting, Hunch
   checks the field really got the text. If the app dropped it, the ghost comes back.

## Reading fields

Accessibility is uneven across apps, and much of `HunchFocus` deals with that:

- **Chromium and Electron apps** keep their accessibility tree off until a screen reader asks. Hunch
  asks them to turn it on.
- **Large fields** are read in a window around the caret (`AXStringForRange`), not as the whole
  document.
- **Terminals** expose the whole screen as one value. A parser finds the AI agent's input box or the
  shell prompt in it (see [Terminals and Code Editors](Terminals-and-Code-Editors)).
- **Code editors** are told apart (source buffer, chat box, commit message, integrated terminal) from
  the focused element's description, role description and placeholder.
- **Mail header rows**, **search fields** and other special inputs are recognized from metadata only.
- **Input methods:** while a Chinese, Japanese or Korean composition is in progress, Hunch waits for
  it to be committed.

## Drawing the ghost

The ghost is drawn by Core Text in a borderless, click-through, non-activating panel just after the
caret. Getting it to look like the app's own text is the hard part:

- **Font:** taken from the field's attributed text where the app reports it. Terminals and some
  editors report none, so Hunch reads the font from the app's own preferences (Terminal and iTerm2
  profiles, VS Code-family settings).
- **Calibration:** web fonts can't be loaded, and many apps report a caret rectangle that doesn't say
  where the baseline is. With Screen Recording granted, Hunch captures a thin strip of the app's own
  window just left of the caret. It draws the text it knows is there at candidate sizes and slides it
  over the capture (template matching). Only a confident match is used. That gives the real
  baseline and x-height, which are saved per app and line style (numbers only). The strip is analyzed
  in memory and discarded.
- **No caret position at all:** some fields (a browser's address bar) answer every text-position
  query with an empty rectangle. Hunch then finds the typed line on screen the same way and places the
  caret after it.
- **Modes:** *inline* (after the caret), *card* (a box under the line, when inline can't line up), and
  per-app opt-in *mirror*: an opaque panel covers the caret's line and redraws your text together with
  the ghost and a blinking caret.
- **Manual nudges:** per-app text size and vertical offset, for what calibration can't fix.

## Other pipelines

- **Autocorrect** runs alongside suggestions in the coordinator: each finished word goes through the
  candidate finder in `HunchText`. Model scoring and the Strong reread go through the same executor as
  suggestions. See [Autocorrect](Autocorrect#how-it-works).
- **Write for me, quick replies and the dictation cleanup** are all *write requests*. They share one
  writer per engine and differ only in their prompt.
- **Screen context** runs on its own task. It captures at most once every few seconds per field and
  hands the coordinator a cleaned excerpt.
- **Learning** observes outcomes (shown, accepted, kept, typed over, corrected) through a pure state
  machine that turns them into learning events. Only the learning service writes the encrypted store.

## Settings and state

- `settings.json` is watched, so a hand edit (or another copy of the app) takes effect without a
  restart.
- Settings search covers every row in every pane, plus the per-app settings. Each searchable row has
  an anchor such as `general.length`, which is also what [`hunch://settings`](URL-Scheme#settings-links)
  links use.
