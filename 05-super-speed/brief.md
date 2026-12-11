# Brief: test before we change the number

**To:** Helen Achebe (decides), Marcus Oyelaran and Wen Li (act). **From:** the Dispatch PM. Fictional teaching scenario. Built on `04-x-ray-vision/ranked-hypotheses.md`; clickable version in `prototype.html`.

## The ask

Hold the one-number fix that engineering says could ship this afternoon. Approve a short sequence instead: measure, run a time-boxed 90-second test, and design a proper way back for responders who have gone quiet.

## The problem

- **Pings are timing out:** Pings that timed out rose from 2.3% to 18.0% (about 8x) after 4.2 cut the wait from 90 to 60 seconds. *Likely, not isolated: all three 4.2 changes landed on 12 Aug.*
- **Four responders went almost silent:** Their pings fell about 70% (about 49 a week to 3, none taken in the last two weeks). A timed-out ping costs a responder 0.12 and a take earns 0.08, and the score never fades back, so they were asked last and could not climb out. Scores rebuilt from the pings fell to about 0.00 for the four while the other 12 stayed at 0.75 to 0.96. *Likely, not proven: the scores are rebuilt, not live.*

## Why not just change a number

- **One number can't fix both problems.** Restoring 90s should stop most timeouts, and a first-order model puts them back near 2.4% and callouts nobody took near 6.7% (from 11.1%). That model assumes responders answer at the same speed as before, and it can't say whether the four would get pings back.
- **The four are already at the bottom.** Their rebuilt scores are at about 0.00 and they get about 3 pings a week, so a longer wait alone leaves little to lift them. This is inferred from the code, not tested.
- **We couldn't tell if it worked.** The pings table has no response times, so time-to-accept can't be measured and a late answer looks the same as silence.
- **It leaves Wen Li's 2019 question unanswered:** should the score fade back?

## What we would do instead

1. **Measure first (Marcus and Wen Li, [date]):** Log response times and push delivery for the four. Replay the post-4.2 callouts changing one setting at a time (wait, weights, penalty) with the real scores. Wen Li confirms whether past scores can be recovered.
2. **Then a time-boxed 90-second test (Helen approves, Marcus signs off, [date]):** One to two weeks with an end date set up front. It needs a release. What it displaces on the 4.3 roadmap is Helen's call.
3. **A designed way back for quiet responders (the replay and test choose):** The score eases back toward neutral over time, a timed-out ping costs less than a turn-down, or a floor above zero. Interim relief for the four needs Marcus's sign-off, because the score floor applies to all 16 responders and ships with a release.

## How we'll know it worked

- Timed-out pings back near 2 to 3% (18.0% now).
- The four get pings again: their share of pings moves from about 2% toward an equal share (6.25%) and they take jobs.

## Briefly, what this leaves out

- **Closeness weight and the seasonal dip:** Left out. The travel-time check doesn't support the first, and the second is weak (callouts down 15%, no prior-year data).
- **Out-of-area pings:** Still a lead. The replay can test it, but nothing here depends on it.
- **Roadmap trade-offs, including Availability Confidence:** Helen's call, not decided here.
- **Handler console controls:** Letting handlers adjust penalties is a bigger build, so not now.

## Risks and open questions

- The four's timeouts may not be late answers. If they are push failures or hours that changed, a longer wait won't help them, and step 1 is how we find out.
- Nothing goes to handlers until Marcus has seen the holding line.
- Was the 4.2 change meant to cover responders who turn jobs down? Marcus asked on 14 Aug and the answer is not recorded.
