# Building ProClubStats

## Problem

Years of competition results could tell a player who won a match. They were harder to use for questions such as which midfielder fits a team, how a club's performances have changed or what a player contributed over a season.

## User needs

Players want a personal performance history. Captains need comparable candidates for specific roles. Organizers need the same confirmed results to support standings and community competitions.

## Constraints

Different seasons have different statistical coverage. Club and player identities must remain consistent. Features that write lineups and competition results need to coexist with historical records that the application only reads.

## Product decisions

I prioritized player and team views, then used the same match context for scouting, rankings and Fantasy. I kept role and sample visible in comparisons and separated historical records from new competition state.

## Implementation

I have owned the product since September 2025. I define analytical rules, scope releases, test user-facing decisions and use AI tools to implement and review changes. The platform includes player and team analytics, Fantasy and Drafts. Later work added season rankings and an operator pilot for extracting match statistics from video.

## Results

Players and captains can move from a profile to its comparison context, while Fantasy participants can review the points earned in a round. My estimate for November 2026 was about 70 daily active users. The original activity definition and averaging window are unavailable, so I use this only as a historical indication of scale.

## Lessons learned

When coverage changes by season, a blank value needs an explanation. A captain can judge an estimate more effectively when the product shows which matches and metrics contributed to it.

[Product showcase](https://github.com/strbje/proclubstats-showcase) · [All cases](../README.md)
