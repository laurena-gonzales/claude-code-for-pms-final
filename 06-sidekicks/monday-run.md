# Brief review: monday-run

Run by hand on 15 Dec 2026 with the `review-checklist` skill, because the scheduled task (`monday-brief-review`, Mondays about 9:13 AM) had not run yet. The scheduled task writes this same report when it runs. Each brief was judged only on what is written in it. Fictional teaching scenario.

## Summary

| Brief | Verdict | Problem and evidence | Owner and open questions | Success measure and baseline |
|---|---|---|---|---|
| Bulk Callout (12 Jan 2026) | Not ready | Pass | **Fail** | **Fail** |
| Handler Phone App (8 Sep 2026) | Not ready | Pass | **Fail** | **Fail** |
| Requisition Approval Chains (14 Jul 2026) | Not ready | Pass | **Fail** | **Fail** |
| Routing Override Audit Log (5 Mar 2026) | Send back | Pass | Pass | **Fail** |
| Director brief, `05-super-speed/brief.md` | Send back | Pass | **Fail** | Pass |

## Bulk Callout

**Verdict:** Not ready

**Failed checks**
- Owner and open questions: no owner, and the open questions have no owner or date. "Flagging this for whoever picks it up next quarter... nobody's picked it up yet."
- Success measure and baseline: a measure is named but there is no starting number. "we don't have a clean baseline for it yet."

**Passed checks:** Problem and evidence

**Question to send the author:** Who will own this, and who will get a baseline for time-to-full-coverage, by what date?

## Handler Phone App

**Verdict:** Not ready

**Failed checks**
- Owner and open questions: the owner is not staffed to build it. "Not yet staffed for a build."
- Success measure and baseline: there is no starting number. "No baseline number yet."

**Passed checks:** Problem and evidence

**Question to send the author:** Who will be staffed to build this, and who will count how often handlers miss a status change today, by what date?

## Requisition Approval Chains

**Verdict:** Not ready

**Failed checks**
- Owner and open questions: the one open question has no owner or date. "How much of the above ships together versus in phases — TBD."
- Success measure and baseline: the target is "zero" but there is no count of requisitions over $2,000 that ship with one sign-off today. "We'll know it's working when that number is zero."

**Passed checks:** Problem and evidence

**Question to send the author:** Who decides which of the asks ship first, and by what date?

## Routing Override Audit Log

**Verdict:** Send back

**Failed checks**
- Success measure and baseline: the brief has no success measure at all. It ends at "Small, contained, ready to build."

**Passed checks:** Problem and evidence; Owner and open questions

**Question to send the author:** What would the support lead count to show the log is working, and what is that number today?

## Director brief (`05-super-speed/brief.md`)

**Verdict:** Send back

**Failed checks**
- Owner and open questions: `[date]` placeholders on the first two steps ("Marcus and Wen Li, [date]"), and an open question with no owner or date ("Marcus asked on 14 Aug and the answer is not recorded").

**Passed checks:** Problem and evidence; Success measure and baseline

**Question to send the author:** Who answers Marcus's 14 Aug question, and by what date will each of the three steps happen?

## Send back first

Suggested from the checks alone, for you to confirm or change: **Requisition Approval Chains**. It fails two checks, so it is Not ready. It already has an owner team, so one question (who decides the phasing, and by when) can go to someone who can answer. Bulk Callout and Handler Phone App also fail two checks, but they have no one to send the question to.

The choice for Lab B is yours. Add your own reason in `prompts.md` at wrap-up.
