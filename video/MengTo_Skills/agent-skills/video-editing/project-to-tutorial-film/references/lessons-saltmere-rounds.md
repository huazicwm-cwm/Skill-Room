# Lessons detail: Saltmere review rounds and last two cuts

Worked provenance only: what each note round changed, and the v4.14/v4.15 step-by-step fixes. Open to see how a rule was earned or to replay a similar repair; the rules themselves live in lessons 1–154. Main index: `lessons.md`.

## What each round of notes changed

| Cut | The note | What changed |
|---|---|---|
| v1 | Desk shots to zoom out to; numbers that tick in; a line that was not a prompt; the cards in the hero scene; a plainer verb; explain the SVG; more demos | Scenes became demos. Every prompt is real. Six rules for motion. Six do-and-don't beats. About a minute of desk shots. Eight live clips. The length could grow to 30 minutes |
| v3 | The wrong display; one look for the camera; fingers that did not match the line; show the work while introducing the maker; no captions about replays; too many sentences with "so"; nothing shown more than three times | Desk shots again, in a night look. One camera look in a square box. Captions gone. A repeat scan. Prompts typed with particles. Whole app windows |
| v4 to v4.2 | The makers' own watch: two demos stacked, floating labels, small windows, long holds, flickers, 15 and 24 fps stutter | One demo at a time. Labels seated on objects. 77 joins moved to whole frames |
| v4.3 | Typing too fast; a quieter live label; a dialog too close; better 3D icons | Typing at a person's pace. A small status line. The whole dialog. New icons |
| v4.4 | Pictures that do not match the words; wider views; smaller, sharper scan dots; squares on the desk; empty space in a tag; the wrong prompt quoted; digits too high; text that jitters in a zoom | v4.5: all of these, plus a hunt with a screenshot per fault |
| v4.6 | A thin outline on a window; one picture shown a third time; boxes that should be glass; subtler borders; add sound effects | v4.7: one glass style in all 162 scenes; effects after three rounds of listening |
| v4.8 | The approved camera clips were not on screen | v4.9: the clips are back on screen |
| v4.10 | Vary the openers; introduce the live clips | v4.11: 15 lines voiced again, 8 new intros, 27 s longer, 76 scenes drawn again |
| v4.11 | Short lines to camera, and no big grins | v4.12: boxes end before a grin |
| v4.12 | No zoom on the face | v4.13: full-height boxes, 22 scenes |
| v4.13 | Soft, tight pictures; more of the creator on camera | v4.14, below |
| v4.14 | 3D icons that flash; the agent window should look like the real app; music for each part | v4.15, below |

## The last two cuts, step by step

### v4.14: more camera, sharper pictures

| Step | What to do | What it found or gave here |
|---|---|---|
| 1. Find every enlarged picture | Step the film every 0.5 s in a headless browser. For each picture, divide its drawn 4K size by its true source size (`probe.mjs` SOFT) | 136 uses over 1.0× in 85 of 163 scenes |
| 2. Correct the source sizes | Read each original's real width after cropping. Run the detail test (lesson 81) and list bitrates | Four desk shots were false alarms |
| 3. Sort by cause, fix each kind its own way | Page takes: record again at a higher device scale. A starved screen recording: again at 4 Mbps or more, shown whole. Generated stills: a faithful ×2. Overshoots up to 1.07×: stop the push at 1.0. A crop that is too tight: widen it | 42 takes, 13 stills |
| 4. Find free room for the camera | Over a small copy of the film at 2 fps, measure edges, motion and brightness in the corner. Score each sentence. Look at six frames of each candidate with the box drawn on | 16 lines kept; in three paragraphs the window moved beside the box |
| 5. Draw all new boxes from one list | Key, start phrase, end phrase, in `camera.spans`, with the same place, fades and crop as the old ones | No scene code touched |
| 6. Show a placement reel, then ask one question | 80 s with stand-ins. One priced question for clips, enlarging and the rented GPU, each with a hard stop | One question instead of three |
| 7. Make the clips from the film's own sound | Four at a time. Check sound match, lip timing, the face inside the crop, grins | 16 clips |
| 8. Trim for grins, then for a free corner | Every 0.25 s, the square plus 20 px | Two spans dropped, eight trimmed. Camera share: 18.8 % → 27.4 % |
| 9. Record and render on one RTX 4090 | Test the graphics path on one page. Record three pages at a time, failures two at a time. Scenes with system fonts stay at home | 91 scenes, 57,630 frames in 49 minutes; 19 scenes at home in 26 |
| 10. Mix, then catch what the fixes broke | Freeze scan: four pushes had gone, so slow pulls and slides went in. Joins against the last cut: one close-up had lost its media key, so it was recorded again | The fourth mix shipped |
| 11. Read the final file | `check.mjs`, then the sheets | No freeze over 1.5 s, −14.0 LUFS, 111,759 frames |

### v4.15: music, flashing icons, an agent window, a freeze

| Step | What to do | What it found or gave here |
|---|---|---|
| 1. Find the flash | Count frames that jump away and back, icon by icon, against the last good cut | 90 alternating frames in one scene, 0 before |
| 2. Name the cause | One shared 3D canvas copied into flat canvases, on the rented GPU's driver | The same scenes rendered at home had none |
| 3. Render those scenes at home | Five icon scenes and the rebuilt window | 6 scenes, 4,140 frames, 15.5 minutes; 0 alternating frames after |
| 4. Rebuild the agent window as HTML | A recording of an app inside a browser gives way to the film's own copy of the desktop app: no browser frame, the right panel off, the source's words exactly | Real 4K text |
| 5. Time it to the voice | Type from one word to another. Send on the next pause. A skill line, a reply and a tool line each on their own word. Zoom in on the box while typing, out on send, in on the result | Every beat sits on a phrase |
| 6. Fix the freeze | The new close-up held still for 1.8 s. A push of 1.2 % a second, framed just under the title bar so no title is cut | One scene drawn again |
| 7. Plan the music | One mood word for each part of the film, shown before anything is made | 7 sections over 14 chapters |
| 8. Make long takes | Instrumental, quiet, steady, 60 to 300 s | 9 takes |
| 9. Build one music track | Each take to the same loudness. Changes on pauses (1.5 s). Short takes carry on from their own 45 s mark under talk (3 s). 18 LU under the voice, 4 dB lower under speech. 1.5 s in, 3 s out | `sound.mjs` does all of this from `music.json` |
| 10. Mix and prove nothing else moved | Stems summed without scaling, −14.0 LUFS, then the voice against the last cut | 0 ms apart at 14 points |
| 11. Listen for masked effects | Compare effects and music in their own pitch ranges | The median effect sat 31 dB above the music |
