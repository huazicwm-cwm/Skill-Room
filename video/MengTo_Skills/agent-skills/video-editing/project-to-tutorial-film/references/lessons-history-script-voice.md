# Lessons detail: history, script and voice (1–32)

Open when gathering the project record, writing chapters/script, or voicing and timing lines. Main index: `lessons.md`.

How to read a lesson: **the rule.** What went wrong → why → the fix → how to check; where the record holds no mistake or no cause, the line goes straight to the fix. Names in `code` ending in `.mjs` are this skill's own tools (`starter/tools/`). "By hand" means no tool checks it yet. "px" means pixels of the 1920 × 1080 stage; the film renders at 2×, so 1 px on the stage is 2 px at 4K. *Onset*: the moment a spoken word's sound starts. *Chunk*: one rendered MP4, one per scene. *Twin*: a lifelike avatar of the creator, driven by audio. *LUFS*: average loudness. *dBTP*: the loudest true peak. *DPR*: device pixels per page pixel.

## 1. History and facts

**The film in numbers**

| What | Value |
|---|---|
| Length | 31:02.65 = 111,759 frames at 3840 × 2160, 60 fps |
| Shape | 14 chapters named as questions, 101 paragraphs, 163 scenes, 8 chapter files, about 5,000 spoken words |
| Timing phrases | 742, all found in the voice |
| Sound | −14.0 LUFS, true peak under −1.5 dBTP, 1,569 effect cues, 7 music sections |
| Speed of a 4K frame | about 30 ms with 4 browsers on a quiet, fast laptop; 103 to 122 ms on a busy one; about 51 ms on one RTX 4090 |
| Speed of a Blender 4K frame | 13 s on one RTX 4090 at 64 samples |

1. **Plan for fifteen review cuts, so that a small note costs a small render.** Each round of notes touched 1 to 163 scenes → notes only come from watching a real cut → one MP4 per scene, joined by copying the stream → check: `render.mjs --scene <id>`, then `mix.mjs --check` asks for nothing else.
2. **Ask every setup question in one message, before anything paid.** The camera look, the voice and the length each changed after work had started → defaults were assumed → ask for the project and its record, length, who is on camera and how much, voice, picture models, 3D shots, where renders run, the most you may spend → check: the answers top the notes file, in the creator's own words.
3. **Keep one running record of every note and every delivery.** A hand-over said no camera clips existed when ten were installed → the facts lived in chat → one line per event, newest last, and a status file per cut → check: someone new can carry on from those two files.
4. **Draw the scenes on an estimated clock before the real voice exists.** It saved a day → 2.45 words a second, 0.42 s after a sentence, 0.24 s after a comma, 0.6 s between paragraphs, 1 s between sections → check: `build.mjs` does this and prints "ESTIMATED clock" until the real words load.
5. **The project's own record is the raw material.** → every prompt with its time (263 here), the git log, the file sizes, the skills that were read → check: `scripts/history.mjs` writes them; every number and quote in the film has a line there.

## 2. Chapters and script

6. **Write the facts first, then the script, then have a second reader check every claim.** Of 107 claims in one draft, 65 were true, 25 needed new words, 12 had no source and 5 were false → it was written from memory → one line a claim: true, reworded, unsupported, false → check: only "true" lines reach the voice.
7. **Name chapters as questions, and give the film one takeaway sentence.** → "What did I build?", "How do you make the hero?"; every chapter serves the takeaway → check: each first paragraph answers its own title.
8. **The voice starts in the first second.** Another film on the same engine opened on 12 silent seconds → the finished result plays under the first words → check: first word before 1 s; `check.mjs` lists silences over 1.2 s.
9. **Stage the opening line word by word.** The first hook did not show each thing as it was named → a browser on "browser", a file icon on "one HTML file", a calendar on "four days", the pull-back to the desk on "in this video" → check: mute it; the objects still tell the sentence.
10. **Every prompt on screen is real, word for word, and useful to the viewer.** An answer to the agent, one name, was shown as a prompt → it had been picked because it was short → pick an instruction; cutting with "…" is fine, changing words is not → check: search for it in `prompts.md` from `history.mjs`.
11. **Teach the method, not the first attempt.** The first cut replayed the rough start → begin with concept pictures, pick the best, build it, leave early drafts out; a step staged again for clarity carries no date and is never called the original → check: no early build in `media.json`. In a game or an app the first version is often the best before and after: show it as that, not as the lesson.
12. **Give the heart of the project the most time, with the real prompt beside every effect you name.** The first cut only showed results → each effect's prompt is on screen while the voice says it → check: the hero chapter is the longest (4 of 31 minutes here); every named effect has a prompt.
13. **Explain a technical word the first time, with what it is good for.** An SVG appeared with no explanation → three short sentences (sharp at any size, light, right for logos) and a real comparison of file sizes → check: a beginner can say what it is.
14. **Add a few do-and-don't beats from words already in the voice.** → six beats of 4 to 8 s; both sides are real demos or prompts; the "don't" side dims to 45 %; no crosses, ticks or emoji → check: the tool really made the "don't" example.
15. **Use words a ten-year-old knows, said to a friend.** Early scripts read as generic → plain verbs, no poetic lines, 2 to 3 natural fillers every 30 s and no more → check: read it aloud; cut any line you would never say.
16. **Vary how sentences start, before the text is voiced.** "So" opened 72 sentences and came 100 times in 4,975 words → a step that wrote the spoken text joined sentences with it → about one a minute at most, never two paragraphs in a row; rotate "Okay", "Now", "As a result" or nothing → check: count the first word of every sentence in `script.md`.
17. **Give each paragraph a key and never rename it.** → scenes, takes and camera clips hang on it, so a new line changes one file and no scene code → check: `build.mjs` refuses a key used twice.
18. **Keep what the voice reads apart from what the screen shows.** "M C P" and "five point two" reached the screen → number words and split initials are for the voice only; digits and normal spelling on screen; several spoken words may share one caption word → check: search the scenes for spaced single letters and number words.
19. **Say only numbers you can point to.** A quoted price and the charged price differed → take it from the charge; give the creator's own figures as the creator's statement; invent no dashboards → check: each number is readable on its own source page.
20. **Cut in live clips only where each teaches something new, and introduce each with a spoken line.** They arrived with another room, another sound and no warning → 8 of 11 candidates used; cut 0.15 s before the first word and 0.25 s after the last, 10 ms fades, one gain each; none that names a company, an attendee or money → check: transcribe the first and last 3 s.
21. **Say nothing that expires, and credit anything reused.** A film is watched for years → no dates, no "% off", no "this week"; one sentence and a capture for each reused part → check: search the script for "today", "now", "this week"; list reused parts first.
22. **If there is a sponsor, use only what its public pages say, and keep the section removable.** A shorter version had to cut reads out of finished scenes, and a label lay over the next line → whole scenes for it, its labels on their own layers → check: the film plays with those scenes left out.
23. **Announce chapters and slow down.** Another film on the same engine moved too fast and had no visible structure → a card per chapter, one thing at a time, pictures held 3 s or more, new items 2 s or more apart, at most 3 on screen, about 1.5 s between chapters → check: measure holds and gaps in the scene data.
24. **Hands-on parts need a real run behind them.** Steps that were only described did not convince → run each step with an agent and replay its real prompt, reply and result, in the past tense; a tool named in the prompt must have made the result; say what to install first, and what to do when the first result is poor → check: each replayed line is in the run's log.

## 3. Voice

25. **Voice one paragraph at a time, two takes each.** 72 paragraphs took 157 takes; lines under about 10 s came out higher than the rest → join short lines; keep the clean take whose pitch sits with its neighbours → check: name them `KEY-1` and `KEY-2`, the one you keep first.
26. **Use a plain clone with no style tag, write run-on text for it, and never swap it once approved.** An excited read and an exaggerated one were turned down → commas and "and" between clauses, lower-case sentence starts, no "!" or "…", numbers as words → check: the creator hears one test line before the batch.
27. **Match the clone to a real recording: pauses, pitch, tone.** It paused 0.22 s against a real 0.48 s, swung 12 to 15 semitones against 4 to 10.5, and was 20 % brighter → pauses of 0.65 s after a question, 0.45 s after a sentence, 0.24 s after a comma; pitch swings × 0.7; an EQ taken from a real microphone and light compression → check: compare with speech the clone never learnt from, then ask.
28. **Transcribe every take against its text.** A name ending in "UI" was read "U1"; one 61.6 s take of 85 words said its text twice → spell it for the voice ("you-eye"), keep the first pass, keep a short list of same-sound words accepted by hand, rewrite a line the checker always mishears → check: `voice.mjs check`; flag takes 30 % longer than words ÷ 2.45.
29. **When one line changes, keep every later word where it was.** A 31.5 s take that replaced a 13.1 s one moved the rest of the film by 18.4 s → every later scene had to be drawn again → new first sound on the old first sound; the end pause absorbs the difference (0.25 to 1.1 s); shorten the opener if it does not fit; 10 ms cross-fades under −50 dBFS; changes that cannot fit go into one batch → check: every sample outside the edit matches the backup, by hand (`voice.mjs join` moves later words).
30. **Cut a word out of finished sound only where there is a real gap.** About a third of unwanted openers have no clean cut and need a new take → cut from 12 ms before its first hiss to the end of the quiet after it, at zero crossings, under −45 dBFS; give the time back as room tone at the paragraph's end → check: transcribe a 6 s window; three words each side survive.
31. **Start on-screen words on the sound's onset.** Titles came before or after their word → a transcriber is 100 to 250 ms off, at worst 640 ms early → read the onset from the waveform → check: `voice.mjs join` moves each word after a pause to its sound; text is readable within one frame of it.
32. **Noise cleaners can eat the last word of a sentence.** Another film on the same engine lost whole words while their captions stayed → compare raw and cleaned sound every 50 ms → check: flag raw above −48 dB with cleaned below −62 dB for 100 ms, by hand.
