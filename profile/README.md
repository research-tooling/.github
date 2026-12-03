# Research Tooling

Tools that let [Claude Code](https://code.claude.com/docs) run and supervise ML experiment sweeps on
SLURM clusters and shared GPU workstations.

Our core design decision is a separation of sweep planning and execution. Most execution tasks such as polling a queue, resubmitting a preempted job, or handling a failed node are mechanical and do not require intervention by the supervising agent. In a long-running sweep, they would pollute the agent's context and cost usage by requiring a model turn every few minutes.
We split the work: Claude plans the sweep, runs the launch checks and handles the failures that need reasoning. A plain supervisor process on a host machine does the
waiting, resubmits transient failures within a budget, and applies scripted fixes for known crash
types, such as OOM (out of memory). You approve each sweep's plan before any of its tasks is submitted, and every cancellation. No scripted fix changes a hyperparameter,
partition or account. Headless check-ins are optional and confined by a guard hook whose limits
[SECURITY.md](https://github.com/research-tooling/hpc-experiments/blob/main/SECURITY.md) states.

We built these tools for our own research and publish them as a reference implementation.
Since June 2026, [Timo Klein](https://github.com/timoklein) has run about 15,000 GPU jobs and 45,000 allocated
GPU-hours on eight SLURM clusters. The largest job array had 420 tasks, and the longest single sweep ran for approximately 21 days.

| Repository | What it does |
|---|---|
| [hpc-experiments](https://github.com/research-tooling/hpc-experiments) | Claude Code skills and the supervisor. Plans a sweep, checks it against the grant's quota, whether the cluster has the code you tested, and an `sbatch --test-only` dry run, submits it, and supervises it over short ssh calls until it finishes. |
| [hpc-compute](https://github.com/research-tooling/hpc-compute) | `hpc`, a read-only CLI: running jobs, free GPUs, budget left and grant end dates across every cluster and workstation, in one table. It never submits or cancels anything. |

The two work together. When you do not name a cluster, hpc-experiments puts `hpc`'s live figures
next to each cluster's GPU type and time limit and marks the clusters that cannot take the sweep.
Claude then recommends, and you choose.

![hpc overview](https://raw.githubusercontent.com/research-tooling/hpc-compute/main/docs/img/overview.svg)

```mermaid
flowchart LR
  P[You approve<br/>the plan table] --> S[Supervisor on your machine<br/>one pass every 5 minutes]
  S -- "short ssh call" --> C[SLURM cluster]
  S -- "preemption, node failure,<br/>known crash: resubmit or fix" --> C
  S -- "needs judgment" --> A[Parked for Claude<br/>and you]
```

## Authors

- [Timo Klein](https://github.com/timoklein) ([timoklein.github.io](https://timoklein.github.io))
- [Andrii Shkabrii](https://github.com/shkabrii) ([shkabrii.github.io](https://shkabrii.github.io))

Both repositories are MIT-licensed and provided as is.
