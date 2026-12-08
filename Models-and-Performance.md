# Models and Performance

Hunch runs open models on your Mac. Text models run through [llama.cpp](https://github.com/ggml-org/llama.cpp)
and speech models through [whisper.cpp](https://github.com/ggml-org/whisper.cpp), both on the GPU with
Metal. Everything is in **Settings → Performance & Models**.

## The three model slots

| Slot | Used for | Notes |
|---|---|---|
| **Language Model** | Suggestions, autocorrect's model checks, and by default Write for me, quick replies and the dictation cleanup | The one model that stays loaded |
| **Writing Model** | Write for me and the dictation cleanup, only with **Separate writing model** on | Off by default: the Language Model already does it, so nothing extra is loaded |
| **Speech to Text** | Dictation | A whisper model. Loaded when you dictate and freed after a few idle minutes |

One loaded model serves typing, writing and dictation cleanup. That's deliberate: a second resident
language model would double the memory for little gain.

## Which model to pick

The catalog is small and every file is pinned by size and SHA-256, so a download is checked against
the exact file that was tested. The recommendation follows your Mac's memory:

| Your Mac | Recommended Language Model | Size on disk |
|---|---|---|
| 8 GB or less | Qwen3 1.7B Instruct (Q4_K_M) | 1.3 GB |
| 16–24 GB | Gemma 4 E4B Instruct (Q5_K_M) | 5.8 GB |
| 32 GB or more | Qwen3 8B Instruct (Q4_K_M) | 5.0 GB |

Gemma 4 E2B Instruct (3.4 GB) is also in the catalog as an in-between option. Settings warns, without
blocking, when a model wants more memory than the Mac has, when the models disk lacks room for the
file plus 10%, or when the Mac isn't Apple Silicon.

Downloads go only to `huggingface.co`, only when you press **Download**. An interrupted download
resumes where it stopped. A file that doesn't match its pinned hash is deleted.

### Instruct vs base models

Hunch reads each GGUF file's metadata to tell **instruct** (chat-tuned) models from **base** models,
and frames the prompt to match (see [The Language Model Engine](The-Language-Model-Engine#prompt-framing)):

- **Instruct models** are the default and can do everything: suggestions, Write for me, quick
  replies, dictation cleanup, and learned-word notes in the prompt.
- **Base models** continue documents and make good plain autocomplete, but can't follow instructions.
  With a base Language Model, quick replies are off and Write for me asks you to set up a writing
  model (or to try the base model anyway).

A file with a chat template but no instruct tag counts as base: many base GGUFs ship a template too.

### Adding your own models

- **Delete a model** to the Trash with a swipe, a right-click or the Delete key.
- **Add a model file…** picks any `.gguf` on disk. It can stay where it is, outside the models folder.
- **Hugging Face search** lists GGUF repos and their files, with their quantization, and downloads
  the one you pick (the file's hash comes from the repo's LFS record).
- Any model llama.cpp supports should work. Hybrid models (Qwen3.5, LFM and other recurrent or Mamba
  style models) work at full speed too; see
  [the engine page](The-Language-Model-Engine#kv-cache-reuse).

## The models folder

All downloads go into one **models folder** that you choose. It can be on an external drive, which
keeps several GB of models off a small internal disk.

- Hunch remembers the folder with a bookmark, so it follows a folder you rename or move on the same
  drive.
- It watches the folder, so files you copy in show up by themselves. Files that aren't valid GGUF
  are listed greyed out with the reason (not a GGUF, truncated, unsupported version, a vision
  projector rather than a model). Split files (`-00001-of-0000N`) count as one model.
- **External drives:** if the drive is unplugged or ejected, a model loaded from it is freed first,
  so the eject succeeds and nothing crashes. Suggestions stop until the drive is back. The menu bar
  says which drive is missing.

## Memory and loading

- The model loads in the background when you first type in an allowed field. The first suggestion
  after a load waits for it.
- Weights are memory-mapped, so macOS can reclaim them under pressure. The KV cache is ordinary app
  memory.
- **Idle release:** after 10 minutes with no work, the model is freed. The next keystroke loads it
  again.
- **Memory-pressure warning:** the model is freed immediately.
- **Unload Model Now** in the menu frees it right away.

## Dynamic Power Mode

On for new installs. When it's on, Hunch switches to smaller **Efficiency** models (Language Model and
speech model) while the Mac is under strain, and back to your normal **Performance** picks once things
calm down. Each signal can be turned on or off:

| Signal | Efficiency when… | Default threshold |
|---|---|---|
| Battery | on battery, at or below the charge | 40% |
| Low Power Mode | macOS Low Power Mode is on | |
| Memory | memory pressure at or above the level | Critical |
| GPU | other apps keep the GPU at or above the load | 90% |
| Heat | the Mac's thermal state is at or above the level | Serious |

New installs start with only the memory and GPU signals ticked, since most people have one model at
first. Efficiency models default to the smallest you have downloaded; you can pick specific ones,
including ones you haven't downloaded yet (they download when you pick them).
Switching to Efficiency is immediate. Switching back waits until readings have stayed calm for a
while, so a model isn't reloaded on every fluctuation. The GPU signal leaves out Hunch's own work and
is only sampled while a model is loaded.

In Efficiency, autocorrect acts as **Light** (spell checker only, no model).

## Providers and online models

Everything runs on your Mac unless you add a provider. **Settings → Performance & Models →
Providers** holds the online services and model servers Hunch can use, each with its API key. Add one
there, then pick it and a model wherever a model is chosen: the **Language Model**, the **Writing
Model**, and [Macros](Macros) (Ask a model and model commands).

| Provider | Notes |
|---|---|
| **OpenAI**, **Anthropic**, **OpenRouter**, **Google Gemini**, **DeepSeek**, **xAI (Grok)**, **Mistral**, **Groq**, **Together AI**, **Fireworks AI**, **Perplexity**, **Cerebras**, **Cohere**, **Moonshot (Kimi)**, **Alibaba Qwen**, **Z.ai (GLM)**, **MiniMax**, **Hugging Face**, **NVIDIA NIM** | The address is filled in. Paste your API key; *Get a key* links to the provider's page |
| **Custom server** | Any OpenAI-compatible server: one on this Mac (`localhost`, `127.x`, `::1`), such as llama.cpp's `llama-server`, LM Studio or Ollama, or an `https` address |

- **Keys** are kept in your Mac's Keychain, one per provider, and sent only to that provider. If a
  custom server's address changes, its key is not sent to the new address until you paste it again.
- **Models**: adding a provider checks the connection and lists its models to pick from (refresh with
  the arrow). If it can't list them, type the model's name.
- **Removing a provider** deletes its key. Features and model commands using it go back to your Mac's
  model, and its Ask a model entries are removed.

### What an online model gets

Only what each feature needs, with secrets removed. **Settings → Privacy & Data → Privacy** lists, for
your current settings, every online model and what it is sent:

| Feature | Sent |
|---|---|
| **Suggestions** (online Language Model) | The text before your cursor and the box's label or placeholder, your instructions, About me and the conversation's tone (casual or formal, read on your Mac). Never the text after the cursor, screen text, clipboard, window title, app or site name, learned words or saved sentences |
| **Write for me and dictation cleanup** | Your instruction, the text it works on and the text before it in the box, your instructions and About me. For dictation, only what you said. Never screen text or the text after the cursor |
| **Ask a model** | Only the prompt you type after its name, when you press Tab |
| **Model commands** | The instruction and the text it reads, plus screen text if the command reads the screen, only when you press Tab on it |
| **Quick replies** | Never use an online model |

Apps, sites and categories set to **Local only** (Apps & Sites) never send text to an online model;
see [Apps, Sites and Categories](Apps-Sites-and-Categories#context-and-privacy). A server on your own
Mac counts as local for macros, but not for Local only's other features, which then use only Hunch's
own model.

Hunch frames the prompt itself, sends it, and reads the streamed answer. Redirects are refused, so
text and keys never follow a redirect. The token count is estimated, since the server's tokenizer is
unknown. A server on your Mac makes sense for running a model too large for Hunch's own process, or to
share one model with other tools.
