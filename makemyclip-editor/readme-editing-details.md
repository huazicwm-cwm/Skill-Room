# MakeMyClip Editor — editing details (upstream Q&A)

Answers describe v0.7.1 (December 2026); installed package is 0.7.7. Upstream `npx` install/run routes mentioned below are superseded on this machine by the local rule in `SKILL.md` (direct `node …/dist/cli.js`, no `npx -y`, system FFmpeg, copied素材, whisper not installed). Open for exact caption styles/fonts and limits, preset/recipe/hook/name-tag/end-card rules, platform-target values and warnings, J/L-cut and blurred-fill rules, short layouts, pro-editor export refusals, and the 0.7.1 export-quality change. Day-to-day commands also live in `references/` (timeline, captions, presets, delivery, effects, file-edits).

Choose a layout when you make the short. The default is **Crop**.

```bash
clip timeline short full-view clip_ec2f047d 1400 1478 --layout blur
clip timeline short interview clip_ec2f047d 1400 1478 --layout split --bottom camera-b.mp4 --offset 0.5
```

**Blurred fill** keeps the whole picture visible over a blurred copy. **Split screen** puts the speaker on top and a second recording below, each filling half the frame. The top video supplies audio and captions. Both follow the same cuts. If the top video is at 12 seconds, an offset of `0.5` shows 12.5 seconds of the bottom video. The default offset is zero. The second video must cover every selected moment, including the padding around words. Use MP4 to keep both pictures.

In `clip ui`, select words in a clip's transcript and choose a layout. For **Split screen**, import a second recording and select it under **Bottom video**. Adjust **Offset (s)** if the cameras started at different times. Press **Make short** to open the short in a tab next to main. **Export all shorts** renders every one.

---

## Questions people ask

Answers describe v0.7.1 (December 2026).

### How do I edit a video with Claude Code?

Install the MakeMyClip Editor skill with `npx skills add MakeMyClip/editor`, then ask Claude Code in plain words, for example "cut the pauses out of talk.mp4 and add captions." The skill runs the `clip` CLI through `npx`, edits a timeline document in a local workspace folder, and renders with FFmpeg on your machine. Every edit can be undone.

### Is there an iMovie or CapCut for Claude?

MakeMyClip Editor is built for that job: an open-source video editor that Claude drives through a Claude Code skill or an MCP server, with a browser timeline (`clip ui`) where you can watch and take over. It covers everyday edits (trim, join, transitions, titles, captions, silence removal) but isn't a full desktop editor; for finishing, it exports to Final Cut Pro, DaVinci Resolve or Premiere Pro.

### Is there an MCP server for video editing?

Yes. `npx -y @makemyclip/editor mcp` starts MakeMyClip Editor's local MCP server over stdio for Claude Desktop, Cursor, or any MCP client. Its tools show the timeline, edit it (add media, trim, split, remove silence, cut words, remove retakes, caption speech in a ready style, reframe to 9:16, set loudness, set a platform target, make shorts, transitions, J- and L-cuts, zoom presets, name tags, hook titles, end cards, starter recipes), list caption fonts, check the cuts, transcribe, undo, redo, and export to mp4, FCPXML or Premiere XML. Media stays in one workspace folder, and no API key is needed.

### How do I remove silence from a video automatically?

With MakeMyClip Editor, add the recording to a timeline and run `clip timeline silence <clipId>`, or ask Claude to "cut the pauses." It finds the quiet stretches with FFmpeg, keeps the speech as back-to-back clips, and lands as one undoable edit. `--sensitivity` (0–1) sets how much it cuts, and `--dry-run` lists what it would remove before changing anything.

### Can I edit a video by its transcript offline?

Yes. MakeMyClip Editor transcribes with whisper.cpp on your machine; install it and point `MAKEMYCLIP_WHISPER_MODEL` at a model file. `clip timeline transcribe` returns each word with its time, `cut-words` removes a range of words, and `remove-retakes` cuts the earlier take of each phrase said twice. Nothing is uploaded. Whisper tends to leave out filler words like "um," so the transcript doesn't find them.

### Can Claude add captions or subtitles to a video?

Yes. After transcription, MakeMyClip Editor's `clip timeline captions` (or the UI's Captions button) puts captions timed to the words on a track above the video, and export burns them in. Captions come as short phrases or one word at a time, with your choice of size, color, position, and background. On a vertical canvas they sit above the bottom quarter, clear of the Shorts, Reels and TikTok buttons, and a line is never wider than fits at its font size. Non-Latin scripts use an installed font that has the glyphs. In the Premiere export, captions become `.srt` files. On Linux, the bundled FFmpeg can't draw text, so set `MAKEMYCLIP_FFMPEG_PATH` to an FFmpeg built with libfreetype and libharfbuzz.

### Can Claude add TikTok-style captions that highlight each word?

Yes. In MakeMyClip Editor, `clip timeline captions --style word-highlight` (or `caption_speech` with `style` from chat) captions the transcribed speech in white capitals, up to 3 words a line, and turns the spoken word yellow. `sentence-highlight` does the same in sentence case, a little larger, so most captions hold two words. `word-box` puts the spoken word on a purple box, `one-word` shows one big word at a time that pops in, `bold-yellow` sets outlined yellow words with no box, and `clean-box` sets calmer white subtitles on a dark box. Other flags override a style, such as `--color`, `--words`, `--outline` and `--uppercase`. The word highlight works in Latin, Greek, Cyrillic, Armenian, Georgian, Chinese, Japanese and Korean; other scripts get the whole line without the highlight. Past 300 highlighted words over one clip (about 2 minutes of speech), export draws that clip's captions whole and says so; `clip timeline split` on a long clip keeps the highlight. Highlights, pop-ins, outlines and shadows render in the mp4; the Final Cut Pro, Resolve and Premiere exports carry the words without them.

### Can I caption a video in my own font?

Yes. MakeMyClip Editor draws captions and text in any font family installed on your computer: `--font-family Montserrat --font-weight 900` on `clip timeline captions` or `clip timeline add-text` (`fontFamily` and `fontWeight` from chat). `clip fonts` lists four free fonts that suit captions (Montserrat, Noto Sans, Poppins and Anton), whether each is installed, and where to get it. The editor never downloads a font. Install a font's static files: variable fonts are skipped, since FFmpeg draws them at their default weight only. A family that isn't installed, or has no glyphs for the text, falls back to a system font, bold from weight 600 up, and the reply's warnings say so.

### Can Claude add punch-ins and zooms to a talking-head video?

Yes. MakeMyClip Editor's `clip timeline preset punch-in 3.1 6.0` (or the `apply_preset` verb from chat) cuts to a tighter frame for that stretch and back. `push-in` zooms in slowly, then cuts back to wide, and `pull-back` cuts in tight, then zooms out. Each cut moves into a pause the audio shows within 0.5 s, and the warnings name any cut that found none. `--scale` sets how tight, and `clip timeline presets` says when each fits. Each preset is one edit that `undo` reverses. The range must lie on one recording. Zooms render in the mp4; the Final Cut Pro, Resolve and Premiere export refuses them for now and names the fix.

### Can Claude add a name tag and an end card to a video?

Yes. MakeMyClip Editor's `clip timeline preset name-tag 0 2.5 --name "<name>" --role "<role>"` (or the `apply_preset` verb from chat) shows the name in white and the role in yellow, each on a dark box, just above the caption line, for that stretch. `clip timeline preset end-card <end> <end+3> --name "<name>" --handle "<@handle>" --cta "<call to action>"` adds a dark full-frame card after the picture, with the lines centered; `<end>` is where the picture ends (`durationSec` in `clip timeline show`). The card has no sound and makes the video longer. The name is required, and the agent takes every line from you instead of making one up. Lines use Montserrat where it's installed, else the system bold, or the font `--font-family` names. A line too wide is drawn smaller, and a line no installed font can draw is refused. Cards are placed in pixels and don't move with later cuts or a reframe, so add them once the cutting is done. Each card is one edit that `undo` reverses.

### Can Claude put a hook title over the first seconds of a short?

Yes. MakeMyClip Editor's `clip timeline preset hook-title 0 3 --text "<your hook>"` (or the `apply_preset` verb from chat) shows the hook in big white capitals with a black outline at the top of the frame, below the top bar Shorts, Reels and TikTok draw there, for that stretch. `hook-card` shows it in yellow capitals on dark boxes, centered a little above the middle. The text wraps into up to three balanced lines, and a line break in it sets where a line ends; a hook too long for three lines is drawn smaller, and the warnings say so. The hook title sits at the top and the hook card above where a name tag goes when the frame has room for both, so a hook, a name tag and the captions can show at once; the warnings name other text a hook meets, such as one-word captions under a hook card. The text is required, and the agent takes it from you instead of writing one; the editor doesn't pick or score hooks. Lines use Montserrat where it's installed, else the system bold, or the font `--font-family` names. Like cards, hooks are placed in pixels and don't move with later cuts or a reframe. Each hook is one edit that `undo` reverses.

### Can Claude add captions, zooms and an end card in one step?

Yes. MakeMyClip Editor's starter recipes lay several presets as one edit. `clip timeline recipe talking-head --hook 0.3-2.9 --key 6.8-9.4 --tag 3.1-6.2 --end-card 3 --name "Alex Rivera"` (or the `apply_recipe` verb from chat) puts a slow push-in on the hook, a punch-in on the key line, bold yellow captions, a name tag and a 3 s end card on a transcribed video, and one `undo` takes it all back. `clip timeline presets` lists the recipes, and `clip timeline presets <recipe>` shows the steps and inputs for a specific recipe. Choose the timeline ranges and supply the card text and duration. The recipe replaces existing captions on the default caption track.

### Can it cut Shorts or Reels out of a podcast?

Yes. Transcribe the recording, then `clip timeline short best-1 <clipId> <fromWord> <toWord>` (or the `make_short` verb from chat) turns that range of words into a vertical short on a timeline of its own: 9:16, filling the frame, captioned, normalized to -14 LUFS, with the silence and retake cuts already made on the recording. Make as many as you like; the long cut stays untouched, and each short exports on its own. You or the agent pick the moments: nothing scores highlights for you, and nothing is uploaded.

### How do I make one video ready for TikTok, Reels, Shorts and YouTube?

Run MakeMyClip Editor's `clip timeline target <tiktok|reels|shorts|youtube>` (or the `set_target` verb from chat) once the cutting is done. It sets what that platform asks for in one edit that `undo` reverses:

- **TikTok, Reels and Shorts:** a 1080x1920 canvas, with a picture of another shape cropped to fill it; `--x` picks the part that shows.
- **YouTube:** 1920x1080 with blurred fill: a picture of another shape is shown whole over a blurred, darkened copy of itself instead of bars.
- **Frame rate:** the recorded one for YouTube and Shorts; Reels raises anything slower than 30 fps to 30 (29.97 counts as 30); TikTok's is left as it is. The rate stays as it is, with a warning, when a source's rate is unknown, the sources disagree, a clip would last about a frame or less at the lower rate, or export would drop a still image at it.
- **Loudness:** -14 LUFS for all four. No platform publishes a level, so this is the editor's own.

Clips with a fit or zoom of their own keep it. A clip with a moving zoom that takes its fit from the canvas stops `target youtube`, and the error gives the `framing` command that fixes it. Set the target before making captions, which are placed for the canvas they're made on. For a vertical and a YouTube version of one edit, export after `target tiktok`, then run `target youtube`, make the captions again and export again.

It warns when the video runs past what a platform takes: 60 minutes on TikTok, 3 minutes for a Short, 20 minutes on Reels and 12 hours on YouTube. It also warns past 3 minutes on Reels, which Instagram does not recommend to new audiences, and past 15 minutes on YouTube, which needs a verified account. `clip timeline targets youtube` lists each value with the platform page it comes from.

### Can Claude make J-cuts and L-cuts?

Yes. In MakeMyClip Editor, `clip timeline split-edit <clipId> L` (or the `split_edit` verb from chat), run on the clip after a cut, brings that clip's picture in while the outgoing voice finishes; `J` starts its sound under the outgoing picture instead. With transcripts, the picture cut is timed to the speech: an L-cut's picture comes in just before the outgoing clip's last phrase, and a J-cut's picture cuts at the first pause in the incoming speech. Without a transcript it uses 0.5 s and says so, and `--offset` or `--word` sets the timing yourself. Each is one edit that `undo` reverses, and `none` makes the cut straight again. Split edits render in the mp4; the Final Cut Pro, Resolve and Premiere export refuses them for now, and the browser UI doesn't show them yet.

### How do I turn a vertical phone video into a YouTube video without black bars?

Use blurred fill. MakeMyClip Editor's `clip timeline reframe 16:9 --fit blur` (or the `reframe` verb with `fit: blur` from chat) shows the whole phone video in the middle of a 16:9 frame, over a blurred, darkened copy of itself that fills the sides. It works the other way too: `clip timeline reframe 9:16 --fit blur` puts a landscape clip in a Short, Reel or TikTok without cropping it. `clip timeline framing <clipId> --fit blur` sets it on one clip, and `--scale`, `--x` and `--y` zoom and place the sharp picture over the blur. Check it with `clip timeline frame <sec>`. A moving zoom needs the picture to fill the frame, so a push-in or pull-back crops its own stretch. Blurred fill renders in the mp4; the Final Cut Pro, Resolve and Premiere export refuses it for now and names the fix.

### Can I finish an AI edit in DaVinci Resolve, Premiere Pro or Final Cut Pro?

Yes. MakeMyClip Editor's `clip timeline export cut.fcpxml` writes FCPXML 1.10 for Final Cut Pro, and `clip timeline export cut.xml` writes Final Cut Pro 7 XML for Premiere Pro and DaVinci Resolve. Both keep the cuts, gaps, fades, volume, and cross dissolves, and point at your original files by path. Anything the format can't hold (speed, color adjustments, chroma key, a reframe's fill, zoom or position) is refused with the fix to make. For Resolve, the [DaVinci Resolve guide](https://github.com/MakeMyClip/editor/blob/main/docs/integrations/davinci-resolve.md) shows how to import it.

### Does cutting a video into many clips lower its quality?

Not in MakeMyClip Editor 0.7.1 and later. `clip timeline export` joins the clips losslessly and encodes the picture (H.264) and the sound (AAC at 192 kbps) once, in its last step, so a recording cut into many clips looks and sounds like the same recording exported whole. Before 0.7.1, every join encoded everything joined so far again, which wore down the sound most in edits with many cuts. Each hard cut still fades the sound out and in over 8 ms so it can't click, and an export with many cuts needs more free temporary disk while it renders.

### How does MakeMyClip Editor compare to Descript?

Descript is a hosted, closed-source editor with its own AI agent, transcript editing, and paid plans. MakeMyClip Editor is MIT-licensed and local: your agent (Claude Code, Claude Desktop, or another MCP client) edits a timeline file on your machine with FFmpeg and whisper.cpp, and the cut exports to Final Cut Pro, Resolve, or Premiere. Descript offers a richer editing app, collaboration, and AI voice features.

### How does MakeMyClip Editor compare to auto-editor?

auto-editor is a mature open-source command-line tool that cuts silence or motion, edits by word with local transcription, and exports to Premiere, Resolve, and Final Cut Pro. MakeMyClip Editor covers the same talking-head cleanup but keeps the edit as a timeline document that an agent (via the skill or MCP) and a person (in the browser UI) share, with undo for every step and a check that flags cuts that may clip a word.

---
