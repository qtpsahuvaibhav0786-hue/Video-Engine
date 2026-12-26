---
name: video-engine
description: Runs a 14-step YouTube explainer workflow, one step per chat, checked against rival videos. Use for "video-engine step 3 for my-video", "next step", or "where am I with my-video".
---
# Video Engine

Makes a YouTube explainer video in 14 steps. Each step runs in its own chat, saves files, is compared with real YouTube videos on the same topic, and waits for the user's approval.

## 1. Work out the step and the video
The user names a step (number or name) and a video, for example "video-engine step 4 for china-gold".

| Step | Name | Instructions |
|---|---|---|
| 1 | topic | references/steps/01-topic.md |
| 2 | benchmark | references/steps/02-benchmark.md |
| 3 | script | references/steps/03-script.md |
| 4 | review | references/steps/04-review.md |
| 5 | revise | references/steps/05-revise.md |
| 6 | verify | references/steps/06-verify.md |
| 7 | storyboard | references/steps/07-storyboard.md |
| 8 | audio | references/steps/08-audio.md |
| 9 | direct | references/steps/09-direct.md |
| 10 | assets | references/steps/10-assets.md |
| 11 | render | references/steps/11-render.md |
| 12 | publish | references/steps/12-publish.md |
| 13 | shorts | references/steps/13-shorts.md |
| 14 | improve | references/steps/14-improve.md |

- **No step named:** look at the files and approvals in the video's folder, say which step is next, and ask whether to start it.
- **New video, no topic:** step 1. **New video with a topic:** step 2.
- **"Where am I?":** list what is done, what is approved, and the next step. Change nothing.

## 2. Find the project folder
The project folder holds `videos/<video-name>/`, `lessons.md` and `ideas/`. It is NOT this skill's folder: never save the user's work inside the skill.

Chats share nothing except these files, so settle this before starting. Use the first that fits:
1. **A folder on the user's computer:** the current folder, or a connected folder, that contains `videos/`. Work there.
2. **A git repository attached to this chat:** pull the latest version first. After the user approves the step, show which files will be saved and ask before the first commit and push of this chat. Never commit video, audio or large image files. Say where they are kept instead.
3. **Neither:** the files made here will not be visible in the next chat. Tell the user this at the start. Ask them to attach the project zip from the last step. At the end, send the whole video folder as `<video-name>-project.zip` and tell them to attach it to the next chat. Send large media as separate files.

If `videos/` does not exist, ask where to create it.

## 3. Do the step
1. Read `references/rules.md` and `references/youtube-check.md`. They apply to every step.
2. Read the instructions for THIS step only, then follow them completely.
3. Do one step per chat. Do not continue into the next step, even if it looks quick: a fresh chat gives an honest review.
4. In these files, "main folder" means the project folder, and `assets/00-brief.md` is the empty brief inside this skill. `assets/` inside a video folder is for that video's own media.

## 4. Finish
Show the result and the YouTube comparison, and ask "Do you approve this step?". Only after a yes, mark it approved and give the exact words for the next chat, for example:

> Use video-engine step 5 for china-gold
