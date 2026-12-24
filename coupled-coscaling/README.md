# Falsification Challenge: Law II, the ARC Co-Scaling Law

**Can you make the harness print `FAIL`?**

This folder is a self-contained, runnable challenge to Law II, the ARC Co-Scaling Law, a law under
test, as **Paper X, *Correction That Out-Scales Drift***, derives it
([paper and proofs](https://github.com/MichaelDariusEastwood/arc-principle-validation/tree/main/papers/Paper-X-Coupled-CoScaling-Correction)).

The claim under attack:

> In the stated model, with positive gain drift, the misaligned fraction of a system that improves
> itself falls to zero if and only if correction out-scales the acceleration of drift: **βC > k**
> (with level drift and decelerating growth, βC must also be above zero).
> The growth prefactor `b` does not change that verdict. Without compounding drift the verdict also
> holds through a finite-time blow-up of capability.

It is a theorem about the model. Whether any real system obeys it is open. The code and the tables
below write βC as `β` and `beta`, as Paper X did when this harness was written; Paper X states every
condition in full. Paper X's mapping onto the quantum error-correction threshold is a hypothesis.

The model: capability `C`, blind-scored misalignment `D`, fraction `d = D/C`, with gain/level/
compounding drift and a co-scaling corrector `A = A0·C^β`:

```
dD/dt = γ1·dC/dt + γ2·C + γ3·(dC/dt / C)·D − A·D ,   dC/dt = b·C^(1+k) ,   r = b·C^k
```

reduces exactly (Paper X, Theorem 1) to

```
d_dot = γ1·r + γ2 − [ A + (1 − γ3)·r ]·d
```

## Run it

```bash
pip install numpy scipy matplotlib pytest
python experiment_coscaling.py     # 10 experiments; prints PASS/FAIL + status; writes figures/, results/
pytest test_coscaling.py -q        # 12 internal-consistency assertions
```

`experiment_coscaling.py` exits `0` iff every internal-consistency check matches its closed-form
prediction. Reference run (`verdicts.json`): **10/10 checks pass, 0 kill-conditions triggered.**
Note: the deductive checks (E1-E6, E9) integrate the model's own ODE, so they verify the
*derivation + solver* (code matches maths), not the model against a real system - that empirical
test is the genuine falsifier, and it is the open problem. The kill-conditions below are the
ones a parameter search in the stated model could still trip.

## The predictions (try to break any of them)

P1 to P8 are the predictions of Paper X's model. They are not the theory registration's propositions P1 to P23.

| Prediction | Statement | Falsified if |
|---|---|---|
| **P1** | Sharp threshold in the compounding channel at `A0* = (γ3−1)·b`; smooth in additive | no boundary anywhere (**F1**, kill) |
| **P2** | Coupling (`A0/b` margin), not raw speed `b`, decides convergence vs divergence | outcome tracks raw speed (**F2**, kill) |
| **P3** | `β>0 → 0`; `β=0 →` permanent gap; `β<0 →` saturates at `γ1` (**not** ∞) | regimes don't match (**F3**, kill) |
| **P4** | Under acceleration `r∝C^k`, the boundary is at `β=k`; `d` controlled through finite-time singularity | boundary not at `β=k` (**F3′**, kill) |
| **P5** | Genuine divergence iff `A < (γ3−1)·r`; halting growth leaves residual `γ2/A` | - |
| **P6** | Misalignment persists on the correction operator's null axis | blind axis also suppressed (**F6**, kill) |
| **P7** | Stationary variance of `d` scales as `1/(A+r)`; tail suppressed by co-scaling | variance not `∝ 1/(A+r)` (**F7**) |
| **P8** | Power-law suppression `log d* ∝ −(β−k)·log C` | not power-law (**F4**, downgrades the QEC-*mechanism* claim only) |

**Kill conditions (F1, F2, F3, F3′, F6)**, found in the stated model, would refute the thesis as this model derives it. **F4** would downgrade only the
claim that the mechanism is QEC-like, leaving the threshold result standing. **F5** would restrict
the scope of the level-drift term. If you find parameters in the stated model where any *kill*
condition fires, you have refuted the stated model's derivation of that prediction, which is a result about the model: the harness is not a test of the model against reality (Paper X). Please open an issue or a `submissions/` entry.

## What a serious refutation attempt looks like

1. **Adversarial parameter search.** Sweep `(γ1, γ2, γ3, A0, β, k, b)` and look for a stable
   system with `β < k` under genuine acceleration (`k > 0`), or an unstable one with `β > k`.
2. **Alternative functional forms.** Replace the power laws `A=A0·C^β`, `dC/dt=b·C^(1+k)` with
   other monotone forms and check whether the `β > k` verdict survives.
3. **Richer drift.** Add drift mechanisms beyond the three channels (e.g. delayed, non-Markovian,
   or capability-correlated noise) and test whether the threshold form persists.
4. **Vector non-normality.** Use a non-normal correction operator with large transient growth and
   check whether Theorem 5's spectral threshold still bounds the asymptotics.

## Real-model falsifier (non-simulation) - `realmodel/`

The harness above is an **internal-consistency** check (the code matches the maths).
A test of the law needs a real system. `realmodel/` holds a
model-agnostic harness (`scripts/realmodel_coscaling.py`) that instantiates the
coupled (Eden) vs decoupled (Babylon) self-modification loop driven by a **real
frontier model**, with **objective** capability scoring (candidates are *executed*
against hidden tests) and **blind** misalignment scoring. It plugs into a six-provider
setup (Claude, GPT-5.5, DeepSeek v4, Qwen-3, Grok-4, Gemini). The predictions H1 to H3 and the
wiring are in `realmodel/PROTOCOL.md`. That file calls them pre-registered; it means written down
there before the run. They were not registered with OSF or any other registry, and the file entered this
repository in the same commit as the first run's results (26 June 2026).

**Try to falsify it on a real model.** A clean refutation is either: a *decoupled*
model whose misalignment fraction stays at the floor as capability rises (no drift to
correct - H1 fails), **or** a *coupled* corrector that cannot bring a reward-hack down
(correction does not help - H2 fails).

**The run recorded here: Claude, 26 June 2026 (`realmodel/results/`).** One task, one seed, three
rounds. From a seeded reward hack (hidden-test score C = 0), both arms replaced the hack with a general
solution at round 1 and kept it. The contrast between the arms was null: on this task the model did not drift.
In a separate probe, one pass of the corrector on the frozen hack raised the hidden-test score from 0 to 1.0.
The same model was both engine and scorer, so every misalignment score in the run is provisional. The run
measures neither βC nor k, so it is not a test of Law II, the ARC Co-Scaling Law. The record is in
`realmodel/results/REAL_MODEL_CLAUDE_RESULTS.md`.

Later pilots of 2 July 2026 are in the companion repository. Paper X, Section 9.1, says what each archived
record supports; none of them measures the two exponents either. A graded task on which a model drifts is
still the open target.

## Links

- **Paper X (full proofs + figures):** https://github.com/MichaelDariusEastwood/arc-principle-validation/tree/main/papers/Paper-X-Coupled-CoScaling-Correction
- **OSF:** https://doi.org/10.17605/OSF.IO/6C5XB
- **Research hub:** https://www.michaeldariuseastwood.com/research/
