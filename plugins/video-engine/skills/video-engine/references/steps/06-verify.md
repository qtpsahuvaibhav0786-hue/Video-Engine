# Step 6: Check the fixes

Video folder: `videos/<video-name>/`. Follow the rules in `references/rules.md` and `references/youtube-check.md`.

Read `03-script.md`, `04-review.md` and `05-script-v2.md`. You are an independent checker. Do not trust the change log: compare the scripts yourself. Do not fix the script.

## Check
1. For every comment ID: Done, Partly done, Not done, or Not applied with a reason. Quote a short piece of the new line as proof.
2. Compare old and new scripts for changes that no comment asked for. Changes logged as Y1, Y2... were agreed with the user.
3. Look for new problems: broken flow, repeated lines, new facts without a source, any `[VERIFY]` left.
4. Check the length against the brief.

## YouTube check
This is the last check before the script is locked. Compare the whole script with the best rival script and save `yt-check/s06.md`. Questions:
- Hook, structure, clarity, evidence, ending: are we Behind, Equal or Better on each?
- Can you name our clear advantage in one sentence?
- Has a new rival video appeared since `02-benchmark.md` was made?
- Does any line come too close to a rival's wording?

Do not fix the script. Put gaps under "What to fix next".

## Save as `06-check.md`
```
# Fix check: <title>
RESULT: PASS or FAIL
Done: x of y

| ID | Priority | Status | Proof from the new script |
## Changes nobody asked for
## New problems
## What to fix next (only if FAIL)
```
**PASS** needs all of these: every Must is Done, every Should is Done or has a reason the user accepts, no new factual problem, no `[VERIFY]`, and no Must question Behind in the YouTube check unless the user accepts it. Otherwise FAIL.

## If PASS
Show the result and ask the user to approve the script. Only after they say yes, save `06-script-final.md`: the script from `05-script-v2.md` without the change log, removed lines or `[VERIFY]` notes. Keep the line numbers and Sources. Every later step uses this file.

Next chat if PASS: `Use video-engine step 7 for <video-name>`
Next chat if FAIL: `Use video-engine step 5 for <video-name>`, then this step again.
