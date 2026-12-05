# Building and Evaluating

## Building from source

### Requirements

- An Apple Silicon Mac on macOS 26 or later.
- The Xcode version that ships the Swift 6.2 toolchain. `scripts/build-app.sh` points at it; set
  `DEVELOPER_DIR` to use another Xcode.

### Signing

macOS ties Accessibility and Input Monitoring grants to an app's signature. An unsigned or ad-hoc
signed app counts as a new app after every build, and you'd grant the permissions again each time. To
avoid that, create one self-signed certificate:

1. Open **Keychain Access → Certificate Assistant → Create a Certificate…**
2. Name it `Hunch Local Signing`, identity type *Self Signed Root*, certificate type *Code Signing*.

`build-app.sh` signs with it. If you later make a new certificate, grant the permissions once more.

### Build, install, run

```bash
scripts/build-app.sh
```

```bash
scripts/install-app.sh --open
```

- `build-app.sh` fetches the pinned llama.cpp and whisper.cpp XCFrameworks into `Vendor/` the first
  time (`scripts/fetch-llama.sh`, `scripts/fetch-whisper.sh`; both check a SHA-256), runs `swift build`,
  assembles `Hunch.app` with both frameworks embedded, and signs it.
- `install-app.sh` replaces the installed copy **in place**, at a fixed path, so the permission grants
  carry over. `--open` launches it.
- `scripts/make-dmg.sh` packages the built app as `build/Hunch-<version>-<date>.dmg`. `--no-build`
  packages the app already built.

The llama.cpp and whisper.cpp versions are pinned on purpose. To upgrade one, change its tag and
SHA-256 together in the fetch script, then re-run the evals below.

### Tests

```bash
swift test
```

Most logic lives in pure modules (`HunchPolicy`, `HunchPrompt`, `HunchDecode`, `HunchText`,
`HunchSession`, `HunchEmoji`, `HunchMacros` and the `Pure` folders of the others). Their tests need no model,
window or permission. A few engine tests load a real model and are skipped when it isn't on disk.

### Repository layout

| Path | What |
|---|---|
| `Sources/` | One folder per module (see [Architecture](Architecture#modules)) |
| `Tests/` | One test target per module |
| `Resources/` | `Info.plist`, icons, word lists |
| `scripts/` | Build, install, packaging, framework fetching |
| `eval/` | The eval harness's cases, configs and judging prompts |
| `Vendor/` | The fetched frameworks (not checked in) |

### Developer switches

Environment variables for debugging, read at launch. None changes behavior for normal users.

| Variable | Effect |
|---|---|
| `HUNCH_DEBUG_TERMINAL_DUMP=<path>` | Appends every changed terminal screen Hunch reads to that file, for writing parser fixtures. Contains whatever the terminal shows; the file is created owner-readable only |
| `HUNCH_DRAFT_LOG` | Logs draft-and-verify and checkpoint statistics |
| `HUNCH_DRAFT_TOKENS` | Draft length (0 turns draft-and-verify off) |
| `HUNCH_CHECKPOINT_MB` | Memory budget for hybrid-model checkpoints |
| `HUNCH_LLAMA_LOG` | Passes llama.cpp's own log through |

Creating `~/Library/Application Support/Hunch/debug-geometry` turns on a caret-geometry trace in
`~/Library/Logs/Hunch/geometry.log` (bundle IDs, offsets, rectangles and fonts, never text).

## The eval harness

`hunch-eval` is a command-line tool that drives the same engine, framers and post-processor as the app,
without the UI. It's how prompt wording, decoding thresholds and model choices are decided: by
measurement, not by feel.

```bash
swift build -c release --product hunch-eval
```

```bash
.build/release/hunch-eval --help
```

Reports go to `eval/reports/<timestamp>/`. Exit codes: 0 ok, 1 failure, 2 usage.

### Main commands

| Command | What it measures |
|---|---|
| `inspect <folder>` | Lists GGUF files: validity, architecture, base or instruct, the framer Hunch would pick |
| `kvcheck <model.gguf>` | Cache reuse (append, trim, shift, checkpoints) against a cold read of the same tokens. The log-probs must match |
| `run --models … --configs …` | Phrases × models × configs: suggestions, suppression reasons, chatbot-voice rate on trap phrases, first-word match, latency (cold and per keystroke) |
| `typing --model …` | Keystroke-by-keystroke replay: latency, wasted GPU work, GPU busy %, memory |
| `autocorrect …` | Fast typing with slips (real and synthetic) through autocorrect: slips fixed vs clean words broken |
| `rewrite --model …` | Strong's reread at each sentence end: slips fixed, words broken, extra words |
| `write --model …` | Write for me drafts and polishes: time, facts kept, unwanted text |
| `copy --model …` | How much screen text or saved sentences suggestions copy |
| `bias --model …` | The learned-word bias: fit, intrusion, effect on the first word, latency |
| `rate`, `judge-export`, `judge-report` | Judged acceptance (below) |
| `live --in live-outcomes.jsonl` | Real-use numbers from the app's own outcome log (only with Debug logging on): acceptance, characters accepted per 100 typed, fixes kept or undone |
| `selftest` | The harness's own helpers |

### Configs and phrases

A config (`eval/configs/*.json`) names a framer, a length, decode overrides (`firstTokenFanout`,
`scoring`, the confidence floors…) and a prompt budget. Phrases (`eval/phrases.jsonl`) are JSON lines
with the text before and after the cursor, a surface, acceptable first words, and tags. Tags mark
special sets: AI-voice traps, code, Traditional and Simplified Chinese, typos that should be
suppressed, rare words that must not be.

### Judged acceptance

Exact-match scoring undercounts: a real sentence can go several good ways. Model and version
comparisons therefore use **judged acceptance**. For a fixed set of moments (written text and noisy
chats with cluttered screens), each model's suggestion is scored by blind LLM judges playing the
writer. Each judge first writes its own likely continuations without seeing any suggestion, then
says how many words of each suggestion it would take with Tab, now and after typing one or two more
letters (which shows how well the model can be steered). A few planted generic suggestions check that
the judges don't wave filler through. Keystrokes saved is kept as a secondary number.

The judges only flag suggestions that clearly don't fit. They're never tuned to one person's taste.

## Contributing

Issues and pull requests are welcome. A few conventions:

- Keep pure logic in the pure modules, with tests; side effects at the edges.
- Field text, prompts and suggestions are never logged outside the opt-in Debug logging.
- Anything that changes suggestion quality should come with an eval run showing it helps.
