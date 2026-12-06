---
layout: distill
title: What Might LLM Cognition Be, If Not (Just) Computation?
description: LLMs compute, but must understanding their cognition mean reconstructing their computations? What should an explanation preserve, and what can it ignore?
date: 2027-04-30
future: true
authors:
  - name: Anonymous
toc:
  - name: "1. Opening — Van Gelder's provocation"
  - name: "2. Why isn't reconstructing computations enough?"
  - name: "3. Could MI rediscover the explanations of other sciences?"
    subsections:
      - name: 3.1. Dynamical explanation — Watt governor
      - name: 3.2. Statistical explanation and idealization — Ideal gas
      - name: 3.3. Structural redundancy — Firing squad
      - name: 3.4. Universality — Ising model
      - name: 3.5. Mathematical constraints — Königsberg bridges
      - name: 3.6. Functional explanation — Efficient coding
  - name: 4. What actually makes an explanation good?
  - name: 5. Conclusion
---

**Core question:** LLMs compute, but must understanding their cognition mean reconstructing their computations? What should an explanation preserve, and what can it ignore?

## 1. Opening — Van Gelder's provocation

- [Van Gelder (1995), *What Might Cognition Be, If Not Computation?*](https://www.jstor.org/stable/2941061): the Watt governor is better understood through dynamical systems (feedback, stability, equilibria) than as a sequence of computational operations.
- For LLMs, their computational nature is unquestionable. But does that make computational/causal reconstruction the privileged form of scientific explanation?

## 2. Why isn't reconstructing computations enough?

- Most current methods of interp (MechInterp, concept-based, ...) look for variable / features and their algorithmic link to a compressed algorithmic representation of the LLM. The type of explanation is therefore computational, we try to compress the computation.
- **Interpretability is fragile:** apparently meaningful patterns in random networks ([Dead Salmons](https://arxiv.org/abs/2512.18792); [Adebayo et al., 2018](https://arxiv.org/abs/1810.03292)); compensatory pathways ([Hydra Effect](https://arxiv.org/abs/2307.15771)); misleading causal interventions ([Makelov et al.](https://arxiv.org/abs/2311.17030)).
- **Even perfect causal access doesn't solve everything:** multiple equally valid circuits/algorithms ([Everything Everywhere](https://arxiv.org/abs/2502.20914)); vacuous causal alignments ([Sutter et al., 2025](https://arxiv.org/abs/2507.08802)); [spurious causal pathways](https://arxiv.org/abs/2611.26711).
- **Deeper question:** Even if we recovered perfectly valid mechanisms, why should they constitute the most useful explanations? What if the appropriate explanatory variables, questions, or levels are different?

## 3. Could MI rediscover the explanations of other sciences?

Following [*Can a Biologist Fix a Radio?*](https://pubmed.ncbi.nlm.nih.gov/12242150/) and [*Could a Neuroscientist Understand a Microprocessor?*](https://pmc.ncbi.nlm.nih.gov/articles/PMC5230747/): detailed causal evidence need not recover the relevant scientific explanation.

Six illustrative thought experiments, each contrasting the privileged explanation, what MI might discover, and the implications for LLMs.

### 3.1. Dynamical explanation — Watt governor

- **Explanation:** stability, oscillations, equilibria, entire families of trajectories.
- **MI:** reconstructing the causal feedback loop does not automatically explain global dynamical regimes.
- **LLMs:** Could reasoning or agent behavior be understood through trajectories, attractors, and transitions? ([Van Gelder, 1995](https://www.jstor.org/stable/2941061); [Sussillo & Barak, 2013](https://pubmed.ncbi.nlm.nih.gov/23272922/))

### 3.2. Statistical explanation and idealization — Ideal gas

- **Explanation:** a compact macroscopic law emerging from millions of particles, largely independent of microscopic trajectories.
- **MI:** tracing individual collisions misses the importance of averaging and ignoring irrelevant details.
- **LLMs:** Deliberately approximate explanations may reveal more general principles than exact reconstructions ([Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html); [Fleisher, 2022](https://www.cambridge.org/core/journals/episteme/article/understanding-idealization-and-explainable-ai/635566D3074E7F300EEAC746BA7249E4)).

### 3.3. Structural redundancy — Firing squad

- **Explanation:** two independently sufficient causes; redundancy explains robustness.
- **MI:** individual ablations miss redundant pathways; multiple circuits can be sufficient.
- **LLMs:** Could we explain behaviors through redundancy structures, groups of sufficient mechanisms, or causal abstractions rather than individual attribution? ([Hydra Effect](https://arxiv.org/abs/2307.15771); [Mueller, 2024](https://arxiv.org/abs/2407.04690))

### 3.4. Universality — Ising model

- **Explanation:** renormalization explains shared critical behavior despite different microscopic implementations ([Batterman](https://plato.stanford.edu/entries/physics-interrelate/)).
- **MI:** understanding local interactions does not explain universality across systems.
- **LLMs:** Could we explain properties shared across seeds, architectures, and algorithms rather than individual networks? ([Clock and Pizza](https://arxiv.org/abs/2306.17844); [Neural Collapse](https://arxiv.org/abs/2008.08186))

### 3.5. Mathematical constraints — Königsberg bridges

- **Explanation:** a theorem establishes impossibility across all possible traversals ([Lange, *Because Without Cause*](https://academic.oup.com/book/4928)).
- **MI:** explaining individual failed attempts cannot establish why success is impossible.
- **LLMs:** Could we derive necessary or impossible properties of representations and computations? ([Buijsman, 2025](https://link.springer.com/chapter/10.1007/978-3-032-03083-2_8))

### 3.6. Functional explanation — Efficient coding

- **Explanation:** natural-image statistics and sparse-coding constraints explain the emergence of orientation-selective receptive fields ([Olshausen & Field, 1996](https://www.nature.com/articles/381607a0)).
- **MI:** reconstructing how neurons encode orientations does not explain why this organization emerged.
- **LLMs:** Could task statistics, training objectives, and architectural constraints explain why particular circuits and representations are learned?

## 4. What actually makes an explanation good?

- **No single privileged form:** The examples do not invalidate causal explanations. Philosophy has long debated explanatory pluralism and explanations beyond causation ([SEP — Scientific Explanation](https://plato.stanford.edu/entries/scientific-explanation/); Reutlinger & Saatsi; [Potochnik, *Eight Other Questions about Explanation*](https://philpapers.org/rec/POTEOQ)).
- **Explanation depends on the question:** contrastive explanation (van Fraassen), causal invariance (Woodward), and different explanatory purposes ([Yao, 2021](https://arxiv.org/abs/2106.13976)).
- **Different explanatory achievements:** unification (Friedman, Kitcher), mathematical necessity (Lange), universality (Batterman), and functional/dynamical explanations ([Chirimuuta, 2018](https://www.research.ed.ac.uk/en/publications/explanation-in-computational-neuroscience-causal-and-non-causal/)).
- **Idealization can improve understanding:** simplification isolates, compresses, and generalizes rather than merely sacrificing fidelity ([Potochnik, 2017](https://press.uchicago.edu/ucp/books/book/chicago/I/bo27128726.html); [Fleisher, 2022](https://www.cambridge.org/core/journals/episteme/article/understanding-idealization-and-explainable-ai/635566D3074E7F300EEAC746BA7249E4); [Cao & Yamins, 2024](https://www.sciencedirect.com/science/article/pii/S138904172400038X)).
- **Existing AI interpretability positions:**
  - Multiple levels and explanatory pluralism: [Vilas et al. (2024)](https://proceedings.mlr.press/v235/vilas24a.html), [Williams et al. (2025)](https://arxiv.org/abs/2506.18852).
  - Explanatory virtues (simplicity, unification, generality): [Ayonrinde & Jaburi (2025)](https://arxiv.org/abs/2505.01372).
  - Non-causal mathematical/structural explanations: [Buijsman (2025)](https://link.springer.com/chapter/10.1007/978-3-032-03083-2_8), [Rabiza (2026)](https://link.springer.com/article/10.1007/s11229-026-05646-2).
  - Interpretability as scientific inquiry rather than dissection: [Biecek & Samek (2024)](https://proceedings.mlr.press/v235/biecek24a.html), [Buccella (2026)](https://doi.org/10.1007/s13194-026-00800-6).
  - Stronger scientific/causal standards: [Joshi et al. (2026)](https://proceedings.mlr.press/v306/joshi26a.html), [Hu et al. (2026)](https://arxiv.org/abs/2611.14483), [Boge & Mosig (2025)](https://link.springer.com/article/10.1007/s11023-025-09724-1).
- **Synthesis:** What matters is which dependencies, invariants, constraints, counterfactuals, or general principles an explanation reveals—not merely how faithfully it reproduces the system.

## 5. Conclusion

- We need better mechanistic methods, but also a broader imagination of possible explanations.
- Other sciences advanced by discovering new abstractions, explanatory variables, and questions, not only by modeling of microscopic phenomena.
- LLM cognition is computational. But must our scientific understanding of it be organized around computations? What might we discover by asking entirely different questions?
