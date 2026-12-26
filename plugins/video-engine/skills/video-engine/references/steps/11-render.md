# Step 11: Rough cut, final render and technical check

Video folder: `videos/<video-name>/`. Follow the rules in `references/rules.md` and `references/youtube-check.md`.

Read `06-script-final.md`, `08-audio.md`, `09-edit-plan.md`, `10-timings.md` and `10-credits.md`. Use the files in `assets/`. If shots are missing, stop and list them.

**Second round:** if `12-review.md` says FAIL, fix only what it lists and render again.

**If a human editor makes the video:** ask the user to save the editor's files as `11-rough-cut.mp4` and later `11-final.mp4`. Do not render. Do the checks below on their files and write clear notes for the editor with times.

## 1. Check the tools
Check that `ffmpeg` runs. If a `video-edit-pipeline` skill is available, use it. Run render commands quietly (for example `-v error`), so logs do not fill the chat.

## 2. Rough cut
Make a small, fast version, `11-rough-cut.mp4`, with the real voice, all shots in place and temporary music. Compare its first 60 seconds and slowest minute with the rivals.

Show the user and wait for approval. Do not start the full render before that.

## 3. Final render
- `11-final.mp4`: H.264 with AAC audio, 1920x1080 unless the brief says otherwise, about -14 LUFS, peaks at or below -1 dB
- Music drops under the voice and rises in the gaps
- `11-captions.srt`: checked against the final script

## 4. Technical check
Save `11-tech-check.md`:
| Check | Result | Fixed? |
- Length, size, frame rate and sound (`ffprobe`)
- A still from every shot: spelling, cropping, wrong or missing pictures
- Black frames, frozen pictures, accidental silence, sudden loud sounds
- Voice and picture match all the way to the end
- Captions match the words and times
- Every asset used is in `10-credits.md`

Report anything unfinished honestly. Never call a missing shot done.

## YouTube check
Save `yt-check/s11.md`, once for the rough cut and once for the final. Questions:
- Is our first 60 seconds as hard to leave as theirs?
- Where is our slowest minute, and is it slower than theirs?
- Is our voice as clear over the music, on a phone speaker?
- Do captions, movement and sound feel as finished as theirs?

Look at stills and sound levels from our real file, not at the plan. Give the user up to 3 moments to compare. Ask the user to approve before giving the words for the next chat.

Next chat: `Use video-engine step 12 for <video-name>`
