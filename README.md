# Visible Value: what determines pay in Major League Soccer?

What decides what a player gets paid? Mostly his roster slot. So what decides the slot? I kept asking until the data ran out.

![Performance vs pay for 440 MLS players](figures/4_performance_vs_pay.png)

*Each dot is a player. Red is paid more than his performance predicts, blue is paid less.*

1. **What decides pay?** Mainly the roster slot. Then age, position and minutes, then performance.
2. **What decides the slot?** Age, position and performance. It goes most often to attackers around 30.
3. **Why them?** Because people pay to see identity and quality. And attackers tend to be the brightest, most visible stars.
4. **Why do slots exist at all?** Because MLS believes in parity, but not enough to give up stars. A slot is that doubt, written into the rules.

*From my MSc Economics dissertation, "Visible Value: Performance, Popularity, and Wage Determination in Major League Soccer" (University of St Andrews, 2025). Fixed-effects wage regressions on 440 players, joining salaries, performance and search popularity.*

## What I found

**Designation dominates.** The slot a player occupies is the single strongest predictor of what they earn. It accounts for 51% of the salary variance the model explains, more than performance, popularity and club combined.

![Share of explained salary variance by factor](figures/1_variance_shares.png)

**Attacking pays. The slot absorbs about half of it.** One standard deviation more attacking output goes with 0.28 log points more pay. Once the slot is accounted for, it's 0.12. Compare players who earned the same in 2024 and it's still there: about 12% more in 2025.

**Defending doesn't pay, even for defenders.** I checked defenders on their own, in case comparing them with strikers was the problem. It wasn't. The return is roughly zero (-0.04, 95% CI -0.16 to 0.08).

| Return to 1 SD, log points (SE) | Total | Same slot | Same 2024 pay |
|---|---|---|---|
| Attack | **0.276 (0.056)** | **0.123 (0.047)** | **0.110 (0.033)** |
| Progression | **0.177 (0.060)** | **0.110 (0.047)** | 0.054 (0.036) |
| Creation | 0.067 (0.052) | 0.006 (0.033) | -0.001 (0.029) |
| Dribbling | -0.049 (0.056) | -0.069 (0.041) | -0.029 (0.024) |
| Defense | **-0.098 (0.034)** | -0.043 (0.029) | -0.024 (0.027) |

Bold is significant at 5%. All columns control for popularity, age, age², minutes, position and club.

## The opportunity

If the league doesn't pay for defending, a club that takes it seriously has an edge. In 2024 my example was Vancouver: win the ball in midfield, hold the shape, players who make the system work rather than players who work despite it.

In December 2026 they won their first MLS Cup. 1-0. A defender scored the winner.

## What I want to know next

I think MLS needs promotion and relegation. Right now you can finish last and keep your place. There's no fear of going down, none of the desperation that brings out raw emotion and ability in other leagues. Would defending pay if there were? I think so. The USL, a rival league, plans to bring it in for 2028. I'll be watching, and MLS probably will be too, because there may be a new sheriff in town...

## How I did it

2024 performance, 2025 pay. The main model is a regression of log salary on five performance scores, with club fixed effects and errors clustered by club. Shapley decomposition splits up what explains pay, and a multinomial logit looks at who gets which slot.

Each score is the average of per-90 z-scores, rescaled to one standard deviation:

- **Attack:** goals, xG, shots, shots on target
- **Creation:** assists, xA, shot-creating and goal-creating actions
- **Progression:** touches, carries, progressive carries, passes attempted and completed, progressive passes
- **Dribbling:** dribbles attempted and completed
- **Defense:** tackles, interceptions, blocks

I also tried to break the attack result. It holds without controlling for minutes, and among the 266 players whose pay moved more than 10%. Every table is in [`output/`](output).

## What it can't tell you

- **The slot is partly defined by pay.** Clubs use Designated Player slots on players who cost more than the cap allows, so some of that 51% is built in. It's also a share of what the model explains. Of all salary variance, it's about 38%.
- **It isn't causal.** I can't see contract length, agents or injuries. Something hidden that mattered as much as last year's salary would erase the attack result.
- **Popularity is mostly Messi.** He sits 18 standard deviations above the mean. Drop the top 1% and the effect is no longer distinguishable from zero.
- **Tackles, interceptions and blocks aren't all of defending.** Defense is about discipline; anticipating and preventing threats before they occur. Stats can miss a lot of that.
- **It's one season.**

## Run it

Needs R 4.3 or later. From the repository root:

```bash
Rscript analysis/wage_model.R
```

The script takes about 20 seconds, lists any packages you are missing, and rebuilds everything in `figures/` and `output/`.

## Data

`data/mls_2024_players.csv` has one row per player: 2024 performance per 90 minutes (FBref), 2025 salary and roster designation (league filings), and Google Trends search interest. The `*_score` columns are the averages above, before rescaling.
