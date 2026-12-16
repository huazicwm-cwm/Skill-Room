# ffmpeg-skill scripts — silence and filler removal

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### silence.py — remove dead air / jump cuts
To match the pauses in a finished reference, run `silence.py REFERENCE --extract-profile -o editor.json`.
Preview with `silence.py INPUT --profile editor.json --dry-run`, then supply `-o master.mkv` to render
and verify. [Presets, protected ranges and saved plans](../docs/contract.md#pacing-profiles-and-the-independent-master-gate).
```
silence.py INPUT [--threshold -35] [--min-silence 0.6] [--margin 0.2] [--margin-lead S] [--margin-tail S] [--min-keep 0.2] [--list]
           [--sentence-min-silence S] [--sentence-margin-tail S]  (with --words FILE or --transcribe) [--edl keep.txt] [--timemap map.json|map.csv] [--audition DIR [--audition-seconds 2]] [--speech-aware] [-o OUT]
silence.py INPUT --filler --words transcript.json [--filler-lang auto|en|ja|ko|zh|es|de|fr|pt|it|nl|pl|ru|tr]
           [--filler-words FILE] [--filler-extra W,W] [--filler-keep W,W] [--filler-pad 0.02]
           [--transcribe] [--engine auto|parakeet-mlx|parakeet.cpp|whisper.cpp|faster-whisper|openai-whisper]
           [--model MODEL] [--filler-list] [--max-cuts 400]
```
Runs `silencedetect`, keeps `--margin` seconds of air around speech (none at the start or the
end of the sound, where there is no speech to keep it for), drops
gaps shorter than `--min-silence`, and re-encodes the kept ranges the way `cut.py --segments
--accurate` does: both streams cut on the same frame times, so the sound never drifts from the
picture at the cuts, and a sound that starts late keeps its offset. `--list` prints silences, kept ranges and seconds removed
without rendering; `--edl` saves the kept ranges in `cut.py --segments` format
so the user can edit the list by hand (written once the cut is, as `--timemap` is). `--max-cuts N`
(400) refuses to render more than N removal ranges; `--list` reports them whatever their number. Quiet rooms need `--threshold -40`
to `-45`; noisy ones `-30`. Always tell the user how many seconds were removed.

**Breaths and weak word endings.** `--margin` is the padding kept on each side of every cut
(default 0.2 s since 2.22, 0.15 s before; 0.3 s for a speaker who trails off). It is kept around
silences only: a filler word's cut is the word plus `--filler-pad` (since 3.1.6). `--margin-tail`
is what is kept after speech ends and `--margin-lead` what is kept before it starts again; each
defaults to `--margin`, and the result's `margins` gives the two values used. A last syllable that
is mostly breath wants more tail than the next word wants lead (`--margin-lead 0.1 --margin-tail
0.4`). `--speech-aware` keeps the short
breaths inside a sentence and cuts only at sentence-boundary pauses. A `--threshold` set too high
(-25, say) counts a weak word ending as silence: the result then warns.

**Pauses inside a sentence and after one.** With word timings (`--words FILE` or `--transcribe`),
`--sentence-min-silence S` and `--sentence-margin-tail S` give a silence that follows a sentence
end its own floor and its own tail; every other silence keeps `--min-silence` and `--margin-tail`.
A sentence end is a transcript word whose text ends in `. ! ? 。 ！ ？ …` (also `।` and `؟`), read
from the transcript and never from the sound; the word before a silence is the last one
whose own midpoint lies before the silence's midpoint, which holds when the engine stretched a
word's timing into the pause. `--words talk.json --min-silence 0.2 --sentence-min-silence
0.3 --margin 0.1 --sentence-margin-tail 0.3` tightens pauses inside a sentence from 0.2 s and
after one from 0.3 s, leaving the sentence end more room. The result lists `silence_positions`
(`sentence_end` or `inside`, one per entry of `silences`) and `sentence` (`min_silence`,
`margin_tail`, `source`, `word_timings`, `sentence_end_words`, `silences`). With no such punctuation
in the transcript no silence is a sentence end: every one uses `--min-silence` and `--margin-tail`,
and the run warns `sentence_ends_not_found`. Not with `--speech-aware`,
which takes a sentence boundary from the pause's length instead; without a transcript the flags
are refused. With `--filler` they turn silence removal on as well (`--filler` alone removes
only the words), reading the same transcript.

**Cut levels (2.22).** Every run measures the RMS level 50 ms either side of each cut on the
source (`cut_points`: `source_time`, `output_time`, `edge` out/in, `rms_dbfs` of the loudest
channel, `null` for digital silence; the whole key is `null`, with a `cut_levels_unmeasured`
warning, when the source could not be decoded for it) and lists in `cut_warnings` the cuts whose level is within 10 dB of `--threshold`,
with a `cut_near_sound` warning. Room tone sits well below the threshold; a breath or a word's
weak tail sits just under it. This is a pointer for listening, not a verdict: `verified` is
unchanged, and filler-word cuts (which sit in sound by design) are measured but not flagged.

**`--timemap FILE` (2.22)** writes the source-to-output time map: every kept range with its
source and output times, and every removed range with the output time it was cut at. `.csv`
gives `type,source_start,source_end,output_start,output_end` rows (a removed row's two output
columns are its cut point); any other path must end in `.json`. Use it to re-time subtitles
made on the source, or to find a removed sentence again. Its times advance by the exact
lengths of the ranges the render cuts on (with a picture, each bound on its nearest frame time;
with sound alone, as asked), rounded only when written, so nothing adds up over many cuts; they
are computed, not measured on the written file. An existing map is refused without `--overwrite`,
and a missing directory or a directory at the path as `kind: input`, before anything runs (a dry
run predicts both); the map is written only after the cut is, so a failed or refused encode
leaves none. A dry run writes nothing.

**`--audition DIR` (#581)** writes, per join between two kept ranges, a short clip of the cut as
it sounds there: `--audition-seconds` (2, 0.5..10) of the range before the join and of the one
after it, each side at most its own range, joined the way the cut is (no fade, the default codec), at most 360
lines high (never enlarged), a fast small encode, `DIR/cut_000.mp4` (`.m4a` for a sound-only
cut), and `DIR/index.json` listing them: `cut_index`, `source_out`, `source_in`, `output_t`,
`clip`, `clip_source`, `join_at` (seconds into the clip) and the measured `duration` and `audio`.
The result's `audition` is the same document. `DIR` must exist; an existing clip or index is
refused without `--overwrite`. The clips come before the cut; under `--list` they are all that is rendered, so the joins
are heard before anything is cut; a range removed at the file's start or end joins nothing and
has no clip. A dry run plans the commands and writes nothing.

**`--filler` (1.17)** removes filler words as well, through the same
`keep_ranges()` graph with more, shorter ranges. It is **never**
applied without measured word timings: pass `--words` (a whisper JSON carrying
per-word `start`/`end`, or whisper.cpp's `--output-json-full` document) or `--transcribe` (the same local engine `caption.py`
uses, never required). There is no heuristic fallback — finding an "um" by
looking for short quiet blips would cut real speech, so the tool refuses
instead. `--filler-list` reports what would go and writes nothing.
Built-in lists (2.19): en, ja, ko, zh, es, de, fr, pt, it, nl, pl, ru, tr. They hold
hesitation sounds only; words that are as often content (`like`, 저, 那个, 啊, ну) are
`--filler-extra` material. Chinese and Japanese are cut only where the transcript shows
a word boundary on each side (punctuation or a 0.1 s pause), because whisper splits them
into tokens rather than words.
`filler.matched_untimed` counts listed words the transcript gives no usable
timing for (not removed, and a `filler_words_untimed` warning), and
`matched_too_long` those longer than a filler (a held vowel, kept).

The built-in lists, one per language, are tabulated in `references/scripts.md` under "silence.py filler lists".

**Discourse markers are not disfluencies.** `like`, `tipo` and `cioè` are
deliberately *not* in the default lists: they are grammatical words in most
sentences, and removing them cuts meaning rather than noise — a judgement about
content, which this skill does not make. They are reachable with
`--filler-extra like`, which says so in its own `--help`. Japanese `なんか` is
in the `ja` list because leaving it out makes the flag useless for Japanese,
and it is orthographically identical to the pronoun use — so every run that
removes one warns, and `--filler-keep なんか` takes it back out. Matching is
case-folded, punctuation-stripped and whole-token only: `umbrella` survives.

Three refusals, all `kind: input`, all before any encode:

- `--filler` with neither `--words` nor `--transcribe` → names both flags.
- `--transcribe` with no engine on PATH → the same message `caption.py` gives,
  with its install lines (Parakeet and whisper engines). Engines that were found
  but did not transcribe are named instead, with why (`reason: engine_failed`,
  or `english_only` for a Parakeet engine auto passed over for `--filler-lang`
  that is not English; see `caption.py --transcribe` in the batch-transcribe-mcp detail file).
- `--transcribe` where the engine runs but its build produces no word-level
  timings → names that engine, says some builds do not support word timestamps,
  and points at `--words`. (`--transcribe` drives whichever engine is installed
  with *its* word-timestamp option — whisper.cpp `--output-json-full`,
  faster-whisper `word_timestamps=True`, openai-whisper `--word_timestamps
  True` — because an SRT cannot answer this: a cue has a start and an end, a
  word does not. `--words` is the tested path and the one to prefer.)
- a transcript with segments but no word-level timings → says that cutting on
  segment boundaries would remove whole sentences, and how to re-run whisper.

Results: `filler.removed_count`, `filler.removed_seconds`, `filler.removed`
(one entry per span), `filler.lang`, `filler.list`, `filler.word_timings` and
`filler.warnings`; `--filler-lang auto` refuses (`kind: input`) a transcript in a language with no built-in list, so pass `--filler-words FILE` for it. With `--transcribe`, `filler.source` is `whisper:ENGINE` or
`parakeet:ENGINE` and `filler.transcription` says which engine, model, language
and routing made the words; with no `--filler-lang`, no detectable language and
no Whisper engine that could take it, an English-only Parakeet model is not run
and the call is refused (`reason: english_only`). The existing `removed_seconds` keeps exactly the meaning it
has always had — the seconds of **silence** this run removed, the figure the
same run would report without `--filler` — and `removed_seconds_total` is the
additive sibling covering everything that went. A filler word quiet enough to
sit inside a detected silence is merged into it rather than counted twice, so
the two figures can be equal.

**`--speech-aware` (1.18)** keeps breaths shorter than `--min-silence` when
they sit inside a sentence, and only cuts at sentence-boundary pauses
(`--min-silence` or longer). It re-runs silence detection at a much shorter
floor to measure the short gaps at all, then classifies each one: shorter than
`--min-silence` is an in-sentence breath (kept, listed in
`speech_aware.breaths`); `--min-silence` or longer is a sentence boundary (cut,
same as the plain flag). It composes with `--filler` through the same
`keep_ranges()`/`merge_spans()` pipeline the filler-inside-a-silence fix
already uses, so `--speech-aware --filler` produces one removal list. `--edl`
writes the resulting cut list exactly as it does today.
