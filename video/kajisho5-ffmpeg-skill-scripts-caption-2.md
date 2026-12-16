# ffmpeg-skill scripts — caption.py (continued)

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### caption.py (continued) — wrapping, languages, fonts, karaoke, burn/mux

Command syntax, margins, fit-size, cue format and emoji are in the caption-1 detail file.

Readable by default (1.12, rebalanced in 1.15): every cue is wrapped to the safe area — the
frame width minus the two side margins (caption-1 detail file), 90 % of it without a `--platform` — at the chosen
`--size`, measured per script — CJK and Thai count a
full em per character, Latin per character from a table read off DejaVu Sans (so
an all-caps line measures as wide as it draws), Cyrillic/Greek about 0.55,
Arabic/Hebrew 0.6, Devanagari 0.7, and a combining mark nothing at all —
breaking between characters for Chinese and Japanese (a katakana word stays whole) and at
spaces otherwise (Korean included: it is written with spaces between words, and a space
that stood at a break is kept when a later pass moves the break), but never between a
character and the combining marks that belong to it (Devanagari matras, Arabic and Hebrew points). Thai (1.16.1) is never
broken inside a run: it writes no space inside a phrase and the wrapper has no
dictionary, so the break goes where you put a space or a `|`, and a run with
none stays long on its own line — `caption.py` counts such lines as `overlong`
and says so. A cue that would need more than `--max-lines` (default 2) is split
into consecutive cues sharing its time; a cue shorter than `--min-duration`
(default 1.0 s) is held longer, never past the next cue's start or the end of
the picture (a cue that runs past it ends there, with a note); `--offset
TIME` shifts every cue (seconds, `mm:ss`, `hh:mm:ss.ms` or `hh:mm:ss:ff`, a
leading `-` for earlier) for `--text`, `--srt` and `--ass`. One `cues:` info line reports what changed;
with `--ass`, `caption.ass_shifted` / `ass_unshifted` count the Dialogue lines moved and those whose
timestamps could not be read (copied as they were), and `ass_malformed` the lines that could not be
read at all and are not counted as cues (each above 0 is a warning). A file you passed in is
never edited: the adjusted copy is written next to the output
(`<out>_adjusted.srt`, `<out>_offset.ass`) and burned instead — under `--dry-run`
/`--plan` the planned command names that same copy and the plan says where it
comes from, but nothing is written until the real run. `--min-duration` and
`--offset` also work with `--write-srt` alone; `--max-lines` does not, because
wrapping needs the input video's real frame size.

Phrase-aware breaking (1.16), `--wrap phrase` (default) — four rules over the
break positions that already fit, so a line is never widened and the line count
never changes: **R1** never inside a word, and a hyphenated token may break only
after its hyphen (never after a non-breaking `‑`, nor a leading/trailing
one); **R2** no line that is a lone digit, one or two punctuation characters, or
a single kana, checked at every boundary rather than only the last; **R3** for
Japanese and Chinese, a break is preferred after `。、！？」』），；：` and (Japanese
only) after a particle — a particle attaches to the word before it, so kinsoku
forbids opening a line with one — discouraged between a kanji stem and its
okurigana, and forbidden before a small kana, `ー`, a closing bracket or the
fullwidth `，；：．` (and after an opening bracket); in `phrase` mode the first
fill does not take such a break either while a permitted one fits, so a cue of three or more lines, and each
piece of a cue split past `--max-lines`, keeps the punctuation on the line it
ends; **R4**
for en/es/pt/fr/de/it, an article or preposition is kept with the phrase it
governs: the break before it is preferred and the break after it penalised (a
frozen table, matched case-folded; `--lang`, else the script detector, picks the
set, and with no language the union of the six is used). `--wrap measured` is 1.15's
width-only wrap exactly, kept so an older split can be reproduced. The result's
`caption` object carries the layout counts plus `wrap` and `phrase_breaks`.
For Chinese cues, phrase wrapping keeps a short list of common two-character words,
including `视频`/`視頻`, `效果` and `功能`, on the same line when they fit.
This list works in Simplified and Traditional captions, including when the script is
inferred. Use manual line breaks for other words that should stay together.
graphics.py takes the same flag for the labels that can hold more than one line
(the hook card, the meme lines, the sticker chip). The breaker never rewrites,
shortens or translates the text: a cue that cannot fit `--max-lines` is split
into consecutive cues, as it always was.

Several languages in one file (1.16): `--srt` is repeatable and each file may
carry a `:lang` suffix — `--mode mux --srt en.srt:en --srt ja.srt:ja --srt
es.srt:es -o ep.mkv` writes one deliverable with three language-tagged,
toggleable streams and copies the video and audio bit for bit. The suffix splits
on the last colon, and only when the tail is a BCP-47-shaped code *and* the whole
token is not itself a file on disk, so `C:\subs\en.srt` and a file named
`a:b.srt` are never mangled; a single `--srt` with no suffix still takes
`--language` (in a mux only: a burn reads `--language` as the script and wrap
hint, not as a track tag). `--offset` shifts every added track (each later one as a
`<output>_trackN.srt` copy); `--min-duration` lengthens the first `--srt`'s cues
only, and a note says so when it changed them. `--track-title` names a track (repeated in `--srt` order;
otherwise a frozen display-name table, and a code the table does not know gets
the code itself — never a guessed or translated name), `--default-track LANG`
marks one for auto-selection. Every other new track is explicitly marked *not*
default, because ffmpeg otherwise flags the first one itself -- so with no
`--default-track` a Matroska file really does leave every track off. Two tracks with the same code, a
code that is not BCP-47-shaped, a `--default-track` no track carries, and more
than one `--srt` with `--mode burn` are all refused. **Container note:** `.mp4`
and `.mov` accept several `mov_text` tracks but many players show only the
first, and MPEG-4 stores an ISO-639-2 code — a two-letter one is silently
dropped, so this tool converts it (`en` → `eng`); Matroska keeps the code you
give. Past two tracks in an MPEG-4 container the result carries a note
recommending `.mkv`. Two further MPEG-4 limits are reported rather than papered
over: it has no per-track title the muxer writes back (so `tracks[].title` is
`null` there, with a note) and it always enables its first subtitle track
whatever disposition is asked for (so that track is reported `default: true`,
again with a note). `.mkv` has neither limit. The result gains `tracks` and `subtitle_tracks`; check.py
prints an informational `subtitles` row (WARN for an untagged stream, never
counted in `failed`). The skill never translates and never generates a second
language.

Fonts by script (1.12): with no `--font` and no font named in your brand file, the
script of the cue text (Japanese, Chinese, Korean, Arabic, Hebrew, Devanagari,
Bengali, Gurmukhi, Gujarati, Tamil, Telugu, Kannada, Malayalam, Sinhala, Thai,
Lao, Khmer, Myanmar, Cyrillic, Greek) picks a font file
that covers it, logged as `font: <file>
(covers ko)`. Han-only text is read as Chinese unless `--lang ja|ko` (or
brand.json `"lang"`) says otherwise; `--language` is the same flag, and still
tags the subtitle stream under `--mode mux` and sets `--transcribe`'s language.
No font for the script fails the job (`kind: input`) instead of rendering boxes
— but only when fontconfig answered: with no working `fc-list` the coverage is
`unknown`, and the job runs with the font as given behind one info line. An
explicit font is always kept, with an info line when it does not cover the text;
`--fonts-dir` is searched first and checked with `fc-scan`, and a directory that
does not cover the script gets one line and a font resolved by script anyway. A directory
with no face named `--font` leaves libass to fontconfig, and `font_used` reports what
fontconfig resolves (`substituted: true` only when that is another family); one holding the
family only in other styles than the one asked names no `file`, with a note. `doctor --json` `fonts.scripts` lists what this machine can render. See
`references/gotchas.md#fonts-by-script` (RTL: use captions, not drawtext).

`--karaoke` uses real per-word timings when the transcript has them (a whisper
`<stem>.json` or `<stem>.words.json` next to the SRT, `{"segments": [{"words":
[{"word", "start", "end"}]}]}`); otherwise `--karaoke-timing` decides. The
highlight waits for the first word (the silence before it is an empty `\k` in
`sweep`, an event with no active word in `word`), and `--offset` moves the word
timings with the cues. With `--karaoke-style word` each word is its own event, and
`--animate` is spread over them as the cue's one envelope: it fades in at the
first event and out at the last, and a slide or a pop carries on across them.
`--animate slide` ends on the line's own anchor (`--position`, a cue's `{\anN}`,
the side margins).

`--mode burn` (default) renders subtitles into the picture and always
re-encodes both streams. `--mode mux` copies video and audio untouched and
adds the SRT as a separate, player-toggleable subtitle stream instead —
takes only a plain SRT (`--srt`/`--text`/`--transcribe`, not `--ass`, since
styling has no soft-subtitle equivalent) and no `--animate`/`--karaoke`. The
subtitle codec follows the output container: `mov_text` for `.mp4`/`.m4v`/`.mov`,
`srt` for `.mkv`, `webvtt` for `.webm`.
`--audio-stream N` (default 0, the first track) picks which audio stream of a
multi-track input (dubbed languages, M&E stems) is kept — applies to burn's
re-encoded audio, mux's stream-copied audio, `--transcribe`'s speech-to-text
source, and karaoke's energy-timing analysis alike, so all four agree on the
same track instead of each silently defaulting to whichever one ffmpeg's own
stream selection would have picked.

