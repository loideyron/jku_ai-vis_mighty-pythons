# AI-Aided Pair: Reflection on Phase II
by: K12148218: Ostap Ohlashennyy
    K12434880: Lloyd Aaron Yandoc

## Phase II Notebooks

AI-aided pair: `phase2/AI-aided/`

- [ostap_token_attribution.ipynb](phase2/AI-aided/ostap_token_attribution.ipynb) (Ostap): which words drive the prediction, tested by changing and deleting them.
- [ostap_representations.ipynb](phase2/AI-aided/ostap_representations.ipynb) (Ostap): where the requirements sit inside the model, layer by layer.
- [phase2_ai-aided_lloyd_experiments.ipynb](phase2/AI-aided/phase2_ai-aided_lloyd_experiments.ipynb) (Lloyd): exploratory trials and hypotheses on how the model decides.
- [phase2_ai-aided_lloyd.ipynb](phase2/AI-aided/phase2_ai-aided_lloyd.ipynb) (Lloyd): the consolidated analysis that answers the two questions.

Human pair: `phase2/human/phase2_human.ipynb`.

## Guiding Questions

1. What do RoBERTa's token contributions and learned representations reveal about missed requirements annotated with multiple actions?
2. How do these differ when additional ambiguity reasons are present and the model detects the requirement as ambiguous?

## Reflection

### 1. AI Aid PROs

- **High Memory for Information** The AI could hold all of the Phase I results at once and relate them to each other. That turned scattered observations into structured hypotheses, and it meant we spent our effort deciding what to ask instead of collating what we already knew.
- *High Effort and Speed** When an experiment takes minutes instead of hours, you ask more questions and drop weak ideas sooner. We tried ideas that we would normally have skipped because of the time they cost.
- **Deeper Analysis Depth** The AI suggested directions that went further into the model and back to the Phase I results, along with a technique to settle each question. Left alone, we would probably have stopped at describing the plots.
- **More Tests** The AI made experiments that are tedious by hand practical, especially experiments that change the input and watch the model react. This let us check our explanations instead of only narrating them.
- **Unprompted Checks** The AI added checks we did not ask for, such as confirming that the saved results were reproduced and that the attributions were complete. It behaved like a methodical colleague, which raised our confidence in the numbers.
- **Remembers Failure** A trial log kept failed attempts next to the ones we used. This made the process honest, because we could always see why a claim was dropped.
- **Better Visuals** Visualizations could be refined quickly for readability when we asked, but the result was only as good as our instructions.

### 2. AI Aid CONs

- **Overexplanation** The AI tends to explain more than is needed. Long explanations bury the main finding, cost the reviewer time, and give claims more room to drift beyond the evidence. We had to cut them back to make them usable.
- **Overconfidence** AI output reads as finished, so a weak result can hide behind confident wording. In our experience, the first version looked complete and only checking it against the actual outputs showed where it fell short.
- **Review Burden** The work shifts from writing code to auditing it. More figures and more text mean more to verify, so part of the time we saved in building is spent in checking.
- **Need Human Intervention** If left alone, the AI chooses hypotheses, techniques and settings that look reasonable but rest on its own assumptions. These choices need our review and guidance, and we found it important to know what each result depended on.

### 3. Comparison with the human-only pair (Phase II)

**Same results, different depth.** Both pairs reached the same basic picture. The detected requirements are carried by cue words, the missed ones are not, and the two groups end up in different regions of the model. The difference lies in how far each approach could take that picture.

**Where the human-only pair did better.**
- Their evidence is direct and readable: the actual words, shown in their sentences.
- Their work is simpler, with fewer figures to audit.
- They stayed curious about something unexpected, the large and cancelling scores on punctuation, and openly said they could not explain it. The AI-aided analysis worked at the level of words and did not follow this up.

### 4. What we take away

- Treat the AI as a collaborator, not an authority. It proposes and does the heavy work, and we decide and verify.
- State the question or hypothesis before asking the AI to build anything, so there is something concrete to check the result against.
- Ask for evidence that could contradict a claim, not only evidence that supports it.
- Keep explanations short. A clear result with a brief reason is easier to check than a long argument.
- Keep a record of what failed. It is as useful as the final result.