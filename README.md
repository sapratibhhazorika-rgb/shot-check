# Shot Check

**Ten checks to run before you spend credits on an AI video shot. Tested on real clips, by a film editor.**

Shot Check is a free agent skill. Give it your scene, your shot list or your video prompt. It runs ten checks, tells you what to fix, and hands back the fixed prompt. It makes no video and spends no credits.

Every check comes from a test, with the count: "2 of 3", "5 of 5", "one take". The tests that failed are in the log too.

Install it in one line, for Claude Code, Codex, Cursor, Gemini CLI and other agents:

```bash
npx skills add sapratibhhazorika-rgb/shot-check
```

<p>
  <img src="assets/96-seconds-made-36-in-the-film.png" width="300" alt="I made 96 seconds of AI video. My film is 36.">
  <img src="assets/3-things-seedance-did.png" width="300" alt="3 things Seedance 2.5 did that I did not ask for.">
</p>

## What you get back

You give it this:

> A woman waits on a night train. A man sits down across from her and grins. She blinks slowly and looks away. Medium shot. 15 seconds. Seedance 2.5.

An example of the answer:

| Check | Result | What to change |
|---|---|---|
| 1. The cut comes first | Fix | No cut plan. How long is this beat in the finished scene? |
| 4. The place picture sets the camera | Fix | One train picture for two angles. Make a second still from his side |
| 5. Size words come out wider | Fix | "Medium shot" came out wider in 5 takes of 5. Say what the frame holds |
| 6. Write how a small action ends | Fix | "Blinks slowly" has no end. Add: "then her eyes open and move to the window" |
| 9. A camera move for every shot | Fix | No camera move is written. Write the move, its speed and where it ends |

Then it gives you the fixed prompt, and a short list of what it could not check.

## The ten checks

| # | Check | What the test showed |
|---|---|---|
| 1 | The cut comes first | 96 seconds made, 36 in the film. Only 38% reached the cut |
| 2 | Ask the pace | A 5-second beat was first made as 15 seconds. 290 credits |
| 3 | A still for every shot, before any video | A wrong frame cost 20 credits in stills. In video: 400 |
| 4 | The place picture sets the camera | 3 of 3 clips copied its camera |
| 5 | Size words come out wider | A medium shot came out one size wider, 5 takes of 5 |
| 6 | Write how a small action ends | "One slow blink" shut the eyes for over a second, 2 takes of 4 |
| 7 | One face for each line | An actor held one grin for 93% of his lines |
| 8 | Name the cut inside the move | The model cut on the move 1 time in 15. Named: 2 of 3 |
| 9 | A camera move for every shot | Four shots with no move. The scene felt flat. 200 credits |
| 10 | Five layers of sound | Three layers felt passive. The place and the crowd were missing |

The full log, with what was measured and which fixes are tested: [TESTS.md](TESTS.md).

## Install

With the skills CLI. It works with Claude Code, Codex, Cursor, Gemini CLI and others:

```bash
npx skills add sapratibhhazorika-rgb/shot-check
```

In Claude Code, as a plugin (Claude Code 2.1.275 or later):

```
/plugin install shot-check --marketplace sapratibhhazorika-rgb/shot-check
```

By hand: copy the folder `skills/shot-check` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

In the Claude app: zip the folder `skills/shot-check` and add it as a skill.

Then ask: **"Run a shot check on this."**

If Shot Check saved you credits, a star on this page helps other editors find it.

## Honest limits

- Most tests were one take. Read "one take" as "it worked once".
- The model was Seedance 2.5, at 480p drafts. Another model may behave in another way.
- Three fixes are not tested yet, or only partly. The log says which.
- This is a check. It does not write your shot list, direct your actors or quote your credits.

## Who made this

I am Sapratibh (Ron) Hazorika, a film and video editor in Mumbai. For 10+ years I have cut film trailers and promos. Now I test AI video the way an editor would: same shot, one line changed, then I measure what comes back. I post the numbers, the ones that fail too.

- LinkedIn: https://www.linkedin.com/in/sapratibh-hazorika-7b5272164/
- Picture Lock AI, Early Access, free: https://whop.com/picture-lock/early-access-8e-a734/

Shot Check is the free check. The full pipeline, from an idea to finished shots, is what I build at Picture Lock AI.

## Licence

MIT. Use it, change it, share it. Keep the notice.
