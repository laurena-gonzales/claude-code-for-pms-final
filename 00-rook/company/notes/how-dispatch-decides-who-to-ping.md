# How Dispatch decides who to ping

Source: the dispatch-routing code (`routing.py`, `offer.py`, `history.py`, `config.py`), as of release 4.2.

## The short version

When an incident comes in, Dispatch builds a list of every responder who is available in that region at that moment. It gives each one a score, sorts the list from highest to lowest, and pings them one at a time from the top. The first responder to take it gets the incident.

Nobody is left off the list. The score decides the order, not whether someone gets asked.

## How the score works

Each responder's score has three parts, added together:

| Part | Weight | What it measures |
|---|---|---|
| Closeness | 60% | How quickly they can reach the incident, using estimated road travel time. Practically there scores 1.0. The score falls as travel time grows and reaches 0 at 45 minutes or more. |
| Recent acceptance | 25% | How often they have taken callouts lately (see below). |
| Right skills | 15% | The share of the capability tags the incident needs that the responder has. All of them scores 1.0. None scores 0. If the incident needs no tags, everyone scores 1.0. |

The weights are relative to each other. Higher total score means asked sooner.

## The recent-acceptance score

- Everyone starts at 0.5 (neutral).
- Taking a callout adds 0.08.
- Turning one down subtracts 0.12.
- A ping nobody answers in time counts exactly like a turn-down.
- The score stays between 0 and 1.
- It does not drift back toward neutral over time. Someone who stops taking callouts keeps the lower score until they accept again. An open question in the code since 2019 asks whether it should fade back.

## What happens when the top person says no

Each responder gets 60 seconds to answer. If they take it, Dispatch assigns the incident and stops. If they turn it down, or the 60 seconds run out, the offer is withdrawn from their phone, their acceptance score drops, and Dispatch pings the next person on the list. If it reaches the bottom of the list without a yes, nobody is assigned.

## Who can change this

The weights, the 60-second window, the 45-minute cutoff and the score adjustments all live in `config.py`. They ship as part of a monthly release. Handlers cannot change them in the console. The file asks that nothing in it changes without telling the engineering manager.

## What changed in 4.2

- Closeness weight went from 45% to 60%.
- Recent-acceptance weight went from 40% to 25%.
- The answer window went from 90 seconds to 60 seconds.
- The skills weight stayed at 15%.

## Not covered here

How travel time is estimated is not in this folder, so this page doesn't describe it. The staff engineer who built the routing is the person to ask.
