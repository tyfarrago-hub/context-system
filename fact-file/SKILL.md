---
name: fact-file
description: Use when Claude should permanently remember something about the user, their tools, or their projects; when the same context gets re-explained every session; when a user says "remember this" or "you should know"; when setting up a memory folder; or when saved memories have grown duplicated, contradictory, or untrustworthy.
---

# fact-file

## Overview

The fact file is `~/.claude/memory/`. It holds **what is true about the user**, one fact per file, with `MEMORY.md` as the index.

One fact per file is the whole design. A single large memory document gets appended to until it contradicts itself and nobody trusts it. Separate files can be updated, replaced, or deleted without touching anything else.

**REQUIRED COMPANION:** the `handbook` skill. `MEMORY.md` only loads because the handbook imports it.

## Setup

Create `~/.claude/memory/` and an index at `~/.claude/memory/MEMORY.md`:

```markdown
# MEMORY.md

## Who I am
## How I work
## Projects
## Reference
```

The index carries one line per fact and nothing else. Never put fact content in the index.

## The file shape

```markdown
---
name: no-meeting-mornings
description: Blocks all meetings before 11am for deep work
type: preference
---

Mornings before 11am are protected for focused building. Never propose a
meeting, call, or synchronous block in that window.

**Why:** This is when the hardest work gets done, and interruptions cost the
whole morning.

**How to apply:** When scheduling anything, offer afternoon slots first. If
a morning is the only option, say so explicitly and let the user decide.
```

Then add one line to the index under the right heading:

```markdown
- [No meeting mornings](no-meeting-mornings.md) · protected before 11am
```

## The four types

| Type | Holds | Example |
|---|---|---|
| `user` | Who they are, what they do | Role, business, location, expertise |
| `preference` | How they want things done | Tone, formats, tools, corrections |
| `project` | Ongoing work not derivable from code | Goals, constraints, decisions and why |
| `reference` | Pointers to external things | URLs, dashboards, credentials location |

## The dedup rule

**Search before every write. No exceptions.**

```bash
ls ~/.claude/memory/ && grep -ril "<subject keyword>" ~/.claude/memory/
```

If a file on that subject exists, **update it**. A second file on a covered subject is the failure that makes the folder untrustworthy within months.

If a saved fact turns out to be wrong, delete the file and its index line. Stale memories are worse than missing ones, because they get applied with confidence.

## What NOT to save

- Anything the code, config, or git history already records
- Anything true only for the current conversation
- Anything the user has not confirmed
- Secrets, keys, or tokens, especially when the folder syncs anywhere

## Harvest mode

When asked to mine a past conversation or transcript for facts:

1. List candidate facts, numbered
2. Show the list and ask which to keep
3. Run the dedup search on each kept fact
4. Write the files and index lines
5. Report what was created versus merged

Never skip step 2. Unreviewed harvests are how folders fill with things the user never said.

## Common mistakes

| Mistake | Why it breaks | Fix |
|---|---|---|
| Appending to one big memory file | It contradicts itself and gets ignored | One fact per file |
| Skipping the dedup search | Forty near-identical files within months | Search first, always |
| Putting fact content in the index | The index stops being scannable | One line per fact, link out |
| Saving conversation trivia | Buries the facts that matter | Ask: will this be true next month? |
| Keeping a fact after it turns out wrong | Applied confidently, causes errors | Delete the file and its index line |
