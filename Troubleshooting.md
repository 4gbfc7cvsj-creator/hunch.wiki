# Troubleshooting

## No suggestions anywhere

- Check the menu bar: is **Hunch: On**? Does the icon show a pause or warning?
- **Settings → Privacy & Data → Permissions:** Accessibility and Input Monitoring must both be allowed.
  If they look allowed but nothing works, remove Hunch from both lists in System Settings, add it again
  and relaunch. This happens after replacing the app with a differently signed copy.
- **Settings → Performance & Models:** is a Language Model chosen and loaded? If the models folder is
  on an external drive, is it connected?
- **Secure Input:** some apps turn it on system-wide (password prompts, Terminal's *Secure Keyboard
  Entry*, some password managers and remote-desktop tools). While it's on, Hunch reads nothing, and
  the menu bar says which app has it on. Close or unlock that app.

## No suggestions in one app

- **Settings → Apps & Sites:** is the app (or its category) off? Code editors are off by default.
- Some apps don't expose their text to Accessibility at all (some terminals, games, canvas-drawn
  editors). Hunch can't read them.
- Chromium-based apps sometimes need a moment after launch before their text is readable.
- The line may simply be too short: see **Start suggesting after**. On **Auto**, the first words of a
  line need a surer guess, so early suggestions show less often.
- **Google Docs:** turn on braille support in Docs (**Tools → Accessibility**) and allow screen
  context for docs.google.com.
- The app or site may be set to **Local only** while your Language Model is an online one: there's
  no model on your Mac to use there.
- The model may not be confident: try a lower **Suggestion confidence**, or Off, to see whether
  anything comes through.

## Tab doesn't accept

- Another app may grab Tab first: **Privacy & Data → Diagnostics → Apps that intercept keys**.
- Some places use another key on purpose: **→** in code editors and at shell prompts, and Tab passes
  through in Mail's header rows. Check the app's **Accept word with** setting.
- macOS's own inline predictions (Mail, Notes and other Apple apps) can overlap Hunch's. Turn off
  **Show inline predictive text** in **System Settings → Keyboard → Text Input** (Settings → General
  warns and links there while it's on).
- A `/` you typed for an app's own command shows a [macro](Macros) result: press Esc, or give that
  macro kind another trigger in Settings → Macros.

## The grey text is in the wrong place or the wrong size

- Grant **Screen Recording**. Hunch then measures the app's real text to match its size and
  baseline. Without it, it relies on what the app reports, which is sometimes off.
- Type a little more: calibration needs some text before the cursor to compare against.
- Per app: **Apps & Sites → Appearance**. Try **Suggestion display → Card**, or **Mirror the field**
  for apps where inline text never lines up, or nudge **Text size** and **Vertical offset**.

## Inserted text is wrong or incomplete

Some apps mishandle synthetic typing. Per app, under **Apps & Sites → Insertion**:

- Missing or doubled spaces: **Use non-breaking spaces**, or **Space as keypress**.
- Missing text in general: **Insertion method → Paste**.
- A stray character or newline after a paste: **Backspace after paste**.

## Suggestions sound wrong

- Tell Hunch who you are and your writing habits (**Personalization → About me**). Set the tone and
  add notes for the app or category in **Apps & Sites → Tone and Notes**.
- Check the app's category and its tone. In chats and email threads Hunch follows the conversation's
  own tone; use the style keys (**⌃⌥⇧→ / ⌃⌥⇧←**) to switch to Casual or Formal for the moment.
- A larger model helps more than any setting (see [Models and Performance](Models-and-Performance)).
- Too much screen text can crowd out your own writing in busy chats: lower **Screen text amount**.

## Autocorrect changed a word it shouldn't have

- A quick double **Backspace** right after the fix puts your word back. **⌃⇧Z** undoes older fixes.
- Words inside quotation marks are left alone unless **Fix quotes** is on.
- Undo it twice and keep your word, and Hunch learns it. Or add it under **Personalization → Learned
  data → Learned words**.
- In chat apps, put the app in the Chats category, or turn on **Allow chat shorthand** for it.

## Hunch uses too much battery or memory

- Turn on **Wait for pause** (a short wait saves a lot of GPU work while typing fast).
- Use a smaller model, or turn on **Dynamic Power Mode**.
- **Unload Model Now** in the menu frees the memory at once. The model also unloads itself after 10
  idle minutes.
- Autocorrect **Light** never uses the model.

## macOS says Hunch is damaged or can't be opened

Hunch isn't notarized. Follow the **Open Anyway** steps in the README, or run:

```bash
xattr -dr com.apple.quarantine /Applications/Hunch.app
```

## Reporting a bug

Check for a newer version first (**Check for Updates…** in the menu bar). Then open an issue with your
macOS version, Mac model, the app you were typing in, and the Language Model.
The **Diagnostic console** (Privacy & Data → Diagnostics) shows what went into a model request and what
came out, which helps explain odd suggestions. Check what you paste from it or from the logs: they can
contain text you typed.
