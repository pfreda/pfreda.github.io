---
layout: default
title: Research
---

<div class="research-section">
  <h2>Agentic AI for clinical data engineering</h2>
  <div class="research-flex">
    <img src="/assets/images/research-clinical-data-engineering.jpg" alt="Layers representing clinical notes, imaging, and tabular data converge into an organized stack">
    <p>Preparing electronic health records (EHRs) for research takes clinical expertise and time, and the decisions that shape a dataset can be hard to reconstruct. We develop agentic AI that uses clinical evidence and descriptions of available variables to propose predictors. For example, agents can combine codes for medications in the same drug class into a single measure. The agents work without seeing patient records, and the resulting definitions are applied locally. Clinicians and researchers can see which variables were grouped and why, then revise those definitions for their own studies. Our goal is to make it easier for teams to build datasets, reproduce one another’s work, and test whether findings carry across institutions.</p>
  </div>
</div>

<div class="research-section">
  <h2>Clinical risk prediction</h2>
  <div class="research-flex research-flex-reverse">
    <img src="/assets/images/research-clinical-risk-prediction.jpg" alt="A lumbar spine model beside several projected curves">
    <p>We build and evaluate models that estimate a patient’s risk of adverse outcomes from electronic health records. In spine surgery, we study outcomes such as prolonged hospitalization, discharge to a care facility, and readmission after lumbar fusion. We use automated machine learning to compare established risk scores with individual clinical measures, examining what <a href="https://www.nature.com/articles/s41598-025-31453-9" target="_blank" rel="noopener">frailty indices</a> capture and what signals such as <a href="https://doi.org/10.1016/j.spinee.2025.01.031" target="_blank" rel="noopener">hemoglobin and anemia severity</a> contribute. We also study substance use-related outcomes and evaluate whether risk estimates remain reliable across patient groups with different baseline risks. These comparisons help researchers understand what contributes to a model’s estimates, decide which predictors to carry forward, and identify where a model needs further validation before it can inform clinical decisions.</p>
  </div>
</div>

<div class="research-section">
  <h2>AI evaluation and experimentation</h2>
  <div class="research-flex">
    <img src="/assets/images/research-ai-evaluation.jpg" alt="Three parallel test channels with different configurations of illuminated modules">
    <p>We run controlled experiments on agentic AI workflows to measure how model choice, prompts, tools, skills, and the division of labor affect performance, reproducibility, and cost. We co-developed <a href="https://github.com/EpistasisLab/ASAREE" target="_blank" rel="noopener">ASAREE</a> to configure, repeat, and compare these experiments. Replicating each configuration helps distinguish ordinary variation between runs from the effects of a design choice. For example, we can compare a workflow with and without a second agent reviewing outputs, then measure whether the extra review catches consequential errors and what it adds in time and cost. Recorded workflow steps let researchers trace those errors to specific decisions, such as an overlooked constraint or a poorly justified transformation, and decide where expert review belongs.</p>
  </div>
</div>

<div class="research-section">
  <h2>Biomedical hypothesis generation</h2>
  <div class="research-flex research-flex-reverse">
    <img src="/assets/images/research-biomedical-hypotheses.jpg" alt="An illuminated path across clusters of connected evidence nodes">
    <p>We use AI agents and curated sources, including biomedical literature and knowledge graphs, to generate testable hypotheses. By connecting findings from separate lines of research, agents can sometimes propose novel relationships. For example, evidence about a biomarker in one patient population might suggest a new question about a different outcome or population. <a href="https://github.com/EpistasisLab/memstara" target="_blank" rel="noopener">Memstara</a> brings literature-guided hypothesis generation and evaluation with clinical data into one workflow. Researchers can trace the evidence behind a proposal, check whether the idea is novel, and examine whether the relationship appears in their data and holds across distinct patient groups within the dataset. That helps them decide which hypotheses warrant an independent study and what that study should measure.</p>
  </div>
</div>

<div class="research-section">
  <h2>Clinical natural language processing (NLP)</h2>
  <div class="research-flex">
    <img src="/assets/images/research-clinical-nlp.jpg" alt="A magnifying lens focuses on an annotated passage in layered clinical documents">
    <p>Clinical notes and discharge summaries can capture details about substance use that are missing from structured data. We develop annotation and natural language processing methods that account for who a note describes, when the events occurred, and whether the clinician affirmed, ruled out, or expressed uncertainty about a finding. A documented history of use, for example, carries different information from a current pattern of use. Our work on <a href="https://mental.jmir.org/2024/1/e53366" target="_blank" rel="noopener">opioid use disorder severity</a> uses these distinctions to define phenotypes for clinical research and prediction. We use annotated records to check whether an extraction method preserves the clinical meaning of a passage, including distinctions among symptoms, treatment, and recovery that matter for downstream analyses.</p>
  </div>
</div>

<div class="research-section">
  <h2>Computational genetics</h2>
  <div class="research-flex research-flex-reverse">
    <img src="/assets/images/research-computational-genetics.jpg" alt="Two intertwined helix-like ribbons with illuminated points where they cross">
    <p>We develop methods to study how genetic variants interact and how their effects depart from additivity in complex traits. These patterns include dominance at a single locus and epistasis, where the effect of a variant depends on the genotype at another locus. <a href="https://arxiv.org/abs/2505.22746" target="_blank" rel="noopener">StarBASE-GP</a> uses genetic programming to search for genotype–phenotype associations, <a href="https://doi.org/10.1186/s13040-023-00331-3" target="_blank" rel="noopener">AutoQTL</a> automates quantitative trait locus analysis, and <a href="https://doi.org/10.1186/s13040-024-00393-x" target="_blank" rel="noopener">PAGER</a> provides genotype encodings for modeling non-additive effects. The way a genotype is encoded determines which inheritance patterns a model can represent. By comparing encodings and modeling strategies, we can ask which associations are consistent across assumptions and which become visible only when the model accounts for a particular interaction or inheritance pattern.</p>
  </div>
</div>
