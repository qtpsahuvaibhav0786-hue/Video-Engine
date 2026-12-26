# Video Engine

A Claude skill for making YouTube explainer videos in 14 steps. Each step runs in its own chat, compares the work with real YouTube videos on the same topic, and waits for your approval.

## Install

### Claude app
1. Open **Customize > Plugins**.
2. Under **Personal plugins**, choose **+ > Add marketplace > Add from a repository**.
3. Enter `qtpsahuvaibhav0786-hue/Video-Engine`.
4. Install **video-engine**.

Menu names can change, and a work account may need an admin to allow it.

### Claude Code (terminal)
```
claude plugin marketplace add qtpsahuvaibhav0786-hue/Video-Engine
claude plugin install video-engine@video-engine-marketplace
```

### Without a marketplace
Download [`downloads/video-engine.skill`](downloads/video-engine.skill) and upload it as a skill in the Claude app, if your account allows it.

## Use
Open a **new chat for each step** and type the step number and a short video name:

> Use video-engine step 2 for china-gold

| Step | Name | What you get | You decide |
|---|---|---|---|
| 1 | topic | 3 topic ideas with gaps on YouTube | Which topic |
| 2 | benchmark | Brief, rival videos, title and thumbnail idea | Which promise to make |
| 3 | script | Script with sources | Is this the right story? |
| 4 | review | Comments as Content Manager and Movie Director | Which comments to keep |
| 5 | revise | Improved script | Any conflicting comments |
| 6 | verify | Every fix checked | **Lock the script** |
| 7 | storyboard | Every shot planned | Visual style |
| 8 | audio | Voice, music and sound plan | Voice and mood |
| 9 | direct | Editor and music director review | **Lock the edit plan** |
| 10 | assets | Voiceover, visuals, music, licences | Costs, voice test, look test |
| 11 | render | Rough cut, final video, captions, technical check | Rough cut, final cut |
| 12 | publish | Final review, YouTube and Facebook details | **Watch it all, then upload** |
| 13 | shorts | Shorts and Reels | Which moments |
| 14 | improve | Improvements after upload, lessons for the next video | Which change to make |

- Topic already chosen? Start at step 2.
- Script already written? Start at step 2, say so in the brief, and step 3 brings it in without rewriting it.
- Lost? Ask: "Where am I with china-gold?"

## Working as a team
The next step can only continue if it can see the files from the last one. This repository holds the skill, **not** your videos.

- Keep each video in one shared place, `videos/<video-name>/`: a shared folder that everyone connects, or a separate **private** repository for video projects.
- Only one person works on a step at a time. Finish and approve it before handing over.
- Write reviewer comments in `videos/<video-name>/editor-comments.md` before step 4.
- No shared place? Claude gives you a project zip after each step. Send it to the next person, who attaches it to their chat.
- Keep video, audio and other large files out of git.

## What you need
- Web access in Claude, so it can look at YouTube
- `ffmpeg` for steps 11 to 13
- Your own voice, image, video or music tools for step 10. Some cost money, and Claude asks first.

## What Claude cannot do here
- Watch or listen like a person. It uses transcripts, still frames, page data and sound levels. You judge music, voice and feeling.
- See rival videos' click rate or watch time. YouTube keeps those private.
- Upload for you. It prepares the files and text, and you post them.

## Change the skill
Files are in `plugins/video-engine/skills/video-engine/`:

| File | What it controls |
|---|---|
| `SKILL.md` | How a step is chosen and where files are kept |
| `references/rules.md` | Channel style, and rules for every step |
| `references/youtube-check.md` | How work is compared with YouTube |
| `references/steps/` | One file per step |
| `assets/00-brief.md` | The empty video brief |

**Using it for another channel?** Change the "Channel" part of `references/rules.md` first.

After a change, raise `version` in `plugins/video-engine/.claude-plugin/plugin.json`, then commit and push. Teammates update the plugin in Claude. The copy in `downloads/` does not update by itself: to refresh it, zip the `skills/video-engine` folder and rename the zip to `video-engine.skill`.
