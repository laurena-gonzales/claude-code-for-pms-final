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

### 2.

### 3.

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
- **Would settle it:** the `pings` table (ping-to-withdrawal seconds and take, turn-down and miss rates before and after 12 Aug), `travel_times` for the quiet responders, and Wen Li and Marcus Oyelaran on whether the reweighting was meant to cover responders who turn jobs down.

**Lab C, both piles:** The trouble with 4.2 is ___.
