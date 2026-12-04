# Lab B: what the support tickets say

**Source:** `support_tickets` table in the Rook database. 155 tickets, filed 29 Jun to 7 Sep 2026, all by handlers. Theme counts come from a keyword query plus a hand read of every ticket, so they are my classification, not a field in the data.

---

## Executive summary

Support tickets rose from about 8 a week before the 4.2 release (12 Aug) to between 21 and 32 a week after it. Two ping problems account for 45 of the 107 tickets filed since 12 Aug, and neither appears in any ticket before the release.

1. **Responders getting far fewer pings.** 30 tickets, all open, first filed 17 Aug. They come from only four handlers, about four responders. Handlers say a responder who used to get 10 to 12 pings a week now gets between 1 and 8.
2. **Jobs gone before the responder can answer.** 15 tickets, all open, first filed on release day. They come from 11 handlers about 11 responders.

The split of the two themes is two thirds to one third, the same as the Support Lead reported in the wiki. The tickets show **what handlers are seeing and when it started**. They do not show how often it happens, how many responders it touches, or why.

---

## What the tickets can tell us

- **When it started.** Neither ping theme has a single ticket before 12 Aug. "Gone before they could answer" begins on release day. "Far fewer pings" begins five days later, 17 Aug.
- **That volume is up.** About 8 tickets a week before the release, then 21, 27, 32 and 25 in the four weeks after.
- **How the two themes break down.** Roughly two thirds "nothing is coming" to one third "gone before I could answer".
- **Which problem is widespread and which is concentrated.** "Gone before answer" is spread across 11 handlers. "Far fewer pings" is concentrated in four handlers who each filed many follow-ups.
- **That the two can hit the same responder.** Farlight's first ping in five days (3118) and The Undertow's first in nine (3148) were both gone before they could answer.
- **What handlers believe the baseline was.** Farlight and The Undertow "about twelve a week", Halfmoon about eleven, Corporal Ashgrove about ten. Weekly counts reported afterwards range from 1 to 8.
- **That handlers don't know the ping wait.** Several ask "Is there a set amount of time before it moves on?" (3055, 3064, 3073). Ambrose asks someone to "confirm the timing is what it is meant to be" (3051).
- **What predates 4.2.** Six tickets, 4 Jul to 11 Aug, complain of pings for jobs far from where the responder works. Duplicate push notifications (3008, 3020, 3047), tag order (3023) and the export time zone (3029) were reported before the release. These line up with items in the 4.2 notes.
- **That nothing asks for a shorter ping wait.** I found no ticket asking for faster pings. Ticket 3039 asks for the opposite: a second or two to undo an accidental decline.
- **That filter persistence landed well, with problems.** Two tickets asked for it. After the release, thank-yous arrive (3070, 3108), but handlers report filters wiping after updates (3052, 3072, 3080, 3142), loading the wrong person's filters on shared computers (3054, 3123), and not following them across computers (3050, 3093).

## What the tickets can't tell us

- **Why any of it happened.** Tickets describe symptoms. None of them contain a mechanism, and none tie a problem to a specific 4.2 change.
- **How often it happens.** A ticket is a report, not a count. There are no timings in seconds, and no ping or callout records in this table.
- **How many responders are affected.** 30 "quiet" tickets are about four responders. The ticket count overstates breadth. "Gone before answer" may be under-reported, because only some handlers write in.
- **Whether the quiet responders share a trait.** Handlers say availability and tags are fine, but that is their own check. The tickets say nothing about acceptance history or location.
- **Whether the numbers are right.** The "used to get twelve a week" figures are recollection. They need checking against ping records.
- **Whether it is seasonal.** The data starts on 29 Jun with no prior year. The "August dip" explanation can't be tested here.
- **What responders think.** Every ticket is a handler's account. Quotes from responders ("nothing again this week. starting to wonder if im still even in the system") are relayed.
- **Who isn't writing in.** Handlers who didn't file tickets are invisible. Of the four interviewed in Lab A, only Ambrose appears.
- **Whether anyone acted on them.** The table has only open or closed. All 45 ping tickets are open, but there are no replies or dates for action.

---

## Key themes

| # | Theme | Tickets | Handlers | Filed | Takeaway |
|---|---|---|---|---|---|
| 1 | **Far fewer pings / "is my account still active?"** | 30 | 4 | 17 Aug onward | Handler-reported drop from about 10 to 12 a week to 1 to 8. Repeated follow-ups from the same four handlers. |
| 2 | **Gone before the responder could answer** | 15 | 11 | 12 Aug onward | Phone buzzes, responder unlocks it, job already gone. Handlers ask if there is a set time limit. |
| 3 | **Filter persistence** | about 16 | many | 4 Jul onward | Welcome feature, but resets after updates and shared-computer problems. |
| 4 | **Far-away pings (before 4.2 only)** | 6 | 3 | 4 Jul to 11 Aug | Responders pinged for jobs well outside their area. None after the release. |
| 5 | **Dark mode** | 4 | 4 | 16 Jul onward | A steady request before and after, unrelated to pings. |
| 6 | **Supply and other console asks** | the remainder | various | throughout | Requisition delays, back orders, wrong deliveries, field-failure reports with no reply, text size, sign-out timing, shared notes. Present before and after 4.2. |

---

## What the tickets tell us about release 4.2

4.2 shipped four things on 12 Aug: proximity weight up (45% to 60%) and recent acceptance down (40% to 25%), ping wait cut from 90 to 60 seconds, console filters that persist, and three defect fixes. Sources for the change list: the 4.2 wiki page and `how-dispatch-decides-who-to-ping.md`. Each item below is graded by how far the tickets alone can take us.

### Supported by the tickets

- **The two ping problems began with 4.2.** There are zero tickets of either kind before 12 Aug, and "gone before answer" starts on release day. This is the strongest finding, and it holds whatever the cause.
- **Filter persistence shipped and handlers like it.** Two tickets asked for it before the release, and thank-yous follow (3070, 3108). Its problems are side issues: filters wiping after updates (3052, 3072, 3080, 3142), loading the previous person's filters on shared computers (3054, 3123), and not following a handler across computers (3050, 3093). None of it explains the ping problems.
- **The three defect fixes show no sign of failing.** Duplicate push notifications (3008, 3020, 3047), tag ordering (3023) and the export time zone (3029) were all reported before the release. I found no ticket reporting any of them after it. That is absence of evidence, not proof.
- **The proximity change matches a pre-release complaint.** Six tickets between 4 Jul and 11 Aug describe pings for jobs far from where the responder works (3005, 3014, 3017, 3034, 3036, 3048). None appear after 12 Aug. The 4.2 page describes the change as "long requested by responders who cover wide areas", and these tickets are consistent with that.
- **No ticket asks for a shorter ping wait.** The tickets give no evidence of demand for the 90-to-60-second cut. Ticket 3039 asks for the opposite direction: a second or two to undo an accidental decline.

### Consistent with the tickets, but not established

- **"Gone before answer" and the 60-second wait.** The timing matches, the handler descriptions match ("phone buzzed, by the time i unlocked it, gone"), and the Support Lead made the same link in the wiki on 18 Aug. This is the most plausible link. The tickets can't confirm it, because none give the seconds a responder actually had. Ping delivery delays (3040, an older phone getting notifications late) could also contribute and predate 4.2.
- **"Far fewer pings" and the ranking change.** The ranking still asks everyone, so a quiet responder means someone ranked above them is taking the job first. Raising closeness to 60% would push responders who are farther from incidents down the list. That fits a story where the four quiet responders sit farther from where jobs occur. Nothing in the tickets says where they are.
- **The two ping problems may feed each other.** In the code, a ping that times out counts like a turn-down: it lowers recent acceptance by 0.12, and the score never fades back on its own. A shorter wait could therefore produce more timeouts and lower scores. Tickets 3118 and 3148 show responders whose first ping after days of silence was gone before they could answer. This is a hypothesis, and the reweighting also shrinks how much acceptance matters.

### Points against a simple explanation

- **The Undertow.** One of the four quiet responders. Before the release, a crew expected him for the clock tower job because he is "based right by there" (3048). A pure distance explanation doesn't obviously fit him.
- **Not all of the surge is 4.2.** 62 of the 107 tickets since 12 Aug are other themes: dark mode, Supply, text size and the rest. These are present before the release too.

### What the tickets can't tell us about 4.2

- Whether the **ranking change** or the **ping wait** (or both, or neither) produced each problem.
- Whether the quiet responders were already turning jobs down or missing pings. The Engineering Manager asked on 14 Aug whether 4.2 was meant to apply to them, because the config doesn't distinguish. No answer is recorded, and the tickets don't resolve it.
- Whether the quiet period is the August dip Priya expected. The tickets start on 29 Jun with no prior year, so it can't be tested here.

### What would settle it (not yet checked)

These need the database or people, not the tickets:
- **`pings`:** seconds between a ping being sent and withdrawn, and the share taken, turned down and missed, per responder before and after 12 Aug.
- **`travel_times`:** estimated against real minutes for the four quiet responders (4.1 moved proximity to travel-time estimates).
- **Wen Li** (built the ranking) and **Marcus Oyelaran** (Engineering Manager) on whether the reweighting was meant to apply to responders who turn jobs down.

---

## Update: checked against the pings table

I later checked the tickets against the `pings` table (1,696 pings, 16 responders, 29 Jun to 6 Sep). It confirms the two ping problems and corrects one detail. The table has no response-time column, so it can't show how long a responder actually had.

- **Ping wait:** After a missed ping, the next ping goes out about 92 seconds later before 12 Aug and about 62 seconds later after it. The 90-to-60-second change is live in the data.
- **Gone before answer:** Missed pings went from 25 of 1,085 (2.3%) to 110 of 611 (18.0%). All 16 responders are affected (4 to 9 misses each after 12 Aug, 0 to 4 before). It is easing, with weekly misses of 38, 28, 24 and 21.
- **Far fewer pings:** Real, but concentrated in four responders: Vesper (13.7 to 4.6 a week), Farlight (11.9 to 3.0), The Undertow (11.9 to 3.8) and Meteor Mite (11.1 to 3.8). They went from about 49 pings a week to 3, and took none in the last two weeks. The other 12 responders went from about 123 pings a week to 162.
- **Correction to the tickets:** The tickets named Farlight and The Undertow correctly, but also Halfmoon (11.0 to 8.9) and Corporal Ashgrove (10.0 to 7.8), which fell only about 20%, close to the overall dip in callouts. Vesper's and Meteor Mite's handlers (Dot and Kip) filed no tickets.
- **Handler baselines were accurate:** "About twelve a week" matches 11.9 for Farlight and The Undertow.
- **Not shown:** Why those four lost their pings. The steady slide fits the code's acceptance score, which never fades back, but the scores haven't been rebuilt. Meteor Mite and The Gale share a handler and an area but moved in opposite directions, so area alone doesn't explain it.

So the "What would settle it" list above is now partly done: `pings` is checked. `travel_times`, the acceptance-score rebuild, and Wen Li and Marcus Oyelaran remain.

---

## Where this leaves Lab B

Based on the tickets, here is what we found: after 12 Aug, handlers filed two new kinds of ping complaint that did not exist before the release: responders receiving far fewer pings (30 tickets, four handlers) and responders losing jobs before they can answer (15 tickets, eleven handlers). The tickets show timing and scale of the reports but cannot show frequency, reach or cause.
