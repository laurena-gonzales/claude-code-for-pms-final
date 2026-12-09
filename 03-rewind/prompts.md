# 03 · Rewind: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly.

Last session you read four conversations and every support ticket
since 4.2, and found the two piles did not agree.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from the
numbers: the number your group would defend, what the pings and the
tickets show together, and what happened to the responder you followed.
It then saves your work to GitHub.

---

### 1.

i want to create some perspective on each reponder and compare with that of every responder. talk to me about how we can best go about doing this, and how we'd visualize?

### 2.

At a high level, what can this data tell me is wrong with the solution we've released?

### 3.

can you do score and travel-time checks to test this?

---

## What I found

**Lab A, the pings:** The number we would defend is missed pings rising from 2.3% to 18.0% of pings (25 of 1,085 before 12 Aug to 110 of 611 from 12 Aug), and it came from the `pings` table: counting rows with `outcome = missed` and splitting on `sent_at` at the 12 Aug release.

**Caveat:** "Missed" means no answer within the ping wait, which was 90 seconds before 4.2 and 60 after, so part of the rise is the lower bar. The data confirms that cut (the next ping goes out about 92s after a miss before, about 62s after). The table has no response-time column, so it can't show how long responders actually had. The rise is spread across all 16 responders (4 to 9 misses each after 12 Aug, 0 to 4 before), and it is easing: weekly misses were 38, 28, 24, 21 after release against 2 to 6 before.

Why this one: it is simple, reproducible from one table and one date, affects every responder, and doesn't depend on picking responders after seeing the data. Not chosen: acceptance rate (76.6% to 64.0%, but back to 72.7% in the week of 31 Aug) and the four responders' drop (about 49 pings a week to 3, but harder to defend because the four were chosen after looking at the data).

**Lab B, the pings and the tickets:** The pings and the tickets agree on what happened and when (missed pings jump on 12 Aug and the first "gone before answer" ticket is filed the same day), but the tickets undercount who was hit, lag the quiet problem by about five days, and named two of the wrong responders as quiet.

Where they agree:
- **Start date:** Missed pings were 0 to 1 a day before 12 Aug, then 7 on the 12th and 12 on the 13th. The first "gone before answer" ticket (3049) was filed on 12 Aug.
- **The ping complaint is real and widespread:** 15 "gone before answer" tickets from 11 handlers, against 110 missed pings across all 16 responders.
- **Handler baselines:** "About twelve a week" in the tickets matches 11.9 pings a week for Farlight and The Undertow in the data.

Where they differ:
- **Tickets undercount who was hit.** Five responders' handlers filed no "gone before answer" ticket, yet their responders missed 4 to 9 pings each: Vesper (Dot, 9), Meteor Mite and The Gale (Kip, 8 and 8), Sgt. Bulwark (Halloran, 7) and Corporal Ashgrove (Yusuf Demir, 4).
- **Tickets lag the quiet problem.** The four responders' taken pings fell on release day (1 to 4 a day, against 6 to 9 before), and their total pings fell from 17 Aug (3 a day, then 1 to 2). The first "far fewer pings" ticket was also filed on 17 Aug.
- **Tickets name the wrong set.** They flag Farlight, The Undertow, Halfmoon and Corporal Ashgrove. The data shows Vesper and Meteor Mite fell about 70% too, while Halfmoon (11.0 to 8.9 a week) and Ashgrove (10.0 to 7.8) fell only about 20%, close to the overall dip in callouts. Vesper's and Meteor Mite's handlers filed no tickets.

What each can't do: the pings show scale and timing but not why or how long responders had. The tickets show who is complaining and in what words, but they are a biased sample of who was hit.

What it suggests, not proves: for the four responders, the taken pings fell first and the ping count fell days later, which fits a score that drops on each miss and never fades back. That was a hypothesis when this was written. A later check rebuilt the scores from the `pings` table (see the score and travel-time check at the end of this file).

**Lab C, one responder:** What happened to Vesper was that after 12 Aug her pings fell from about 14 a week to about 5, and every time she was asked first she didn't take the job (11 first-asks, 8 missed and 3 turned down), so her only 5 takes came after another responder had already passed on it, and she has had no ping since 1 Sep.

**Who Vesper is:** An Old Town responder (flight, de-escalation, hazmat-tolerant) looked after by Aunt Dot, one of the four handlers interviewed in Module 2. Dot filed no support tickets, so her account only exists in the interview.

Before and after (`pings` table, Vesper only; before is 29 Jun to 11 Aug, after is 12 Aug to 6 Sep):

| | Before 12 Aug | From 12 Aug |
|---|---|---|
| Pings | 86 (about 13.7 a week) | 17 (about 4.6 a week) |
| Asked first for the callout | 75 (87%) | 11 (65%) |
| Average position in the list | 1.14 | 1.53 |
| Taken | 70 (81%) | 5 (29%) |
| Turned down | 13 | 3 |
| Missed | 3 (3%) | 9 (53%) |
| For a callout in her own area (Old Town) | 72 (84%) | 10 (59%) |

What stands out:
- **Zero takes when asked first.** Before 12 Aug she was asked first 75 times. After, she was asked first 11 times and took none: 8 missed (Lakeshore, Hillcrest, Old Town) and 3 turned down. Her 5 takes were all at position 2 or 3.
- **Quiet stretches match Aunt Dot's account.** Her longest gaps were 4 days (19 to 23 Aug) and 6 days (26 Aug to 1 Sep), and nothing since. Dot's 3 Sep interview describes a phone that "just sits there" and "a race, phone to stairs" that her responder now loses more than he wins.
- **More pings outside her area.** 7 of her 17 pings (41%) were for other areas, against 14 of 86 (16%) before. Her first four misses after the release were all out-of-area callouts (Lakeshore, then Hillcrest three times). This is a lead I haven't followed up, because `travel_times` is unchecked.

What this can't tell us: The `pings` table has no response-time column, so we don't know how long Vesper actually had to answer. It also doesn't say whether the missed pings were responses that would have landed inside 90 seconds, so part of the rise in misses may just be the shorter 60-second wait. The cause of her lost pings is still a hypothesis: a score that drops on each miss and never fades back fits this pattern (see the score and travel-time check below), but it isn't proven.

**Score and travel-time check (follow-up, rebuilt from the `pings` and `travel_times` tables):**
- **Travel time is not the cause.** Only Vesper, The Gale and Sgt. Falkirk have travel-time estimates that are far too long (about 27 to 32 minutes over, home area 5 estimated against 2 actual). The Gale and Sgt. Falkirk still gained share (+3.7 and +2.7 points), and Farlight, The Undertow and Meteor Mite have accurate estimates (within 1 minute) yet still lost about 70% of their pings. The bad estimates are a separate defect.
- **The acceptance score fits.** Rebuilt with the real rules (start 0.5, +0.08 taken, -0.12 turned down or missed), the four were level with everyone else on 12 Aug (about 0.92 against 0.94), then fell to about 0.13 by 25 Aug and 0.00 by 6 Sep, hitting the floor between 27 Aug and 5 Sep. The other 12 stayed at about 0.75 to 0.96, and responders who dipped but kept getting pings recovered (Nightwell 0.44 to 1.00 in a week; Farlight 0.40 to 0.04).
- **Why it traps them.** A score of 0.0 against 0.9 costs about 17 minutes of travel time in the ranking, and the code never eases the score back (the 2019 TODO in `history.py`), so someone asked last gets few pings and needs about a dozen takes to climb out. 4.2 actually cut the weight on acceptance (0.40 to 0.25), so the likely flaw is the 60-second wait producing misses that a never-fading score then locks in.
- **Not shown:** why the four missed first (no response-time column); whether my scores match the real ones (I started everyone at 0.5 on 29 Jun); and the callout-by-callout re-ranking, which timed out in the database.
