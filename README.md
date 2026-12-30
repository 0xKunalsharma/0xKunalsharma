# kunal sharma

i do independent ml research — mostly evals, metacognition, and preference persistence.  
estimate unknown functions just to put hats on variables ($\hat{y}$, $\hat{f}$). i publish negative results too.

[lab notebook](https://0xkunalsharma.github.io/) · [linkedin](https://www.linkedin.com/in/mlksh) · [kaggle](#) · [neo.kunal.s@proton.me](mailto:neo.kunal.s@proton.me)

---

### right now
working on **[preference persistence](https://github.com/0xKunalsharma/preference-persistence) (v0.4)** — a pre-registered mech-interp study (569 items, 375-cluster power recompute, zero runs at deposit) checking if an MSM-induced preference survives reversal fine-tuning, stays decodable in activations, and comes back under elicitation. human-designed, agent-executed. [doi:10.5281/zenodo.25247697](https://doi.org/10.5281/zenodo.25247697)

### things i've put out
*(none of the sprint reports are peer-reviewed — they're apart research participant reports with open reviews attached)*

- **[MetaProbe](https://github.com/0xKunalsharma/MetaProbe)** — metacognitive eval on kaggle. 4 tasks, 11 models, spec is public.
- **[tax-safety-lab](https://github.com/0xKunalsharma/tax-safety-lab)** — 598 analyzed agent tax filings across 62 setups. 0/473 violations at no target or <=73 credits, 2/125 at 80.
- **BAZT + Stop** — zero-trust swarm monitoring. skipped inspections the budget couldn't act on anyway: 11.91% fewer checks under insider attack across 4,320 clean/attacked pairs with identical outcomes. [doi:10.5281/zenodo.24755290](https://doi.org/10.5281/zenodo.24755290)
- **Question Sets and Answer Keys** — matched question sets on ScienceQA flipped GPT-3's 0.06pp lead into a 7.68pp lead for LaVIN-7B (4/20 leaderboard comparisons reverse). also found >=48.8pp hidden both-correct gain from a WinoGrande adapter fix. [doi:10.5281/zenodo.24755059](https://doi.org/10.5281/zenodo.24755059)
- **upstream bug fix:** [lupantech/ScienceQA#24](https://github.com/lupantech/ScienceQA/issues/24) — 26 of 109 leaderboard rows reported subset scores in `Avg` as all-question averages. maintainer updated the leaderboard and README within 3 days so `Avg` only reflects all 4,241 test questions.
- **GAMMAF** — in 256 paired debates, early intervention dropped vote switches 64 -> 23 while correct answers went 40 -> 39 (reviewer caught a prompt-construction confound). EpistemicGuard beat PREM by 4.14pp. [doi:10.5281/zenodo.24756156](https://doi.org/10.5281/zenodo.24756156)

also: 4 public kaggle scoring notebooks, and 17 unique breaks in gray swan arena.

### code & scratch stuff
- **[Orbitwars](https://github.com/0xKunalsharma/Orbitwars)** — pure-tensor rolling-horizon planner for kaggle's orbit wars (`LB 957/4729`, top 21%). the one repo here with a pinned env and a `pytest` suite.
- **`jax-ml-scratch`** — transformers, tokenizers, optimizers in raw jax.
- **[TidalPrime](https://github.com/0xKunalsharma/TidalPrime)**, **`Statistical-Learning-JAX`**, **[Algorithms-for-Reinforcement-Learning](https://github.com/0xKunalsharma/Algorithms-for-Reinforcement-Learning)** — ISLR in jax, tabular q-learning, stochastic gridworld. keeping the exercises public.

---

<sub>statistically self-employed · life is expensive... like softmax · greetings from antarctica with tux 🐧</sub>
