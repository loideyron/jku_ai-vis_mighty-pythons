# Phase II: what did the model learn? — AI interaction record (as a conversation)
by Lloyd Aaron Yandoc
**Tool:** Copilot in VS Code (an AI assistant using the Copilot SDK).
**Model:** Claude Sonnet 5.5

---

# Part A — The experiments notebook

## A1. Getting oriented

> **User:** learn this jku_ai-vis repository, learn what was learned in the activities for phase 1

**Copilot:** read the README, the training documentation, the four Phase I notebooks, the Phase I AI-interaction files and the saved metrics, and reported what Phase I had found: test accuracy 0.930 with 36 false positives and 56 false negatives; a decision dominated by modal words; `multiple_actions` annotated alone missed 25 of 28 times; overconfident errors. It also pointed out inconsistencies in the repository.

## A2. What to improve and how to show it

> **User:** based on the phase1 analysis, what should we look at in our pipeline to improve it, and how do we visualize it

**Copilot:** read `training/train.py` and `training/common.py` and answered with a short list: check whether the model relies on the modal word, look into the multiple-actions-only misses, examine the overconfidence, and tune the untuned 0.5 threshold. It also noted the single seed, the 648-row validation set and the missing calibration, and matched each point to a plot. 

## A3. First notebook

> **User:** build a [phase2_ai-aided_lloyd_experiments] noebook

**Copilot:** built a run-comparison notebook (overview metrics, training curves, miss rate per reason with intervals, fixed and broken requirements, seed noise, threshold sweep, calibration, modal-word dependence, source bootstrap). It executed it on the real baseline and, to test the pairwise sections, on temporary synthetic runs that it deleted afterwards. The baseline numbers matched Phase I exactly (calibration error 0.055, 25/28 missed, 9.6% error without a modal word).

## A4. The Phase II brief

> **User:** Investigate how the model produces ambigiouos and unabigious outputs, build hypothesis and test them, provide visualization and explanation for each

**Copilot:**
- Phase I behaviours became testable hypotheses: **H1** the decision relies on the modal word; **H2** multiple-actions-only requirements sit in the unambiguous region and get no positive evidence from the conjunction; **H3** confident errors lie inside the opposite class region.
- Every hypothesis gets at least two techniques: layer-wise probes, PCA and t-SNE, nearest neighbours (kNN) for the representations; Integrated Gradients (IG) and occlusion for token contributions; word swaps as interventions.
- It left out attention maps (weak as explanations) and LIME/SHAP (new dependencies, same question already covered).
- The fine-tuned weights were not on the machine, so Copilot **downloaded the team's model zip from the Google Drive link in the README** (429 MB, into the git-ignored `models/` folder). Its first attempt used a file ID typed from memory and received an error page; it then read the ID from the README. Everything runs on CPU.
- The old comparison toolkit became Part B (renumbered B0-B9); the new analysis became Part A.


**What Copilot reported:**

| | Result |
|---|---|
| H1 supported | Swapping `shall` to `should` flips 401 of 420 unambiguous test requirements to ambiguous; `should` to `shall` flips 131 of 213; deleting modals flips 207 of 371. The modal word is encoded from layer 1; the label is assembled over layers 1-8. Because the annotation rule marks weak modals as ambiguous, this is learning the dataset's rule as much as a shortcut. |
| H2 supported for the representation, partly for attribution | The probe AUC for `MA only` vs unambiguous falls from about 0.84 to 0.70 in the last layers (the model's own output gives 0.69, word count alone 0.73). At layer 12, 85.5% of the neighbours of `MA only` are unambiguous training requirements. Conjunctions receive under 5% of the attribution. |
| H3 supported | The kNN vote agrees with the wrong prediction for 98% of the 92 errors (100% of the 70 confident ones). |
| Techniques compared | In the swap test occlusion predicts the real effect better (Spearman 0.95) than IG (0.52), because the model output is saturated. |


## A5. Expanding H2

> **User:** expand on H2, create a visualization on how to study and prove h2. provide possible improvements based on h2 analysis

**Copilot:** said that one figure cannot "prove" a hypothesis, so it split H2 into five sub-claims, each with a test that could falsify it, drew the evidence as one map (claim, test, falsification condition, result, verdict colour computed from the numbers) and added the improvements underneath. It ran the tests and **reported that two of its own earlier statements did not hold**:

| Sub-claim | Test | Outcome |
|---|---|---|
| H2a not a surface effect | TF-IDF and length / conjunction classifiers on `MA only` vs unambiguous | **Not supported.** Surface AUC 0.83 and 0.86 match the layer 1-8 probes (0.84); the model's own output is 0.69. |
| H2b `MA only` sits with unambiguous text | kNN share inside each source | **Supported.** Nearer to unambiguous in 7 of 8 sources, below `MA + others` in 6 of 6. |
| H2c structure in middle layers, weak late | Heads on frozen layer *k*, trained on the label and trained for `MA only`; recall at a 5% false-alarm rate | **Partly supported.** Label heads catch at most 6/28 on any layer (model 3/28); `MA only` probes catch 13-14/28 on layers 1 and 8 and 4/28 on layer 12. |
| H2d second action not used | Join two unambiguous requirements with `and` vs as two sentences (196 pairs) | **Supported, tiny effect:** about 2% of the effect of a modal swap. |
| H2e `MA + others` carried by other cues | Modal deletion per group | **Supported, small sample:** 15 of 26 have no modal and are all detected; of the 11 with a modal, 45% flip. |

## A6. Answering the two questions

> **User:** Summarize your findings to answer the questions:
> 1: What do RoBERTa's token contributions and learned representations reveal about missed requirements annotated with multiple actions?
> 2: How do these differ when additional ambiguity reasons are present and the model detects the requirement as ambiguous?
> if this questions still cannot be answered, make new hpothesis again about the model and further study the model until the questions are answered.
> when showing findings, link to the very important visualizations about what you are discussing.

**Copilot:** judged that the notebook **could not yet answer the questions**: it had aggregated attribution over many groups, IG and occlusion agreed only weakly on single `MA only` requirements, and nothing compared the *missed `MA only`* group with the *detected `MA + others`* group directly. It therefore formed two new hypotheses and tested them:

| | Hypothesis | Result |
|---|---|---|
| **H4** | A missed `MA only` requirement is read as an ordinary obligation statement. | **Supported.** Strongest supporting word +0.35 logits (unambiguous +0.15); replacing `shall`/`must`/`will` by `should` flips 25 of 25; keeping only the first action flips 1 of 24; the group crosses to the unambiguous side at layer 5 and ends at -0.93 (unambiguous -1.01). No single suppressing word explains the miss. |
| **H5** | A detected `MA + others` requirement is carried by independent additional cues. | **Supported.** Strongest supporting word +4.4; the cut matters only when it removes the cue (5 of 6 flips); the swap flips 0 of 19; position +1.09, equal to `weak_modal`; the direction from `MA only` to `MA + others` has cosine 0.89 with the ambiguity axis. |

---

# Part B — The final analysis notebook

## B1. A cleaner notebook that answers the two questions

> **User:** lets make a new notebook called [phase2_ai-aided_lloyd] to consolidate the trials and comparisons done in [phase2_ai-aided_lloyd_experiments.ipynb].
> in this new notebook, we will simply anser the 2 questions:
> - focus the phase1 analysis towards this questions
> - focus the phase2 trials and experiments towards answering the questions
> - create improved visualization during the phase2 trials and experiments to more highlight the answer to the questions

**Copilot:** planned and built a self-contained notebook in three parts, reusing the cached embeddings and attributions:
- **Part 1, Phase I focused on the questions:** the miss-rate contrast (25/28 vs 0/26), the confidence of the misses (median probability 0.01, not borderline), the same contrast inside the six shared source documents (22/25 vs 0/20) and equal length (26.5 words), ending with predictions that Part 2 can contradict.
- **Part 2, experiments for the two focal groups** (missed `MA only`, detected `MA + others`) against unambiguous requirements: the ambiguity axis by layer with nearest-neighbour composition, a two-dimensional map of the representation, a headroom comparison of probes and surface classifiers, cue strength and attribution by word class, per-requirement before/after lines for the two interventions, and one typical example per group. A trial log of 15 entries consolidates the experiments notebook, including the claims that failed.
- **Part 3, answers** with a scorecard.
- The run-comparison toolkit was left out because it does not bear on the questions.
- **Visualization changes (Copilot's choices):** one colour per group in every figure; titles that state the finding; focal groups emphasised and the others faded; before/after lines per requirement instead of box plots; a two-axis map instead of t-SNE; a scorecard.

**Findings were the same as in Part A.** One value differs by definition: 93% of the nearest training neighbours of the 25 *missed* requirements are unambiguous (the earlier 85.5% was for all 28 `MA only`).


## B2. Explain the process

> **User:** Expllain the process for each part

**Copilot:** gave every section the same four parts: **Question** (what it asks), **Process** (what was done, how, why this method), **Reading** (how to read the figure) and **Consequence** (what it changed, including dead ends). It added a section on how the experiments were chosen (the route from the first notebook, through the H2 sub-claims, to H4 and H5), stated the ground rules before any result (references built from training data only, thresholds on validation, test for reporting, fixed seeds, a control group for every claim), and made the code print the numbers quoted in the text instead of typing them in.

## B3. Figures in the answers

> **User:** For part 3, improve your visualization from the experiment and explain the relationship

**Copilot:** gave each answer a short chain of figures, each followed by a note on how it supports the answer and how it relates to the previous figure.
- *Question 1:* where the missed group ends up (axis by layer, neighbours); **a new view** plotting each requirement's strongest supporting word against its position on the ambiguity axis (80 of 234 requirements have no supporting word and sit on the unambiguous side: 54 of the 60 unambiguous and 21 of the 25 missed `MA only`; rank correlation 0.59); the interventions; and the headroom of probes trained for `MA only` against the model.
- *Question 2:* cue strength against the missed group; **a new view**, a ledger with one row per detected `MA + others` requirement naming its strongest cue and the result of the two interventions (9 of 26 have no single word above 1 logit; the cut flips 6 of 25, with the strongest cue cut away in 5 of those; the modal swap flips none of 19); and the two-dimensional map.


---

# 5. Decisions: What the user decided
The following decisions were decided by Copilot based on the  user's input :
- the hypotheses H1-H5, the five groups (`unambiguous`, `weak_modal`, `other ambiguous`, `MA + others`, `MA only`) and the two focal groups;
- the techniques, and leaving out attention maps and LIME/SHAP;
- parameters: 15 neighbours, 64 IG steps, an all-`<pad>` baseline, 60 sampled requirements per large group, probe regularisation `C = 0.05`, a 5% false-alarm operating point, a supporting word being one above 1 logit;
- the modal-word list (`should`, `may`, `might`, `could`, `can`, `would`, taken from the Phase I notebook) and the strong-modal list (`shall`, `must`, `will`);
- the definition of the ambiguity axis (training centroids of unambiguous and other-ambiguous requirements) and the rule for joining requirements (same source, 8-30 words, no `and`/`or`, predicted unambiguous);
- the cut at the first `and`/`or` and the reading that reliance on `should` partly reflects the annotation rule;
- the selection of what to keep from Phase I, the visualization redesign, and which figures count as "the most interesting";
- downloading the model weights and running on CPU.

# 6. Limits and failure patterns of the assistance
- **Plausible but unchecked first drafts.** The first notebook did not meet the brief and the first attribution run had not converged. Both looked complete and were caught only by reading the outputs and checking completeness.
- **Over-interpretation.** Single-requirement attribution maps are unreliable here (low agreement between methods), so conclusions use aggregates and interventions. Several draft sentences were stronger than the numbers (see the corrections above).
- **Numbers carried between runs.** Figures from earlier runs nearly entered the final text several times; every number in the answers was re-checked against the final run.
- **A process slip.** Once, text was appended to a temporary source file with a shell command instead of the edit tool; the content was unaffected and the edit tool was used afterwards.
- **Scope limits that remain.** Only the final checkpoint exists, so *when* behaviours emerge during training was not studied. The groups are small (25 missed and 26 detected, 3 detected `MA only`). One seed, one dataset, 14 source documents. Word deletion and the cut at `and`/`or` are crude interventions. None of the proposed improvements has been trained or tested.

# 7. Practices that emerged
1. Turn each Phase I observation into a falsifiable hypothesis before choosing a technique.
2. Test every hypothesis with at least two independent techniques and report disagreement, not only agreement.
3. Back an attribution with an intervention, and prefer the method that predicts it.
4. Add simple controls (word count, lexical base rates, a surface classifier) before interpreting a representation result.
5. Check convergence and reproduction (saved predictions, IG completeness) before trusting an explanation.
6. Re-verify every number in the written conclusions against the final run.
7. State the ground rules (training-only references, validation-only thresholds, a control group) before looking at results.