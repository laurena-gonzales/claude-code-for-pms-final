# Dispatch routing: written requirements vs the code

Sources: the Rook wiki (Rook Dispatch one-pager, the 4.2 page and its comments, the roadmap items "Change to who gets pinged" and "Ping timeout tuning"), Priya's handoff (21 Aug), and the code in `00-rook/code/dispatch-routing/` (`config.py`, `routing.py`, `offer.py`, `history.py`, `availability.py`, `CHANGELOG.md`). Rook is fictional.

There is no formal spec for routing. Priya's handoff says so: "There is no written description of how we decide who gets pinged." The only descriptions are the code, a few code comments, and `00-rook/company/notes/how-dispatch-decides-who-to-ping.md`, which was written from the code.

## Written statements checked against the code

| Written statement | Source | What the code does |
|---|---|---|
| "Weight proximity more heavily when ranking who gets pinged" | Roadmap item, Committed for 4.2 | Matches. Proximity went from 0.45 to 0.60 and recent acceptance from 0.40 to 0.25. |
| "Tune how long a ping waits for an answer before it moves on" | Roadmap item, Committed for 4.2 | Matches in spirit. The wait went from 90 to 60 seconds. No target value, reason or limit is written down. |
| Proximity change was "long requested by responders who cover wide areas" | 4.2 page, Priya's handoff | The tickets agree: the far-away-ping complaints stop after 12 Aug. |
| "Dispatch ranks every available responder" | Rook Dispatch one-pager | Matches. `routing.py` removes nobody. |
| A ping "turned down, or missed because nobody answered in time, moves to the next responder" | Rook Dispatch one-pager | Matches in `offer.py`. |
| Acceptance rate is the share of pings "taken rather than turned down or missed" | Rook Dispatch one-pager | Matches the way the score counts a miss as a turn-down. |
| Routing config "ships as part of the release," not a handler setting | Rook Dispatch one-pager | Matches `config.py`. |
| Time-to-accept, "median seconds from ping sent to ping taken" | Rook Dispatch one-pager | Can't be checked. The `pings` table has no response-time column. |

## Never written down

**Built, and only visible in the code**
- **The recent-acceptance score.** It starts at 0.5 and moves +0.08 for a take and -0.12 for a turn-down, capped at 0 and 1. The 60% break-even that follows from those numbers is written nowhere.
- **A miss counts like a turn-down.** The only statement is one code comment ("Same either way — we asked and we didn't get a yes").
- **Everyone ahead of the winner is penalised.** If the third responder on the list takes a callout, the first two are marked as declined. This is in `offer.py` only.
- **The score never fades back.** The only mention is the 2019 TODO in `history.py`, which leaves the question open.
- **The score is one number per responder.** It ignores callout area and time of day, and `history.py` keeps it in memory only. Whether anything else saves it is unknown.
- **The skills rule.** The score is the share of required tags the responder has, and a callout with no tags gives everyone 1.0.
- **The 45-minute cutoff.** Anyone 45 minutes or more away scores 0 on closeness.
- **The ending when nobody says yes.** The code gives up and assigns nobody. The one-pager only says an unanswered ping "moves to the next responder."
- **The weights and the 60 seconds.** The numbers 0.60, 0.25 and 60 appear in no written requirement, and neither does the reasoning behind them.

**Built, but the code isn't in the folder**
- **The travel-time estimate**, introduced in 4.1. The data shows it gives Vesper, The Gale and Sgt. Falkirk estimates about 27 to 32 minutes too long. No written description exists to compare that with.

**Written only in a code note, for another team**
- **The availability record shape.** `availability.py` says Rook Supply reads it and to tell the Supply team before changing it.

**Never built, and never written down either**
- A rule that a responder who falls behind still gets some pings, or a way for them to recover.
- Any check that the 60-second wait is long enough for responders to answer.

## Not in the roadmap or release notes

- **Availability Confidence** is committed for 4.2 on the roadmap but is not in the 4.2 release notes or the changelog, and nothing by that name is in the code folder.

## Open questions only the Staff Engineer or Engineering Manager can answer

- Was the 4.2 ranking change meant to apply to responders who have been turning jobs down? (The Engineering Manager asked on 14 Aug; no answer is recorded.)
- Should a miss cost the same as a turn-down?
- Should the score fade back toward neutral?
- What was the 60 seconds based on?
- Are scores saved anywhere outside the running service?
