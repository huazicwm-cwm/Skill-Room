# ffmpeg-skill — use cases, demos, ecosystem, transcription detail

Relative links resolve from this directory into `kajisho5__ffmpeg-skill/`. The main README covers what the skill is, quick start, the review page and why; this file holds the routing and provenance detail behind it.

## Use cases, end to end

- [A vertical short with captions](kajisho5__ffmpeg-skill/docs/use-cases/vertical-short.md)
- [A podcast as an audiogram](kajisho5__ffmpeg-skill/docs/use-cases/audiogram.md)
- [Cleaning a phone clip](kajisho5__ffmpeg-skill/docs/use-cases/phone-clip.md)
- [A cut-down of a long recording](kajisho5__ffmpeg-skill/docs/use-cases/cut-down.md)
- [One master, several platforms](kajisho5__ffmpeg-skill/docs/use-cases/platforms.md)
- [A talk from two cameras](kajisho5__ffmpeg-skill/docs/use-cases/two-cameras.md)

Japanese README: [README.ja.md](kajisho5__ffmpeg-skill/README.ja.md). What the skill reads, writes and opens: [SECURITY.md](kajisho5__ffmpeg-skill/SECURITY.md#what-you-install-and-what-it-touches).

## Demos and showcase

Example commands behind the demo GIFs: `caption.py --animate pop --karaoke`, `fit.py --aspect 9:16 --fit crop`, `silence.py --threshold -35`, `loudness.py -I -14 --tp -1`. Every before/after demo with its exact command is in [docs/demos.md](kajisho5__ffmpeg-skill/docs/demos.md), all built by `python3 demos/build.py`. Demo pictures come from [demos/footage/](kajisho5__ffmpeg-skill/demos/footage/README.md): clips AI-generated with Google Veo (the people and places do not exist) and a few shot on a phone; the sound is synthetic, and a few demos (HDR10, a panorama) use a synthetic picture. Left half is the input, right half is what the command produced.

The showcase is twelve clips edited by asking — colour, slow motion and reframing, a talk laid out with its slides and cut into a captioned short, a pause removed, a green-screen composite, a levelled horizon, and three phone clips (stabilised, a night shot lifted and denoised, 60 fps slowed down) — at https://kajisho5.github.io/ffmpeg-skill/#showcase (English and Japanese), with requests and exact commands in [docs/showcase.md](kajisho5__ffmpeg-skill/docs/showcase.md). Nine clips are Veo-generated; three are shot on a phone.

## Ecosystem routing

Standalone, ffmpeg-skill needs no other repo. In kajisho5's ecosystem it is the *hands* (cut, measure, export, structured JSON); deciding cuts, approval, highlights or caption wording is a *brain*'s job in front of it, and cue text is burned as written, never rewritten to fit.

| You want to... | Use |
|---|---|
| Cut / join / measure / export a file right now | **ffmpeg-skill**, standalone |
| Decide cut points, approve a deliverable, plan a whole edit | [`video-production-agent`](https://github.com/kajisho5/video-production-agent) / [`AI-video-production-OS`](https://github.com/kajisho5/AI-video-production-OS) |
| Build a typed editing graph across a workspace, without writing raw `ffmpeg` | [`video-editing-skill`](https://github.com/kajisho5/video-editing-skill) / [`audio-production-skill`](https://github.com/kajisho5/audio-production-skill) |
| Put Remotion motion graphics (animated captions, silence jump cuts, audio-peak motion) on a real recording | [`remotion-ffmpeg-skill`](https://github.com/kajisho5/remotion-ffmpeg-skill): its compositions take length, fps, frame, silences, scene cuts, audio peaks and beats from this repo's `probe.py`, `silence.py` and `scenes.py`; it verifies with `check.py`/`look.py`, composites with `overlay.py` (`--place` for `--sparse`), and delivers through `render.py --template` |

Other ecosystem repos — [`media-analysis-skill`](https://github.com/kajisho5/media-analysis-skill), [`transcription-skill`](https://github.com/kajisho5/transcription-skill), [`subtitle-skill`](https://github.com/kajisho5/subtitle-skill), [`thumbnail-skill`](https://github.com/kajisho5/thumbnail-skill), [`color-grading-skill`](https://github.com/kajisho5/color-grading-skill), [`motion-graphics-skill`](https://github.com/kajisho5/motion-graphics-skill), [`qc-skill`](https://github.com/kajisho5/qc-skill) — read this repo's `contract --json`, tool `--json` output and `doctor`; this repo calls none of them. The dependency runs one way.

## Transcription detail

`silence.py --transcribe` applies with `--filler`, or with `--sentence-min-silence` / `--sentence-margin-tail`. `FFMPEG_SKILL_ASR_MODEL` can pin a model such as `large-v3-turbo` where that whisper.cpp model is installed; without the env vars the defaults are auto engine and `base` model. parakeet-mlx, faster-whisper and openai-whisper download model weights on first run (parakeet-mlx's default from Hugging Face); the audio itself is never uploaded.
