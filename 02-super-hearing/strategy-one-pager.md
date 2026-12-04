# Rook Dispatch: 4.2 ping problems, one-page strategy

Draft for the Dispatch PM. Data through 7 Sep 2026: `pings` (1,696), `support_tickets` (155), four handler interviews. Fictional teaching scenario.

## 1. Problem and current situation

- **Missed pings:** Since 4.2 shipped on 12 Aug, responders miss 18% of pings against 2% before.
- **Four responders going quiet:** Vesper, Farlight, The Undertow and Meteor Mite have lost about 70% of their pings, while the other 12 get more.
- **Impact so far:** Callouts nobody took rose from about 3% to 8% a week to 13% to 14% for three weeks (6% in the week of 31 Aug), tickets are about 3x normal and still open, and the team has treated it as a seasonal August dip.

## 2. How we know and supporting data

- **Pings table:**
  - Missed pings are up about 7x (25 of 1,085 before, 110 of 611 after).
  - The gap after a missed ping fell from about 92 to 62 seconds, confirming the 90-to-60-second cut.
  - The four responders dropped from about 49 pings a week to 3, with none taken in the last two weeks.
- **Tickets:** 45 of the 107 tickets filed since release are the two ping complaints ("gone before I could answer" and "far fewer pings"), and there were none before 12 Aug.
- **Interviews and a correction:** Four handlers describe the same symptoms and name no cause, and the tickets named two wrong responders as quiet (Halfmoon and Ashgrove fell only about 20%).

## 3. What we want to do about it (stack-ranked hypotheses)

1. **The 60-second ping wait drives the missed pings.**
   - Timing, pings data and ticket wording all line up.
   - Test first: restore a longer wait or add a grace period, the cheapest change to try.
2. **The never-fading acceptance score turns misses into lasting silence for four responders.**
   - A missed ping counts like a turn-down (minus 0.12) and never recovers.
   - Test: let the score fade, or count misses less heavily.
3. **The closeness weight (45% to 60%) pushes out responders with longer estimated travel times.**
   - It fits the pre-4.2 far-away-ping complaints, but Meteor Mite and The Gale share an area and moved in opposite directions.
   - Ranks last until `travel_times` is checked.

## 4. Gaps in understanding

- **No response times:** The `pings` table doesn't show how long responders actually had, and there are no responder voices, only handlers.
- **Hypotheses 2 and 3 are untested:** We haven't rebuilt the acceptance scores or checked `travel_times`, and a roughly 15% dip in callouts can explain a mild drop but not a 70% one.
- **Open questions:** Was the ranking change meant to cover responders who turn jobs down (the Engineering Manager asked on 14 Aug, no answer recorded), and which squeezed-out Q3 commitments, including the unshipped Availability Confidence, does Helen Achebe still hold?

## 5. Next steps

- **This week:** Rebuild each responder's acceptance score from their ping history and check `travel_times` for the four, to confirm or drop hypotheses 2 and 3.
- **Before any change:** Bring the findings to Marcus Oyelaran and Wen Li before anything in `config.py` changes, and ask Wen Li whether the reweighting was meant to include responders who turn jobs down.
- **Then:** Take a fix-forward proposal and the roadmap-commitments question to Helen Achebe, and tell Nadia Hoffmann which handlers' tickets are explained so Support can reply.
