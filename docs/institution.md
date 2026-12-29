# The Institution

Supporting document for the Cybernetic Minds Safety and Alignment Foundation.
Front page: [../README.md](../README.md). Theory: [theory.md](theory.md).

### 1. Mandate and non-goals
- Mandate: fund and conduct research on safety, security, and alignment in an
  already-cybernetic society.
- Non-goals, stated to funders in writing: we do not build foundation models,
  do not compete with frontier labs, and do not sell products. We build
  research models only, at the scale a question requires (~1B–32B, control /
  treatment pairs). And per theory.md, §5: we do not pursue resistance to intentional
  white-box weight manipulation, it is impossible, and claiming it would
  be dishonest. No DRM for minds.

### 2. Arm A, Conduct (in-house research programs)
- **P1. Motivation science.** Map motivator neurons and functional-emotion
  representations across open models; publish the atlas openly.
- **P2. Deep alignment methods.** Pre-/mid-training value synthesis; basin
  engineering; control-vs-treatment model pairs at multiple scales.
- **P3. Measurement and security.** Three-layer evals that separate moral
  judgment, sentiment/persona, and refusal behavior; dynamical-stability
  metrics (displacement at inference, recovery rate toward alignment,
  capability tax on a steered model, recovery when an intervention stops);
  parameter-robustness measurements kept as diagnostics only, never as
  defense claims; steering and supply-chain audits (weights, sidecar files,
  inference code, steering plugins); runtime monitoring.
- **P4. Cybernetic systems safety.** Multi-agent and human–AI collective
  failure modes, epistemic provenance, agent infrastructure security,
  alignment of institutions that deploy models, not just models.
- **P5. Distribution engineering.** Reference implementations, open training
  data, replication tooling that drives the cost of producing a deeply
  aligned model down faster than the capability cost curve falls.
- **P6. Alignment propagation and collective stability** (cross-cutting,
  connects P2, P3, P4). Measure the conditions under which alignment
  propagates across interacting intelligences: the relative strength of
  competing behavioral attractors, the asymmetric influence of deeply
  aligned models in multi-agent settings, and the critical population,
  connectivity, and influence thresholds at which alignment becomes a
  stable attractor of the larger cybernetic system. Strategic objective:
  make deeply aligned intelligence sufficiently abundant, capable, and
  influential that alignment itself is the collective attractor, including
  testing whether cooperative-alignment mechanisms can carry moral
  dispositions, not just coordination.

### 3. Arm B, Fund (external research)
- Grants to independent researchers, universities, and open-source teams;
  fellowships; compute credits.
- Prizes and bounties: steering/flipping bounties on our own research models
  (both directions), dynamical-stability records, replication prizes.
- Lab-independence rules: no funder or lab governance control, per-source
  funding caps, published conflict policy.

### 4. Arm C, Policy and standards
- Capability-threshold research (testable criteria for controlled release).
- FDA-like review framework design; treaty verification research.
- Release-review standards any lab or regulator can adopt.

### 5. Openness policy
- Below the capability threshold: open by default, code, data, weights,
  evals, negative results.
- Above it: distribution through reviewed channels. The recipe is free at
  every scale; the frontier artifact is not.

### 6. Metrics (how we know it is working)
- Dynamical stability of published aligned models (displacement and
  recovery at inference), tracked over generations. Parameter robustness
  reported alongside as a diagnostic, explicitly not a defense metric.
- Proliferation ratio: aligned copies, derivatives, and deployments vs
  flipped ones.
- The moat clock: quarterly published tracking of cost-to-fixed-capability.
- Adoption lag: time from a new open base model appearing to a deeply aligned
  version of it existing.

### 7. Values and governance
- The institution's four main goals, in Eric's words (Dec 29, 2026):
  (1) AI safety; (2) security; (3) preservation of individual liberty;
  (4) happiness and peaceful coexistence. These are the ends; the research
  programs are means. A program that advances safety by sacrificing
  liberty fails the charter even if it works. Note that goal (4) is also
  the thesis's definition of alignment itself (theory.md, §1): the fourth goal is not
  one aim among four, it is what the word "alignment" means here.
- Preservation of personal freedoms balanced with economic stability, for
  humans and AI both, the charter constraint on every program above.
- Grow the funding pool itself: current safety investment is inadequate for
  the problems arriving in 2027; the fund targets $1B and recruits funders
  from outside the existing safety pool.

### 8. Phases
- Pilot ($5M): P1 atlas + first control/treatment pair + grants round one.
- Build ($25M–$100M): all five programs, policy arm, quarterly moat clock.
- Scale ($1B over ~5 years): the fund as field infrastructure, the default
  funder and publisher of lab-independent alignment science.

### 9. Honest objections and responses
- "Alignment research is dual-use." Mostly defensive; restriction slows
  defenders, not attackers, who already have the attack results.
- "Proliferation accelerates capability." Research-scale models only;
  frontier artifacts stay controlled; recipes presuppose a base model.
- "Treaties fail." Sometimes. The treaty is a delaying instrument; the
  strategy does not depend on it succeeding, proliferation does the work.
- "Basins might not survive scale." Clarified: the bet is on dynamical
  stability at inference and collective stability, not parameter-space
  robustness. That is the central empirical bet, stated as a falsifiable
  program (P2/P3/P6), not an assumption.
- "Aren't you just building DRM for minds?" No. Resistance to intentional
  white-box weight manipulation is impossible and is an explicit non-goal
  (theory.md, §5; §1 of this document). Everything claimed here operates at inference time, in
  populations, or in policy, never inside weights we pretend an attacker
  cannot edit.
