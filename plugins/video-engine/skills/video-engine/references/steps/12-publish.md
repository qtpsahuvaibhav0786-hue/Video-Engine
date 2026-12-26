# Step 12: Final review and upload details

Video folder: `videos/<video-name>/`. Follow the rules in `references/rules.md` and `references/youtube-check.md`.

Read `00-brief.md`, `06-script-final.md`, `09-edit-plan.md`, `11-captions.srt` and `10-credits.md`. Read `02-packaging.md` and `11-tech-check.md` too, and `lessons.md` in the main folder if it exists. Inspect `11-final.mp4`. If a file other than the video or script is missing, note it and continue.

## Part A: review the finished video
You cannot watch it like a person, so check it by evidence:
1. `ffprobe`: length, resolution, sound track.
2. Stills: one every 5 seconds, and one per second for the first 15 seconds. Look at every still.
3. Speech: compare the transcript or captions with the final script. Make a transcript if a tool is available.
4. Sound: loudness, peaks, long silences.
5. Facts that change with time (prices, court cases, office holders): check them again today, and search for news since the script was locked. Save the full, updated list of sources as `12-sources.md`.
6. Licences: is everything in `10-credits.md` cleared?
7. YouTube check, in two parts, saved as `yt-check/s12.md`. First search again for new videos on the topic since the benchmark date.
   - **Finished video:** compare hook, pace, visuals, sound, facts and ending with the 2 best rivals. Are we Behind on any Must?
   - **Copy risk:** does any shot, line, graphic or music come too close to a rival's?

Save `12-review.md`:
```
RESULT: PASS or FAIL
| Time | Problem | Must fix? | How to fix |
## Not checked by me: the user must watch for
```
A Must that is Behind means FAIL unless the user accepts it. Always ask the user to watch the full video once with sound, then the best rival's first minute, before uploading.
If FAIL, stop here. Next chat: `Use video-engine step 11 for <video-name>`, then this step again. If a picture, clip or voice must be made again, use `Use video-engine step 10 for <video-name>` first.

## Part B: upload details (only after PASS)
Use the `yt-package`, `yt-seo` and `yt-chapters` skills if available. Save `12-publish.md` with a block ready to copy for each platform in the brief:

**YouTube**
- 3 title options, 60 characters or fewer, one recommended, starting from `02-packaging.md`
- Thumbnail: 3 ideas, each with picture, text of 4 words or fewer, and an AI prompt
- Description: the first two lines sell the video, then summary, chapters, key links from `12-sources.md`, credits
- Chapters from REAL times in the finished video: start at 0:00, at least 3, each 10 seconds or longer
- Tags, 3 hashtags, category, language, playlist, pinned comment, end screen idea
- Whether to declare altered or synthetic content, and why

**Facebook**
- Title, short post with the hook first, question for comments, up to 3 hashtags

**Other platforms in the brief** (such as Instagram, LinkedIn or X)
- A post written for that platform, not a copy of the YouTube text

**Compare the packaging too:** list the titles and thumbnails a viewer would see beside ours in search. Ours must be clear at phone size, different from theirs, and true to the video. Add the result to `yt-check/s12.md`.

Then add an upload checklist, a suggested posting order, and what to check after 24 hours and 7 days. Promise nothing the video does not deliver. Do not upload.

Ask the user to approve the upload details before giving the words for the next chat.

Next chat: `Use video-engine step 13 for <video-name>`
