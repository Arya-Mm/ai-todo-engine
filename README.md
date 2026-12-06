# AI To-Do Engine

A personal planner that learns how many hours a day you can actually sustain. You set goals with deadlines and break them into milestones. Each morning it builds a plan for the day, and each time you log work it updates its own model of your pace.

It's an experiment in applying reinforcement learning to a problem most planners ignore: plans fail because they assume a fixed capacity, while real output surges and collapses.

## How it works

1. **Goals and milestones.** Each milestone has an hour estimate. Milestones unlock in dependency order.
2. **Daily briefing.** The scheduler works out your capacity for the day and your current phase: `STABLE`, `SURGE` or `COLLAPSE`, read from recent performance. It splits milestones into execution units and fills the day by criticality.
3. **Logging work** is where the learning happens:
   - **State:** a 14-feature vector covering hours remaining, days left, required daily rate, actual velocity, schedule pressure, the velocity gap and the phase.
   - **Action:** how many hours to commit (0.5 to 5).
   - **Reward:** a lower required daily rate, hitting or missing the plan, the deadline forecast moving (`SAFE` → `AT RISK` → `WILL MISS DEADLINE`) and completing the milestone.
   - **Learning:** temporal-difference Q-learning (α 0.1, γ 0.9, ε-greedy 0.1). There is a tabular version and a linear function-approximation version.
4. **Deadline risk model.** A random forest predicts whether a milestone will miss its deadline. It starts from synthetic data and can be retrained on your own logs from the menu.

## Run it

```bash
pip install numpy pandas scikit-learn joblib
python main.py
```

Menu: add a goal · add a milestone · generate the briefing · log work (triggers learning) · retrain the deadline model.

Data is stored in a local SQLite file (`tasks.db`).

## Code map

| File | Role |
|---|---|
| `main.py` | Command-line menu |
| `scheduler.py` | Daily briefing and plan |
| `execution_phase.py` | Stable, surge or collapse detection |
| `state_embedding.py` | 14-feature state vector |
| `reward_model.py` | Reward function |
| `td_learning.py`, `td_allocator.py` | Tabular TD learning |
| `reinforcement_allocator.py` | Linear function-approximation Q-learning |
| `synthetic_data.py`, `train_model.py` | Bootstraps the deadline-risk model |
| `online_training.py`, `feature_engineering.py` | Retrains it on your own logs |
| `database.py` | SQLite schema and queries |

## Status

Experimental. `scheduler.py` imports a `milestone_graph` module (milestone dependencies and criticality) that isn't committed yet, so the briefing step won't run until it's added.

## Stack

Python, NumPy, pandas, scikit-learn, SQLite.
