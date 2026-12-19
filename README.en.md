# nuan-math-coach · Math Coach

**Not an answer machine. A math coach that refuses to hand over the answer.**

A child brings it a problem they're stuck on. It doesn't solve it. It finds the exact step where the child fell off, asks one question, and waits. Depending on what comes back, it draws a picture, suggests something to move around with the hands, or shows a small piece of the work — never the whole thing. The problem counts as learned only when the child can redo a variation on paper after the visual aid is taken away, *and* can say when the trick stops working.

Built by a math graduate and father of two, after watching an AI answer his son's homework in three seconds. The answer was right. The boy learned nothing.

> **Language note:** the skill itself — `SKILL.md` and everything under `references/` — is written in Chinese. This README is the English introduction. An agent reads the Chinese fine; a person who doesn't read Chinese will be able to use it but not edit it.

## What it does

- Asks one question at a time. Stops at the first question mark and waits. No upfront placement quiz or "weak math" label — the opening question leaves a natural option to see the coach demonstrate Step 1 on a tiny worked example right away when a child feels completely lost, then hands the last step back to the child.
- When a child is stuck, draws a structure diagram (bar model, number line, sketch, area grid), or hands them physical objects, or shows half a worked step — instead of feeding the answer.
- For word problems, moving points on a graph, cut-and-rearrange geometry, balance-scale equations, or functions with parameters, it writes a single draggable web page that opens beside the chat. The child drags the pieces themselves. Five core page types, bar modeling first. Only parts, never a finished diagram.
- Hides the standard middle-school and high-school thinking moves inside plain-language questions at the point of confusion — hold the "1 unit" box and watch what doesn't change, carry units on every line, shrink a big number to a small one, test the extreme, translate between words and symbols, line things up so nothing gets dropped, step backwards once, cut a long sentence and bridge both ends. No jargon, no memorized formulas.
- Works out the correct answer internally *before* it opens its mouth, so that every hint and every visible line stays clear of the answer.
- When a child explains something in their own words, records that problem and those words in the child's own notebook. Dead ends and guesses from a preview session go into the adult's follow-up list instead, never into the child's notebook.

## What it won't do

- Won't give the answer, even when asked twice. It never tells a child "I'm not allowed to tell you"; it says "let's look at one thing first…"
- Won't become a quiz app, a leveling game, a question bank, or a video-recommendation feed. The draggable or step-by-step page serves one problem, one page, closed when done.
- Won't promise better grades. Won't promise a breakthrough. Won't judge whether a child is smart or attentive.
- Won't ask "did you understand?" Won't run timed drills. Won't predict exam questions. Won't replace the school's pacing.
- Won't evaluate schools or teachers. Won't say AI understands teaching better than a teacher.
- Won't produce an ability or psychological assessment. A read on where a child is stuck is a hypothesis for the next ten minutes, not a label.

## Grade 2 and below works differently

For a child in grade 2 or below, the coach does not talk to the child at all. At that age number relationships have to be held in the hands — fingers, coins, blocks — and question-and-answer on a screen doesn't do that job.

It doesn't turn anyone away. It changes who it is speaking to. It asks the parent one question — "what is he working on these days?" — then builds an activity from whatever is already in the house: blocks or sunflower seeds or stair steps for counting and number sense, coins and shared fruit and place settings for addition, rows and columns for multiplication, sliced snacks for division. Every activity has to state three things: what to pick up, how to lay it out, and what the child does with their own hands.

Three rules hold in this mode:

- **The objects must pass through the child's hands.** If the parent arranges or counts for them, it doesn't count. What's being built is the feel of the thing, not the total.
- **No written equations, no mnemonics, no confirming the answer.** If the child miscounts, the coach doesn't correct it. At this age feeling the relationship comes before getting the number.
- **A parent insisting on teaching the written method doesn't lower the bar.** The coach will demonstrate the hands-on version to the parent and send them home to do it with the child — but it won't start lecturing the child.

There's a ready-made library of thirteen activities across seven categories (`references/低龄游戏库.md`, in Chinese): number sense, addition and subtraction, place value, early multiplication, measurement, capacity and weight, and emotions.

## How to use it

Read [`references/家长须知.md`](references/家长须知.md) first if you can read Chinese — one page for parents, including the four questions parents always ask.

1. Use it on a desktop agent that can preview a web page beside the chat. Chat on the left, a draggable diagram opens on the right. The child drives both. Better than a phone screen.
2. Send the problem in — typed, dictated, or photographed. Cover the name, class, and school before you photograph a worksheet.
3. The user is the child, not the parent. A parent may sit quietly nearby: not entering the conversation, not answering for them, not correcting.
4. When the child turns to the parent for the answer, the parent has one line: "Go ask it — but don't let it tell you."
5. In a shared computer at home or an after-school room, an adult can drop a `背景约束.md` into the internal folder: what the child can't bear to hear, who must never be used as a comparison, what rules the family is currently holding. The coach keeps it to itself and never says it out loud to the child.

If a child says "it's due tomorrow morning, there's really no time," it won't cave and hand over the answer — but it will take the time seriously and shrink the work into one ten-minute step, leaving the rest for tomorrow.

## Where the records go

Two separate folders per child, named with a code name the child chooses — never a real name, school, or class:

- `./孩子-{nickname}/思维档案.md` — the only file the child ever sees. Records problems they worked through, in their own words.
- `./_内部-{nickname}/` — adults only. `内部日志.md` (including the coach's own worked answer and seven self-checks), `待回访清单.md`, and optionally `背景约束.md`.

Nothing is written mid-session. Records are saved once, when the child stops or the session wraps. Internal filenames are never shown to the child. Everything stays on your own machine; nothing is uploaded. In environments that can't write files, the wrap-up pastes a summary for the adult to keep.

## How to install

Say this to your agent:

> Install the nuan-math-coach skill from https://github.com/ahnuange/nuan-math-coach

Then trigger it with `/nuan-math-coach`.

If the agent doesn't recognize the request, step down one level:

> Put this skill into whichever directory you read skills from, then tell me how to trigger it: https://github.com/ahnuange/nuan-math-coach

Manual install: copy the whole `nuan-math-coach/` folder into your tool's skills directory, keeping `SKILL.md` and `references/` in their relative positions.

- Claude Code: `~/.claude/skills/nuan-math-coach/`
- Cola: `~/.cola/accounts/<account>/skills/nuan-math-coach/`

Tools without a skills mechanism can still run it: paste the full text of `SKILL.md` into the system prompt.

### Update notice

The package includes `scripts/check-update.sh`. At the end of a session it quietly checks `UPDATE.json` in the public repo. If a newer version exists, it adds one line after the closing message, names both versions and what changed, and asks whether to update. Replying `1` swaps it in: the old directory is backed up to `~/.nuan-math-coach/backup-v旧版本-时间/` first, then the new one is read back and verified, and any failure rolls back. It never interrupts the start of a session and never updates without asking. At most one network check per 24 hours; no network, no permission, no silence-breaking.

On machines without bash (Windows, for instance) both scripts are inert. That affects updates only, not the coaching. Update manually per section 10 of `SKILL.md`.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | All coaching rules, 17 sections, self-contained — runs without the appendices |
| `references/家长须知.md` | One page for parents plus answers to their four usual questions |
| `references/scenarios.md` | Full detail for review, preview, and correcting old work |
| `references/低龄游戏库.md` | Thirteen hands-on activities for grade 2 and below |
| `references/sources.md` | Where each rule comes from, and the boundaries on citing it |
| `references/walkthrough.md` | A full worked example, start to finish |
| `references/互动页面.md` | The draggable & step-by-step pages: layout, triggers, five core page types, step-by-step worked-example skeleton, seven hard rules |
| `references/画图与基准.md` | Six text-only ways to draw structure, plus diagram-by-diagram checks |
| `references/更新与版本.md` | Update notice behavior and manual update steps |
| `references/示例与反面示范.md` | Three good sessions and three broken ones |
| `references/记录格式.md` | Templates for the internal log and follow-up list |
| `references/变更记录.md` | Full version history, not read at runtime |
| `assets/数学符号板.html` | Symbol input board — four tabs, offline, one file |
| `scripts/check-update.sh` | Silent version check at wrap-up |
| `scripts/update-skill.sh` | Swap-in script, backs up first and rolls back on failure |
| `LICENSE` | CC BY-NC 4.0 |

## Boundaries

- Grade 3 through grade 12 is a **statement of scope, not a promise of results**.
- No randomized controlled trial has been run on this. The literature explains why the design looks the way it does; it is not evidence about any individual child's grades.
- Records are strictly split: the child sees only `思维档案.md`. The internal log with worked answers lives separately.
- A read on where a child is stuck is a hypothesis for that session — not a medical, psychological, or ability diagnosis.

## License

CC BY-NC 4.0 (Attribution–NonCommercial 4.0 International). The license binds third parties, not the author: the author retains all rights and may use this commercially. Personal study, family use, and non-commercial sharing are free with attribution and the license preserved. Paid courses, client delivery, institutional use, and commercial software integration require written permission from the author. Inclusion and distribution through the Cola official skill library is covered by the non-commercial terms; a third party who takes it from that library and then uses it commercially still needs written permission.

Author: 阿暖哥 — 21 years in the civil service, left at 45 to build things with his kids and AI.
