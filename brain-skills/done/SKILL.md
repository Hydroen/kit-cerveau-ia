---
name: done
description: Close a work session by hand. Saves what changed into the right brain project (ABOUT.md with the reason behind each decision, ROADMAP.md, journal), captures loose ideas and todos, then saves the brain with git. Use when the user types /done, says "save", "sauvegarde", "on a fini", "c'est bon pour aujourd'hui" or ends a conversation in the brain.
---

Close this conversation so the next session starts from the files, not from memory. The brain is the folder named in the `## Brain` section of `~/.agents/AGENTS.md`, else the current folder when it holds an `AGENTS.md` and `projects/` (a brain set up with `--demo`), else `~/brain`: read its `AGENTS.md` if you have not this session. Talk to the user in their language, without jargon. Write every file in English.

1. Go back over the whole conversation and list what is worth keeping: decisions and the reason behind each one, options that were tried or rejected and why, results, new ids, links, numbers, paths, what is finished, what is next, and anything the user corrected about how you work. Skip what the files or git already say.
2. Find the project each fact belongs to (`projects/**/ABOUT.md`), fact by fact: one conversation often touches several projects. A fact goes where someone would look for it, the project of the thing it is about, never the project the conversation started in. If the work fits no project and will continue, create `projects/<slug>/` with its `ABOUT.md` (skeleton below) and confirm the name and place in one line. A one-off question gets no project.
3. Update each `ABOUT.md` (always in capitals): change the current state in a few lines (replace what is no longer true instead of adding below it), keep ids, links and paths right, set `updated:` to today, change `status` when the project is paused or done. Add each decision under `## Decisions`, one line each: `- <date> <what was decided>, because <why>`, and `- <date> Not <option>, because <why>` for what was rejected. Use the user's own reason, never invent one: when nobody said why, write the decision without "because". When a decision changes, replace its line. Anything long (a story, figures, copy, research) goes to a note in the project's `files/`, with one line pointing to it. One fact, one place.
4. Update `ROADMAP.md`: tick what is finished, add the real next steps, remove dead ones. Create it only when there are open tasks.
5. Add one line per project touched to `notes/journal/<today>.md` (`YYYY-MM-DD.md`): the project and what moved. An off-topic idea goes in `notes/ideas/`, a loose todo in `notes/todos/`, as a line in an existing file when one fits.
6. When the user corrected how you work or said "always" or "never", write it where it applies: that project's `ABOUT.md`, the brain `AGENTS.md` for all the brain, or the `## Output style` of `~/.agents/AGENTS.md` for every folder. When the conversation did a task they will do again, offer in one line to turn it into a skill with `skill-manager`.
7. Trash the scratch files this session left in `.tmp/` that nothing needs. Create no folder that stays empty. Commit everything in the brain with `git add -A` and a message `done: <project>: <what changed>`, and push when the brain has a GitHub copy.
8. Tell the user in 3 to 5 short lines what you saved and where, and the next step from the roadmap.

`ABOUT.md` skeleton for a new project:

```markdown
---
status: active   # active | paused | done
updated: <today, YYYY-MM-DD>
---

# <Name>

<One paragraph: what it is and the goal.>

## Key info
- Links, ids, accounts, paths

## Current state
- What is done, what is next (short)
```

This `/done` runs only when the user types it: nothing saves on its own, and nothing tidies the brain over time.
