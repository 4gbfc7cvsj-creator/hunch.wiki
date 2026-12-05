# Personalization

What Hunch knows about you and the place you're writing in decides how much a suggestion sounds like
you. All of it is in **Settings → Personalization**, and every source can be turned off globally or
for single apps and sites. Everything stays on your Mac.

## About me

| Setting | What it is |
|---|---|
| **Personal info** | Lets the model know your Mac account's full name and your *About me* text. It helps with sign-offs, introductions and "I am a…". Turn it off for single apps or sites in **Apps & Sites**. |
| **About me** | Who you are: your role, where you work or study, the people and projects you often write about. |
| **Writing habits** | Habits that hold wherever you write: spelling (British or American), the languages you mix, punctuation, words you like or avoid. Always used, and never replaced. Leave tone out: Hunch matches each conversation's tone, and apps, sites and categories set their own (see [Apps, Sites and Categories](Apps-Sites-and-Categories#tone-and-notes)). Earlier versions called this *How I write*. |
| **Suggestion styles** | Auto, Casual, Formal and your own, to switch to on the fly. See [Suggestions](Suggestions#tone-and-styles). |

Why it matters: a small model that doesn't know who's writing has to guess at "I am a…", "Best,"
and "We met at…". Without a real answer it tends to guess something generic, or something that
sounds like an AI talking about itself.

## Suggestions context

| Setting | What it adds | Default |
|---|---|---|
| **Window title** | The window title: a chat's name, an email subject, a document name. The app's name and, in browsers, the website are always used. The title is more specific and more private. | On |
| **Recent clipboard** | Plain text you copied in the last 5 minutes. | On |
| **Screen Awareness** | Text on screen near the cursor: the message you're answering, the email thread, the page. Needs Screen Recording. | On |
| **Learn words and phrases** | Learning from your writing (below). | On |
| **Personalize word choice** | How strongly learned words and phrases steer suggestions. | |
| **Learn writing style** | Shows the model two of your saved sentences that fit what you're writing, so suggestions sound like you. | On |

### Screen Awareness

When you start typing in a field, Hunch captures **only that field's window**. It never captures other
apps, notifications or menus. It runs Apple's on-device text recognition (Vision) on the capture and
throws the image away at once. What's left is cleaned up before it goes into a prompt:

- **Hygiene:** duplicated and garbled lines, toolbar and status rows next to the field, and lines
  outside the field's column (sidebars, conversation lists) are dropped.
- **Who said what:** in two-sided chats (Messages, WhatsApp, Signal, Telegram, AI chat apps) your
  messages sit right-aligned and theirs start at the left edge, so lines are labeled *Me* or with the
  sender's name. In list-style chats where everyone's messages line up on the left (Discord), Hunch
  learns your avatar from messages you sent and recognizes it later. It saves only a tiny color
  fingerprint of the avatar and the name beside it, never the picture or your messages.
- **Secrets:** one-time codes, card numbers, API keys, tokens, `password=` pairs and long random
  strings are removed. Web addresses are removed as well.
- **Interface lines:** lines an app keeps showing next to the text box (a model picker, "… has
  notifications silenced") are learned and left out. A line is learned only when it stays put while
  the messages above it change, so your own sign-offs aren't. Review or delete them in **Learned
  data → Learned interface text**.
- **Speakers:** each speaker is named once per turn, and no suggestion starts with a *Me:* or
  *Them:* label copied from the screen.
- **Tone:** whether the conversation is casual or formal is read here too, on your Mac, so suggestions
  and drafts match it.
- **Nearest first:** lines closest to the cursor are kept first, up to *Screen text amount*
  (**Settings → Suggestions → Advanced**; 500 tokens on new installs). More helps when the whole
  window is one topic; less keeps busy chats from crowding out your own writing.
- **Only what changed:** when nothing on screen really changed, the excerpt stays the same, so less
  has to be read again and suggestions come faster in busy windows.

The excerpt is kept in memory for the current field only, and captured at most once every few
seconds. Turn it off per app or site with **Apps & Sites → Allow screen context**. The built-in
Private category turns it off.

With Screen Recording granted, Hunch also measures a thin strip of your typed text next to the cursor
(even with Screen Awareness off) to match the grey text's size and baseline. It keeps only a few
numbers. See [Architecture](Architecture#drawing-the-ghost).

### Clipboard

Clipboard text is skipped when a password manager marks it concealed or transient, when it's a
single word that looks like a password or code, or when it has secret-looking lines. Hunch never
reads the clipboard during Secure Input, and keeps only the current excerpt in memory.

## Learning from your writing

With **Learn words and phrases** on, Hunch watches what happens to its suggestions and to your typing:
which suggestions you keep, correct or type over, and which words and phrases you use often. It
learns:

- **Words:** names, jargon and spellings you use often (not common words such as "the"). A word
  becomes active after you've used it on a few occasions (three times over two days, or in two
  places), or after you've undone an automatic fix of it twice and kept it. Active words steer
  suggestions toward them and are never flagged as typos.
- **Phrases:** how your own sentences tend to continue. Suggestions lean toward them, using only
  sentences from the same app, or from apps and sites in the same category.
- **Sentences:** a few of your sentences, saved when you finish writing in a field or send a
  message, for *Learn writing style*.
- **Often mistyped:** words Hunch fixed for you three times where you kept the fix. See
  [Autocorrect](Autocorrect#how-it-works).
- **Learned replies:** your answers to questions you get often. See
  [Quick replies](Write-for-Me-and-Quick-Replies#learned-replies).

Learned data **fades**: it decays with a 30-day half-life, so words you stopped using lose their pull.
Words you add by hand don't fade.

Nothing is learned from password fields, during Secure Input, or in apps where learning is off
(**Apps & Sites → Learning**; off in the built-in Private category).

### Learned data

**Settings → Personalization → Learned data** lists everything learned:

- **Learned words**, with *Active*, *Learning* (being watched) and *Blocked* tabs. Add a word by hand
  and it's active at once. Delete one to have it corrected again. Block a word to keep Hunch from ever
  learning or suggesting it; the decoder then steers away from it. Words you kept over fixes that look
  like your own typos ("stil" for "still") are blocked as *potential typo*. Unblock one if it's a
  real word.
- **Often mistyped**, **Learned replies**, **Learned dictation fixes**, **Chat avatars**, **Learned
  interface text** and **Saved sentences**, each with its own list and delete buttons.
- **Delete Everything Learned…** removes the encrypted history file and its key, and the saved chat
  avatars. It can't be undone.

### How learning steers suggestions

- **Base models:** learned words and phrases become a small bias on the model's next-token scores
  during decoding. The bias only applies when the text so far fits a word's learned context (the one
  or two words it usually follows, the app it's used in). It's strongest in the apps a word is used
  in most, and weaker elsewhere. *Personalize word choice* sets its strength.
- **Instruct models:** an always-on word list made the model use the words where they didn't fit, so
  Hunch instead names the few learned words that fit right now as notes in the prompt. A word fits
  when the words before the cursor are a context it was learned after ("tell" → a name you often
  write after it), or when your past sentences with it share topic words with the screen or the
  sentence you're typing.
- **Style examples:** the two saved sentences most relevant to what you're writing go into the prompt
  as examples of your voice, labeled as reference.

### Storage

Learned data is one AES-GCM-encrypted file, `~/Library/Application Support/Hunch/history.bin` (mode
0600). Its 256-bit key is in a private file next to it, `history.key`, which is excluded from
backups, so a backed-up history can't be decrypted from the backup alone. See
[Privacy and Data](Privacy-and-Data) for the full list of files.
