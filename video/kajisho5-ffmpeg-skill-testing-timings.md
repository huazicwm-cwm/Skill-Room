# ffmpeg-skill — caption delivery, one-hour timings, long edits

### Captions on a phone capture and a 29.97 control

`tests/caption_delivery.py` (#729) runs `cut.py --accurate`, `caption.py --mode mux` and
`export.py --preset copy` on a clip, with three cues near the start, at the middle and near the
end, and compares each delivered cue with the request: its start within one delivered frame, the
first frame it is on screen less than a frame later, its end against the end `--min-duration`
gave it. It records the source's provenance and ffprobe packet times, the sample rate at each step,
the CFR grid the cut chose and the delivery's lengths. It always runs a 30000/1001 CFR control it
generates; [its report](kajisho5__ffmpeg-skill/docs/caption-delivery/cfr-30000-1001-control.md) (600 s, FFmpeg 6.1.1)
passes, with the 0.4 s end cue lengthened to 1 s by the default minimum. No phone footage is in
this repository: to check your own, keep the file where it is and run

```bash
python3 tests/caption_delivery.py ~/Movies/IMG_0001.MOV --report-dir ~/caption-report
# or: FFMPEG_SKILL_PHONE_CAPTURE=~/Movies/IMG_0001.MOV python3 tests/caption_delivery.py --report-dir ~/caption-report
```

The capture is only read; the cut, captioned and delivered files go to a temporary folder that is
removed (`--work DIR` keeps them), and the exit status is 1 when a check fails. The report names
the file and its make, model and software tags (never its location): read it before you share it.
A real VFR phone capture has not been run here yet.

### A one-hour recording

Measured at 2.17.0 (2026-10-25) on one 60-minute 1080p30 H.264 file (4.3 GB, AAC mono 48 kHz,
synthetic `testsrc2` picture and a tone). The machine was a 4-vCPU Xeon at 2.1 GHz with FFmpeg
6.1.1 on Linux, and each tool ran alone. The analysis rows read the whole hour
(`silence.py`, `scenes.py` and `check.py` report 3600 s). The edit and export rows used 10-minute segments cut from it with
stream copy, and the last row is the whole hour.

| Step | Wall time | Note |
|---|---|---|
| `probe.py` | 0.3 s | |
| `silence.py --list` | 14 s | one audio decode |
| `loudness.py --measure-only` | 66 s | |
| `look.py` (contact sheet) | 97 s | |
| `scenes.py` | 241 s | |
| `check.py --platform youtube --content` | 308 s | the rows, `dropouts` included, cover the full hour |
| `cut.py`, a 10-minute stream-copy segment | 2.4–4.4 s | no re-encode |
| `join.py`, two 10-minute segments | 624 s | `join.py` re-encodes by default, so it can crossfade and conform (`--copy` does not, for clips that match) |
| `export.py --preset youtube`, a 10-minute segment | 514 s | about 1.2× real time at the default `medium` preset |
| `export.py --preset youtube --fast`, the same segment | 162 s | about 3.7× real time at `veryfast` |
| `export.py --preset youtube`, the whole hour | killed at 1802 s | `kind: timeout` at the default `--timeout` of 1800 s (below) |

**A full-length re-encode of an hour does not fit in the default `--timeout`.** The limit is
1800 s per ffmpeg call. On this machine `export.py --preset youtube` on the whole hour was
killed at 1802 s with `kind: timeout` (exit 124), and nothing was written. At the 10-minute
segment's rate it would have needed about 50 minutes. A whole-hour `join.py` would land at the
limit. The error message names the fix. For a long master, pass `--timeout 0` (no limit) or a
larger value, or `--fast`, which at the measured rate takes about 16 minutes for the hour.
Analysis tools and stream-copy cuts stay far below the limit.

### Plan a long edit or batch

1. Probe the master and make one lightweight copy for review with
   `python3 scripts/proxy.py master.mp4 --width 640 -o review.mp4`. Use the
   master for the final cut and check the chosen boundaries on its timeline.
2. Run whole-file analysis once and save the results. For example,
   `python3 scripts/silence.py master.mp4 --list --json > silence.json` lists
   the ranges to review. Pass the chosen ranges to `cut.py --segments`. When
   the delivery uses only selected material, trim before reframing, adding
   captions, or applying effects.
3. Time a representative segment at the final resolution, codec, and quality
   to set the export timeout. Watch peak memory across the tool and its FFmpeg
   children. For a batch, start with `--jobs 1` and increase to `--jobs 2` on the
   same sample only if throughput improves and the workstation has memory
   headroom. Each concurrent encode has its own decoder, filter buffers, and
   encoder threads. A parallel batch shares one timeout across its items.

