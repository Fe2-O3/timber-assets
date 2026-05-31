# timber-assets

Public download assets for [Timber](https://github.com/Fe2-O3/timber) — a local-first
iOS text-to-speech reader. The app source repo is private; this repo exists only to
host large model/voice files that the app downloads at runtime.

## Releases

- **kokoro-v1.0** — Kokoro-82M assets for on-device TTS (KokoroSwift / MLX):
  - `kokoro-v1_0.safetensors` — float model weights (~327 MB)
  - `voices.npz` — 28 voice style embeddings (~14.6 MB)

Kokoro-82M is Apache-2.0. These files are redistributed unmodified for Timber's
download flow.
