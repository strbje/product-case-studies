# Dota Coach: deciding when to give advice

## Problem

A Dota 2 player can see the final scoreboard and still struggle to choose one thing to practise. A coaching product can make that worse if it explains a loss using events the data provider never observed.

## User needs

Before a match, a carry player wants a lane plan. Afterwards, the player needs a specific observation, the evidence behind it and a concrete action to try in a future game.

## Constraints

Provider records differ in detail. A missing purchase log cannot establish when an item was bought. Unconfirmed roles, incomplete histories and restricted profiles limit which comparisons are meaningful.

## Product decisions

I narrowed the pre-game flow to Lifestealer carry. Post-match analysis uses a shared carry rule set once the player's role is confirmed, with hero-specific handling where supported. I made the source and coverage of a finding part of the coaching experience.

## Implementation

The product uses OpenDota for match and history data and STRATZ for supported role and event evidence. Rules convert supported observations into priorities. A player can inspect farm intervals, item purchases or other available evidence, then accept a supported practice challenge. A separate win-rate view displays coverage for the underlying participant histories.

## Results

The MVP delivers a pre-game plan, a role-gated post-match review and historical win-rate comparisons. Browser fixtures demonstrate desktop and mobile layouts and partial-data states. There is no validated claim about coaching effectiveness, rank improvement or win-rate uplift.

## Lessons learned

A recommendation is easier to trust when the player can trace it back to a match observation. Explaining why a finding is unavailable can be as important as producing one.

[All cases](../README.md)
