### [YF-1] Efficient Multi-Robot Coordination through Symbolic-Language Model-Based Task Planning

### Intro 
We hand a team of two deliberately different home robots a household task in plain English ("put the bowl on the shelf"), and the system decides which robot does what, and in what order; the robots then carry it out in an official Habitat simulation.   
The question: **can a small language model (0.6–35B parameters, running locally) run a robot team, and where does a classical PDDL planner still have to step in?**

- Small models
- Skills as tools
- Sound plans

![End to end demo](media/demo.gif)

### Abstract
Recent approaches to multi-robot coordination increasingly rely on small language models (SLMs) to translate natural-language missions into executable task plans, but invoking a language model on an edge device for every planning decision createscomputational and energy overhead, particularly for routine or previously seen scenarios. This project explores a neuro-symbolic hybrid planner that pairs a symbolic reasoning layer-encoding robot capabilities, task preconditions, and known mission templates as a formal knowledge base-with an SLM invoked only as a fallback for novel or ambiguous instructions the symbolic layer cannot resolve. A grounding cache further reduces SLM usage by storing successful language-to-symbolic mappings for reuse across similar future missions. The system will be developed and evaluated using a multi-robot simulator, followed by validation in a 3D virtual simulator. The experiments are expected to cover a suite of templated and novel mission scenarios involving heterogeneous simulated robots with varying capabilities. The project will compare the hybrid planner against SLM-only and symbolic-only baselines on task success rate, end-to-end planning latency, SLM inference call frequency, and estimated energy cost. The goal is to test whethersymbolic-first reasoning can substantially reduce language model dependence without sacrificing the flexibility needed to handle open-ended, natural-language missions.

### System Flow
![system flow](media/flow.png)

### The Stack
| Component | What we use |
|---|---|
| Simulator | habitat-sim 0.3.1 (Bullet) + habitat-lab v0.3.1, kinematic mode, own conda env |
| Scenes | HSSD (Habitat Synthetic Scenes Dataset): 12 validation homes |
| Episodes | hab3-episodes validation: 1,200 rearrangement episodes, 2 target objects each |
| Task and success | official `multi_agent_tidy_house` PDDL task; success = Habitat's `pddl_success` |
| Robots | Fetch (wheeled, 7-DoF arm) + Stretch (wheeled, telescoping arm that points sideways) |
| Our own episodes | E8: 4, 6, 8 objects per task · E9: all goals on 1–2 hub receptacles |
| Also on disk | Matterport3D (90 multi-floor scenes), for later multi-floor tasks |

### The Experiments 

### Key Results
Nine experiments (E1–E9 + E8r, 120 episodes, 13 models). With a classical planner in the loop the model choice stops mattering (62–64% success vs 63% for classical-only), the language interface costs **+0.3% of the energy budget** at 4B scale, and the information given to the model matters more than the model's size

### Documents and links
- Final Report
- Presentation Video
- Source Code
- Project Plan
- Design Document

### Contributors
Xiaoyue Hu
Trenton Millner
