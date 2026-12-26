# Step 5: Revise the script

Video folder: `videos/<video-name>/`. Follow the rules in `references/rules.md` and `references/youtube-check.md`.

Read `03-script.md` and `04-review.md`.

**Second round:** if `06-check.md` exists and says FAIL, start from the existing `05-script-v2.md` instead of `03-script.md`, and fix only the items the check lists as not done, partly done or new problems. Copy the existing file to `old/` first.

## Do
1. If "Conflicts for the user to decide" has open items, ask about them first.
2. Apply every Must and Should comment. Apply Could comments when they help.
3. Change only what a comment asks for. Leave everything else word for word.
4. Keep line numbers stable. New lines get a letter (S2.3a). For a removed line write `[S2.4] (removed, R7)`.
5. If a comment cannot be followed, do not skip it silently. Give the reason in the log.
6. Any new fact needs a source in the Sources table.
7. Recount words and estimated length.

## Save as `05-script-v2.md`
The complete script in the same format as `03-script.md`, with only the chosen hook in place, then:
```
## Change log
| Comment | Line | What changed | Status (Applied / Not applied: reason) |
```
Every comment ID from `04-review.md` must appear in this log. Changes from the YouTube check are logged as Y1, Y2...

## YouTube check
Compare with `02-benchmark.md` and save `yt-check/s05.md`. Questions:
- Is every comment with Source = YouTube now closed?
- Did any change make the hook or pace weaker than the rivals'?
- Is our version still clearly our own?

Suggest any extra change to the user first. Make it only if they agree, and log it.

Ask the user to approve before giving the words for the next chat.

Next chat: `Use video-engine step 6 for <video-name>`
