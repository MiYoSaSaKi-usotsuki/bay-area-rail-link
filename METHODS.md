# Measuring connectivity under changing rules

[Back to the case study](README.md)

## A catalog-level comparison

The Shenzhen–Hong Kong scenario contains **184 station records**, **43 distinct printed service tags** and **373 station–service memberships**. Of those records, 145 list more than one service. A record may represent a combined location under the game's own conventions.

For each scenario, let `L(s)` denote the effective services of station `s`. Visit each unordered pair of distinct records once. Count the pair if the intersection of their effective sets is nonempty. Multiple common lines still count as one pair. The denominator stays fixed at 16,836 possible pairs.

| Single change from baseline | Pairs with a shared service | Change | Stations with zero effective services |
| --- | ---: | ---: | ---: |
| No active event | 2,021 | 0 | 0 |
| Express service skips selected stops | 1,958 | −63 | 2 |
| Branch and trunk share one service identity | 2,057 | +36 | 0 |

These are direct counts from the local engine's effective-line function over the entire scenario catalog with city-specific options unset. The express condition removes the line 11 tag at six stations. The through-service condition maps the line 6 branch to line 6. Both use the engine's default normalization.

This projection loses stop order and distance. Two stations on opposite ends of the same service count as a connected pair. A station with no effective service might still be playable through another rule. The comparison excludes activity filtering, hand composition, turn restrictions and special actions.

## Verification in an isolated checkout

The frontend build succeeded on Node.js 24.19.0. All 47 automated tests passed, including station identity, regional subsets, room updates, timing and rule checks. A browser session exercised the network picker and a local practice turn.

The private simulation command was `npm run simulate -- 96 1114`. The run used consecutive seeds 1114–1209. Table sizes cycle from three to six. The script alternates random play with mixed policies and varies event load across groups. Each transition checks conservation of station cards and the inventory of special cards.

| Outcome within 600 actions | Runs |
| --- | ---: |
| Winner recorded | 12 |
| Observation limit reached without a winner | 84 |
| Engine marked the game stalled | 0 |

The limit belongs to the measurement script. It does not end live games. A capped run may still finish later. The mixed conditions are useful for finding broken transitions, but cannot isolate a causal effect of one rule. The aggregate combines different player counts, bot strategies and event settings.

## What can be reproduced here

The [five-station example](explorer.html) calculates the same set-intersection statistic on invented labels. The initial graph has four connected pairs out of ten. Inspect the pair list to verify the count. Reproducing the full table or the bot run requires the original catalogs and engine, which are outside this release.
