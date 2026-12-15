# Lessons

Rules from one 31-minute, 4K, 60 fps tutorial film, "Saltmere" (public on YouTube): how one three.js landing page was made with AI. The picture is HTML, drawn frame by frame and timed by the voice's own word times, with the creator's AI twin on camera, real camera clips, Blender desk shots, captures of real pages, sound effects and music. It took nineteen cuts; most lessons cost a round of work before they were written down.

This file is the index: the twenty costliest misses, then every rule (1–154) in one line. The cause, exact numbers and check for each rule are in the detail file named at its section head — open that file before acting on a rule, not after. Names in `code` ending in `.mjs` are this skill's own tools (`starter/tools/`); "by hand" in a detail file means no tool checks it yet. "px" means pixels of the 1920 × 1080 stage; the film renders at 2×, so 1 px on the stage is 2 px at 4K. *Onset*: when a spoken word's sound starts. *Chunk*: one rendered MP4, one per scene. *Twin*: a lifelike avatar of the creator, driven by audio. *LUFS*: average loudness. *dBTP*: loudest true peak. *DPR*: device pixels per page pixel.

Scoped exceptions, so rules are not read as contradicting each other: never enlarge a source (80), except a faithful ×2 of generated stills, compared first (85); rebuild app windows as HTML (72), except record the running app when its look is the system's own glass (88); teach the method, not the first attempt (11), except a game/app first version shown as a before-and-after, not as the lesson.

## The twenty that cost the most when missed

- **Write sourced facts before the script.** The second script had 5 false claims and 12 nobody could back. (lesson 6)
- **Show real prompts and running demos, not slides about them.** The first cut leaned on headlines and cards. (lessons 53, 10)
- **Show nothing more than three times.** The hero picture came back about 35 times before anyone counted. (lesson 52)
- **Fix repeated openers in the text, before the voice.** "So" opened 72 sentences. Afterwards it is audio surgery. (lesson 16)
- **Transcribe every take against its words.** Names were read wrong, and one take said its text twice. (lesson 28)
- **Start on-screen words on the sound, not on the transcript.** Transcripts are 100 to 250 ms off. (lesson 31)
- **Put every cut on a whole frame.** 77 joins flashed one frame of the wrong scene. (lesson 60)
- **Never round a zoom.** Three decimals made slow pushes tick 4 px at a time. (lesson 61)
- **Draw nothing larger than its own pixels at 4K.** 136 uses in 85 scenes were enlarged, the worst 9.3×. (lesson 80)
- **Set the device scale on the browser session that captures.** If not, the film is drawn at 1080p and enlarged. (lesson 118)
- **Give the browser room for every tile.** Layers went missing for one frame in 35 scenes. (lesson 117)
- **Rebuild an app window as HTML. Never enlarge a recording of it.** It took two rounds of notes to get there. (lesson 72)
- **Count the camera's seconds on the drawn film.** Five cuts showed no camera and nobody noticed. (lesson 89)
- **Show one test, one still, one short stretch, and get a yes before the batch.** (lessons 152, 101, 138)
- **Change the source, never the face.** A retouch that judges scored higher was turned down at once. (lesson 95)
- **Put a sound only on something seen, and duck it under the voice.** (lessons 106, 108)
- **Check one scene of each kind on a rented GPU before the whole film.** The 3D icons flashed every other frame. (lesson 120)
- **Tag the colour inside the video stream.** If not, YouTube plays the film darker. (lesson 128)
- **Keep every source, script and mask on a list that every clean-up reads.** 32 GB of shots and masks once vanished. (lesson 148)
- **After any fix, run every check again on the file you deliver.** Sharper pictures made four frozen stretches. (lesson 132)

## Every rule, by step

### 1. History and facts — detail: `lessons-history-script-voice.md`

1. Plan for fifteen review cuts, so that a small note costs a small render.
2. Ask every setup question in one message, before anything paid.
3. Keep one running record of every note and every delivery.
4. Draw the scenes on an estimated clock before the real voice exists.
5. The project's own record is the raw material.

### 2. Chapters and script — detail: `lessons-history-script-voice.md`

6. Write the facts first, then the script, then have a second reader check every claim.
7. Name chapters as questions, and give the film one takeaway sentence.
8. The voice starts in the first second.
9. Stage the opening line word by word.
10. Every prompt on screen is real, word for word, and useful to the viewer.
11. Teach the method, not the first attempt.
12. Give the heart of the project the most time, with the real prompt beside every effect you name.
13. Explain a technical word the first time, with what it is good for.
14. Add a few do-and-don't beats from words already in the voice.
15. Use words a ten-year-old knows, said to a friend.
16. Vary how sentences start, before the text is voiced.
17. Give each paragraph a key and never rename it.
18. Keep what the voice reads apart from what the screen shows.
19. Say only numbers you can point to.
20. Cut in live clips only where each teaches something new, and introduce each with a spoken line.
21. Say nothing that expires, and credit anything reused.
22. If there is a sponsor, use only what its public pages say, and keep the section removable.
23. Announce chapters and slow down.
24. Hands-on parts need a real run behind them.

### 3. Voice — detail: `lessons-history-script-voice.md`

25. Voice one paragraph at a time, two takes each.
26. Use a plain clone with no style tag, write run-on text for it, and never swap it once approved.
27. Match the clone to a real recording: pauses, pitch, tone.
28. Transcribe every take against its text.
29. When one line changes, keep every later word where it was.
30. Cut a word out of finished sound only where there is a real gap.
31. Start on-screen words on the sound's onset.
32. Noise cleaners can eat the last word of a sentence.

### 4. Look and type — detail: `lessons-look-layout-motion.md`

33. Take the film's look from the project itself.
34. Titles: a small light line over a big bold one, on a plane in perspective.
35. Nothing under 28 px, except inside redrawn app windows.
36. One glass style for every caption box, copied from a real card of the project.
37. Round every nested picture, and clip its content to the corner.
38. Spoken numbers roll in and land on their word.
39. No "example", "replayed" or "redrawn" captions.
40. Never draw a company's logo.
41. Put a bright page in a window over a near-black stage.
42. Chapter cards move, and show something from the chapter.
43. Score 3D icons and close-up objects against a written rubric, and let the creator decide when to stop.
44. Bundle every font the film draws, with its licence.

### 5. Layout and composition — detail: `lessons-look-layout-motion.md`

45. Keep 5 % of the frame clear on every side.
46. Text goes beside a picture or under it, never across it, and no word is cut at an edge.
47. Show a design, a dialog or a page whole.
48. If more than half the frame is an empty window, zoom to the content.
49. At most two panes, and one full-frame demo at a time.
50. Give each half its full half.
51. Seat every small label on an object, and keep live-footage labels quiet.
52. Show nothing more than three times, and make B-roll new every time.
53. At least a quarter of the film is the real thing on screen; aim for three quarters.
54. Show what is named when it is named, and match the words, not just the mood.
55. No stray pointers, footers or second faces.
56. A quoted post enters from its top, author first, in whole sentences.

### 6. Motion, zooms, transitions — detail: `lessons-look-layout-motion.md`

57. Smooth, with no skipped frames and no overlaps, comes before any effect.
58. Every frame is a pure function of the film's time.
59. Cut by default. Soften only where the subject changes.
60. Every cut sits on a whole frame.
61. Never round scale or position to three decimals.
62. Text inside a slow zoom is painted once, at its largest size, and only moved.
63. One camera move at a time, in one straight direction.
64. Use few easing curves, and bring things in at 92 to 97 % of their size, never from zero.
65. Nothing sits half-shown, and words appear in reading order.
66. Fix clips that are not 60 fps by what is in them.
67. Every still gets a slow push, and no clip is shown longer than its footage.
68. A move ends with its content whole.
69. Motion blur: 4 samples over half of each 1/60 s, on moving frames only.
70. Generated pictures arrive through a fine scan, not a blurry one.
71. Emphasis turns on a window are small.

### 7. Typed prompts, code, agent windows — detail: `lessons-prompts-captures-camera-blender.md`

72. An app recorded inside a demo video is never sharp enough. Rebuild it as HTML.
73. Show only prompts, tool lines, files and prices the record holds.
74. Show the whole window with even space round it, then zoom for the line that matters.
75. Type like a person, and finish before the voice moves on.
76. Show prompt → result → prompt → result.
77. Hide private names, paths and files in every list and replay.
78. An app's browser pane loads the page at the pane's real width.
79. Cards hold three rows at most, and rings never cover what they point at.

### 8. Real captures and resolution — detail: `lessons-prompts-captures-camera-blender.md`

80. Nothing is drawn larger than its own pixels at 4K.
81. Test real detail, not a file's size.
82. Record a page again at a higher device scale instead of zooming the old take.
83. A browser caps any WebGL picture at 7680 × 4320, and leaves parts of a page undrawn above 4×.
84. Keep every recorder, script and original take, and record on a clock you step.
85. Enlarge generated stills only, with a faithful ×2, and compare.
86. Let a 3D page finish drawing before each capture, and wait for pages with a limit.
87. Read every second of a captured site before you use it.
88. Record the running app when its look is the system's own glass.

### 9. Camera: the creator's twin and real footage — detail: `lessons-prompts-captures-camera-blender.md`

89. Agree the camera's share early, and count it on the drawn film every cut.
90. One corner, one size, one look, never graded.
91. Do not zoom on the face.
92. Train the twin on real footage, not on a generated still.
93. Drive the camera with the film's own sound for that line.
94. Ask for the calmest expression, and end the box before a big grin.
95. Never retouch, warp or re-animate the creator's face, generated or real.
96. Play a clip forward, once, at its own speed.
97. Show whole sentences of 5 to 30 s, and watch what the hands count.
98. Check that the corner is free for the whole span, every 0.25 s.
99. Show a short reel of where new boxes land before you make the clips.

### 10. Blender — detail: `lessons-prompts-captures-camera-blender.md`

100. Check the real desk and its light before you build.
101. Send one still of every shot before any sequence renders.
102. Delete painted shadows and flat decals when a real-time scene comes into Blender.
103. Put the live page on the display frame by frame, and back up corners and masks like code.
104. Render every shot at 4K60, and again wherever a changed object shows.
105. Use real camera moves that start and end on the full page.

### 11. Sound effects — detail: `lessons-sound-render-checks-delivery.md`

106. Put effects only on things seen on screen, one sound per event.
107. Typing sounds like a keyboard and is heard.
108. Duck effects under the voice.
109. Keep them short and few.
110. Replace sounds that read as computer-made.

### 12. Music and mix — detail: `lessons-sound-render-checks-delivery.md`

111. Plan music chapter by chapter.
112. Change section on a pause in the voice, and never loop in one.
113. Music sits 18 LU under the voice, and 4 dB lower while someone speaks.
114. Judge effects against music in their own pitch range.
115. Mix to −14.0 LUFS, under −1.5 dBTP, in two linear passes.
116. Prove the voice did not move, and hear every paragraph in the exported file.

### 13. Render — detail: `lessons-sound-render-checks-delivery.md`

117. Give the browser room for every tile.
118. Set the device scale on the session that captures.
119. Wait for a frame to finish, and take odd ones again.
120. Test one scene of each kind on a rented GPU before the whole film.
121. Choose the graphics path with a test page, and split scenes by font.
122. Run few workers, set from the machine's real limits.
123. Encode every scene the same way, so it joins without encoding again.
124. Repair one bad frame without a render, and cut by frame count, not by time.
125. Anything a scene plays is part of its cache key.
126. Never render a scene before its code is final.
127. Keep every media key in one list, and stop the render when a picture is missing.
128. Tag the colour inside the stream, not only on the file.
129. Make long jobs resumable, and end each with a line that says so.
130. Upload in 300 MB parts with checksums, and stop jobs from a script file.

### 14. Checks — detail: `lessons-sound-render-checks-delivery.md`

131. Before a render, run the checks in this order.
132. After fixing one kind of fault, run every check again.
133. Compare each changed scene's joins with the last approved cut.
134. Read 2-second contact sheets yourself, then have two fresh watchers read stills 0.25 s apart of what changed.
135. Hunt mistakes with screenshots, and let the creator choose.
136. Judges are new, blind, given the creator's notes as their rubric, and shown the built video.
137. A better number never replaces showing the creator.
138. Send three short stretches of sound before mixing the film.

### 15. Delivery and YouTube — detail: `lessons-sound-render-checks-delivery.md`

139. Hand over the 4K file after every big step, with its version in the name.
140. Finish every check before you upload.
141. The first two lines of a description are the ones people see.
142. Take chapters from the paragraph starts of the final voice.
143. Cover words make people curious, and a cover is one whole picture with a natural face, real type and real logos.
144. Declare paid promotion, and say Yes to the AI label when a twin or a cloned voice says lines nobody recorded.
145. Make short cuts easy.

### 16. Several agents, one machine — detail: `lessons-sound-render-checks-delivery.md`

146. One owner per file, a written brief each, and short tasks with a status file.
147. Look at the machine before a heavy job, and take turns on the graphics card.
148. Keep a list that every clean-up reads.
149. A hand-over has six parts.
150. Keep working on what needs no decision.

### 17. Paid steps and permission — detail: `lessons-sound-render-checks-delivery.md`

151. Price first, with a hard stop, then run on a typed yes.
152. Test one, then make the batch.
153. Delete a rented machine and read it back as gone.
154. Ask before each download, upload, post and publish, and keep keys, ids and private briefs out of anything public.

## Detail Files

- `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/lessons-history-script-voice.md` — Saltmere in numbers; lessons 1–32 in full (history/facts, chapters/script, voice). Open with `muse.read` when gathering the record, writing, voicing or timing.
- `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/lessons-look-layout-motion.md` — lessons 33–71 in full (look/type, layout/composition, motion/zooms/transitions). Open when setting type or glass, composing scenes, or building movement.
- `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/lessons-prompts-captures-camera-blender.md` — lessons 72–105 in full (typed prompts/code/agent windows, captures/resolution, twin and real camera, Blender). Open for app-window rebuilds, page captures, camera placement or desk shots.
- `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/lessons-sound-render-checks-delivery.md` — lessons 106–154 in full (sound effects, music/mix, render, checks, delivery/YouTube, several agents, paid steps/permission). Open when mixing, rendering, checking, delivering, coordinating agents, or before any paid or external step.
- `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/lessons-saltmere-rounds.md` — what each review round changed, and the v4.14/v4.15 repairs step by step. Open only for provenance or to replay a similar repair; the binding rules are 1–154 above.
