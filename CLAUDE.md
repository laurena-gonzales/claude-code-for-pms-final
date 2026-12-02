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
- **Not yet read:** the wiki's Customer interviews and Research pages.
