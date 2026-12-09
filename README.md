# jku_ai-vis_mighty-pythons
JKU WS2026 AI and Visualization Course Assignment : Group Mighty Pythons

# Members
- K12147981
- K12148218
- K12111267
- K12434880

# Task 
Ambiguity Detection in Natural-Language Software Requirements

# Model 
RoBERTa @ https://huggingface.co/docs/transformers/model_doc/roberta

## Shared fine-tuning pipeline

See [training/README.md](training/README.md) for environment setup,
fine-tuning, and held-out predictions. The binary classifier trains
both RoBERTa-base and its classification head. Data and the source-disjoint PURE
seed-42 split are included under `data/`; annotation reasons are analysis metadata.
Large model files remain local under `models/` and are excluded from Git. 

The fine-tuned RoBERTa model together with its accompanying files can be downloaded at 
https://drive.google.com/file/d/1ikOri73aQ5pPbTRRmbybiiTu3e_2C_ST/view?usp=sharing. All model files 
should be copied into `models/roberta-pure-seed-42/`. The model weights are then located at 
`models/roberta-pure-seed42/model.safetensors`.

# DataSet 
- PURE (Dataset of Public Requirements Documents) - Reference Dataset, without Annotation:
  - https://zenodo.org/records/1414117
- Annotated PURE Dataset:
  - https://github.com/profzivkovic/software-requirements-ambiguity-detection-replication

# Repository structure

Both pairs analyzed the same fine-tuned RoBERTa model. Vladyslav Protsko and Simon Stromberger used AI in Phase I, and Ostap Ohlashennyy and Lloyd Aaron Yandoc used AI in Phase II.

```text
.
├── phase1/
│   ├── AI-aided/
│   │   ├── dataset-context-model-behaviour.ipynb  (Vladyslav Protsko)
│   │   └── multiple_actions_investigation.ipynb  (Simon Stromberger)
│   └── Human/
│       ├── phase1_human_lloyd.ipynb  (Lloyd Aaron Yandoc)
│       └── phase1_human_ostap.ipynb  (Ostap Ohlashennyy)
└── phase2/
    ├── AI-aided/
    │   ├── ostap_representations.ipynb  (Ostap Ohlashennyy)
    │   ├── ostap_token_attribution.ipynb  (Ostap Ohlashennyy)
    │   ├── phase2_ai-aided_lloyd.ipynb  (Lloyd Aaron Yandoc)
    │   └── phase2_ai-aided_lloyd_experiments.ipynb  (Lloyd Aaron Yandoc)
    └── human/
        └── phase2_human.ipynb  (Vladyslav Protsko and Simon Stromberger)
```

- [Training code and setup](training/README.md), [datasets and split](data/), and [training and evaluation results](results/).
- [AI interaction records for both phases](ai-interactions/), [Phase I reflection](ai_reflection_midpoint.md), and [Phase II reflection](ai_reflection.md).
- [Phase I slides](phase1/phase1.pdf) and [midpoint recording link](phase1/Phase1_VideoReport.txt).
