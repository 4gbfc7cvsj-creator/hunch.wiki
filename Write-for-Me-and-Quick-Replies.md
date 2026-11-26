# Write for Me and Quick Replies

Both features use an instruct (chat-tuned) model. By default that's the Language Model you already
use for suggestions, so nothing extra is loaded. See [Models and Performance](Models-and-Performance)
for using a separate writing model.

## Write for me

Write the gist ("tell her thursday works, ask about parking") and press **⇧Tab**. Hunch drafts the
message it describes, in a preview panel under the cursor. Nothing in the field changes until you
insert.

### What it works on

- **A selection**, if you have one.
- Otherwise **the paragraph the cursor is in**.

Hunch guesses whether that text is an instruction to write from (**Write**) or a message to clean up
(**Polish**), and opens the panel in that mode. Switch with **⌘1** / **⌘2**.

- **Write** turns the instruction into the message, fitted to the conversation on screen.
- **Polish** keeps your message and every fact in it, and fixes wording, grammar and flow. Changed
  words are highlighted. When polishing a prompt for an AI, Hunch also notes what the prompt may
  still be missing ("Missing: which file"). The note is never inserted.

### The panel

| Key | Action |
|---|---|
| **⌘Return** | Insert the draft |
| **Return** | With the refine box empty: insert. With text in it: refine the draft ("shorter", "more formal", "add that I'm free Friday") |
| **Tab** | Insert, unless you're editing the draft |
| **Esc** | Cancel |
| **⌘1 / ⌘2** | Write / Polish |

You can edit the draft in the panel before inserting. On insert, Hunch checks the field still holds
the text the draft replaces, selects it and pastes over it. If the field changed meanwhile, the draft
goes on the clipboard instead, so nothing is overwritten by surprise.

### Shapes

A draft's **shape** decides its form. Under **Adaptive** (the default), Hunch picks it from where you
are writing:

| Shape | Used for |
|---|---|
| **Email** | A complete email body: a greeting (with the recipient's name when it's known), short paragraphs, a sign-off and your name |
| **Message** | A chat message: short, no greeting or sign-off |
| **AI prompt** | A request to an AI chat or coding agent: direct, specific, no small talk |
| **Paragraph** | Plain prose (Adaptive and dictation only) |

Set a fixed shape for an app, site or category under **Apps & Sites → Write for me**. You can edit the
wording of the presets, or add your own shapes ("Team update"), and pick them per app the same
way. New installs come with an *AI Image Prompts* shape that writes a detailed image-generator prompt
from a short idea.

The built-in Work category uses Email and the AI category uses AI prompt.

### Voice instructions (experimental)

With **Settings → General → Experimental → Voice instructions for Write for me** on, a second
shortcut (**⌥⇧A** on new installs) listens instead of reading the field:

- With text selected: say what to do with it ("make this shorter", "translate to Chinese").
- With nothing selected: describe what to write, and the draft appears in the panel.
- With the panel open: say a refinement.

What you said appears in the panel, editable. Change it and press Return to run it again.

## Quick replies

In an empty text box in a chat, Hunch can offer a few ways to answer the newest message on screen.
They appear as a bubble above the cursor or as chips at the cursor (**Quick replies layout**).

- **Tab** highlights the next reply. Return or a click inserts it. Nothing is ever sent.
- **Esc** closes the bubble.
- Until you press Tab, Return keeps its normal meaning in the app.

Quick replies need **Suggestions** on, **Screen Awareness** on (Hunch has to read the conversation)
and an instruct model. The model may also decide nothing on screen asks for a reply; then no bubble
shows. Turn them off per app under **Apps & Sites → Quick replies**.

### Learned replies

When learning is on, Hunch remembers what you answered to questions you get often ("are you
coming?") and offers those answers again for the same kind of question. It matches only the message
you're replying to, never anything else on screen. Answers fade over time unless you added them by
hand. Review them in **Settings → Personalization → Learned data → Learned replies**.

## How it works

- **The prompt.** One user turn holding the task, the shape, what Hunch knows about you and the
  place (if you allowed it), the reference text (screen, clipboard, the rest of the field), and last
  your instruction or the text to polish. Then the model's turn is left open for the draft. Reference
  text is labeled as reference: the prompt tells the model to follow only your instruction and your
  own notes, and never to copy the reference into the draft.
- **Decoding.** Greedy, with a light repetition penalty, stopping at the end-of-turn token or a length
  cap. The draft streams into the panel as it's written, with your pop-in effect if you turned that
  on ([Appearance](Appearance)).
- **Where it runs.** On the Language Model, a separate writing model, or an
  [endpoint](Models-and-Performance#endpoints), in that order of setup. With a base (non-instruct)
  Language Model, Hunch asks first: set up a writing model, or try the base model anyway (weaker).
- **Quick replies** use the same writer with their own prompt: the newest message, who you are and
  where you are, and a request for a short list, one reply per line, or a marker meaning nothing
  needs a reply. Who wrote each line comes from [screen context](Personalization#screen-awareness),
  which tells your messages from theirs by layout.
