---
name: handbook
description: Use when setting up or repairing ~/.claude/CLAUDE.md, when Claude keeps forgetting stated preferences between sessions, when CLAUDE.md has grown into a junk drawer of facts and project notes, when a user says Claude ignores their instructions or "I have to explain this every time", or when a user wants Claude to remember them permanently.
---

# handbook

## Overview

The handbook is `~/.claude/CLAUDE.md`. It answers exactly one question: **how should you behave?**

It is one of three documents. Each holds a different kind of thing, and each has a different lifetime:

| Document | File | Holds | Lifetime |
|---|---|---|---|
| Handbook | `~/.claude/CLAUDE.md` | How to behave | Rarely changes |
| Fact file | `~/.claude/memory/` | What is true about the user | Grows forever |
| Shift note | `~/.claude/primer.md` | Where we left off | Overwritten every session |

Handbooks fail when they absorb the other two. A handbook holding project status and personal facts becomes a wall of stale text that gets skimmed and ignored.

**REQUIRED COMPANIONS:** the `fact-file` and `shift-note` skills. The handbook is inert without them.

## Setup: no handbook exists

Interview first. Ask **up to 5 questions**, then stop and write. Do not ask what can be read from their machine.

Cover: what they do all day, how they want responses shaped, tools they live in, what Claude has gotten wrong before, and what "done" requires. Then write the skeleton below.

## Repair: a handbook already exists

Read it, then sort **every line** into one of four buckets. Report the counts before changing anything.

| Line describes | Belongs in |
|---|---|
| A behavior, rule, tone, or format preference | Stays in the handbook |
| A fact about the user, their tools, or a project | Move to `fact-file` |
| Current status, next steps, what is in progress | Move to `shift-note` |
| Nothing the user would defend today | Delete |

Move content by invoking the other two skills. Never delete a line without showing it to the user first.

## The skeleton

**Resolve the home directory before writing the imports.** `~` does not reliably expand inside `@` imports, and it fails silently: the file loads, the imports do not, and nothing announces it. Write OS-native absolute paths.

```bash
echo $HOME            # Mac and Linux
echo $env:USERPROFILE # Windows PowerShell
```

Substitute that value into the first two lines below.

```markdown
@/Users/NAME/.claude/primer.md
@/Users/NAME/.claude/memory/MEMORY.md

## WHO I AM
[Two or three lines. Role, what they build, who they serve.]

## HOW I WANT YOU TO WORK
- [Response shape: length, format, tone]
- [What to do when uncertain]
- [What "finished" requires before you claim it]

## WRITE RULES
- When you learn something lasting about me, save it with the fact-file skill.
- Before saving, search the memory folder for an existing file on that subject
  and update it instead of creating a duplicate.
- At the end of every session, rewrite the shift note with the shift-note skill.
- Never save what the code or git history already records.
```

The two `@` lines are the whole loading mechanic: they pull the other documents in on every session. Without them nothing else fires.

**Verify them.** After writing, start a fresh session and ask what the shift note says. If the answer is vague, the imports did not resolve. Re-check the paths before assuming the system works.

The `WRITE RULES` block is what people mean by "it updates itself." Instructions, not software.

## Rules

- **Cap it at ~100 lines.** Length is the symptom, misplacement is the cause.
- **Behavior only.** Still true in five years, it may belong here. Stale next month, it belongs elsewhere.
- **Write rules are mandatory.** Without them the system never updates, which is the complaint that led here.
- **Show the diff.** The user reviews every change before it is written.

## Common mistakes

| Mistake | Why it breaks | Fix |
|---|---|---|
| Pasting project status into the handbook | Goes stale in days, poisons every session | Move to `shift-note` |
| Listing personal facts inline | Loads on every session whether relevant or not | Move to `fact-file` |
| Omitting the `@` imports | The other two documents never load | Add both lines at the top |
| Using `~` in the `@` imports | Fails silently on Windows, nothing loads | Resolve `$HOME` first, write the full path |
| Write rules phrased as wishes | "Try to remember things" produces nothing | Name the skill and the trigger |
| Rewriting the file without showing it | The user loses rules they depended on | Show the diff, then write |
