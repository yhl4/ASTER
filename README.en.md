<p align="center">
  <img src="docs/aster.svg" width="100%" alt="ASTER — Automata for Stateful Task Execution and Recovery">
</p>

<p align="center">
  <a href="README.md"><b>简体中文</b></a>
  /
  <a href="#architecture">Architecture</a> ·
  <a href="#evaluation">Evaluation</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

**ASTER** is an embodied agent project for long-horizon tasks. Its design pairs temporal logic specifications with an automaton that tracks progress. The agent uses the remaining task requirements and local observations to choose when to gather information, plan, or act.

The focus is recovery after an interruption. The agent needs to distinguish past events from facts about the world that may have changed. It can then preserve valid progress and recheck the facts that affect its next decision.

> **Project status** &ensp; This repository contains the system design and evaluation plan. The first milestone is a complete execution loop in [AI2-THOR](https://ai2thor.allenai.org/), from a natural language instruction to a verified outcome.

## Architecture

<picture>
  <source media="(max-width: 680px)" srcset="docs/architecture-mobile.svg">
  <img src="docs/architecture.svg" width="100%" alt="The task automaton and world memory inform the agent policy. The agent calls tools, checks their outcomes and updates memory before the next decision.">
</picture>

- **Task memory** translates instructions into linear temporal logic over finite traces (LTLf) and compiles each specification into a deterministic finite automaton (DFA). The current state and paths to acceptance encode remaining obligations and alternatives.
- **World memory** tracks individual objects, their locations and attributes, and the time and source of each observation. Conflicting observations remain available for inspection.
- **Tool selection** uses a language or vision-language model to decide when to request an observation, invoke a planner, execute a skill, or stop.
- **Outcome verification** checks each skill’s expected effects against subsequent observations. If evidence is missing, the outcome stays unconfirmed. After a failure, the agent can retry, gather evidence, or revise its plan.

## Evaluation

The planned comparison covers ReAct, a subgoal list with outcome verification, and automaton-based memory. All three use the same model, initial scenes, perturbations, and interaction budget. An independent evaluator checks final conditions and trajectory constraints against the full simulator trace. The agent sees only local observations and tool outputs.

| Dimension | Metrics |
| --- | --- |
| Task completion | Success rate, constraint violations, fraction of completion claims that fail verification |
| Recovery | Task success after recoverable faults, extra steps to recover |
| Generalization | Success on held-out scenes and task combinations |
| Cost | Tool calls, input and output tokens, elapsed time per episode |

## Roadmap

- [ ] **Simulation and baseline** — Connect AI2-THOR, define a skill interface, and build a ReAct baseline with replayable traces.
- [ ] **Task and world memory** — Compile LTLf specifications, track automaton states, and retrieve observations by object identity.
- [ ] **Closed-loop recovery** — Verify skill outcomes, inject faults, replan, and evaluate trajectories independently.
- [ ] **Policy post-training** — Fine-tune on verified trajectories and explore verifiable rewards for multi-turn tool use.
