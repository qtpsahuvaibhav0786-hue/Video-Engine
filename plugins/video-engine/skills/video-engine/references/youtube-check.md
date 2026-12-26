# The YouTube check

Every step from s03 to s13 ends with this check. It compares OUR work from this step with real YouTube videos on the same topic, before the user approves the step.

## How to do it
1. Read `02-benchmark.md`. Pick the 2 or 3 videos that are strongest at what this step makes. For sound, choose the ones with the best sound, not the most views.
2. Use the questions in this step's own "YouTube check" section.
3. For each question, look at the real video, transcript or frames. Use the notes in `02-benchmark.md` first, and open the video again when the notes do not answer the question.
4. Score OUR work:
   - **Behind:** theirs is clearly stronger
   - **Equal:** no real difference
   - **Better:** ours is clearly stronger, and you can say why
5. Mark each question **Must** (viewers would leave or lose trust) or **Nice**.
6. Fix every Must that is Behind, in your own step's file, then score again. Stop after 2 rounds and show the user what is left. Review steps (s04, s06, s12) report gaps instead of fixing them.
7. Show the user the result and wait for approval.

## How to look at a YouTube video
Use what is available, in this order:
1. An installed skill or tool for transcripts or video frames
2. `yt-dlp`, for title, views, chapters and captions only. Do not download the video itself.
3. A connected browser, for the page, chapters, most replayed moments and screenshots
4. Web search, for finding videos
5. Ask the user to paste a transcript or screenshots

Never guess what is in a video. For each finding, say how you know: transcript, frames, captions, page data, or told by the user. You cannot judge music or voice by ear, so give the user the exact moment to listen to.

## Be fair
- YouTube does not show other channels' click rate (CTR), watch time or retention. Never state or guess them. Use views, titles, thumbnails, hooks, comments and most replayed moments.
- Many views do not mean high quality. Compare a video's views with what that channel normally gets.
- Do not give our work "Better" to be kind. If everything is Better, check again.
- Rival videos are NOT fact sources. Facts still need original sources.

## Learn, do not copy
Take the principle, never the thing itself. No copied lines, jokes, shot sequences, thumbnails, music or graphics. If our version looks or sounds like theirs, change ours.

## Save as `yt-check/<step>.md` (for example `yt-check/s07.md`)
```
# YouTube check: <step name>
Compared with: <video links>    Checked on: <date>

| Question | Must/Nice | What they do (link with time) | What we do | Score | How I know | Fixed? |

## Our clear advantage: at least one thing we do better than all of them
## Still behind
## Too similar to theirs? (yes/no, and what was changed)
## Watch these yourself: up to 3 links with exact times, and what to look for
Approved by user: NO
```
Link to an exact moment by adding `&t=90s` to the video address (90 = seconds).

## The gate
The step is approved only when:
- no Must question is Behind, or the user has accepted it
- there is at least one clear advantage
- the user has said yes

In s04, and in s03 when the user brought their own script, gaps may stay open because the next steps fix them.

When approved, change the last line to `Approved by user: YES, <date>`. If the user wants changes, make them, check again and ask again. Do not give the words for the next chat before approval.

At the start of each step, look at the check file from the step before. If it is missing or not approved, tell the user and ask whether to go back or continue anyway.
