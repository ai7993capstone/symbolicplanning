### [YF-1] Efficient Multi-Robot Coordination through Symbolic-Language Model-Based Task Planning

### Intro 
We hand a team of two deliberately different home robots a household task in plain English ("put the bowl on the shelf"), and the system decides which robot does what, and in what order; the robots then carry it out in an official Habitat simulation.   
The question: **can a small language model (0.6–35B parameters, running locally) run a robot team, and where does a classical PDDL planner still have to step in?**

### System Flow

![system flow](media/flow.png)

We give the robots an instruction in plain English; each robot first tests feasibility so the plan only asks for what's doable, the planner then picks who does what and in what order, and both robots execute it in the simulation.

An instruction such as "put the bowl on the shelf" plus the current world state flows
through four layers.

![End to end demo](media/demo.gif)

### The Stack
| Component | What we use |
| --- | --- |
| Simulator | habitat-sim 0.3.1 (Bullet) + habitat-lab v0.3.1, kinematic mode, own conda env |
| Scenes | HSSD (Habitat Synthetic Scenes Dataset): 12 validation homes |
| Episodes | hab3-episodes validation: 1,200 rearrangement episodes, 2 target objects each |
| Task and success | official `multi_agent_tidy_house` PDDL task; success = Habitat's `pddl_success` |
| Robots | Fetch (wheeled, 7-DoF arm) + Stretch (wheeled, telescoping arm that points sideways) |
| Our own episodes | E8: 4, 6, 8 objects per task · E9: all goals on 1–2 hub receptacles |
| Also on disk | Matterport3D (90 multi-floor scenes), for later multi-floor tasks |

Everything here is the official Habitat stack — simulator, scenes, episodes, task and
success metric. The main thing to note: the two robots are
**deliberately different** — Fetch's 7-DoF arm and Stretch's sideways telescoping arm
reach different things, which is exactly what makes "who moves which object" a real
allocation problem.

### The Experiments 
| Run | Question | Answer |
| --- | --- | --- |
| E1–E3 | Can a small model plan at all? Which prompt? | Prompting took P0 from 10% to 90% on 10 easy episodes |
| E4–E5 | Predict reach from geometry? Build P1/P2 | Geometry 38% accurate; simulated trials instead |
| E6 | P0 vs P1 vs P2 on official Habitat, 30 episodes | P2 matches P1 (about 63%), even with a 2B model |
| E7 | 120 episodes, 13 models, repair, replanning | P2 = P1 with any 4B–35B model; P0 close only with help |
| E8 | Scale to 2–8 objects; remove template; hide names | P0 seemed to collapse with size (later corrected) |
| E8r | Same, with P0 given P1's information | P0 reaches as many goals as P1, with longer plans |
| E9 | Can the SLM add verified structure (mutexes, macros)? | Not here: interference costs under 1% (two gates failed) |

### Key Results
Nine experiments and one correction( 120 episodes, 13 models). With a classical planner in the loop the model choice stops mattering (62–64% success vs 63% for classical-only), the language interface costs **+0.3% of the energy budget** at 4B scale, and the information given to the model matters more than the model's size

| Planner | Success | Input tokens |
|---|---|---|
| P1 classical + replanning | 63% | 0 |
| P2, any of 8 models (4B–35B) | 62–64% | about 180 |
| P0 gemma3:27b, repair + replan | 66% | about 2,850 |
| P0 qwen3:8b, repair | 62% | about 4,700 |
| P0 gpt-oss:20b, repair | 40% | about 3,900 |
| P0 under 4B parameters | 0–23% | about 1,100 |

- Goal translation was exact in 98–100% of episodes for every model but one.
- **Size is not quality:** qwen3:8b beat gpt-oss:20b on 29 episodes against 3 (p < 0.001).
- **Ceiling:** in 64% of episodes the trials found a robot for every object; the rest are
unsolvable by any planner.

#### Energy Usage
Energy was our fourth metric, locked in from the start. The robot energy column
dominates every row — thousands of joules. The small language model's contribution is
small by comparison, topping out at 77 joules. P0 consumed more overall, but that was
largely robot motion, not the model.

| Planner | Robot | Tokens/ep | SLM | Total/ep | vs P1 |
|---|---|---|---|---|---|
| P1 classical only | 5,652 J | 0 | 0 J | 5,652 J | — |
| P2 SLM + classical | 5,664 J | ~212 | ~6 J | 5,670 J | +0.3% |
| P0 SLM only | 6,951 J | ~2,736 | ~77 J | 7,028 J | +24% |

*Robot joules are modelled (platform wattages × 0.25 s steps, active robots only); SLM joules are measured on the serving GPU (0.028 J/token for qwen3:4b with idle baseline subtracted)*

Language inference is nearly free, and the model's cost is token-bound — it grows only with the number of tokens the planning uses. 

### Documents and links
- Final Report
- Presentation Video
- Source Code
- Project Plan
- Design Document

### Contributors
![Xiaoyue Hu](media/sherry.png) **Xiaoyue Hu** - planning, experiments
![Trenton Millner](media/trenton.png) **Trenton Millner** - simulation, energy acccounting
