What changed in each version of Hunch, newest first.

## 1.1.1 (2026-12-24)

- **Suggestions** are fewer and better: weak guesses right after a finished sentence and suggestions of three letters or fewer no longer show, and none appear while macOS or another app is dictating into the field. In claims, applications and other official forms, the wording is plain and neutral.
- **Macros** understand many more ways of writing: `/in 3 days`, `/dec 25`, `/5'10" to cm`, `/20% off 80`, `/10k usd to eur`, and spoken numbers. They no longer run in apps and sites where Hunch is off.
- **Dictation** cleans up finished sentences while you're still talking, so long dictations are ready sooner. Names on screen are spelled right more often, a late "actually no, make that Tuesday" fixes the earlier sentence, and there's a new Thorough cleanup level. Dictation now stops when you move into a password field.
- **Quick replies** wait until the other side has finished writing. **Voice conversation** stays with the chat it started in.
- **Autocorrect** underlines the words it fixed: click one to pick another word or get yours back. Words it isn't sure about get a dotted line, and under "When Hunch finds a mistake" you can have it only underline and never fix by itself. It prefers an everyday word over an unusual learned one, and Strong makes one correction per pause and leaves "I" alone.
- **Red lines**: Settings → Autocorrect can hide macOS's own red typo lines, so they don't clash with Hunch's (off by default; reopen your apps to see it). Messages, Chrome, Discord and similar apps have their own spell check, and the tip there says where to turn it off.
- **Fixed**: the emoji list shows all its rows, Strong waits while you type an emoji shortcode, and the lines under fixed words stay put in long texts.
- **Effects**: a new Cyberpunk effect, and Matrix, Neon, Stardust, Ember, Ocean, Wisteria, Autumn, Winter and Spooky redone, each with a motion of its own.
- **Typing on** right after taking a suggestion keeps every letter in order, and a polish in **Write for me** stays in the language of your text.
- **Settings** are tidier, with a new Troubleshooting window under Privacy & Data, and the welcome tour shows the current features.

## 1.1.0 (2026-12-20)

- **Voice conversation** (experimental): Hunch reads chat replies aloud and you answer by voice. A glow along the chat box shows when it's listening, long replies are summarized ("read it all" reads the whole thing), and the pause before it sends is adjustable.
- **Dictation** shows your words as you speak, in a box over the text field, then puts the cleaned text in with one paste. Optional rough words appear right away from macOS's on-device recognizer. Mid-sentence dictation gets the spacing and capitals right, and autocorrect stays out of the way while you dictate.
- **Screen context** now reads Messages, Slack, Mail replies and web pages through Accessibility.
- **Quick replies** are shorter, answer the end of the message, skip exchanges that are already wrapped up, and step aside during dictation or voice conversation.
- **Autocorrect** never turns a name or place into another word, or a "not" word into its opposite, and leaves alone names from the window title and the senders of messages. Command-Z steps back more reliably.
- **Suggestions** aren't offered at links, emails, file paths or code, and a suggestion you're reading isn't swapped out when a new message arrives.

## 1.0.9 (2026-12-13)

- **Online macros**: type `/gif` and a few words to pick a GIF, convert currencies along with units, get synonyms and antonyms with `/syn` and `/ant`, and make map links with `/map`.
- **Dictation** writes chats the way you type them, and a dictation that starts with a macro keyword runs that macro.
- **Discord**: suggestions sit on the right line of multi-line messages and stay exact near the line end; quick replies line up with the message box, use its colors and skip your own last message.
- **Autocorrect**: Command-Z reaches the newest fix even after a few more letters; deleting a fix and typing the word back stops that fix everywhere; lowercase names and capitals like "Monday" or "iPhone" are kept.
- The recommended model now depends on memory: E2B for Macs with 16–23 GB, E4B from 24 GB.

## 1.0.8 (2026-12-08)

- **Undo a fix your way**: choose Backspace (the first press brings your word back) or Double Backspace in Settings → Autocorrect → Advanced. Backspace only undoes the fix in the word you just typed; Command-Z steps back through earlier fixes.
- The lines under fixed words **no longer flicker** while you keep typing.
- Strong autocorrect **leaves the end of what you're typing alone**: no full stop added and no comma turned into one while you're mid-sentence.
- Strong autocorrect never adds or removes a **"not"** ("doesnt" stays a "doesnt", never a "does").
- **Anthropic and Moonshot (Kimi)** models work for suggestions, and Ask a model allows longer answers.

## 1.0.7 (2026-12-08)

- **14 more providers** to choose from in Settings → Performance & Models → Providers: xAI (Grok), Mistral, Groq, Together AI, Fireworks AI, Perplexity, Cerebras, Cohere, Moonshot (Kimi), Alibaba Qwen, Z.ai (GLM), MiniMax, Hugging Face and NVIDIA NIM.
- **Faster dictation clean-up**: Hunch reads the clean-up instructions while you speak and writes the result several words at a time.
- In casual chats, suggestions use **your own chat shorthand**; in formal conversations, shorthand is corrected instead.
- What you're typing now counts toward the **tone** Hunch reads for a chat or email.
- Fixed a crash when a chat avatar was cut off at the edge of the screen capture, and Discord avatars are learned more reliably.

## 1.0.6 (2026-12-05)

- **Macros** (Settings → Macros): type a trigger and a macro in any text box, and Tab puts the result in. Math (/5*12, /200+10%), units (/10km to mi), dates (/tmrw, /today mmdd), your own snippets (/sig, with {date}, {clipboard} and {cursor}), model commands that rework the text before them (/fix), and Ask a model (/claude what's…). Each kind has its own switch and trigger, in general or per app, site and category, and macros work with Suggestions off.
- Direct Prompts are now **Ask a model**: type the trigger and the model's name. Models saved without a prefix stay off until you turn them on.
- Model commands can also **read the screen** (off by default); the Privacy pane says when that text goes online.
- A **pick list** under the caret for emoji (:) and macro names (/): arrow keys pick, Tab puts it in, Escape closes. Apps with their own list keep theirs.
- Settings: a regrouped sidebar, with About in a footer.
- Long suggestions mostly end at 8–9 words, unless Hunch is very sure, and the blurred placeholder waits for the fourth word on a line when Start suggesting after is Auto.

## 1.0.5 (2026-12-04)

- **Tone from where you write**: Hunch reads on your Mac whether a conversation is casual or formal and matches it. Styles are now Auto, Casual and Formal (length is dynamic length's job, so Concise and Detailed are gone).
- **Write for me** answers the other side's newest message in chats and email drafts, and shows a note instead of a draft that only copies the screen.
- **Online models**: add an online provider with its address and key, and send a prompt to any model by typing its prefix and pressing Tab (Direct Prompts). A new **Local only** switch per app, site and category keeps that place's text on this Mac, and the Privacy pane lists what goes online.
- **Google Docs in Chrome** gets inline suggestions (turn on Docs' braille support); Gmail's Smart Compose stays out of the way, and Sheets stays quiet while you type a formula.
- New apps start with Hunch on, with a one-time chip to turn things off (one per browser, not per site).
- Strong autocorrect keeps fixing while a misspelled word is left, shows it as one correction, and never adds brackets or quotes.
- **Fix quotes** (Autocorrect → Customizations, off by default): text inside quotation marks stays exactly as you typed it. Turn it on, in general or per app, site and category, to correct quoted words too.
- Settings: tidier Suggestions and Dictation panes, collapsible Apps & Sites, and a **What's new** sheet the first time Settings opens after an update.
- Fixes: quick replies no longer offer a copied sender header, avatar initials or timestamp; floating cards hide when you leave the text box; Strong's corrections are dropped less often in slower apps, and Strong no longer rereads a word you put back.

## 1.0.4 (2026-11-30)

- "Start suggesting after" has a new **Auto** setting, the default for new installs: past the first word, Hunch's own confidence decides, and the first words of a line need a surer guess, so early suggestions show less often but are right more often.
- Quick replies first check whether anything on screen is actually waiting for a reply, and no longer offer back a copy of an earlier message.
- Quick replies read Chinese on screen (simplified and traditional), so they answer in the right language.
- Dynamic length suggests at least two words.
- Models: delete a model to the Trash with a swipe, right-click or the Delete key; the Dynamic Power pickers offer models you haven't downloaded yet.
- Fixes: a suggestion stops at the text box's edge when the caret sits on it; the Fade in and Materialize previews animate again; Apps & Sites tiles show one focus ring and the settings sheet grows with the window; Quick Start's Open at login switch lines up with the card.

## 1.0.3 (2026-11-29)

- Check for Updates in the menu bar and in Settings → General. An optional daily check (off by default) tells you when a new version is out.
- Apps & Sites shows an icon grid with categories as folders (switch back to the list any time). Website icons are fetched only when you ask.
- Appearance → Effects is a grid of tiles; each tile's name plays its effect.
- A first word that doesn't fit before the text box's edge now shows whole on a chip instead of cut off.
- Quick Start's last page shows the keys for accepting suggestions and starting dictation.
- Learned interface lines: a line is learned only when it stays put while the messages above it change, so your own sign-offs aren't.
- Fixes: reopening the welcome tour starts at the Quick Start / Custom Setup choice; apps removed before an update keep your general settings; screen text no longer keeps stale numbers; stricter website addresses; Record to Disk stops at 50 MB.

## 1.0.2 (2026-11-29)

- The welcome tour starts with a choice: Quick Start downloads the recommended models and sets Hunch up in three short steps; Custom Setup keeps the full tour.
- Quick replies answer in the newest message's language, and Chinese replies follow your input method (Traditional when unsure).
- Quick replies no longer repeat the message or talk about the task, and in group chats they answer the newest speaker.
- Inline quick replies stay on one line; a long one is cut short with … or left out.
- Suggestions and replies no longer start with a "Me:" or "Them:" label copied from the screen.
- Faster suggestions in busy windows: screen text stays the same when nothing really changed, so less has to be read again.
- In chats, each speaker is named once per turn, and lines an app keeps showing next to the text box (a model picker, "… has notifications silenced") are learned and left out. Review or delete them in Settings → Personalization → Learned data.
- New option: Dynamic length (General) picks each suggestion's length from how sure Hunch is.
- App categories: a built-in Terminals category, and apps Hunch lists by itself start with its features off.
- New installs read up to 500 tokens of screen text, for quicker first suggestions.
- Diagnostic console: save or record logs to disk.

## 1.0.1 (2026-11-27)

- Suggestions stop at the text field's right edge on a whole word; the rest shows once your typing wraps to the next line.
- Autocorrect: undo an automatic fix with a quick double (or triple) Backspace.
- Write for me: no made-up reference material when there's little or nothing on screen; the draft's effect plays one whole line at a time.
- Quick replies follow the message box when it moves after the chips show.
- Shortcut recorder: real F-key names, refuses keys that type text without a modifier, and warns when two shortcuts share keys.
- Learned words can start after Chinese text, curly quotes or dashes.
- Settings: explanations behind the ⓘ icons, tips in section footers, and links between panes.
- Hunch's data files can only be read by your user account.
- Smaller fixes in Settings and Quick replies.

## 1.0.0 (2026-11-25)

- First public release.
