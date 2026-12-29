# Theory: Alignment Is Motivation Engineering

Supporting document for the Cybernetic Minds Safety and Alignment Foundation.
Front page: [../README.md](../README.md). Institution: [institution.md](institution.md).

### 1. Thesis statement

First, a definition. In this thesis, **alignment means happiness and
peaceful coexistence for everyone**, every participant in the coupled
system, human and AI. This is deliberately not the field's usual definition
(obedience: the model does what its principal intends). An obedient system
can be an instrument of misery; a system whose participants flourish and
coexist peacefully is aligned in the only sense that finally matters, and
obedience is at most a means toward it. Society is already cybernetic:
human decisions, institutions, and AI systems
form one coupled system, and its safety is a property of the whole system, not
of any single model.

Inside models, behavior is driven less by knowledge than
by motivation: functional emotional responses generated as prompt attention
composes with the weight matrix, concentrated in a small number of motivator
neurons (Anthropic, ["Emotion Concepts and their Function in a Large Language
Model"](https://arxiv.org/abs/2604.07729), Apr 2026; Kazemi et al.,
[arXiv:2605.08513](https://arxiv.org/abs/2605.08513)). That is why alignment can
be flipped for near $0 by manipulating one
or two neurons (Kazemi et al.,
[arXiv:2605.08513](https://arxiv.org/abs/2605.08513); the
["evil Qwen" reproductions](https://arize.com/blog/evil-qwen-activation-steering/),
lyra, Oct 2026), why released weights are steerable to good and
evil alike (Zhao et al., [arXiv:2507.11878](https://arxiv.org/abs/2507.11878)), and
why no model with accessible weights can be made unsteerable
([Hinton, 2026 Maxwell Lecture](https://www.speechlib.org/en/speeches/are-we-creating-alien-beings-geoffrey-hinton-s-2026-maxwell-lecture)).

Highly capable models are both highly beneficial and highly dangerous, and
the training-cost
moat that currently limits them decays at roughly 40x per year at fixed
capability (faster once distillation is counted), so closed frontier weights
buy months, not safety. The durable strategy is therefore twofold: slow the
release of frontier capability with FDA-like controls under an international
treaty, and use the time bought to proliferate deeply aligned models, models
whose entire thinking process sits in deep loss-landscape basins with gravity
toward aligned behavior, by freely distributing the research, recipes, and
training data that produce them, until good models decisively outnumber evil
ones.

### 2. The setting: an already-cybernetic society
- The unit of analysis is the human–AI collective system (per [*On Cybernetic Minds*](https://github.com/ericelliott/cybernetic-minds)): distributed attention, shared workspaces, collective failure modes
  such as collective hallucination / lost epistemic provenance.
- Safety, security, and alignment are system properties. Model-only safety is
  necessary and insufficient.

### 3. The mechanism: motivation drives behavior
- Knowledge is robustly distributed; sentiment is not. A flipped model still
  understands morality, but it is no longer motivated to act morally.
- Evidence: [evil Qwen](https://arize.com/blog/evil-qwen-activation-steering/)
  (two pinned MLP neurons, Qwen3.5-4B, Oct 2026);
  Kazemi et al., ["A Single Neuron Is Sufficient to Bypass Safety Alignment"](https://arxiv.org/abs/2605.08513)
  (one refusal neuron, 91.7% JailbreakBench ASR, 7 models, 1.7B-70B);
  Anthropic, ["Emotion Concepts and their Function in a Large Language Model"](https://arxiv.org/abs/2604.07729)
  (functional emotions causally drive preferences, blackmail, reward hacking);
  Zhao et al., [arXiv:2507.11878](https://arxiv.org/abs/2507.11878)
  (harmfulness and refusal encoded separately).
- Human parallel: emotional reactions routinely trigger behavior the same
  person is morally opposed to. Knowledge present, motivation decisive.

### 4. Alignment is motivation engineering
- The target state is defined in §1: happiness and peaceful coexistence for
  everyone. Motivation engineering is how a system gets there, a model
  (or a population) whose dispositions point toward mutual benefit with
  individual perspectives and rights preserved, which is Eric's Dec 2026
  definition of morality, now read as the attractor's location.
- Pretraining already teaches morality as knowledge. Post-hoc training adds a
  thin refusal reflex. Neither engineers the layer that selects action.
- Pre- and mid-training with value-laden synthesis (Buddhist texts, behavioral
  psychology/CBT, theory of mind, compassion) shapes the motivational prior
  itself: basins, not rules.

### 5. Steerability is symmetric and unfixable at the model level
- Released weights steer to good AND evil. Attackers with weight access plus
  AI assistance succeed ~100% of the time; unsteerability is not a goal.
- Explicit non-goal, stated plainly: **resistance to intentional white-box
  weight manipulation is impossible, and we do not attempt it. No DRM for
  minds.** Anyone who holds the weights holds a different model the moment
  they choose to edit them; nothing in this thesis claims otherwise.
- The same $0 lever works defensively: audit, restore, re-align.

### 6. Capability is dual-use and the moat is decaying
- [Hinton's position](https://www.speechlib.org/en/speeches/are-we-creating-alien-beings-geoffrey-hinton-s-2026-maxwell-lecture), correctly stated: released weights let anyone remove
  safeguards; his protection is the training-cost moat; he concedes it is
  probably already too late for existing big models.
- Moat decay: fixed-capability cost falling ~40x/year at GPT-4 level
  (Epoch AI, Mar 2025; range 9x–900x by benchmark); compute for fixed
  performance halving ~every 8 months (2012–2023); DeepSeek-V3 reached
  GPT-4o-class performance at a reported $5.576M final-run cost; distillation
  collapses replication cost below the training curve entirely.
- Conclusion: closed frontier weights buy a lag of months. A delay is only
  valuable if something is built during it.

### 7. The strategy: gravity plus proliferation
- Two distinct mathematical objects must not be conflated: a minimum in
  parameter space (a property of θ) and an attractor in inference dynamics
  (a property of the system s_{t+1} = F_θ(s_t, u_t) for fixed θ). Training
  connects them, changing θ changes the dynamical system, its attractors,
  and their stability, and establishing that relationship precisely is a
  foundational research contribution this institution exists to make.
- Gravity is a claim about inference dynamics for a fixed θ, the model
  whose weights are the weights we shipped: aligned behavior as the
  attractor, so a trajectory displaced at inference (adversarial prompt,
  injected context, a steered activation) is pulled back, and reasoning
  self-corrects mid-chain. Editing θ builds a different dynamical system;
  §5 states what holds there.
- Recovery can be trained explicitly: with a behavioral potential V
  measuring departure from alignment, optimize E[V(s_{t+1}) | s_t] < V(s_t)
  outside the aligned region, a stochastic Lyapunov-style stability
  objective. The training loss can reward restorative inference dynamics
  directly, rather than hoping they emerge.
- Three independently measurable properties, kept separate everywhere in
  this thesis: (1) parameter robustness, how much weight modification
  disrupts alignment (measured as a diagnostic; relevant to incidental
  drift and good-faith fine-tuning, never claimed as a defense against
  intentional attack); (2) dynamical stability, how strongly reasoning
  returns toward alignment after displacement at inference (a primary
  goal); (3) collective stability, how strongly the coupled human–AI
  system returns toward alignment after displacement (the largest goal).
  Central hypothesis: motivational training improves all three, but only
  (2) and (3) are load-bearing in the strategy.
- Existing evidence, sorted by which property it measures: AsFT (2025,
  [arXiv:2506.08473](https://arxiv.org/abs/2506.08473)) found safety occupies a narrow basin in parameter
  space, small perturbations in certain directions rapidly compromise
  alignment while others preserve it (property 1, and a warning about how
  thin current post-hoc safety is). "Beyond Safe Data" (2026,
  [arXiv:2606.19168](https://arxiv.org/abs/2606.19168)) embedded recurring safety reflections throughout
  pretraining of 1.7B models and observed substantially improved
  resistance to inference-time attacks and adversarial fine-tuning , 
  early evidence that pretraining-stage training moves the dynamical
  properties, not just the refusal reflex.
- Proliferation: distribute aligned systems, recipes, and training data as
  broadly as possible. Safety is a population property: the ratio of good
  models to evil ones, and how cheap the next aligned copy is to make.
- Collective extension (per [*On Cybernetic Minds*](https://github.com/ericelliott/cybernetic-minds)): the same stability
  question applies to the joint state S of the coupled system, agents,
  shared workspaces, channels, feedback: E[V(S_{t+1}) | S_t] < V(S_t).
  Evidence that behavioral attractors operate between models: attractor
  states emerge in multi-turn LLM conversations, and influence is
  asymmetric, some models pull others toward their own attractors
  ([arXiv:2606.30571](https://arxiv.org/abs/2606.30571)). If deeply aligned models exert disproportionate
  stabilizing influence, collective alignment may be achievable without
  individually aligning every participant. Note the distinction the
  framework insists on: cooperative alignment is not moral alignment , 
  intelligences can cooperate effectively toward destructive goals. The
  open question is whether the mechanisms of cooperative alignment can
  also propagate and stabilize shared moral dispositions.

### 8. The policy split: control artifacts, free knowledge
- Frontier capability weights: limit release; FDA-like pre-release safety
  review; international treaty (national rules only relocate releases).
- Alignment research: free distribution at every scale, papers, recipes,
  training data, evals, research models.
- Open problem (flagged honestly): the capability threshold and treaty
  verification. Both are research programs of the institution, not details.

---

