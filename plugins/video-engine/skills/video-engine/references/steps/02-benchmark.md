# Step 2: YouTube benchmark

Video folder: `videos/<video-name>/`. Follow the rules in `references/rules.md` and `references/youtube-check.md`.

## Start
1. If the folder or `00-brief.md` does not exist, create it from the skill's `assets/00-brief.md`. Ask for the topic, audience, language and length, then fill in the brief. If `01-topic.md` exists, use it first.
2. If `02-benchmark.md` already exists, do not start again. Refresh the view counts, look for new videos since its date, fill any gaps, and keep the useful notes.
3. Check which ways of looking at YouTube work here (see `references/youtube-check.md`) and tell the user.

## Find the videos
Search with at least 4 different phrases a real viewer would type. Choose 5 to 7:
- 3 or more on the same topic, in the brief's language where possible
- at least 1 in our format (for example faceless)
- at least 1 published in the last 3 months, if there is one
- 1 with outstanding quality, even if the topic is only close

If a `yt-viral` skill is available, use it. If there are fewer than 3 videos on the topic, say so and use the closest topics.

Show the list and ask the user to add or remove videos before studying them.

## Study each one
- **Page:** title, thumbnail idea, views, channel's usual views, date, length, chapters
- **Hook:** what is said and shown in the first 15 and 30 seconds
- **Structure:** sections in order, and where the pace changes
- **Visuals:** style, how often the picture changes, best visual idea
- **Sound:** voice pace, where music changes, repeated sounds, silence
- **Replayed moments:** the peaks, if YouTube shows them. Treat them as hints.
- **Comments:** what viewers praise, dispute or ask for

Describe in your own words. Do not paste transcripts.

## Save as `02-benchmark.md`
```
# YouTube benchmark: <topic>
Checked on: <date>    Method: <how the videos were studied, and what could not be checked>

## Videos
| No. | Video (link) | Channel | Views | Length | Published | Format | Strongest at |

## Notes for each video
## What the good ones share
## What all of them miss: our opening
## What viewers ask for in comments
## Our targets
| Area | Target to equal or beat | Set by |
```
Targets cover: hook, structure, facts and sources, visuals, sound, title and thumbnail, Shorts.

## Title and thumbnail idea
Decide the promise before the script is written. Save `02-packaging.md`:
```
Promise to the viewer, in one sentence:
| Working title (60 characters or fewer) | Thumbnail picture | Thumbnail words (4 or fewer) | How it differs from the rivals |
Recommended:
What the script MUST deliver to keep this promise:
```
Give 3 options. If a `yt-package` skill is available, use it. The final wording is chosen in step 12.

## Finish
Give the user the 3 most useful moments to watch, with links and times. Ask them to approve the video list, the targets, and one title and thumbnail idea. Add `Approved by user: YES, <date>` at the end of the file.

Next chat: `Use video-engine step 3 for <video-name>`
