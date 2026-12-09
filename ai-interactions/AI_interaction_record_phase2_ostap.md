# Phase II: AI interaction record
by Ostap Ohlashennyy

**Tools:**
- **Claude (claude.ai, Claude Opus 5.5):** choosing the methods, writing the task descriptions for Claude Code, reviewing the results.
- **Claude Code:** writing and running the notebooks in the repository.

**Notebooks:** [ostap_token_attribution.ipynb](../phase2/AI-aided/ostap_token_attribution.ipynb), [ostap_representations.ipynb](../phase2/AI-aided/ostap_representations.ipynb)

---

## Decisions, in order

### 1. Choosing the techniques
> **Request:** suggest how to investigate the two research questions.

The AI proposed four options: token attribution with Integrated Gradients (IG), sentence representations with nearest neighbours (kNN), a layer-by-layer analysis, and an interactive explorer.
- **Accepted:** IG as the first technique, representations + kNN as the second.
- **Decided:** go deep on one finding (the `multiple_actions` contrast) instead of covering several.
- **Rejected:** attention maps, which are weak as explanations, and the interactive explorer, to keep the notebooks simple.

### 2. First notebook: token attribution
> **Request:** IG notebook for the multiple-actions groups, with a reproduction check first, in a single file.

- The re-scored probabilities matched the saved predictions (max difference 6e-06).
- **Changed by the AI:** the attribution target became the log-odds instead of the probability, because the probability target did not converge.

### 3. Simplification and second technique
> **Request:** review the notebook and make it simpler and clearer.

The review found too many figures, some showing the same measure twice, small groups hidden behind large reference groups, and an unreliable "second verb" category.
- **Decided:** at most 6 slide-ready figures. Dropped the "second verb" category.
- **Added:** a word-swap test (`shall` → `should`, with `must` as control), a table linking top words to the annotated reasons, and the representations notebook (UMAP, kNN, layer-by-layer position).
- **Tried and not useful:** 300 integration steps did not reduce the IG error. The results were kept, with a robustness check and a stated limitation.

### 4. Validation
> **Request:** strengthen the evidence with minimal changes.

The review found a missing control and a word list written after seeing the results (circular).
- **Added:** the swap test on clear sentences, cue words derived from the training labels, a keyword-rule comparison with RoBERTa, a "word or meaning" test with hedges unseen in training, and significance tests.
- **Rejected:** a training-dynamics experiment and an interactive playground, to keep the scope focused.

### 5. Correcting conclusions
Two written conclusions were stronger than the results:
- missed sentences described as "just like clear sentences", although the kNN test showed a small significant difference;
- "the model reacts to words, not meaning", although it generalises to "ought to".

Both were rewritten to match the numbers.

---

## Failure patterns
- First versions were overloaded: too many panels, repeated measures.
- A validation was circular: the word list was written after seeing the results.
- Controls were missing until asked for.
- Conclusions were sometimes stronger than the tables beneath them.
- The AI sometimes ignored file restrictions; this was reverted or blocked.
