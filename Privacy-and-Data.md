# Privacy and Data

Hunch reads what you type in every app, so it has to be careful with it. This page covers what it
reads, what it keeps, where it keeps it, and how to delete it. **Settings → Privacy & Data → Privacy**
shows a live summary of what is currently stored, based on your settings.

## What leaves your Mac

By default, nothing you type or say leaves your Mac. Suggestions, Write for me, quick replies and
dictation run on your Mac. No account, no telemetry, no analytics. The only network traffic is:

- **Model downloads** from `huggingface.co`, only when you download or search for a model.
- **Update checks** to GitHub, when you click **Check for Updates…** or once a day with **Check for
  updates automatically** on (off by default). Nothing about you or your text is sent.
- **Online models you set up yourself.** If you add a
  [provider](Models-and-Performance#providers-and-online-models) (OpenAI, Anthropic and others, or a
  server of your own) and pick it for a feature or a macro, that feature sends it only what it needs,
  with secrets removed. The table on that page lists exactly what each feature sends; screen text goes
  only to a model command you set to read the screen. Quick replies never use an online model. API keys
  are kept in your Keychain and sent only to their own service.
- **Local only**, per app, site or category in Apps & Sites, keeps that place's text on your Mac
  even when a feature uses an online model elsewhere.

**Settings → Privacy & Data → Privacy** lists what leaves your Mac with your current settings: nothing,
or each online model and what it is sent.

## What Hunch never reads

Every time focus moves or text changes, the field passes these checks **before** any of its text is
read:

1. **System checks, before touching the field:**
   - **Secure Input** is off. Password prompts, Terminal's *Secure Keyboard Entry* and some password
     managers turn it on. While it's on, Hunch hides the ghost, stops taking keys and reads no text.
   - Hunch is on, the app is allowed, and it isn't Hunch itself.
2. **Field checks, on the field's description only (role, title, placeholder):**
   - Not a secure text field, and not marked as protected content.
   - No sensitive words in its name or placeholder (password, passcode, PIN, one-time code,
     verification code, CVV, card number, social security number…).
   - Editable. Optionally, not a search field.
3. **Only then** is the field's text read, through a single code path that requires a pass from the
   checks above. The pass is valid for one field and a short time. Nothing else in the code can read
   field text.
4. Before showing or inserting anything, the system checks run again. If Secure Input came on in the
   meantime, nothing is shown and Tab reaches the app.

Password managers are treated as sensitive and off by a built-in rule.

## What Hunch reads, and for how long

| Source | When | Kept |
|---|---|---|
| The focused field's text near the cursor | While you type in an allowed field | In memory, for the current request |
| Screen text near the field | With Screen Awareness on | The image is discarded at once. A cleaned excerpt stays in memory for the current field |
| A thin strip of your typed text | With Screen Recording granted | Only a few numbers (baseline, x-height) |
| Clipboard text from the last 5 minutes | With Recent clipboard on | In memory only. Concealed/transient items, passwords and secrets are skipped |
| Key presses | Always, through Input Monitoring | Not recorded. Used to know that you're typing and to catch shortcuts |
| Microphone audio | While you dictate | Not kept after transcription |

### Secret redaction

Before any surrounding text reaches the model, your saved history, or an online model, Hunch redacts
secret-looking strings: API keys of common services, JWTs, PEM private keys, credentials in URLs,
`password=` or `token:` pairs, long environment assignments, IBAN-like numbers and signed-URL
signatures. The few words right at your cursor are kept as typed, so the suggestion can continue
them. Screen text also loses one-time codes, card numbers and long random tokens.

## What Hunch saves

All in `~/Library/Application Support/Hunch` unless noted:

| File | What's in it |
|---|---|
| `settings.json` | Your settings, including About me, Writing habits, snippets and model commands |
| `app-policies.json` | Per-app, per-site and per-category settings, including tones and notes |
| `places.json` | The apps and sites you typed in (names and addresses only), for the Apps & Sites list |
| `history.bin` | Learned words, phrases, saved sentences, learned replies, often-mistyped words. **AES-GCM encrypted** |
| `history.key` | The key for `history.bin`. Private to your account and excluded from backups |
| `dictation-fixes.json` | Dictation fixes: the word heard and the word you wrote |
| `my-avatars.json` | Discord only: tiny color fingerprints of your own avatar and the name beside it, never the picture or messages |
| `calibrations.json`, `typed-anchors.json` | How text is drawn in each app (sizes and positions), to line up the ghost. Numbers only |
| `folder.json` | Your models folder's bookmark |
| your models folder | The model files |

Nothing in that list stores what you typed, except the learned data (encrypted, and only with learning
on), the dictation fixes, and the text you wrote yourself (About me, Writing habits, tones, notes,
snippets). API keys for online providers are in your Keychain, not in these files.

### Why the key isn't in the Keychain

Hunch isn't signed with an Apple Developer ID. For apps signed that way, the login keychain ties
"Always Allow" to each build, which meant a password prompt after every update. The key therefore
lives in a file next to the history, readable only by your account. A process running as you could
read it, but such a process could already read the history file and watch your typing, so little
protection is lost. Excluding the key from backups means a backup of the history alone can't be
decrypted.

## Deleting your data

- **Settings → Personalization → Learned data:** delete single words, replies, fixes, avatars or
  sentences, or **Delete Everything Learned…** (removes the history file, its key and the saved
  avatars).
- **Settings → Privacy & Data → Diagnostics → Saved logs:** review and delete diagnostic logs.
- Turn off learning, screen context or personal info for any app, site or category in **Apps &
  Sites** (the built-in Private category turns them all off).
- To remove everything, see [Getting Started → Uninstalling](Getting-Started#uninstalling).

## Diagnostics

Everything here is **off by default** and only for tracking down problems.

- **Debug logging** turns on every diagnostic log at once, saved **in plain text** on your Mac in
  `~/Library/Logs/Hunch` and `~/Library/Application Support/Hunch`. They include what you typed in AI
  chats and emails with the screen text near it, messages where you made a slip, what became of each
  suggestion and automatic fix (kept 90 days), and what you dictated. Also timings, sizes and details
  about the fields you type in. Turning it off stops logging. Saved logs stay until you delete them.
- **Saved logs** lists those files, with Show in Finder and Delete.
- **Diagnostic console** shows what went into each model request and what came out, live, while its
  window is open. It's kept in memory only and thrown away when you close it.
- **Apps that intercept keys** lists running apps with keyboard event taps.

Without Debug logging, Hunch's logs hold lengths, hashes, timings and reasons (why a suggestion was
blocked or suppressed), never field text, prompts or suggestions.

## Screen sharing

The ghost window is captured like the app's own text, so it shows up in screenshots and screen
sharing, as typed text would.
