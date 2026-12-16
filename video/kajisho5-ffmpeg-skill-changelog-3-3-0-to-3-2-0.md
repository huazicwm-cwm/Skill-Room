# ffmpeg-skill changelog archive — 3.3.0 to 3.2.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`. Newest first. Index: `kajisho5-ffmpeg-skill-changelog-3-7-to-3-0.md`.

## 3.3.0

_Automated release: version and notes generated from pull requests merged since 3.2.3._

### Added

- **`source_carry`: every result says what the output lost from its source.** A tool that writes a
  media file compares what its first input carried besides the picture and the sound (subtitle
  tracks, chapters, a cover picture, surround channels, `creation_time`, the audio language tag, the
  start timecode) with the written file and reports `source_carry: {kept, dropped}`. A lost subtitle
  track, chapter list, cover picture or surround layout is also a `source_items_dropped` warning,
  unless the tool already says it through `dropped_non_av_streams`. Until now such a run was
  `verified: true` with no note (#401). The key appears only when the source had one of the items,
  never changes `verified`, and no tool writes a different file.

- **`npx ffmpeg-skill mcp`** starts the stdio MCP server (`python3 mcp/server.py`), the command
  the MCP Registry manifest (`server.json`, kept on the package version by the release bump)
  publishes. An OpenSSF Scorecard workflow runs weekly and on pushes to `main` (#369).

- **`tests/sweep.py`** runs one input through the 25 single-input tools and prints what each said
  (`--baseline PLAIN` keeps only the rows that differ from a plain clip's). With the
  `sibling-sweep` skill, the AGENTS.md rule and the PR template's "Siblings" section, a reported
  defect is now checked across the tools before it is fixed. Its first run, on the class behind
  #437, found #438.

- **Codex and Gemini CLI plugin installs find the skill.** `codex plugin marketplace add
  kajisho5/ffmpeg-skill` already installed the plugin, but Codex listed no skill for it: Codex
  0.167 and Gemini CLI 0.68 discover a plugin's skill only at `skills/<name>/SKILL.md`. The
  repository now carries `skills/ffmpeg-skill/SKILL.md`, generated from the root `SKILL.md`, a
  `gemini-extension.json` and a `.cursor-plugin/plugin.json`; the release bump moves their
  versions. Claude Code still counts one skill (#406).

- **A `plugin` branch with only what a plugin install needs.** Each release commits the npm
  tarball's contents plus the plugin manifest and the `skills/` copy (2.6 MB, 88 files) to the
  `plugin` branch. Pointed at the repository root, a Claude Code or Codex plugin install copies all
  28 MB of it, tests and evals included. The marketplace entry moves to the branch once the first
  release has published it.

### Fixed

- **`caption.py --srt --position` put the text in the wrong place** for every value but the bottom
  row (#436): `top` landed mid-left, `center` top-left, `top-left` top-right. The SRT burn hands its
  style to libass's `force_style`, which reads `Alignment` in the legacy SSA numbering, and it was
  given the v4+ numpad value. It now gets the legacy one (`top` 6, `center` 10, `top-left` 5,
  `top-right` 7); `--text` and `--transcribe`, which burn a generated ASS file, were right already.
- **An odd-sized 4:2:0 JPEG (a phone screenshot) failed with "Invalid odd size"** in `insert.py`
  and in every tool that converts a BT.601 source to BT.709 (#437): the `colorspace` filter, first
  in the graph, refuses an odd width or height. The frame is now padded to even for the conversion and cropped
  back to its own size after it, so no pixel is lost or resampled; an even-sized source runs the
  command it ran before.
- **An odd-sized clip failed in `caption.py` and aborted `stabilize.py`** (#438, found by sweeping
  the class behind #437). The runner's even-size retry put its scale at the head of the `-vf`
  chain, where a later filter could make the frame odd again; it now goes at the end, where the
  encoder reads it. `stabilize.py` scales an odd frame to even before both vid.stab passes
  (vid.stab asserts on one) and records `odd_dimensions_scaled_even`.
- **Release versions: a squash commit whose subject does not end with "(#N)" is resolved to its PR
  by the merge commit's SHA** (a failed lookup stops the release job instead of guessing)**.** 3.2.3 shipped three features as a patch because the subject ended
  "(#433, carries #432 and #434)" and the `feature` label was never read.
- Say what the output lost from its source; fix --srt --position and odd-sized video; plugin branch (#435)

## 3.2.3

_Automated release: version and notes generated from pull requests merged since 3.2.2._

### Added

- **An alpha-preserving path for grading and compositing.** `color.py --correct/--lut --keep-alpha` grades an alpha clip and keeps its alpha (split off before the grade, merged back unchanged, compared with the source's frame by frame); `graphics.py --keep-alpha` and `overlay.py --keep-alpha` draw on the input's alpha and write the element with it; `background.py --transparent` writes a fully transparent canvas to draw one element on. The line is ProRes 4444 by default (`--alpha-codec qtrle|png|vp9`), `--alpha-mode straight|premultiplied` says how the colour is stored, and the source's colour tags are kept as `--codec prores` keeps them. Every such run reads the alpha back as an `alpha` verification step (`alpha_codec`, `alpha_mode` in the result). Without the new flags the tools write what they wrote before.
- **`check.py --levels bt709|ebu-r103`** measures the broadcast signal range: a `legal levels` row
  with the share of luma and of chroma samples outside the standard's legal range, counted exactly
  in every frame (lutyuv mask + signalstats), the worst frame and min/max Y/U/V; FAIL when one frame
  has more than `--levels-tolerance` (1 %) out. The JSON `levels` document repeats it per clip and per
  `--levels-window` seconds (10), with signalstats' BRNG beside it. Limits follow the bit depth
  (bt709: 16-235 / 16-240 at 8 bits; ebu-r103: luma -1 %..103 %, 14-241). Without the flag the rows
  and the document are unchanged.
- **`color.py --legalize bt709|ebu-r103`** (with `--to-sdr`, `--lut` or `--correct`; `--correct`
  alone clamps only) clamps luma and chroma into the same limits as the last filter, after the 8-bit
  4:2:0 conversion, and measures the written file (`legalize`, verification step `legal_levels`,
  `legalize_residual` warning when the encode left samples out of range). It writes the H.264 line, so
  `--keep-alpha` and a `--codec` other than h264 are refused with it; `--drop-alpha` combines.
- **`cut.py --smart`**: a keyframe-aware, frame-exact cut for H.264. Only the frames from each cut
  point to the next keyframe (and from the last keyframe to the end point) are re-encoded, with
  libx264 matched to the source's profile, level, pixel format, reorder depth, size, SAR and colour
  tags. The whole GOPs between are the source's packets, joined through MPEG-TS parts (in-band
  parameter sets) and kept on the source's time base.
  - The result is checked before it is moved into place: the frame count and frame grid, the copied
    packets against the source's, framemd5 of the re-encoded parts and of the first 300 frames
    of each copied part, and the stream parameters (`smart.checks`, `smart_*` steps, `mode: smart`).
  - A source it cannot match, or a failed check, falls back to the full re-encode. The result then
    says why (`smart.reason`, `reason_code`, `reencode_reason` `smart_fallback`).
  - Without `--smart`, every cut is unchanged.
- **`probe.py --keyframes-near T[,T...]`** (`--keyframe-window`, 5 s): the keyframes around each
  time, with the nearest before and after (`keyframes`).

### Changed

- **An output that loses a used alpha is no longer `verified`.** `color.py` (`--correct`, `--lut`, `--to-sdr`), `graphics.py` and `overlay.py` on a source whose alpha is used (ProRes 4444, QuickTime Animation, PNG, VP9 with alpha; a frame below opaque) wrote opaque H.264 and reported `verified: true`. The run still completes and writes the same file, but a failing `alpha` step (`reason: alpha_dropped`), `alpha_dropped: true` and an `alpha_dropped` warning now say the alpha was lost; `--drop-alpha` records that an opaque output is wanted. An opaque source runs and reports as before.
- **`doctor` reads `ffmpeg -decoders`.** The capability names gain `decoder:<name>`, and the alpha tools' optional capabilities (`decoder:libvpx-vp9`, `encoder:qtrle`, `encoder:png`, `encoder:libopus`, ...) are resolved like every other one: `available`, `missing_optional` or `unknown`, never affecting `ok`. `detection` gains a `decoders` entry.

### Fixed

- **`overlay.py --video` with a layer that has alpha covered the picture with an opaque rectangle.** A VP9 layer stored with alpha (`export.py --preset vp9-alpha`) lost it in FFmpeg's own VP9 decoder and is now decoded with libvpx-vp9; an RGB layer (QuickTime Animation, PNG in .mov) lost it in its conversion to BT.709 YUV, which now keeps the alpha plane. Their transparent parts show the picture under them.
- Alpha-preserving path, broadcast legal levels, smart cut (#433, carries #432 and #434)

## 3.2.2

_Automated release: version and notes generated from pull requests merged since 3.2.1._

### Fixed

- **`scenes.py --beats` on a music bed with no picture, and to the ms.** An audio-only input
  (WAV/FLAC/MP3 ...) was refused with "input has no video stream"; it is now measured as one
  scene (`audio_only: true`), and `--sheet` / `--shots`, which need a picture, refuse it. Wrapped
  in a video, a synthetic click track's grid was 40-90 ms off (sound-design-skill's 20 ms check of
  `generate-bgm --bpm` could not pass): the 10 ms envelope is 220 samples at 22050 Hz, 9.977 ms,
  and was timed as 10 ms (0.23 % stretch, 68 ms over 30 s), and the tempo was a whole number of
  envelope steps (90 BPM as 0.67 s, 3.3 ms a beat). `beat_grid.step_s` is now the real step, the
  tempo and phase are refitted to the onsets, and each onset is placed on the decoded samples
  (new `beat_grid.onset_refinement`). On 90/120 BPM click tracks every beat is within 1 ms
  (WAV/FLAC), 9 ms (MP3). `cut.py --snap beats` measures its own grid at the real step too.
  With `--beats` the decode is checked (a failed decode is an ffmpeg failure, not "no steady
  pulse"), and under `--dry-run` an input an earlier plan stage has not written is skipped
  (`measurement_input_pending`) instead of failing the plan in ffmpeg.
  Contract: `scenes` is `audio_only: true`, `video_required: false`; `audio_only`, `beats` and
  `beat_grid` are described in its output schema.
- fix(scenes): --beats on audio-only input, beat grid within 1 ms of a click track (#431)

## 3.2.1

_Automated release: version and notes generated from pull requests merged since 3.2.0._

### Fixed

- **`audio.py --denoise-strength` accepts 20..60, down from 10..60.** The value becomes afftdn's noise floor `nf=-N`, which ffmpeg accepts only in -80..-20, so 10..19.99 passed the check and then failed inside ffmpeg (exit 222). Those values are now refused as `kind: input` before ffmpeg runs; the help text says the value is a starting noise floor that `tn=1` tracks, not an amount removed. The default 25 and every value from 20 to 60 produce the same filter as before.
- Fix audio.py --denoise-strength range to match afftdn nf (20..60) (#379)

## 3.2.0

_Automated release: version and notes generated from pull requests merged since 3.1.8._

### Added

- **`look.py --guides title,action,4:3`** draws broadcast safe-area outlines (93 % action, 90 % title, and the 4:3 centre cut with its own) on the preview PNG, never into a video, alongside `--safe PLATFORM` (#423).
- **`export.py --preset key-fill`** writes a fill and a key (the alpha as a luma matte) from one alpha source in one run, ProRes 422 HQ with the source's start timecode; it checks both hold the same frames, size, rate and length, checks the key's level against the source's alpha, and reports both SHA-256 hashes; the source's subtitle/data streams are not written and are listed in `non_av_streams` (#418).
- **Alpha masters in `export.py`**: `--preset prores4444|prores4444xq|qtrle|vp9-alpha|hap-alpha` keep the source's alpha (a source without one is refused), take `--alpha-mode straight|premultiplied`, and read the alpha back over every written frame against the source's (`alpha` verification step); a VP9 source is decoded with libvpx-vp9, and `--hw` leaves them on the CPU (#417). Image sequences (PNG/EXR) are not included.
- **`loudness.py --versions streaming,ebu-r128,broadcast-jp`** (or `LUFS/TP` pairs) writes one normalised file per target from one master, each measured after; `verified` holds only when every version met its own target (#421).
- **`export.py --preset dnxhr-lb|dnxhr-sq|dnxhr-hq|dnxhr-hqx|dnxhr-444`**: DNxHR editing masters (.mov, PCM audio, source size and rate) beside `prores`. These presets and `prores` now read the written codec, profile and pixel format back as a `codec` verification step (#419). DNxHD at its fixed broadcast sizes and bitrates is not included.
- **`loop.py --crossfade S`** fades the clip's last S seconds into its first S, picture and sound, so every repeat meets the next without a jump; `--times 1` writes one seamless loop file (#422). Every loop now reports its first seam measured (`seam`: picture step against the typical frame-to-frame step, sound level step) and checks its length against the request (`expected_duration`) and its streams.
- Delivery features: alpha masters, key/fill, DNxHR, loudness versions, seamless loops, safe-area guides (#430)

