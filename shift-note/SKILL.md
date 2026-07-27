---
name: shift-note
description: Use when a working session is ending, when a user says they are stopping, wrapping up, done for the day, or picking this up tomorrow; when a new session begins with no idea what was in progress; when a user opens with "where were we"; or when primer.md has grown into an append-only log nobody reads.
---

# shift-note

## Overview

The shift note is `~/.claude/primer.md`. It holds **where we left off**, and it is the only document that gets thrown away and rewritten every time.

A new session starts with zero recollection of the last one. The shift note is what closes that gap. It is handed forward the way an outgoing shift briefs the incoming one: what got done, what is next, what is broken.

**REQUIRED COMPANIONS:** the `handbook` skill (which imports this file) and the `fact-file` skill (which this one calls first).

## The one rule that matters

**Overwrite. Never append.**

An appended primer becomes a diary. Diaries grow until the current state is buried under nine sessions of history, and then nobody reads them, including Claude. The value is that it is short and current.

If history matters, it belongs in `fact-file` as a durable fact. The shift note carries the present only.

## Procedure

Step 1 comes first because facts outlive session state.

1. **Harvest.** Hand anything durable from this session to the `fact-file` skill. Skip what is already saved.
2. **Draft.** Fill the template below.
3. **Show it.** The user corrects "next step" more than anything else, and a wrong one misdirects the whole following session.
4. **Overwrite** `~/.claude/primer.md` completely.
5. **Confirm** in one line what the next session will open knowing.

## The template

```markdown
# Session Primer

## Active project
[What is being worked on, and where it lives on disk.]

## Just completed
[What finished this session. Include how it was verified, not only that it was done.]

## Exact next step
[One concrete action, specific enough to start cold. Not "continue the feature".]

## Open blockers
[What is broken, waiting, or undecided. Write "none" when there are none.]

## Do not repeat
[Approaches already tried that failed, so the next session skips them.]
```

Cap the whole file at **100 lines**. Past that, the detail belongs in `fact-file`.

## Writing a next step that works

The next step is the highest-value line in the file, and the one most often written uselessly.

| Weak | Strong |
|---|---|
| Continue the dashboard | Wire the date filter on `/reports` to the existing `useRange` hook |
| Fix the bug | Reproduce the 500 on POST `/api/save` with an empty title, then patch the validator |
| Keep going on auth | Add the password reset email template, the route already exists |

A strong next step names a file, a function, or a command. If the next session needs to re-derive what to do, the line failed.

## Common mistakes

| Mistake | Why it breaks | Fix |
|---|---|---|
| Appending instead of overwriting | Current state gets buried in history | Overwrite every time |
| Vague next step | Next session reopens the whole investigation | Name a file, function, or command |
| Skipping the harvest | Durable facts get lost when the note is overwritten | Run `fact-file` first, always |
| Recording that something was done, without how it was checked | The next session trusts unverified work | Record the evidence alongside the claim |
| Letting it pass 100 lines | It stops being read | Move detail to `fact-file` |
| Writing it without showing it | A wrong next step misdirects the next session | Show the draft first |
