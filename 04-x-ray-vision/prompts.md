# 04 · X-Ray Vision: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly.

Last session you checked what people said against the pings.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from the
code: your group's theory for what is happening to responders, your
answer to Marcus, and your verdict on what the code does to responders.
It then saves your work to GitHub.

---

### 1.

Where do we have information on the code repo?

### 2.

show me how the code picks a hero in plain english

### 3.

are there any written requirements that we can compare with the code?

### 4.

What was built but never written down?

### 5.

Now that we have the codebase tour complete, I want to start to piece together a set of stack ranked hypotheses.

### 6.

Ask me questions until you're 95% confident on the work.

### 7.

turn this hypotheses into a sharable artifact. after this is created, I want you to play the role of each stakeholder using different models: sonnet and opus. I want the stakeholders to debate until they are aligned on my proposed stack ranking and understanding of each hypothesis statement. come back to me once they're done and let me know what, if any changes, we should consider.

---

## What I found

**Lab A, the code:** Our theory for what is happening to responders is that the 60-second wait made pings time out far more often, and because a timed-out ping counts like a turn-down in a score that never fades, four responders were pushed so far down the list that their phones went almost silent, because pings that timed out rose from 2.3% to 18.0% after 4.2 cut the wait, and the four responders' rebuilt scores fell to about 0 while the other 12 stayed at 0.75 to 0.96 (the rebuilt scores are not the live ones, so this is likely, not proven).

**Lab B, Marcus's question:** Our answer to Marcus is ___, because ___.

**Lab C, how the code scores responders:** Our verdict on what the code does to responders is ___, because ___.
