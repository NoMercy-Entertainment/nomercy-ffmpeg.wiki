# whisper language detection

The `whisper` filter transcribes speech with whisper.cpp. The filter itself is upstream FFmpeg. The upstream filter documentation is at [ffmpeg.org/ffmpeg-filters.html#whisper](https://ffmpeg.org/ffmpeg-filters.html#whisper).

This page covers one NoMercy patch: the filter reports **which language it detected**, and how sure it is. Upstream FFmpeg does not expose that.

The word-level timestamps, the prompt and beam search are a second patch. They have their own page: [Whisper-Word-Timestamps](Whisper-Word-Timestamps).

**Since:** v1.0.39.

## Quick example

```bash
# Print the detected language as frame metadata
ffmpeg -i speech.wav -af "whisper=model=ggml-base.bin:use_gpu=0,ametadata=mode=print:file=-" -f null -

# Write it into the JSON output instead
ffmpeg -i speech.wav -af "whisper=model=ggml-base.bin:format=json:destination=-" -f null -
```

## Where the result appears

| Where | What you get |
|---|---|
| Frame metadata `lavfi.whisper.language` | The language code, for example `en`. |
| Frame metadata `lavfi.whisper.language_confidence` | A number from 0 to 1. |
| `format=json` output | The first line is `{"detected_language":"en","language_confidence":1.000000}`. |
| The log (info level) | `detected language: en (confidence: 1.000000)`. |

The metadata keys are set on every frame that carries a transcript. The JSON line is written once, before the first segment.

Both outputs were checked on v1.0.47 with `ggml-base.en.bin`:

```
{"detected_language":"en","language_confidence":1.000000}
{"start":0,"end":2944,"text":"And so, my fellow Americans!"}
```

## How the language is decided

| Situation | Result | Confidence |
|---|---|---|
| You set `language=<code>` | That code. Nothing is detected. | `1.0` |
| An English-only model (`*.en`) with `language=auto` | `en`. These models cannot detect a language. | `1.0` |
| A multilingual model with `language=auto` (the default) | The language whisper.cpp picks. | The probability whisper.cpp gives that language. |

Detection runs once per filter instance. It costs one extra encoder pass.

The multilingual row follows the code in `scripts/includes/af_whisper.c`. It was not run in this documentation pass, because only an English model was at hand. The other rows were run.

## Options

The patch adds no options. It uses the existing `language` option.

| Option | Type | Default | What it does |
|---|---|---|---|
| `language` | string | `auto` | Language for transcription. `auto` detects it. |

The full list of filter options is in `ffmpeg -h filter=whisper`.

## Related metadata

The same patched filter sets two more keys. They tell you what the run really used.

| Key | Meaning |
|---|---|
| `lavfi.whisper.backend` | The backend that ran: `cpu`, or the GPU backend. It reports what ran, not what you asked for. |
| `lavfi.whisper.cpu_variant` | The CPU instruction-set variant ggml chose. See [CPU-Instruction-Sets](CPU-Instruction-Sets). |

For GPU use, see [GPU-Acceleration](GPU-Acceleration).

## Platform notes

The `whisper` filter is in every platform archive. You need a ggml model file. The release archives do not contain one. Get whisper.cpp models from <https://huggingface.co/ggerganov/whisper.cpp>.
