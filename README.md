# pdftompv

Convert PDF documents into MP3 audiobooks using `pdftotext`, `edge-tts` (Microsoft Edge neural text-to-speech), and `mpv`, with optional `evince` PDF viewing, URL/clipboard downloads, and persistent chunk caching.

---

## Features

* **Parallel audiobook rendering:** Extracts text with `pdftotext -raw`, splits into ~4,000-character segments, and renders chunks in parallel up to CPU core count.
* **Live per-chunk progress:** Prints each completed chunk with its file size, current count out of total, and elapsed time as jobs finish.
* **Persistent chunk caching:** Stores rendered chunk MP3s under `${XDG_CACHE_HOME:-$HOME/.cache}/pdftompv` keyed by voice, speech rate, and chunk content so interrupted runs or repeated builds reuse completed segments.
* **Voice preview and gallery:** Preview a neural voice at your chosen speech rate or open the voice gallery.
* **URL and clipboard support:** Download a PDF from a URL or directly from the clipboard.
* **Integrated playback and viewing:** Open `.pdf` files in `evince`, `.mp3` files in `mpv` with interactive terminal controls, or both together.

---

## Dependencies

* **Required for PDF extraction:** `pdftotext` (`poppler-utils`)
* **Required for TTS synthesis:** `edge-tts` (installed automatically via `pipx` when needed) and `pipx`
* **Required for audio playback:** `mpv`
* **Required for PDF viewing (`--open`):** `evince`
* **Optional tools:** `wget` (for `--url`), `xclip` / `xsel` / `wl-paste` / `pbpaste` (for clipboard URLs), and `sha256sum` / `shasum` / `python3` (for cache keys)

If a system package is missing, `pdftompv` prompts to install it via `apt`.

---

## Usage

```text
Usage: pdftompv [OPTIONS] [URL | TARGET]
```

### Actions

| Flag | Description |
| :--- | :--- |
| `--pdf` | Convert target PDF to an MP3 audiobook |
| `--open` | Open target file (`.pdf` in `evince`, `.mp3` in `mpv`, or both) |
| `--url [LINK]` | Download PDF from `LINK` (or read URL from clipboard if omitted) |

### Voice & Cache

| Flag | Description |
| :--- | :--- |
| `--voice [NAME]` | Set neural voice and play a short preview (or open voice gallery if omitted) |
| `--rate RATE` | Set speech rate (default: `+25%`) |
| `--no-cache` | Bypass chunk cache reads and writes for this run |
| `--clear-cache` | Delete cached chunk audio files |

### General

| Flag | Description |
| :--- | :--- |
| `--version` | Print version information and exit |
| `--help` | Show usage help and exit |

---

## Examples

Convert a PDF to an MP3 audiobook:

```bash
pdftompv --pdf "Introduction to Linux.pdf"
```

Convert a PDF and open both the PDF viewer (`evince`) and audio player (`mpv`):

```bash
pdftompv --pdf --open "Introduction to Linux.pdf"
```

Download a PDF from a URL, convert it, and open it:

```bash
pdftompv --url "[https://example.com/guide.pdf](https://example.com/guide.pdf)" --pdf --open
```

Preview a voice and speech rate before rendering:

```bash
pdftompv --voice en-US-GuyNeural --rate +15%
```

Bypass or clear the chunk cache:

```bash
pdftompv --no-cache --pdf book.pdf
pdftompv --clear-cache
```

---

## How Caching & Recovery Work

* **Cache location:** `${XDG_CACHE_HOME:-$HOME/.cache}/pdftompv`
* **Cache key:** Derived from `SELECTED_VOICE`, `SPEECH_RATE`, and the text of each chunk. Changing voices or rates creates distinct keys without overwriting existing cached audio.
* **Early failure abort:** If a chunk fails after 3 retries, `pdftompv` stops scheduling new chunks, terminates active worker processes on cleanup, and prints `edge-tts` diagnostic output from the working directory before exiting.

---

## Project & Bug Reports

* Repository & issues: <https://github.com/galaxy-cli/pdftompv/issues>