# Context System

Three skills that make Claude Code remember you between sessions.

Claude is a brilliant new hire with amnesia. Every morning, back to zero. You do not fix that by hiring someone smarter. You fix it with paperwork.

These are the three documents.

| Skill | Document | Holds | Lifetime |
|---|---|---|---|
| `handbook` | `~/.claude/CLAUDE.md` | How to behave | Rarely changes |
| `fact-file` | `~/.claude/memory/` | What is true about you | Grows forever |
| `shift-note` | `~/.claude/primer.md` | Where we left off | Overwritten every session |

The handbook's first two lines import the other two, which is why everything loads by itself. And "it updates as I go" is not an app: it is a short block of write rules inside the handbook telling Claude when to save. Instructions, not software.

## Install

Copy the three folders into your skills directory:

```bash
cp -R handbook fact-file shift-note ~/.claude/skills/
```

Windows PowerShell:

```powershell
Copy-Item -Recurse handbook,fact-file,shift-note "$HOME\.claude\skills\"
```

Restart Claude Code so it picks them up.

## Use

Start here. It interviews you, then writes your handbook and wires the other two in:

```
/handbook
```

Then, whenever you tell Claude something worth keeping:

```
/fact-file
```

And at the end of a working session:

```
/shift-note
```

After the first run, the write rules in your handbook fire the other two on their own. You will mostly stop typing them.

## Order matters

Run `handbook` first. It creates the imports that make the other two load at all. Running `fact-file` or `shift-note` before it produces files nothing reads.

## One store, not one per project

Claude Code can keep memory per project. This system deliberately uses a single folder at `~/.claude/memory/` instead, because a per-project store fragments the moment your personal life and your work are separate folders. One location, everything in it, loaded everywhere.

## If you already have a CLAUDE.md

Run `/handbook` anyway. It reads what you have, sorts every line into keep, move, or delete, and shows you the plan before it changes anything. Most existing handbooks are carrying facts and project status that belong in the other two documents, which is usually why they stopped working.

## Two warnings

**Anything you sync is public.** If your memory folder ever lands in a git repo or a shared drive, treat it as published. No keys, no tokens, nothing private.

**Deduplicate or it rots.** The `fact-file` skill searches before every write for a reason. Skip that and six months later you have forty near-identical facts and an index you stop trusting.
