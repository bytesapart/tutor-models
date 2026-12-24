# tutor-models

Copies of openly licensed models, for apps that run them on the phone. The files are under [Releases](../../releases). They are data; there is no program here.

| File | Model | Made by | Converted by | Licence |
|---|---|---|---|---|
| `gemma-4-E2B-it.litertlm` (two parts) | [Gemma 4 E2B](https://huggingface.co/google/gemma-4-E2B-it) | Google | [litert-community](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm) | Apache 2.0 |
| `zonos3-mini-*.gguf` | [ZONOS3-Mini](https://huggingface.co/Zyphra/ZONOS3-Mini) | Zyphra | Zyphra | Apache 2.0 |
| `cohere-transcribe-2.0-nano-Q8_0.gguf` | [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | Cohere Labs | [handy-computer](https://huggingface.co/handy-computer/cohere-transcribe-2.0-nano-gguf) | Apache 2.0 |
| `whisper-small-Q8_0.gguf` | [Whisper small](https://huggingface.co/openai/whisper-small) | OpenAI | [handy-computer](https://huggingface.co/handy-computer/whisper-small-gguf) | Apache 2.0 |

**Changes made here:** the ZONOS3-Mini files have a longer name, and the Gemma file is cut into two parts because GitHub takes files up to 2 GiB. The contents are the same, byte for byte. To join the parts: `cat gemma-4-E2B-it.litertlm.part1 gemma-4-E2B-it.litertlm.part2 > gemma-4-E2B-it.litertlm`.

`files.json` in each release lists every file with its size and SHA-256. The exact sources are in [sources.tsv](sources.tsv); the [workflow](.github/workflows/release.yml) fetches them, checks them and makes the release.

The licence text is in [LICENSE](LICENSE), a notice that came with one of the models in [NOTICE-whisper-small.txt](NOTICE-whisper-small.txt). This repository is not connected with or endorsed by the makers of the models.
