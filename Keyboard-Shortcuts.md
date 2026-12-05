# Keyboard Shortcuts

Change any of these in **Settings → Shortcuts**: click a field and press the keys. Delete clears it, Esc
cancels the recording. The defaults below are what a new install starts with.

Most keys are only taken while they have something to do (a suggestion on screen, a fix waiting).
The rest of the time they reach the app as usual.

## Suggestions

| Action | Default | Taken when |
|---|---|---|
| Accept next word | **Tab** | A suggestion is showing |
| Accept whole suggestion | none | A suggestion is showing |
| Next / previous alternative | **⌥↓** / **⌥↑** | A suggestion with alternatives is showing |
| Next / previous suggestion style | **⌃⌥⇧→** / **⌃⌥⇧←** | A suggestion is showing and a style is enabled |
| Suggest now | none | Always (asks for a suggestion when typing wasn't detected) |
| Dismiss | **Esc** | A suggestion is showing. What it does is set in General → Esc key |

Per app or site, **Apps & Sites** can set its own accept keys, or none. Built-in exceptions:

| Where | Accept next word | Accept all |
|---|---|---|
| Code editors | **→** | as set |
| Terminal shell prompt | **→** | **⌥→** (or ⌥Tab) |
| Mail header rows | Tab goes to Mail | |

## Autocorrect

| Action | Default | Taken when |
|---|---|---|
| Apply a shown fix | **Tab** | A struck-through fix is showing |
| Undo a fix | **⌃⇧Z** | A fix is still in the field. Press again for older fixes |
| Fix a missed word | **⌥Tab** | A fix was shown and you typed past it |
| Undo an automatic fix | **Backspace** twice, quickly (once if set to Single) | Right after the fix. With Strong, three times undoes the whole reread |

## Macros and pick lists

| Action | Key | Taken when |
|---|---|---|
| Put in a macro's result | **Tab** | A [macro](Macros) result is showing |
| Hide a macro's result | **Esc** | A macro result is showing |
| Move through a pick list | **↑ / ↓** | The emoji (`:`) or macro (`/`) list is open |
| Put in the highlighted entry | **Tab** | A pick list is open |
| Close the pick list | **Esc** | A pick list is open |

## Writing and dictation

| Action | Default |
|---|---|
| Write for me | **⇧Tab** |
| Dictation | **⌘⇧'**: tap to start and stop, or hold to talk |
| Voice instruction (experimental) | **⌥⇧A**, only while voice instructions are on |

### In the Write for me panel

| Key | Action |
|---|---|
| ⌘Return | Insert |
| Return | Insert, or refine when the refine box has text |
| Tab | Insert (unless editing the draft) |
| Esc | Cancel |
| ⌘1 / ⌘2 | Write / Polish |

### In the quick replies bubble

| Key | Action |
|---|---|
| Tab | Highlight the next reply |
| Return or click | Insert it (nothing is sent) |
| Esc | Close |

## Turning Hunch off

| Action | Default |
|---|---|
| Pause in this app (a few minutes) | none |
| Turn Hunch on/off | none |

## Apps that intercept keys

Some utilities (window managers, launchers, keyboard remappers) catch keys before Hunch sees them.
If Tab or a shortcut seems dead, **Settings → Privacy & Data → Diagnostics → Apps that intercept
keys** lists the running apps that install keyboard event taps.
