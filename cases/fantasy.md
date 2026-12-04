# Fantasy built around a community's own league

## Problem

A player could follow their own 11v11 fixture and have little reason to follow the rest of the round. Fantasy creates a reason to pay attention to players across clubs.

## User needs

Managers need to know who is eligible, when a squad locks, how points are awarded and which player affected the result. Organizers need a controlled way to settle rounds and handle corrections.

## Constraints

Lineups lock before every underlying result is available. Player positions can change during a season. Rewards and card exchanges must remain consistent when a job is retried or a match result changes.

## Product decisions

I designed the round around a recurring choice: select a squad, follow its players, then review the result. A card's role affects eligibility. Squad-building challenges create a use for collected cards beyond fielding a lineup. A completed round needs an explanation a manager can inspect.

## Implementation

ProClubStats supports squad confirmation, round deadlines, scoring and individual round recaps. Challenges specify card requirements and award a defined reward. Position changes have an effective round, so an organizer can identify which rule governed a squad. Referral participation provided a separate route into the community.

## Results

My historical estimates cover about **200 participants across two seasons**, **85% of first-season participants returning for the second**, and **about 30 participants attributed to referrals**. Cross-season deduplication, the retention activity threshold and the referral attribution window are unverified. These observations cannot isolate the effect of rewards, referrals or the recap.

## Lessons learned

To evaluate a new mechanic, define entry, squad confirmation and repeat participation separately before launch. A return to the site, a submitted squad and a completed challenge represent different decisions.

[See a round recap](https://github.com/strbje/proclubstats-showcase/blob/main/gallery.md#fantasy-round-recap) · [All cases](../README.md)
