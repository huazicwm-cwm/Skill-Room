# Lessons detail: sound, render, checks, delivery, agents and permission (106–154)

Open when mixing, rendering, checking, delivering/publishing, coordinating agents, or before any paid/external step. Main index: `lessons.md`.

How to read a lesson: **the rule.** What went wrong → why → the fix → how to check. Names in `code` ending in `.mjs` are this skill's own tools (`starter/tools/`). "By hand" means no tool checks it yet. "px" means pixels of the 1920 × 1080 stage; the film renders at 2×, so 1 px on the stage is 2 px at 4K.

## 11. Sound effects

106. **Put effects only on things seen on screen, one sound per event.** Effects on every movement were noise → times from the scene code (`F.sfx`), the sound's onset on the frame; two signs of one send within 0.4 s are one; none over live clips, on a cut, or after the last word → check: `sound.mjs --list`; each cue's frame shows its event.
107. **Typing sounds like a keyboard and is heard.** The first round was quiet, glassy ticks → real key sounds, 12 to 14 LU louder, about 11 a second, uneven, never two under 55 ms apart; after 1 s of a long line drop 4 dB and leave a fifth out → check: send one minute before the full mix.
108. **Duck effects under the voice.** Effects competed with the words → 9 dB down from 50 ms before a word to 175 ms after; gaps under 0.225 s stay down → check: `sound.mjs` does this; typing sits about 18 LU under the voice.
109. **Keep them short and few.** Long tails hung over the next line → keys and clicks under 120 ms, pops under 250 ms, whooshes 0.4 s at most and 4 s apart, hovers none, ticks one a second → check: one minute with the picture off still sounds calm.
110. **Replace sounds that read as computer-made.** In another film on the same engine, a synthesised swish, pop and blip scored 0.04 to 0.48 for realness → takes learnt from real recordings (paper, a card, a laptop key) score 0.80 to 0.99 → check: score each take by machine, then listen; do the same for any clip that brings its own sound.

## 12. Music and mix

111. **Plan music chapter by chapter.** One track under half an hour goes flat → 7 sections over 14 chapters (curious, gentle, wonder, focused, forward, reflective, uplifting); instrumental, quiet, steady takes of 60 to 300 s → check: one mood word a section, shown to the creator first; `music.json` holds it.
112. **Change section on a pause in the voice, and never loop in one.** A loop seam in a pause is heard → a 1.5 s equal-power fade on the quietest 1.2 s within 6 s of the planned word; a short take carries on from its own 45 s mark under talk, over 3 s → check: `sound.mjs` does both.
113. **Music sits 18 LU under the voice, and 4 dB lower while someone speaks.** → set every take to the same loudness first; 80 ms down, 600 ms back; 1.5 s in at the start, 3 s out at the end → check: measure both stems (−16.2 and −37.1 LUFS here).
114. **Judge effects against music in their own pitch range.** A plain level check called 856 of 1,603 moments too quiet → music and clicks live at different pitches → per band, the median was 31 dB above the music → check: per band, by hand.
115. **Mix to −14.0 LUFS, under −1.5 dBTP, in two linear passes.** An automatic mode made music jump 9 dB in a trailer → feed the first measurement into the second, aim at −2.0 so the AAC file lands under −1.5, add stems without "normalise" → check: `mix.mjs` does this; `check.mjs` measures the file.
116. **Prove the voice did not move, and hear every paragraph in the exported file.** An export of another film once lost the sound of 18 takes → 0 ms off at 14 points against the last cut; transcribe the finished file into a new folder, and any paragraph it misses on its own, because long files can loop → check: `check.mjs` "voice" compares the finished file with the voice track, paragraph by paragraph.

## 13. Render

117. **Give the browser room for every tile.** Layers dropped out for one frame in 35 scenes → a tilted, zoomed 4K window needs more tiles than the default allows → `--max-tiles-for-interest-area=4096 --force-gpu-mem-available-mb=16384 --default-tile-width=2048 --default-tile-height=2048` → check: set in `lib.mjs`; `check.mjs` "strays" reads none.
118. **Set the device scale on the session that captures.** Another film on the same engine was soft while its stills were crisp → a second debugging session resets the page to 1× and the capture enlarges it → set the metrics (scale 2) on the capturing session; inside a tilt enlarge with CSS `zoom`, not `scale` → check: `render.mjs` reads `devicePixelRatio` and stops if it is wrong.
119. **Wait for a frame to finish, and take odd ones again.** In another film on the same engine, single black and half-painted frames sat at chunk starts → the first frame was taken before its pictures had decoded → two warm-up frames; if a capture's size jumps over 6 %, take two more and keep the middle one → check: `render.mjs` does this and counts them; look at the first and last three frames of each chunk.
120. **Test one scene of each kind on a rented GPU before the whole film.** The 3D icons flashed: 90 alternating frames on one icon, none at home → one shared 3D canvas was copied into flat ones, and every other copy was empty → render those scenes at home → check: `check.mjs` on that one scene first.
121. **Choose the graphics path with a test page, and split scenes by font.** One path gave a black canopy and no light rays (picture match 0.81, against 0.92); missing fonts change line breaks → try `FILM_ANGLE=gl-egl`; scenes with system fonts stay home (19 of 103 here) → check: a known frame beside your own machine's; the render job stops on software drawing.
122. **Run few workers, set from the machine's real limits.** 8 were no faster than 4 on an 18-core laptop; a script asked for 75 on 13.6 cores; encoders opened 341 threads each → pages in one browser share a graphics process, and a container sees its whole host → one browser a worker, about 5.6 GB and 1.6 cores each, 8 threads an encoder, two heavy 3D recordings at a time → check: `pod/job-render.sh` counts memory; milliseconds a frame in the log.
123. **Encode every scene the same way, so it joins without encoding again.** In another film on the same engine, joined pieces left 0.35 ms gaps, 36 ms over a lesson → exact 60 fps time stamps; JPEG captures at quality 94, H.264 CRF 16, a key frame at each start → check: `mix.mjs --check` refuses gaps, mixed sizes and scenes whose time moved.
124. **Repair one bad frame without a render, and cut by frame count, not by time.** 2 to 8 frames of removed scenes flashed at each cut → copying by time lets late frames through → encode again only the 600-frame stretch that holds the fault, with the mean of its neighbours → check: flag a frame under 0.55× the brightness of both neighbours.
125. **Anything a scene plays is part of its cache key.** In another film on the same engine, re-recorded takes were ignored → only the data was in the key → data, engine, styles, scale and every source file → check: after a source changes, the list to draw is not empty; `render.mjs --fresh` remembers which pictures and clips each scene showed and draws it again when one was cut again.
126. **Never render a scene before its code is final.** One review cut carried an old 30 fps version of a shot → its data changed after the render began → checks, then render, then nobody touches those files → check: the code is older than the chunk.
127. **Keep every media key in one list, and stop the render when a picture is missing.** 39 folders that only the chapters knew were not rebuilt after a clean-up, so scenes fell back to the wrong clip → there were two lists → one `media.json` → check: `anchors.mjs` prints NO MEDIA; `render.mjs` fails by name.
128. **Tag the colour inside the stream, not only on the file.** In another film on the same engine, one frame measured 44 instead of 54 on YouTube → the transfer was tagged sRGB or unknown → BT.709 primaries, transfer and matrix, TV range; a wrong tag can be fixed without encoding again → check: `render.mjs` writes them; `check.mjs` reads them.
129. **Make long jobs resumable, and end each with a line that says so.** One crashed at frame 6,300 and lost its work; others died when their parent ended → finished scenes are skipped; run detached; give every probe an alarm → check: `render.mjs --fresh`, and `RENDER_DONE` in the log.
130. **Upload in 300 MB parts with checksums, and stop jobs from a script file.** Files of about 580 MB were refused; a typed kill pattern ended its own shell → the pattern matched its own command line → `pod/send.sh` sends the parts; the kill goes in a file → check: sizes both ways; the job is gone and your shell is not.

## 14. Checks

131. **Before a render, run the checks in this order.** → phrases and pictures, layout, contact sheet, chunks → check: `anchors.mjs` (0 problems), `probe.mjs --step 0.25` (0 issues), `stills.mjs --every 2`, then `mix.mjs --check`. Turn every layout note you get into a new `probe.mjs` rule.
132. **After fixing one kind of fault, run every check again.** Sharpness fixes made four freezes, cut a row of tabs and lost a close-up → a fix changes crops, speeds and media → the full list after each mix; one cut needed four → check: `check.mjs` on the file you deliver.
133. **Compare each changed scene's joins with the last approved cut.** It caught the lost close-up → flag a jump over 3 (of 255) that is also over 2.5× the old one at the same place → check: by hand.
134. **Read 2-second contact sheets yourself, then have two fresh watchers read stills 0.25 s apart of what changed.** → high, medium, low, with times; fix high and medium → check: every sheet was looked at, not only made.
135. **Hunt mistakes with screenshots, and let the creator choose.** A list of faults in words is slow to answer → group the findings, a boxed picture each → check: one page with every finding.
136. **Judges are new, blind, given the creator's notes as their rubric, and shown the built video.** Scores of 8 to 9 went out and the creator saw cropped text at once; a plan scored 32 of 42 and its built version 10 → an example for each score; any failed item caps a scene at 7; two judges, the lower counts; a builder scores about 1 high; measure margins, brightness and sharpness first → check: put an unchanged scene in each round and watch its score.
137. **A better number never replaces showing the creator.** A fix that passed its checks still looked wrong → send before and after, name every flaw you can see, say what was not checked → check: the answer comes before the batch.
138. **Send three short stretches of sound before mixing the film.** → 60 to 80 s each, as sound and as small videos; three rounds of notes took minutes instead of full mixes → check: the creator's "good" names the round.

## 15. Delivery and YouTube

139. **Hand over the 4K file after every big step, with its version in the name.** → compare it with the master byte for byte; keep the last approved master; 12 GB free for a render and a mix → check: identical; `check.mjs --phone` writes a small copy.
140. **Finish every check before you upload.** YouTube cannot swap a file → upload unlisted, set everything, reload, read it back, then make it public → check: title, promotion, AI label, chapters, end screens and dubbing, each read after a reload.
141. **The first two lines of a description are the ones people see.** The rest hides behind "more" → one sentence about the video, then the next most important link, no blank line between → check: under about 100 characters each.
142. **Take chapters from the paragraph starts of the final voice.** A 27 s insert moved everything after it → first at 0:00, at least three, each 10 s or longer → check: `voice/words.json`, then the published page.
143. **Cover words make people curious, and a cover is one whole picture with a natural face, real type and real logos.** Painted titles came out with a broken letter, twice → 2 to 4 big words; the picture without words, then type in HTML; three title and cover pairs, each with its own layout and hook → check: readable at phone size; zoom on every letter.
144. **Declare paid promotion, and say Yes to the AI label when a twin or a cloned voice says lines nobody recorded.** → real takes alone: No; mixed: ask → check: both read back after it is public.
145. **Make short cuts easy.** → scenes start on key frames, so a cut needs no new encode; for 9:16 keep words inside the middle 3:4 (y 240 to 1680 of 1920) → check: measure drawn frames.

## 16. Several agents, one machine

146. **One owner per file, a written brief each, and short tasks with a status file.** Helpers were stopped halfway through an edit and no copy of the good code existed → it was not in version control → a commit, or a copy named after the cut, before any change; chapters in their own files; changes to the shared engine are opt-in and merged → check: `build.mjs` and `anchors.mjs` run clean after each hand-in.
147. **Look at the machine before a heavy job, and take turns on the graphics card.** The load reached 650 and the disk hit zero twice; on a busy machine each frame took 3 to 4 times longer → load under 200, 12 GB free, one browser job at a time, one lock refreshed every minute; long renders go to a rented machine → check: both numbers in the log.
148. **Keep a list that every clean-up reads.** Shots, masks, recorders and a whole folder disappeared → the list names what stays, sources first → check: rebuild one scene from what is left.
149. **A hand-over has six parts.** → the goal, where things are, what is done, the rules, the next steps, the open questions → check: someone new can start with it.
150. **Keep working on what needs no decision.** Ten camera lines waited days for one answer while other work could go on → list what is blocked, do the rest → check: the status names both lists.

## 17. Paid steps and permission

151. **Price first, with a hard stop, then run on a typed yes.** → "about X, stop at Y", for that exact thing; a passed-on yes is not a yes; quote from measured speed (11 to 28 frames a second for this engine) plus half again for start-up, uploads and restarts → check: the yes is quoted in the record; ask again for a substitute.
152. **Test one, then make the batch.** A whole batch made before a yes is a batch made twice → one voice line, one clip, one shot → check: it was seen and approved.
153. **Delete a rented machine and read it back as gone.** → and give it a timer that stops it by itself → check: "not found".
154. **Ask before each download, upload, post and publish, and keep keys, ids and private briefs out of anything public.** → one exact yes for one thing → check: search the file before you share it.
