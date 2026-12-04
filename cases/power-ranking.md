# A season ranking that explains a player's place

## Problem

Goals and assists make a convenient leaderboard, but a goalkeeper, a holding midfielder and a striker contribute in different ways. A strong performance in a handful of matches can also distort a season ranking.

## User needs

A player wants to know why they rank where they do. A captain needs a meaningful comparison group. An organizer must be able to explain why an otherwise active player does not yet qualify at a position.

## Constraints

The source has uneven coverage by metric and role. Some players split their appearances between positions. A goalkeeper can face very different shot quality from one match to the next.

## Product decisions

I defined separate role groups within a league and an appearance threshold tied to the team's played schedule. The current threshold is **70% in the role**. For a team with ten matches in scope, seven role appearances meet the threshold. This trades the inclusion of some versatile players for a more representative positional sample.

## Implementation

Eligible players are scored against a role profile. Goalkeepers have their own signals, including shot-stopping evidence where available. The interface exposes sample size, score components and movement between published snapshots. A league without a publication has an explicit empty state.

## Results

Players can browse league and role leaders and inspect how a score was assembled. A captain can distinguish eligibility from performance when a name is missing. The evidence supports the existence of the comparison workflow. No external validation against scouting decisions or match outcomes is available.

## Lessons learned

The explanation for exclusion is part of the ranking. A player with six qualifying appearances out of ten should be able to understand the rule before debating their performance score.

[See the ranking screens](https://github.com/strbje/proclubstats-showcase/blob/main/gallery.md#season-rankings) · [All cases](../README.md)
