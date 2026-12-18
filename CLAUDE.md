# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

Built from the Rook wiki (About Rook, Glossary, Team directory, Releases, Q3 roadmap, Product briefs, 4.2 page and comments), Priya's handoff, and `00-rook/code/dispatch-routing/`. Wiki pages date from July to early September 2026; recheck the wiki before relying on any status below.

The user is the new PM for Rook Dispatch, replacing Priya Raghunathan (left 21 Aug 2026). They started Monday 24 Aug, per the 28 Aug comment on the 4.2 page.

### Company and products
Rook Industries (founded 2014, 241 staff, HQ Site Aleph) sells coordination and provisioning software to independent masked responders and the handlers and quartermasters who support them, on a per-responder subscription. Releases ship monthly as 4.x.
- **Rook Dispatch (this PM's product).** Ranks available responders for an incident, pings the top one, and moves down the list on a turn-down or missed ping. Handlers use a web console; responders a native phone app. Headline metric is acceptance rate (share of pings taken); also time-to-accept (median seconds) and coverage gap (incidents with no responder holding the required tags).
- **Rook Supply.** Gear requisitions, quartermaster approval, maintenance schedules. Supply reads Dispatch's Responder Availability Record (Dispatch writes it) to schedule maintenance; tell the Supply team before changing its shape.
- **Confidentiality.** Rook stores no mapping from responder cover identity to legal identity. Never try to work out who anyone is, and read Security Policy 4.1 before designing anything that touches responder records.

### People (wiki comments use roles; this maps them)
- Marcus Oyelaran, Engineering Manager, Dispatch (Site Aleph). Start here when unsure. Can pull rough numbers.
- Wen Li, Staff Engineer, Dispatch (Berlin). Built the ranking. Was away 14-24 Aug.
- Helen Achebe, Director of Product (Site Aleph). Owns roadmap and commitments. This PM's director.
- Sofia Marino, Product Designer (Site Aleph). Owns console and phone app; ran the September interviews.
- Ravi Menon, Data Analyst (Singapore). Reports weekly on how often responders take pings.
- Nadia Hoffmann, Support Lead (Berlin). Owns tickets; hears handler complaints first.
- Priya Raghunathan, former Dispatch PM. Wrote the handoff.

### Vocabulary
- **Callout**: request for a responder to attend an incident. **Ping**: one callout offered to one responder. **Taken / turned down / missed**: yes / no / no answer in time; the last two both pass it on and both lower the responder's recent-acceptance score.
- **Ping wait**: how long a ping stays on a phone (set per release, same for everyone). **Routing priority**: the score that ranks responders. **Capability tag**: e.g. flight, hazmat-tolerant, aquatic, de-escalation.
- **Handler** looks after a responder or small group. **Quartermaster** owns equipment and approvals (Supply). **Mutual aid**: responders covering for each other across areas; unsupported, on the Q4 exploration list.

### How ranking works (from the code, release 4.2)
Everyone available is scored and asked in order; nobody is removed. Score = 0.60 x proximity (travel time, 0 at 45+ min) + 0.25 x recent acceptance + 0.15 x capability match. Recent acceptance starts at 0.5, gains 0.08 per taken, loses 0.12 per turned down or missed, and never fades on its own. Settings live in `config.py` and ship with a release; tell the engineering manager before changing them. Full write-up: `00-rook/company/notes/how-dispatch-decides-who-to-ping.md`. The travel-time code is not in the folder.

### Where things stand
- **Releases:** 4.0 (7 Apr): console navigation, profile redesign, routing override audit log. 4.1 (16 Jun): travel-time proximity, bulk callout, push reliability. 4.2 (12 Aug): proximity weight 0.45 to 0.60, recent acceptance 0.40 to 0.25, ping wait 90s to 60s, console filters persist, three defect fixes.
- **After 4.2 (comments, 13-28 Aug):** Support Lead reported callout tickets about 3x normal since Wed 12 Aug (release day), still elevated 26 Aug, roughly two thirds "phone never goes off" and one third "gone before I could answer". Priya and the Engineering Manager expected a seasonal August dip; no weekly numbers are in the sources, so that is unconfirmed. The Engineering Manager asked on 14 Aug whether the ranking change was meant to apply to responders who have been turning jobs down; the config does not distinguish them. The Staff Engineer was away and no answer is recorded. On 28 Aug the Engineering Manager proposed regrouping on 4.2 after the new PM had a week.
- **Q3 roadmap (last reviewed 30 Jun; Priya owned all items):** committed for 4.2: change to who gets pinged, ping timeout tuning (both in the 4.2 notes) and Availability Confidence (not in the 4.2 notes). Committed for 4.3: requisition approval chains (Supply). Exploring for Q4: handler phone app, shared cover between responders. Which squeezed-out items are still commitments is unconfirmed with Helen Achebe.
- **Briefs:** Bulk Callout (shipped 4.1) and Routing Override Audit Log (shipped 4.0) are done. Handler Phone App is Q4 exploration, unstaffed. Requisition Approval Chains (Supply) bundles several asks, phasing TBD.
- **Priya's handoff:** routing is the risk; talk to Helen Achebe about roadmap commitments; she cautions against a revert debate on 4.2.
- **Module 2 sources (the wiki's Customer interviews and Research pages, read in Module 2):** the Customer interviews database holds four handler calls (Aunt Dot, Mr. Ambrose, Halloran, Kip, 2-5 Sep) for the console redesign; the Research page only embeds it. They describe jobs "gone before I could answer" and one responder quiet while another is swamped, but none name a 4.2 change or a cause. Only Ambrose also filed a ticket (3051, 13 Aug).
- **Tickets (`support_tickets`, 155, 29 Jun-7 Sep):** about 8 a week before 12 Aug, 21 to 32 a week after. 45 of the 107 filed since release are two ping complaints, none before it: 30 "far fewer pings" (4 handlers) and 15 "gone before answer" (11 handlers). Six far-away-ping complaints (4 Jul-11 Aug) stop after release, and no ticket asked for a shorter ping wait.
- **Pings (`pings`, 1,696, 16 responders, no response-time column):** missed pings went from 25 of 1,085 (2.3%) to 110 of 611 (18.0%), spread across all 16 responders. The gap after a missed ping went from about 92s to 62s, confirming the 60s wait. Four responders (Vesper, Farlight, The Undertow, Meteor Mite) fell about 70% (about 49 pings a week to 3, none taken in the last two weeks) while the other 12 rose (about 123 to 162). The tickets wrongly named Halfmoon and Corporal Ashgrove (only about 20% down). Callouts nobody took ran 3% to 8% a week before, 13% to 14% for three weeks after, 6% in the week of 31 Aug.
- **Still open:** why those four lost their pings. Untested: the acceptance score never fading after misses, and closeness at 60% (`travel_times` not yet checked; Meteor Mite and The Gale share Eastgate and a handler yet moved opposite ways). Also whether the reweighting was meant to cover responders who turn jobs down (Engineering Manager's 14 Aug question, still unanswered) and which Q3 commitments Helen Achebe still holds.
- **Module 2 outputs in `02-super-hearing/`:** strategy-one-pager.md (stack-ranked hypotheses), lab-b-tickets-summary.md, tickets-timeline.html and module-2-hype.html.
- **Module 3 (`03-rewind/`):** the number to defend is missed pings 2.3% to 18.0% (25 of 1,085 to 110 of 611), all 16 responders. `responders-share-of-pings.html` shows each responder's share of all pings: Vesper, Farlight, The Undertow and Meteor Mite fell about 4 to 5 points while others gained 1 to 4.
- **Score and travel-time checks (rebuilt from `pings` and `travel_times`):** travel time does not explain the four (only Vesper, The Gale and Sgt. Falkirk have estimates 27 to 32 min too long, and The Gale and Falkirk gained). The recent-acceptance score rebuilt from pings fell to about 0 for the four by 27 Aug to 5 Sep while the other 12 stayed at 0.75 to 0.96, which fits a never-fading score locking them out after 60-second misses; 4.2 cut the acceptance weight, so the 60s wait plus the never-fading score is the likely flaw. Not proven.
- **Still open after Module 3:** why the four missed first (no response-time column), whether the reconstructed scores match the real ones, the callout-level re-ranking (timed out), the Engineering Manager's 14 Aug question, and which Q3 commitments Helen Achebe still holds.
- The responder I picked: Vesper
- **Module 4 (`04-x-ray-vision/`):** `code-vs-written-requirements.md` shows there is no written spec for routing. The score rules (+0.08 / -0.12, a timed-out ping counts like a turn-down, everyone asked ahead of the winner is penalised, the score never fades, the 45-minute cutoff, scores kept only in memory) and the numbers 0.60, 0.25 and 60s are written only in the code.
- **`ranked-hypotheses.md` (also a private Claude doc):** ranked by evidence: 1) the 60s wait, timed-out pings 2.3% to 18.0% (about 8x); 2) timed-out pings push four responders down the list (never-fading score, 60% break-even); 3) out-of-area pings, a lead. Caveats: a release may reset the in-memory scores; closeness weight untested; seasonal dip weak (callouts 139.8 to 118.5 a week, down 15%, no prior-year data).
- **Stakeholder review:** the ranking was tested by role-played stakeholders (Marcus, Wen Li, Helen, Nadia, Ravi, Aunt Dot, run as Opus and Sonnet), not the real people. They all accepted the order; the real Wen Li and Marcus still need to confirm.
- **Still open after Module 4:** real live scores and whether past ones exist, whether scores are saved across restarts, push delivery for the four, why the four timed out first, a replay changing one setting at a time, the 14 Aug question, and the owner dates in the note (left as [date]).
- **Module 5 (`05-super-speed/`):** Helen's request (`director-request.txt`) asked for a one-pager, ideally clickable, on what to build instead of quietly changing a number (engineering says the fix is small; Wen left a 2019 note asking whether the score should fade). The PM wrote it from their own point of view, built on hypotheses 1 and 2 together, not from the responder's.
- **`brief.md` and `prototype.html`:** the ask is to hold the quick fix, then measure first (response-time and push logging, a one-setting-at-a-time replay), run a time-boxed 90-second test, and design a way back for quiet responders (score eases back, a timed-out ping costs less than a turn-down, or a floor above zero; the tests choose). Success: timed-out pings back near 2 to 3% (18.0% now) and the four getting pings again. Left out: closeness weight and seasonal dip; out-of-area pings, roadmap trade-offs and handler console controls get one line each. The prototype is a decision page (ship the quick fix, test first, restore 90s) that opens each option's plan.
- **First-order model (not saved to a file):** restoring 90s with the ping stream held fixed gave timed-out pings of about 2.4%, taken about 75.2%, and callouts nobody took about 6.7% (from 11.1%). It assumes responders answer at the same speed and cannot say whether the four get pings back; the four's rebuilt scores are about 0.00.
- **Still open after Module 5:** the `[date]` placeholders, what a 90-second test displaces on the 4.3 roadmap (Helen's call), the real live scores and response times, and whether Helen or the real Marcus and Wen Li have seen the brief.
- **`working-prototype.html` (05-super-speed, added after the brief):** a standalone mock on a snapshot of the real pings (16 responders, 6 Sep): side-by-side responder phone and console, a Today (4.2) / Proposed toggle, four way-back designs (eases back, passed-on costs less, a floor, guaranteed re-entry), a live ping demo, and a team-only presenter view. A "View as" switch simulates roles: handlers see only their own responders, and minutes appear only in the presenter view and Engineering detail.
- **Prototype review (`review-pack.md`):** ten role-played responders and handlers (Opus, Sonnet, Haiku) reviewed it over three rounds and all ended aligned, not the real people. Blockers fixed: handler privacy, no-blame phone wording, no minutes on phones, the effect on busy responders (The Gale, Captain Vantage). Team only for now; handlers get a plain notice, not the prototype.
- **Still open after the prototype:** names and dates left as placeholders (contact, reply time, interim-relief date, who checks the busy-responder limit and can stop the test, notice sender), the effect on pings per week for busy responders under three of the four designs (not modelled), and whether past late answers can be identified (no response-time column).
- **Module 6 (`06-sidekicks/`, `.claude/skills/review-checklist/`):** the skill `review-checklist` checks a brief on problem and evidence, owner and open questions, and success measure and baseline, and hands back Ready / Send back / Not ready plus one question for the author. A scheduled task `monday-brief-review` (Mondays, about 9:13 AM, runs only while the app is open) is set up to run it on the four briefs in `06-sidekicks/briefs/` and `05-super-speed/brief.md`; its first run from the session was blocked, so `monday-run.md` was first written by hand on 15 Dec 2026, then replaced by the task's own run on 17 Dec 2026.
- **Brief review results:** Bulk Callout, Handler Phone App and Requisition Approval Chains are Not ready (two checks fail each). Routing Override Audit Log (no success measure) and the director brief (`[date]` placeholders, Marcus's 14 Aug question unowned) are Send back. The PM would send back Requisition Approval Chains first.
- **`final-presentation.html` (top of the folder):** a Tube-style "Release 4.2 Line" deck: a clickable line map (eight stops, one per module, with a branch for the four quiet responders and one for the ranked hypotheses), a station page per stop with a "Mind the gap" caveat strip, a score game, a before/after bars toggle, and the working prototype embedded live. The deck is written in plain language (no AI jargon: "checklist", "pretend reviewers", "rough estimate"), and comic, brick and newspaper themes were tried and dropped. Its responder bars show seven of the 16 responders, because the notes only give weekly pings for those; Aunt Dot's only exact recorded words are "just sits there".
- **Still open after Module 6:** the task has run once (17 Dec 2026, started by hand with "Run now") but not yet on its Monday schedule, the briefs were judged only on what is written in them (the notes say Bulk Callout and the Routing Override Audit Log shipped in 4.1 and 4.0), and everything open after Modules 4 and 5 still stands.
- **Course check before the LMS:** every module's prompts and "What I found" lines are filled except Module 1's `prompts.md`, which the student chose to leave blank. All Module 5 and 6 files are in place (`brief.md`, `prototype.html`, the skill, `monday-run.md` written by the scheduled task's own run on 17 Dec 2026, and `final-presentation.html`). The repo must stay Public until the course ends.
