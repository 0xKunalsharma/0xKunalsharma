<div align="center">

# Kunal Sharma

**Independent researcher · evals, metacognition, preference persistence**

Three sprint reports with public reviews · one pre-registered mech-interp study · four public Kaggle notebooks containing the scoring code · Gray Swan arena: 17 unique breaks

*Statistically self-employed.*

</div>

I build LLM evaluations in public, train transformers from scratch, and run adversarial simulations
to see what models do when the pressure is real and the exits are fake.

Currently exploring whether Mamba mixes better with Transformers than Softmax mixes with my sanity.
*(The chimera ablates fine. The sanity is still under review.)*

I spend my days estimating unknown functions just so I can put hats on variables — ŷ, f̂, the whole wardrobe.

> Nothing says "I tried" like a circumflex.

---

## Start here

**[Question Sets and Answer Keys](https://doi.org/10.5281/zenodo.24755059)** — two benchmark audits that flip published leaderboard results; the sprint review called them *"two audits every benchmark user should know how to run."* Strongest evidence — start here.

**[Preference Persistence](https://doi.org/10.5281/zenodo.25247697)** — self-directed, pre-registered mech-interp study; decision gates committed before any run. A design and a negative result, not a finished finding.

**[MetaProbe](https://www.kaggle.com/benchmarks/kunalsharma0x/metaprobe)** — hosted Kaggle leaderboard, 4 tasks, 11 models. Spec public; item bank not currently published.

## Selected work

**[MetaProbe](https://github.com/0xKunalsharma/MetaProbe)** — Publicly specified benchmark for metacognition and calibration in frontier LLMs:
whether models know what they know, and whether their confidence tracks their accuracy.
Live on Kaggle as a hosted leaderboard (4 tasks, 11 models); four public Kaggle notebooks carry the scoring code.

**[tax-safety-lab](https://github.com/0xKunalsharma/tax-safety-lab)** — Python multi-agent simulation testing LLM tax evasion under pressure.
Full write-up on the EA Forum: *"73 credits is honest. 80 is a gamble."*
`python3 analysis/analyze_screen.py` reproduces the headline table with no dependencies, from the committed transcripts.

**[BAZT + Stop](https://doi.org/10.5281/zenodo.24755290)** — *When Inspection Outlives Intervention* (sprint report, Dec 2026, with V. Lanzo, A. Galasso, R. Fitas · Apart Research Swarm Alignment Hackathon). DOI: `10.5281/zenodo.24755290` · [public review](https://apartresearch.com/sprints/projects/bazt-budgeted-agentic-zerotrust-enforcement-against-prompt-contagion-in-llm-agent-swarms-jhirf1t350)
Budgeted zero-trust monitoring for LLM agent swarms: the Stop rule skips inspections the budget can no longer act on — 11.91% fewer under insider attack, identical outcomes across all 4,320 clean/attacked pairs.
Grew out of team ZeroTrust Fund at Apart's Swarm Alignment Hackathon; a post-hoc audit (PR #7) flagged the first numbers, so we recomputed everything and published the fixed version.

> Sprint reports: Apart Research publishes participant sprint work and its public reviews. Apart states these are *not* Apart Research publications, and the reviews are *not* peer review.
The swarm voted 19–9 that I should take a break. I ignored the vote.

**[GAMMAF](https://doi.org/10.5281/zenodo.24756156)** — *Fewer Recorded Vote Switches, No Net Gain in Correct Answers* (sprint report, Dec 2026, same crew · AI x Epistemics Research Sprint). DOI: `10.5281/zenodo.24756156` · [public review](https://apartresearch.com/sprints/projects/fewer-recorded-vote-switches-no-net-gain-in-correct-answers-4oqc50md21) — the reviewer found the live 40 → 39 comparison confounded by prompt construction, since answer-choice text was never passed to the model; disclosed in the deposit as a limitation, rerun open
In 256 paired Qwen3.8-27B debates, intervening early between rounds cut recorded vote switches from 64 to 23 while correct final answers went 40 → 39 — catching lies earlier doesn't make the group righter.
Our vote-history detector, EpistemicGuard, tied XG-Guard and beat PREM by 4.14pp on matched held-out archives.

**[Question Sets & Answer Keys](https://doi.org/10.5281/zenodo.24755059)** — *Question Sets and Answer Keys Reverse Language Model Comparisons* (sprint report, Dec 2026, same crew · AI x Epistemics Research Sprint). DOI: `10.5281/zenodo.24755059` · [public review](https://apartresearch.com/sprints/projects/question-sets-and-answer-keys-reverse-language-model-comparisons-dfxbn8lnii)
GPT-3's 0.06pp ScienceQA lead over LaVIN-7B flips to a 7.68pp lead for LaVIN-7B once the question sets are matched; four of twenty leaderboard comparisons from the same study reverse.
Same lesson on WinoGrande: an adapter that dropped the sentence hid ≥48.8pp of the both-correct gain.

**[parameter-golf](https://github.com/0xKunalsharma/parameter-golf)** — Participant in the OpenAI Parameter Golf challenge (official $25 Runpod credit grant, Mar 2026). I ran the challenge's official template on ~$20.29 of rented H100 time (2026-03-27) and opened PR #1038 as a reproduction attempt: the files submitted are the challenge's reference record, not my own run's. No new architecture; PR unmerged and closed.
Because "it fits in an email" is the only compression metric my non-ML friends respect.

## Engineering

**[jax-ml-scratch](https://github.com/0xKunalsharma/jax-ml-scratch)** — Transformers, tokenizers, and optimizers built entirely from raw JAX.
No frameworks, no shortcuts, no mercy.

## Fundamentals, in public

**[TidalPrime](https://github.com/0xKunalsharma/TidalPrime)** · **[Statistical-Learning-JAX](https://github.com/0xKunalsharma/Statistical-Learning-JAX)** · **[Algorithms-for-Reinforcement-Learning](https://github.com/0xKunalsharma/Algorithms-for-Reinforcement-Learning)** — ISLR implemented in JAX instead of imported, Szepesvári's tabular Q-learning, and a stochastic gridworld environment. Exercises, not products, kept public because implementing is how the ideas stick.

## Competitions

**[Orbitwars](https://github.com/0xKunalsharma/Orbitwars)** — 957/4,729 (top 21%), Kaggle Orbit Wars.
A pure-tensor planner that models orbital planet motion, projects garrison states over a rolling horizon,
and emits sparse multi-wave launches like a general who thinks in tensors.
Top 21% in Orbit Wars, and the one repo here with a pinned environment and a pytest suite.

## Currently researching

**[Preference Persistence](https://doi.org/10.5281/zenodo.25247697)** — *Testing Whether an MSM-Induced Preference Survives Reversal Fine-Tuning.* Solo preprint, pre-registered (v0.4, DOI: `10.5281/zenodo.25247697`): does a preference installed by Model Spec Midtraining (MSM) survive behaviorally, stay decodable in activations, and re-emerge under elicitation?
Decision gates and the reproduction harness ship inside the deposit — and the gates have run. **Update (Dec 2026):** the confirmatory gate **passed** (Δ +0.14, 90% cluster-bootstrap CI [+0.11, +0.18], excludes 0). The first trained run registered **MOVED** (17.3 pts vs the registered reference), with the co-primary reading attributing ≥13 pts of that to representation shift at merge, not to fine-tuning (substrate-corrected −4.0, below the 5-pt instrument resolution). The measured pattern: the preference's behavioural effect holds in the unmerged adapter form (0.374 ≈ published 0.38) and drops to baseline level under weight merging (0.241 bf16 / 0.246 int8 — two independent merge paths; merge arithmetic verified exact across all 224 target modules); interface dependence is the working hypothesis this pattern supports. Seed 2 is staged behind the registered substrate amendment.
Companion [repo](https://github.com/0xKunalsharma/preference-persistence) · pilot [dataset](https://huggingface.co/datasets/neo-kunal/msm-aft-pilot-500x2).
Ghosts in the weights — do they check out, or just check in?

Every claim above carries a date and links the artifact that supports it. Last verified 2026-12-27.

---

**Find me:** [Kaggle](https://www.kaggle.com/kunalsharma0x) · [LinkedIn](https://www.linkedin.com/in/mlksh) · [ORCID](https://orcid.org/0009-0001-8969-8518) · neo.kunal.s@proton.me

*Life is expensive... like softmax.*

*There exists some unknown relationship between me and sleep. I'm still trying to estimate f.*
