# 02 · Super Hearing: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly. Last session you built a context file and met the
company.

You still do not know what actually went wrong.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from what you
read in the qualitative data: the interviews, the tickets and the
comparison of the two. It then saves your work to GitHub.

---

### 1.

Where do we have information about customer interviews?

### 2.

do we have any other interview data to pull from or anything else that even led us to build 4.2 in the first place?

### 3.

Don't pull the tickets or database data yet. Interview me so I can build a 95% confidence level of the stakeholder interview synthesis.

### 4.

add back in the caveat

### 5.

Can we commit this to the right .md to document this analysis in github before moving on to lab B?

### 6.

What are responders versus handlers?

### 7.

Back to the tickets data in lab 2. Can you create a version for me of what the data can tell us and what it can't tell us, an executive summary, and list out key themes?

### 8.

Can you add a section for what this tells us about release 4.2?

### 9.

What are takeaways I need to know from this incident data?

### 10.

Can you put this ticket synthesis in the prompts.md file with lab a?

### 11.

Create a visualization for who filed what and when over time. Factor in interviews as well.

### 12.

Can you now pull in the pings data?

### 13.

Update Labs B and C

### 14.

let's put together a one pager strategy doc. let's keep it succinct with each section being no more than 3 sentences. sections include: 1. problem and current situation, 2. how we know and supporting data 3. what want to do about it (stack ranked hypotheses), 4. gaps in understanding, 5. next steps

### 15.

reformat this with bullets where applicable

### 16.

create a 45s hype video from this

### 17.

If I needed to put together a 2 sentence pitch on what the data is telling us (interview, support tickets, pings) what could we able to glean from it?

### 18.

Is there anything I need to finish from Module 2?

---

## What I found

**Lab A, the interviews:** Based on the interviews, the trouble with 4.2 is that handlers report callouts being gone before their responder can answer, and more than before. They also report uneven workload, with one responder starved and another swamped. A filter that resets without warning is a third, minor complaint.

**Caveat:** None of the four handlers tie these to a 4.2 change, and Ambrose's only release link is filter persistence. These are four handlers' reports, with no timing data and no baseline, so the interviews describe the symptoms but can't show what caused them.

Source: the four September 2026 console-redesign interviews (Aunt Dot, Mr. Ambrose, Halloran, Kip) in the wiki's Customer interviews database. No other interview data exists in the wiki.

Confidence by claim:

| Claim | Evidence | Confidence |
|---|---|---|
| Jobs are gone before the responder can answer | Dot and Ambrose firsthand, Halloran second-hand. Nothing timed or precisely dated. | Medium-high that handlers experience it; frequency unknown |
| It is happening more than it used to | Dot and Ambrose, from memory, no baseline | Low-medium; directional only |
| Workload is uneven (starved vs swamped) | Kip, unprompted and firsthand. Dot's version was prompted by the interviewer, so it is discounted. | Low-medium; one strong source |
| Filter persistence resets without warning | Ambrose only, twice; he also praised the feature | Low |
| Any of this is caused by 4.2 | No handler makes the link | Not supported by the interviews |

Judgement calls: the sample is skewed (Halloran barely uses the console, Kip has two responders), so Dot and Ambrose carry the most weight. To raise confidence: more handlers (especially large rosters), dates and timing for missed callouts, and a second interviewer to check prompting. Off-topic asks (text size, dark mode, alert sounds, Supply requisitions) are kept as a separate list for the console redesign, not part of this finding.

**Lab B, the tickets:** Based on the tickets, here is what we found: after 12 Aug, handlers filed two new kinds of ping complaint that did not exist before the release. Responders are receiving far fewer pings (30 tickets, all open, from only 4 handlers), and responders are losing jobs before they can answer (15 tickets, all open, from 11 handlers). Weekly tickets rose from about 8 to between 21 and 32. The tickets show when it started and what handlers are seeing. They cannot show how often it happens, how many responders it reaches, or why.

**Caveat:** Every ticket is a handler's account, not a responder's. The "used to get about twelve a week" figures are recollection, and no ticket gives the seconds a responder actually had. Only handlers who file tickets appear, and of the four interviewed in Lab A only Ambrose filed one. The 30 "far fewer pings" tickets are about four responders, so the count overstates how widespread that problem is.

Source: `support_tickets` table, 155 tickets, 29 Jun to 7 Sep 2026. Theme counts are my classification (keyword query plus a hand read of every ticket). Full write-up: `02-super-hearing/lab-b-tickets-summary.md`.

Key themes:

| Theme | Tickets | Handlers | First filed |
|---|---|---|---|
| Far fewer pings / "is my account still active?" | 30 | 4 | 17 Aug |
| Gone before the responder could answer | 15 | 11 | 12 Aug (release day) |
| Filter persistence (welcome, but resets and shared-computer problems) | about 16 | many | 4 Jul |
| Far-away pings (before 4.2 only; none after) | 6 | 3 | 4 Jul to 11 Aug |
| Dark mode | 4 | 4 | 16 Jul |
| Supply and other console asks, present before and after | the rest | various | throughout |

What the tickets say about 4.2:
- **Supported:** Both ping problems began with 4.2 (no ticket of either kind before 12 Aug). The proximity change matches six pre-release far-away-ping complaints, which stop after the release. No ticket asked for a shorter ping wait.
- **Consistent, not proven:** "Gone before answer" fits the 60-second wait (the Support Lead made the same link). "Far fewer pings" fits closeness weighted up to 60%, but nothing says where the quiet responders are. The two may feed each other, because a timed-out ping lowers recent acceptance and the score never fades back.
- **Against a simple story:** The Undertow is one of the quiet responders, yet a crew expected him for a job because he is "based right by there". 62 of the 107 tickets since release are other themes.
- **Would settle it:** the `pings` table (checked, see below), `travel_times` for the quiet responders, and Wen Li and Marcus Oyelaran on whether the reweighting was meant to cover responders who turn jobs down.

Checked against the `pings` table (1,696 pings, 16 responders, 29 Jun to 6 Sep). The table has no response-time column, so it can't show how long a responder actually had:
- **Ping wait confirmed.** After a missed ping the next ping goes out about 92 seconds later before 12 Aug and about 62 seconds later after it. The gap after a turn-down is unchanged at about 22 seconds.
- **"Gone before answer" confirmed, and widespread.** Missed pings went from 25 of 1,085 (2.3%) to 110 of 611 (18.0%), about 7x the daily rate. Every one of the 16 responders has 4 to 9 misses after 12 Aug, against 0 to 4 before. It is easing: weekly misses 38, 28, 24, 21.
- **"Far fewer pings" is real, but the tickets named the wrong set.** Four responders lost about 70% of their pings: Vesper 13.7 to 4.6 a week, Farlight 11.9 to 3.0, The Undertow 11.9 to 3.8, Meteor Mite 11.1 to 3.8. Together they went from about 49 pings a week to 16, then 6, then 3, and took none in the last two weeks. The tickets named Farlight and The Undertow correctly, but also Halfmoon (11.0 to 8.9) and Corporal Ashgrove (10.0 to 7.8), which fell only about 20%, close to the overall dip in callouts (about 140 a week to 110–127). Vesper's and Meteor Mite's handlers (Dot and Kip) filed no tickets.
- **The pings went elsewhere.** The other 12 responders went from about 123 pings a week to 162, with total pings roughly flat.
- **Handler-reported baselines were accurate.** "About twelve a week" matches 11.9 for Farlight and The Undertow.
- **Callouts nobody took** ran at 3% to 8% a week before, rose to 13% to 14% for three weeks after 12 Aug, and was 6% in the week of 31 Aug.
- **Still not shown:** why four responders lost their pings. The steady week-by-week slide fits the code's acceptance score, which drops on each miss or turn-down and never fades back, but I haven't rebuilt the scores. Meteor Mite and The Gale share a handler and an area (Eastgate) yet moved in opposite directions (3.8 and 18.6 a week), so area alone doesn't explain it.

**Lab C, both piles:** The trouble with 4.2 is that, since the 12 Aug release, pings are reaching responders unevenly in two ways. Every responder now misses far more pings (18% of pings against 2% before), and four of the 16 responders (Vesper, Farlight, The Undertow, Meteor Mite) have lost about 70% of their pings and now get almost none, while the other 12 get more. The interviews and tickets both describe these symptoms and date them to the release, and the `pings` table confirms them and shows the scale. The data confirms the ping wait was cut to 60 seconds but doesn't yet show why those four responders were the ones to lose out.

**Caveat:** The interviews and tickets are handler accounts, not measurements, and the tickets named the wrong set of quiet responders (two of the four named were only about 20% down). The `pings` table has no response-time column, so it can't show how long a responder actually had, and the cause of the four responders' loss is still a hypothesis.

**Update after checking the `pings` table:** this replaced the earlier draft, which said neither pile could show how often. The earlier draft read: "pings are reaching responders unevenly. Some responders are barely getting any, and the pings others do get are gone before they can answer. Both piles describe these symptoms and date them to the release, but neither can show why they happen or how often."

Where the two piles agree:
- **Gone before the responder can answer:** Dot, Ambrose and Halloran (second-hand) in the interviews; 15 tickets from 11 handlers, starting on release day.
- **Responders going quiet:** Dot and Kip in the interviews; 30 tickets from 4 handlers, starting 17 Aug.
- **Timing:** Halloran dates it to August, and no ticket of either kind exists before 12 Aug.
- **Side asks:** text size, dark mode, alert sounds, filter resets, requisitions and field-failure reports appear in both piles, which suggests the interviews are a fair sample of what handlers say.

What only one pile shows:
- **Interviews only:** the human texture (a responder upstairs or half into a suit when the ping lands) and Kip's "swamped" responder, The Gale.
- **Tickets only:** scale, the 12 Aug start, handler-reported drops from about 12 pings a week to between 1 and 8, and six far-away-ping complaints before 4.2 that stop after it.

Judgement calls:
- **Ambrose** is the only person in both piles. His 13 Aug ticket and 2 Sep interview describe the same moment (Captain Vantage with his coat and one boot on), so it is counted once. The interview's "two weeks ago" is treated as a memory slip.
- **One combined problem:** the two piles weigh the symptoms differently, so Lab C states them as one uneven-distribution problem and doesn't pick a lead.
- **The "swamped" half** was one interview (Kip) and no tickets. The `pings` table now supports it: The Gale went from 13.0 to 18.6 pings a week and the 12 non-quiet responders from about 123 to 162. It is now a finding, though a milder one than "on fire", since total callouts also fell.
- **Cause:** the 60-second ping wait is confirmed as live and fits the jump in missed pings. Why those four responders lost their pings is still a hypothesis. The code's acceptance score (it drops on each miss or turn-down and never fades back) fits the week-by-week slide but hasn't been tested.

What would settle it: `travel_times` for the four, a rebuild of each responder's acceptance score from their ping history, and Wen Li and Marcus Oyelaran on whether the reweighting was meant to cover responders who turn jobs down. Interviews with responders would show how long they actually had to answer.
