# AirCombatSim

*By Avi Lochab, Machine Learning Engineer*

**An AI fighter pilot that wins 83% of its dogfights, where the best hand-written tactic wins 25%.**

AirCombatSim is a physics-based air combat simulator and a reinforcement-learning pilot trained inside
it. The flight model is checked against published performance figures, and the pilot learned to
dogfight entirely in simulation. Where scripted tactics fight each other to a standstill, it finishes
the fight, and it carries that skill over to a MiG-21 it never trained against.

![The RL pilot (blue) reversing a defensive start against the scripted BFM tactic (red) and winning in 59.6 s](assets/replay_viewer.gif)

*The RL pilot (blue) starts defensive with the scripted BFM tactic (red) behind it. It dives, pulls
up to 9 g, reverses the fight and wins with a gun solution at 59.6 s. Red never gets a shot. Recorded
from the project's 3D replay viewer; the clip plays at five times real speed.*

## Highlights

- **83.1% wins against 24.6%** for the best scripted tactic, over the same 2,800 seeded fights.
- **85.1% wins against the MiG-21bis**, a jet it never trained against (1,400 fights).
- **88.8% wins against the BFM tactic it first learned from**, losing only 3 of 400 fights.
- **Ground crashes cut from 11% to zero.** An early version of the pilot crashed in 11.0% of 1,000
  fights against the five fighting tactics; the final pilot crashed in none of 2,800.
- **Stalemates cut from 75% to 13%.** Scripted fights end with no winner 74.6% of the time; the RL
  pilot's end that way 13.2% of the time. Against the five fighting tactics alone: 92.6% to 11.6%.

## What's inside

### A validated flight model

The F-16C, MiG-21bis and Rafale C are modelled from public data. The F-16 model lands inside published
ranges for:

| Check | Model | Published |
|---|---|---|
| Service ceiling | 57,700 ft | 50,000-60,000 ft |
| Top speed at 40,000 ft | Mach 1.99 | Mach 1.9-2.1 |
| Sustained turn, sea level | 17.1 deg/s | 16-20 deg/s |
| Corner speed, sea level | 360 kt CAS | 350-450 kt CAS |

The MiG-21bis service ceiling (57,000 ft) also lands inside its published range.

![E-M diagram of the F-16 at 15,000 ft](assets/em_diagram_f16_15000ft.png)

*The F-16's energy-maneuverability diagram at 15,000 ft: where it gains energy (green), where it
bleeds energy (red), the hardest turn it can hold (10.9 deg/s) and its corner speed (Mach 0.72,
21.5 deg/s).*

### A full 3D dogfight

Two jets fight in three dimensions under real energy physics, so diving for speed and zooming back up
work the way they do in a real aircraft. A gun kill requires the target to stay within range and in
front of the guns for a set time, and the RL pilot flies with an Auto-GCAS-style ground-collision
safety system. Flying into the ground loses the fight.

### Scripted opponents

Seven scripted tactics serve as opponents and as the baseline: straight-and-level flight, a constant
turn, pure, lead and lag pursuit, a defensive break, and an adaptive BFM tactic that switches between
them. They are based on established dogfighting and energy-management principles.

### The RL pilot

The pilot was trained with reinforcement learning (PPO). It first learned by imitating the best
scripted tactic, then improved over four training phases against harder and harder opponents,
finishing by fighting earlier versions of itself.

## Catching the pilot gaming its reward

Reinforcement learning optimises exactly what it is rewarded for, and twice the pilot found a
shortcut. Both were spotted by watching replays, and both were engineered out.

**It learned to run away.** Early in training the pilot discovered that it could avoid losing by
never fighting: it flew away until the fight ended in a draw. After the fix it turned and fought.

**It learned to dive into the ground.** Against harder opponents, some fights ended the same way:
starting on the defensive, the pilot dove away and hit the ground long after the dive began. After the
fix, ground crashes went to zero.

Each loophole was closed by changing what the pilot is rewarded for, together with the ground-collision
safety system, and the pilot's win rate went up, not down.

## Results

Every pilot below flew the same 2,800 seeded fights: 200 against each of the seven scripted tactics,
once with the opponent in an F-16 and once in a MiG-21bis. The RL pilot only ever trained against
F-16s.

![Win rate of the RL pilot and the best scripted tactic against each opponent tactic](assets/win_rate_by_tactic.png)

**Win rate per opponent tactic** (200 fights per cell)

| Opponent tactic | Scripted BFM, vs F-16 | **RL pilot, vs F-16** | Scripted BFM, vs MiG-21 | **RL pilot, vs MiG-21** |
|---|---|---|---|---|
| BFM (adaptive) | 0.0% | **87.0%** | 0.0% | **90.5%** |
| Defensive break | 0.0% | **84.0%** | 0.0% | **87.0%** |
| Lead pursuit | 8.0% | **89.5%** | 9.5% | **96.0%** |
| Pure pursuit | 9.5% | **84.0%** | 12.0% | **91.5%** |
| Lag pursuit | 14.5% | **76.0%** | 13.5% | **83.5%** |
| Straight and level | 54.0% | **75.5%** | 53.5% | **74.5%** |
| Constant turn | 85.0% | **72.5%** | 84.5% | **72.5%** |
| **All seven** | 24.4% | **81.2%** | 24.7% | **85.1%** |

Across all 2,800 fights the RL pilot won 83.1% and lost 0.5%, with no ground crashes.

**Stalemates fell with every training phase.** Share of the 2,800 fights that ended with no winner:

| Pilot | Fights with no winner |
|---|---|
| Scripted BFM | 74.6% |
| RL pilot, Phase 1 | 60.8% |
| RL pilot, Phase 2 | 41.5% |
| RL pilot, Phase 3 | 19.6% |
| **RL pilot, Phase 4 (final)** | **13.2%** |

![Share of fights ending with no winner, scripted BFM and each RL training phase](assets/stalemate_trend.png)

## Engineering quality

- **233 automated tests** cover the flight physics, the simulation, the training code, the dashboard
  and the 3D viewer, which is driven in a real headless browser. They run on CI on every push and
  pull request.
- **Full flight data recording.** Every evaluation fight can be recorded in full, with a per-fight
  summary of how it was won or lost.
- **Exact replays.** The 3D viewer reproduces each recorded fight exactly, and automated tests check
  it sample by sample.
- **An interactive 3D replay viewer.** Aircraft bank and pitch as they fly, motion is smooth at 60 fps,
  and the camera can orbit freely, chase either aircraft, or jump to plan and profile views. Each
  aircraft's gun cone and aim point appear as the fight closes in, and they light up the moment that
  aircraft has a gun solution.
- **An interactive dashboard** ties it together: aircraft comparisons, energy-advantage maps, live
  simulations against any tactic and GIF export.

![The 3D replay viewer at the moment of the gun solution, chasing the RL pilot](assets/viewer_gun_solution.png)

*Chase view at the moment the RL pilot takes its shot: the green cone is its gun envelope, the ring is
the aim point, and the panel shows both aircraft's flight data.*

![The 3D replay viewer showing the whole fight](assets/viewer_overview.png)

*The whole fight in the free camera: both flight paths, their shadows on the ground grid, an altitude
ruler, and the timeline of gun solutions.*

## What's next

**Beyond-visual-range combat.** Modern air combat often begins long before the pilots can see each
other. The next frontier for AirCombatSim is the fight beyond visual range.

## Code

The source code is private. I'm happy to walk through the design and code in conversation.

- Email: [lochabav@msu.edu](mailto:lochabav@msu.edu)
- LinkedIn: [linkedin.com/in/avi-lochab-20207721b](https://linkedin.com/in/avi-lochab-20207721b)
