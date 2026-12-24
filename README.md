# tutor-models

Data that a language app downloads: copies of openly licensed models that run on the phone, and recorded voices. The files are under [Releases](../../releases). There is no program here.

| Release | What it holds |
|---|---|
| `v1` | The models below |
| `voices-1` | Four recorded Spanish voices, see [Voices](#voices) |

A release is never changed. New files get a new release.

## Models

| File | Model | Made by | Converted by | Licence |
|---|---|---|---|---|
| `gemma-4-E2B-it.litertlm` (two parts) | [Gemma 4 E2B](https://huggingface.co/google/gemma-4-E2B-it) | Google | [litert-community](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm) | Apache 2.0 |
| `zonos3-mini-*.gguf` | [ZONOS3-Mini](https://huggingface.co/Zyphra/ZONOS3-Mini) | Zyphra | Zyphra | Apache 2.0 |
| `cohere-transcribe-2.0-nano-Q8_0.gguf` | [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | Cohere Labs | [handy-computer](https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf) | Apache 2.0 |
| `whisper-small-Q8_0.gguf` | [Whisper small](https://huggingface.co/openai/whisper-small) | OpenAI | [handy-computer](https://huggingface.co/handy-computer/whisper-small-gguf) | Apache 2.0 |

**Changes made here:** the ZONOS3-Mini files have a longer name, and the Gemma file is cut into two parts because GitHub takes files up to 2 GiB. The contents are the same, byte for byte. To join the parts: `cat gemma-4-E2B-it.litertlm.part1 gemma-4-E2B-it.litertlm.part2 > gemma-4-E2B-it.litertlm`.

`files.json` in each release lists every file with its size and SHA-256. The exact sources of the models are in [sources.tsv](sources.tsv); the [workflow](.github/workflows/release.yml) fetches them, checks them and makes the release.

The licence text of the models is in [LICENSE](LICENSE), a notice that came with one of the models in [NOTICE-whisper-small.txt](NOTICE-whisper-small.txt). This repository is not connected with or endorsed by the makers of the models.

## Voices

Carmen (Andalusia), Yoel (Havana), Itzel (Oaxaca) and Andrés (Bogotá) are computer voices, made with [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS). They are not recordings of real people.

- `voice-<name>.bin`: all recordings one after the other. MP3, mono, 24 kHz, 32 kbit/s.
- `voice-<name>.json`: where each recording is and when its words begin, `id: [offset, bytes, length, start of word 1, …]`. Times are in hundredths of a second; a negative number is a pause around that moment. The ids are made from the app's own list of lines.

The licence of the models does not cover the recordings. They are here for the app to download; no other use is licensed.
