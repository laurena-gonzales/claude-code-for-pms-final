# Dispatch 4.2: stack-ranked hypotheses

For engineering, product and, through the plain lines, handlers and responders. Ranked by strength of evidence, not by how many tickets each one explains. Each entry has an impact line that says which hurts more and whether that is measured or inferred. Data through 7 Sep 2026 (pings, travel times, support tickets, callouts, four handler interviews) plus the routing code. The fixes are proposals for Marcus Oyelaran and Wen Li, not decisions: nothing in the routing config changes without telling Marcus first. Revised after a role-played stakeholder review (two rounds, six roles). Fictional teaching scenario.

## Summary

- **What we know:** Pings that timed out rose from 2.3% to 18.0% after the 4.2 wait cut, across all 16 responders. Four responders were pushed so far down the list that they got about 3 pings a week, with none taken in the last two weeks.
- **What we don't know:** Why those four timed out first, whether the scores we rebuilt match the live ones, and whether a push ever reached the phone.
- **Test order:** Replay the ranking one setting at a time and log response times and push delivery first. A time-boxed 90-second test comes only after that.
- **Asks:** Wen Li for the real scores, how they are stored and the answer to the 14 Aug question. Marcus for the replay, the logging and the push data. Helen for approval of the time-boxed test.
- **Handlers:** Nothing goes out until Marcus has seen the holding line below.

## 1. Pings that timed out rose from 2.3% to 18.0% (about 8x) after the wait dropped to 60 seconds

- **Part of the same chain as hypothesis 2.**
- **In plain words:** Handlers report jobs disappearing before their responder could answer. Since 4.2 a ping stays on the phone for 60 seconds, not 90, and about 18 in every 100 now time out.
- **Technical:** 4.2 cut the ping wait from 90s to 60s. Timed-out pings went from 25 of 1,085 to 110 of 611, across all 16 responders. The rate rose about 8x and the count about 4.4x, because there were fewer pings overall. The next ping now goes out about 62s after a miss, against about 92s before. That shows the new timeout is applied, not that it causes the misses.
- **Read this with it:**
  - All three 4.2 changes (wait, proximity weight, acceptance weight) landed on 12 Aug, so timing alone can't single out the wait.
  - The code records a ping as missed whether or not the push reached the phone, so push delivery for the four is not yet ruled out.
  - The pings table has no response-time column, so we can't show responders needed more than 60s.
  - The wait alone doesn't explain why jobs nobody took fell back to 6% in the week of 31 Aug with the wait unchanged. That is unexplained.
- **Impact (measured):** Jobs nobody took rose from 3 to 8% a week to 13 to 14% for three weeks. The "gone before I could answer" theme is about a third of the ping tickets (15 of 45).
- **Confidence:** Likely. The rise is established; the wait as its cause is not isolated.
- **Cheapest test:** Replay the post-4.2 callouts changing one setting at a time (wait, weights, penalty) and log response times and push delivery for a week. Restoring 90s is a config change that needs a release and Marcus's sign-off, so it comes after the replay, as a time-boxed test and not a revert.
- **Proposal:** After the replay, a time-boxed 90-second test or a grace period, plus a response-time column so time-to-accept can be measured.

## 2. Timed-out pings push some responders so far down the list that their phones go almost silent

- **Part of the same chain as hypothesis 1.**
- **In plain words:** Handlers report that some responders' phones have stopped going off, and the pings show four responders whose pings dropped sharply. The tickets named two of the wrong responders, which was a mix-up and not anyone's fault. Handlers were right that some phones went quiet. When a phone stays quiet, a responder loses jobs, pay and trust that the app will call them.
- **Technical:** A timed-out ping counts like a turn-down (-0.12, against +0.08 for a take), the recent-acceptance score never fades back, and the break-even take rate is 60%. Vesper, Farlight, The Undertow and Meteor Mite fell about 70% in pings and took 13 of their 56 pings after 12 Aug (Vesper 5 of 17, Farlight 2 of 11, Meteor Mite 3 of 14, The Undertow 3 of 14), against 64 to 71% for the other 12. That take rate is measured on leftover pings, so it is partly an effect and not only a cause. Nobody is removed from the list: the four were asked last.
- **For:** The scores rebuilt from the pings (rebuilt, not live) fell for the four from about 0.92 on 12 Aug to about 0.13 on 25 Aug and 0.00 on 6 Sep, while the other 12 stayed at 0.75 to 0.96. Nightwell dipped to 0.44 and recovered to 1.00 in a week, as an example of a responder who kept getting pings. A score of 0.0 against 0.9 costs about 17 minutes of travel time in the ranking.
- **Against or gap:** The rebuild starts everyone at 0.5 on 29 Jun and assumes no reset (see the caveat below). The full re-ranking test timed out. We don't know why the four timed out first, and we haven't checked whether their availability hours changed.
- **Fairness to engineering:** The score and its 2019 rule predate 4.2, and 4.2 reduced the score's pull (a 0.9 against 0.0 gap was worth about 36 travel-minutes at weight 0.40 and about 17 at 0.25). The likely flaw, not yet proven, is the 60-second wait meeting an older rule. If this holds, the extra misses drive it, not the weight. This is a finding, not a fault.
- **Impact (inferred):** Consistent with the "phone never goes off" theme, 30 of the 45 ping-complaint tickets. The rise in jobs nobody took is consistent with hypotheses 1 and 2 together, and we can't yet split it between them. This is the bigger harm: a quiet phone costs a responder a whole week's work, where a lost race costs one job.
- **Confidence:** Likely, not proven.
- **Cheapest test:** Wen Li confirms whether past scores can be recovered, and gives today's real scores. If past scores don't exist, the replay uses the rebuilt ones and inherits their caveat. Also replay with a miss at half penalty, or with the score fading, and see whether the four keep their pings. Start logging scores from now so the 90-second test has real values.
- **Proposal:** Let the score drift back toward 0.5 over time (the 2019 TODO in the code), count a timed-out ping as less than a turn-down, or keep a floor above zero so no one stops being asked.

## 3. Out-of-area pings may feed hypothesis 2

- **In plain words:** Some pings are for jobs outside a responder's own area, and a ping that times out counts against the responder the same either way, even though a far-away job is harder to reach in time. No handler has reported this, so it isn't something to say to handlers yet.
- **Technical:** The acceptance score is one number per responder, not split by area. Every responder asked ahead of the one who took it gets the same -0.12 as a turn-down. Proximity counts distance but scores 0 past 45 minutes, and that responder is still asked.
- **For:** Pings for a responder's own area fell for all 16 after 12 Aug. Vesper's out-of-area share went from 16% to 41%, and her first four timed-out pings after the release were all for other areas.
- **Against or gap:** Untested, and the own-area comparison is confounded by travel time and by how far down the list the ping was. It may be an effect of timed-out pings passing callouts down the list, not a cause. "Own area" needs a definition (the code ranks only people available in the callout's region).
- **Confidence:** Lead.
- **Cheapest test:** Compare timed-out rates for own-area against other-area pings for all 16 responders, before and after 12 Aug, controlling for position in the list, and check whether the four's availability hours changed.
- **Proposal:** If it holds, stop counting timed-out pings on callouts far from a responder's area against their score, or weight the penalty by distance.

## Caveats and open questions

- **Does a release reset everyone's score?** The score history is kept in a plain in-memory dictionary with no history. Whether anything else loads or saves it depends on how the service is deployed (restarts, number of instances), which Wen Li would need to check. A reset would put everyone back at 0.5, so its effect depends on each responder's prior score: it lifts low scores and cuts high ones. The rebuilt scores in hypothesis 2 assume no reset. Not for handlers: they must never hear "reset."
- **Why did the four time out first?** Unknown. Candidates: response time (not measured), push delivery (not ruled out) and availability hours (not checked).
- **Why did jobs nobody took fall to 6% in the week of 31 Aug** with the wait unchanged? Unexplained, so the 13 to 14% should not be read as a steady state. The final week is partial.
- **Was the 4.2 ranking change meant to apply to responders who turn jobs down?** Marcus asked on 14 Aug and the answer is not recorded. This is a product-intent question, so Wen Li and Helen or the PM co-own it.

## Weak or not supported

- **The closeness weight (0.45 to 0.60): not supported by the travel-time check, and the 0.60 weight itself is untested.** Three of the four have accurate estimates, and two responders with badly wrong estimates (The Gale, Sgt. Falkirk) gained pings. Vesper's estimate is badly wrong too, and at 0.60 a 30-minute error costs 0.40 of score, so 4.2 may have amplified that separate defect.
- **A seasonal August dip (Priya's view): weak.** Callouts averaged 139.8 a week before 12 Aug and 118.5 after, down 15% (879 callouts over 6.3 weeks against 440 over 3.7 weeks, from the callouts table, final week partial). There is no prior-year data. A dip that size can't explain a rate rise of about 8x or a 70% drop for four responders.
- **Good news:** The six far-away-ping complaints filed between 4 Jul and 11 Aug stopped after the release.

## Decisions and asks

- **Wen Li [date]:** Today's real scores. Whether past scores can be recovered. How scores are stored and what a restart does. The answer to the 14 Aug question.
- **Marcus [date]:** The replay (one setting at a time), response-time logging and push delivery data for the four. A decision on interim relief for the four, for example a score floor or a one-off reset to 0.5. SCORE_FLOOR in `config.py` applies to all 16 and ships with a release, and a manual floor needs a code change or a one-off write, so it needs his sign-off and Wen Li's view on how to apply it. The four shouldn't wait weeks with a silent phone while tests run.
- **Helen [date]:** Approve a time-boxed 90-second test after the replay. What it displaces on the 4.3 roadmap is to be agreed with Helen. Availability Confidence was committed for 4.2 and not shipped. Its absence does not bear on the routing cause, and whether it remains a commitment is a separate conversation with Helen.
- **Gaps stated up front:** Time-to-accept can't be measured today. A replay without response times can only test the ranking, not why responders timed out.

## For Support: ticket themes and what to tell handlers

- **"Gone before I could answer" (about a third of ping tickets):** Likely explained by the shorter wait. Today: "4.2 changed how long pings stay on the phone."
- **"Phone never goes off" (about two thirds):** Not yet explained. Hypothesis 2 is consistent with it, but that depends on the real scores. Today: nothing about the cause.
- **Far-away pings (before 12 Aug):** Stopped after release. This is good news that can be shared.
- **Holding line, once Marcus has seen it and decided on any score floor:** "We know 4.2 changed how long pings stay on the phone, and we're checking whether that's behind what you're seeing. We will tell you by [date] what we found. Please don't change anything on your side."
- **Handler-facing text:** Use "fewer pings" and "jobs nobody took", never "score", "reset" or "locked out". Don't name the four responders to other handlers; tell each responder's own handler.
