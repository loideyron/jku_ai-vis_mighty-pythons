---
marp: true
paginate: true
style: |
  section {
    padding: 24px;
    font-size: 12px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
  }
  section h1 {
    font-size: 24px;
  }
  section h2 {
    font-size: 18px;
  }
  section table {
    font-size: 12px;
    margin-inline: auto;
  }
  section > ul {
    width: max-content;
    max-width: 92%;
    text-align: left;
  }
  section.human-layout {
    display: block;
    text-align: center;
  }
  section.human-layout .human-columns {
    display: grid;
    grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr);
    align-items: center;
    gap: 24px;
    text-align: left;
  }
  section.human-layout .human-copy table {
    width: 100%;
  }
  section.human-layout .human-visual img {
    display: block;
    width: 100%;
    height: auto;
  }
  section.human-layout .human-visual img + img {
    margin-top: 12px;
  }
  section.detection-layout {
    display: block;
    text-align: left;
  }
  section.detection-layout h1 {
    text-align: center;
  }
  section.detection-layout .detection-flow {
    display: grid;
    grid-template-columns: minmax(0, 1.15fr) 28px minmax(0, 0.9fr) 28px minmax(0, 1.15fr);
    align-items: stretch;
    gap: 8px;
    margin: 18px auto 10px;
    width: 96%;
  }
  section.detection-layout .detection-card {
    border: 2px solid #d5deeb;
    border-radius: 12px;
    padding: 12px;
    background: #f7f9fc;
  }
  section.detection-layout .detection-card h2 {
    margin: 0 0 8px;
    font-size: 15px;
  }
  section.detection-layout .detection-arrow {
    align-self: center;
    text-align: center;
    color: #3976ad;
    font-size: 24px;
  }
  section.detection-layout .cue {
    color: #8a3d08;
    background: #ffe4c2;
    border-radius: 4px;
    padding: 1px 3px;
    font-weight: bold;
  }
  section.detection-layout .score-track {
    position: relative;
    height: 14px;
    margin: 12px 0 4px;
    border-radius: 8px;
    background: linear-gradient(to right, #dce8f4 50%, #f6d8d2 50%);
  }
  section.detection-layout .score-track::after {
    content: "";
    position: absolute;
    left: 50%;
    top: -4px;
    height: 22px;
    border-left: 2px dashed #29394a;
  }
  section.detection-layout .score-labels {
    display: flex;
    justify-content: space-between;
    font-size: 10px;
  }
  section.detection-layout .detection-takeaway {
    margin: 10px auto 0;
    width: 96%;
    padding: 9px 12px;
    border-left: 5px solid #d28a24;
    background: #fff7e8;
  }
---

# Problem

To detect ambiguity in Natural-Language Software Requirements using the RoBERTa model

# Current Progress 

- created a common fine-tuned pipeline for RoBERTa using the annotated PURE dataset, saved the fine-tuned RoBERTa to be used by the group
- analyzed the training dataset (Human / AI-Aided)
- analyzed the test dataset and corresponding results from the fine-tuned RoBERTa

---

<!-- _class: detection-layout -->
# What does ambiguity detection do?

<div class="detection-flow">
  <div class="detection-card">
    <h2>1 · Requirement text</h2>
    <p>“The system <span class="cue">should</span> process requests <span class="cue">quickly</span>.”</p>
    <small>Illustrative example: weak modal + vague timing.</small>
  </div>
  <div class="detection-arrow">→</div>
  <div class="detection-card">
    <h2>2 · RoBERTa</h2>
    <p>Reads the whole requirement and uses patterns learned from human-labelled examples.</p>
    <small>Not just a keyword checklist.</small>
  </div>
  <div class="detection-arrow">→</div>
  <div class="detection-card">
    <h2>3 · Prediction</h2>
    <p>Produces a score for “ambiguous”. At the project’s 0.5 threshold:</p>
    <div class="score-track"></div>
    <div class="score-labels"><span>0 · unambiguous</span><span>0.5 cutoff</span><span>1 · ambiguous</span></div>
  </div>
</div>

<div class="detection-takeaway">
  <strong>What it does not do:</strong> point to the exact vague phrase, explain its decision, or rewrite the requirement. A score is a prediction—not proof. In our test analysis, it missed <strong>25 of 28</strong> requirements labelled with <code>multiple_actions</code> as their only ambiguity reason.
</div>

---

<!-- _class: human-layout -->
# Human Group

<div class="human-columns">
<div class="human-copy">
<table>
<tbody><tr><td>K12148218: Ostap Ohlashennyy</td><td>K12434880: Lloyd Aaron Yandoc</td></tr></tbody>
</table>
<h2>Key Findings</h2>
<ul>
<li>The label mix is generally balanced across the training, validation, and test sets.</li>
<li><code>weak_modal</code> is the most frequent annotated ambiguity reason.</li>
<li>Model probabilities are often near 0 or 1, including for some incorrect predictions.</li>
<li><code>multiple_actions</code> has the highest observed miss rate.</li>
</ul>
</div>
<div class="human-visual">
<img src="phase1_human_viz.png" alt="Human Group visualizations">
</div>
</div>

---

<!-- _class: human-layout -->
# AI-Aided Group

<div class="human-columns">
<div class="human-copy">
<table>
<tbody><tr><td>K12147981: Vladyslav Protsko</td><td>K12111267: Simon Stromberger</td></tr></tbody>
</table>
<h2>Key Findings</h2>
<ul>
<li>The model missed 25/28 requirements annotated with multiple actions alone, versus 0/26 with additional reasons. The contrast persists within shared-source comparisons and across length bands.</li>
<li>Clarifications noticeably lowered ambiguity scores for two of four requirements, while paraphrases barely affected them. Only the broader size/timing rewrite changed the predicted class. This small pilot shows wording sensitivity, not reliable improvement.</li>
</ul>
</div>
<div class="human-visual">
<img src="phase1_ai_fig_1a.png" alt="Miss rates: multiple actions only vs. with additional reasons">
<img src="phase1_ai_fig_6.png" alt="Paired score changes: clarification versus control">
</div>
</div>

---