# Appearance

**Settings → Appearance** sets how suggestions look when they arrive, and Hunch's icons. A live
**Preview** at the top replays your choice.

## Effects

An effect plays once when a new suggestion appears. Typing through a suggestion never replays it.
The effects are shown as a grid of tiles; each tile's name plays its effect, so you can compare them
before picking one.

| Effect | What it does |
|---|---|
| None | Appears at once. |
| Fade in | A quick, soft fade. |
| Fade + slide | Fades in while gliding out of the cursor. |
| Typewriter | Types itself out, letter by letter. |
| Float up | Rises from below the line, bobs once and settles. |
| Wiggle | Fades in with a few wobbles that die down. |
| Materialize | Sharpens out of a blur. |
| Matrix | Scrambled code that decodes into the words. |
| Wisteria, Autumn, Winter | Letters hang down and settle, shedding petals, leaves or snowflakes. |
| Neon | Letters flicker on like a neon sign, throwing a few sparks. |
| Ocean | A ripple runs through the letters while bubbles float up. |
| Stardust | Letters fly in from scattered spots and lock into place among sparkles. |
| Ember | Each letter flares with a warm glow that cools, while embers drift up. |
| Spooky | Each letter ripples into place while little wisps drift up. |
| **Paws** (default on new installs) | Calico paws walk along the line, stamping the words onto the page. |
| Custom | Mix your own from the parts of the others. |

Most effects have sliders of their own (speed, particle count, colors). With **Reduce Motion** on in
macOS's Accessibility settings, every effect plays as a plain fade.

## Color and strength

| Color | Meaning |
|---|---|
| **Follow effect** | Settles in the effect's final color. |
| **Match text** | A tint of the app's own text color. |
| **Grey** | The classic grey. |
| **Accent** | Your macOS accent color. |
| **Custom** | Any color you pick. |

**Strength** sets the opacity of the suggestion text.

## Also use the effect

- **In dictation:** dictated text plays the effect at the cursor, then is pasted once it settles.
  Pressing a key or clicking pastes at once.
- **In Write for me:** the draft plays the effect as it streams into the panel.
- **In quick replies:** the replies pop in with it.

## Per app

Any app, site or category can have an **Own look** (effect, color and strength) under **Apps &
Sites → Appearance → Look**, for example a calm fade at work and Paws in chats.

## Icons

- **App icon:** a choice of cat icons, shown in Hunch's windows and set on the app in Finder. It's
  applied again at each launch, since an update replaces the app bundle.
- **Menu bar icon:** the arched cat (default), a slimmer cat, a lowercase *h* with ears, the
  dictation pill's cat face, or a paw print.

## How the ghost is drawn

The suggestion is drawn in a borderless, click-through window that floats over the app, right after
the cursor, in the app's own font and size where Hunch can find them. Matching an app's text exactly is
harder than it sounds: some apps report the wrong font size, web apps use fonts Hunch can't load, and
some report no caret position at all. [Architecture → Drawing the ghost](Architecture#drawing-the-ghost)
explains how Hunch measures the real text to line up with it. When nothing lines up, use the per-app
**Suggestion display**, **Text size** and **Vertical offset** settings
([Apps, Sites and Categories](Apps-Sites-and-Categories#appearance)).
