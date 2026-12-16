---
name: review-checklist
description: Reviews a one-page product brief against three checks (problem and evidence, owner and open questions, success measure and baseline) and hands back a verdict with a short list of what failed. Use when the PM asks to review, check or triage a brief or one-pager, or says "run the checklist" on a brief.
---

# Review checklist

Read the brief the PM names (a `.md` or `.txt` one-pager). Judge it only on what is written in it. Don't add facts from elsewhere, don't rewrite the brief, and don't guess what the author meant.

## The three checks

**1. Problem and evidence**
- Pass: it says what goes wrong for a real person (a handler, a responder, a quartermaster) and points to where that came from: a ticket, a call, a named person, or a number.
- Fail: it opens with a solution ("we should build...") and no problem, or the evidence is missing or only second-hand ("it came up").

**2. Owner and open questions**
- Pass: a named person or team owns it and is able to build it, and every open question has an owner and a date.
- Fail: the owner is missing, "not yet staffed", or described as "whoever picks it up". Also fail it if open questions are left as "TBD", with no owner or date.

**3. Success measure and baseline**
- Pass: there is a measure someone could check, and a starting number to compare against (or a named person who will get one, by a date).
- Fail: there is no measure, or the measure has no baseline ("no baseline yet", "we don't have a clean baseline"), or it can't be counted as written.

## What to hand back

Use exactly this shape, and keep it short:

**Verdict:** Ready / Send back / Not ready
- Ready: all three checks pass.
- Send back: one check fails, and the author could fix it without rethinking the idea.
- Not ready: two or more checks fail.

**Failed checks** (one line each: the check, what is missing, and the short quote from the brief that shows it)

**Passed checks** (one line, names only)

**Question to send the author** (one sentence: the single most useful thing to ask first)

If the brief is missing or you can't open it, say so in one sentence and stop.
