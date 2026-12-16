# Review pack: what the working prototype shows

Fictional teaching scenario (Rook Industries). This is a text capture of `working-prototype.html` (open that file to see styling), taken at 6 Sep 2026, the last day of data. Everything is a snapshot of the real ping history; "treated as further away by N min" is how far down the ask-list a responder sits, rebuilt from their ping history (not the live value).

## The change being proposed (from the brief)
Hold the quick one-number fix. Measure first (log response times and push delivery; replay one setting at a time), then a time-boxed 1 to 2 week test of a 90-second ping wait, and design a way back for responders who have gone quiet. Three way-back designs are under test: (A) eases back over time (the gap halves every 7 days), (B) a timed-out ping counts half as much as a "no", (C) a floor (nobody treated as more than about 13 min further away). Success: timed-out pings back near 2 to 3% (18.0% now) and the four quiet responders get pings again. Not decided; Helen Achebe (Director of Product) decides, Marcus Oyelaran (Engineering Manager) signs off.

## Facts the screens are built on
- 4.2 (12 Aug) cut the ping wait from 90s to 60s. Timed-out pings rose from 2.3% to 18.0% across all 16 responders. Callouts nobody took: 11.1% since release (3 to 8% a week before).
- Four responders went almost silent (about 70% fewer pings): Vesper (handler Aunt Dot, Old Town), Farlight (handler Linda Pruitt, Uptown), The Undertow (handler Desmond Okafor, Harborside), Meteor Mite (handler Kip, Eastgate). Others rose. Kip's other responder, The Gale (Eastgate), got 21 pings last week against 13 usual.
- Captain Vantage (handler Mr. Ambrose, Hillcrest): 18 pings last 7 days vs 12 usual. Sgt. Bulwark (handler Halloran): 11 vs 9.
- Vesper: 70 of 86 pings taken before 12 Aug, 5 of 17 since; timed out 3% then 53%; last ping 1 Sep; 1 ping in the last 7 days vs about 14 usual. Farlight: 0 pings in the last 7 days, last ping 28 Aug, took 2 of 11 since release. Meteor Mite took 3 of 14, The Undertow 3 of 14.
- Handlers' tickets this period: "far fewer pings" and "gone before I could answer". The tickets named two wrong responders (Halfmoon and Corporal Ashgrove), a mix-up.
- Real handler interviews (Aunt Dot, Mr. Ambrose, Halloran, Kip) described jobs "gone before I could answer" and one responder quiet while another is swamped.
- Wording rules agreed earlier: never say "score", "reset" or "locked out" to handlers or responders; say "fewer pings" and "jobs nobody took"; say "pushed down the list". Don't name the four to other handlers.

## Prototype structure
Top bar: Rules toggle (Today (4.2) / Proposed) and, under Proposed, three way-back buttons. Tabs: Side by side (default), Phone: incoming ping, Phone: my pings, Console: roster, Console: responder. "Side by side" shows Vesper's phone (switch between My pings and Incoming ping) on the left and Aunt Dot's console page for Vesper on the right, with a release-context overview below.

## Screens, TODAY (4.2)

### Phone: incoming ping (Vesper)
"New callout · Old Town. A retired lion tamer has barricaded the public library." Big countdown "60s", bar, "60-second wait (today) · clock paused". Buttons: Take it, Turn down. Below: Start the clock, Skip ahead 15s, Start over. Underneath: "Start the clock, then take it, turn it down, or let it run out."
If the clock runs out: "Gone. The 60 seconds ran out. This callout was passed to the next responder." (today only, a button "Answer anyway, at Ns" until 90s, with the note "Today this answer is too late. The proposal would still count it.") Then two result cards: "Today's rules (60 s): Timed out: passed on. Treated as further away by 19 min → 19 min" and "Proposed (90 s, eases back): Timed out: passed on. Treated as further away by 13 min → 16 min", plus a line "Vesper's position is her rebuilt level on 6 Sep under each set of rules. One ping moves it a little, which is why the way back matters more than any single answer."

### Phone: my pings (Vesper)
"Pings in the last 7 days: 1. You usually get about 14 a week." "Your last ping: 1 Sept · timed out." Bar chart "Pings per week" (blue before 12 Aug, orange after, 12 Aug line). "No reason is shown today (assumed for this mock)."

### Console: roster
"Today the console shows each responder with no quiet flag (assumed for this mock). Click a responder." Columns: Responder, Handler, Area, Pings last 7 days, Usual a week, Last ping, Treated as further away by, Status. 16 rows alphabetical, e.g. Farlight / Linda Pruitt / Uptown / 0 / 12 / 28 Aug / 19 min; Meteor Mite / Kip / Eastgate / 1 / 11 / 5 Sept / 19 min; The Undertow / Desmond Okafor / Harborside / 1 / 12 / 5 Sept / 19 min; Vesper (tagged "Aunt Dot's") / 1 / 14 / 1 Sept / 19 min; Captain Vantage / Mr. Ambrose / Hillcrest / 18 / 12 / 6 Sept / 2 min; The Gale / Kip / Eastgate / 21 / 13 / 5 Sept / 1 min. Status column empty.

### Console: responder page (Vesper, looked after by Aunt Dot)
Four tiles: Pings last 7 days 1 (usually about 14 a week); Taken before/since 12 Aug: 70 of 86 → 5 of 17; Timed out before/since: 3% → 53%; Treated as further away by 19 min (on 6 Sep). Two charts: pings per week; "How much further away Vesper is treated as being (minutes)" over time with a 12 Aug marker. "No reason is shown today." Table of recent pings (date, outcome, area, callout text): 1 Sept timed out, 26 Aug timed out, 24 Aug turned down, 23 Aug timed out, 23 Aug turned down, 23 Aug timed out (Lakeshore), 19 Aug timed out, 17 Aug taken. A collapsed "Engineering detail" section holds the actual number and rules.

## Screens, PROPOSED (design A, eases back, unless stated)

### Phone: incoming ping
Same screen with "90s" and "90-second wait (proposed)". A late answer between 60 and 90 seconds now counts as taken. Result cards as above.

### Phone: my pings
Same top and chart, plus a panel "Why your phone has been quiet": "9 of your last 17 pings timed out. Timed-out pings lower how often you are asked. Right now you are treated as if you were about 13 minutes further away than you are (it would be 19 under today's rules). Under the proposal this eases back: it halves every week you are not asked. The wait is 90 seconds." (Design B: "...about 10 minutes... a timed-out ping counts half as much as a 'no'." Design C: "...about 13 minutes... there is a limit: nobody is treated as more than about 13 minutes further away than they are.")

### Console: roster
"Anyone whose pings in the last 7 days fell under half their usual is flagged as quiet, and the reason is on their page. Click a responder." Quiet responders sorted to the top with an orange "Quiet" chip: Farlight, Meteor Mite, The Undertow, Vesper. The "treated as further away" column drops: Farlight 12 min, Meteor Mite 14, The Undertow 13, Vesper 13 (design A). Healthy responders move slightly (e.g. Captain Vantage 3 min, Sgt. Falkirk 7, The Drift 8).

### Console: responder page (Vesper)
Header gets an orange "Quiet" chip. Tile "Treated as further away by 13 min, today: 19 min". The minutes chart shows today (dashed grey) and the proposal (purple). A panel "Why this responder is quiet": "9 of 17 pings since 12 Aug timed out (53%), against 3 of 86 (3%) before. Timed-out pings lower how often a responder is asked, and until now that has not eased back. Under the proposal it halves every 7 days."

## Release-context overview (below the side-by-side)
Three cards: "What happened after 4.2" (wait 90s to 60s; timed-out 2.3% to 18.0%; four responders down about 70%; callouts nobody took 11.1% vs 3 to 8%; "likely, not proven: levels are rebuilt, not live"); "What we'd do instead of a quick fix" (1 measure first, 2 time-boxed 90s test, 3 a way back for quiet responders; interim relief needs Marcus because the floor applies to all 16 and ships with a release); "How we'll know it worked" (timed-out near 2 to 3%; the four get pings again; two open questions). A table "Today vs the proposal" for wait, timed-out cost, way back, phone, console, Vesper's position.

## Footnote on the page
Source is the Rook pings, callouts and responders tables, embedded as a snapshot. Levels are rebuilt from pings starting everyone at neutral on 29 Jun, not the live values. The proposal is replayed on the same history, so it shows how the level would have moved, not who would have been asked instead. The 7-day easing, half penalty and 0.30 floor are illustrative. What "today" shows on the phone/console is assumed; the quiet flag is part of the proposal, not an existing feature.
