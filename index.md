---
layout: default
title: Home
show_title: false
---

<div class="hero-section">
  <img src="/assets/images/FredaLabLogo.png?v=2" alt="FREDA logo with a mountain peak, gear, and knowledge graph" class="hero-logo">
  <div class="hero-content">
    <h1>{% include site-wordmark.html %}</h1>
    <p class="hero-subtitle">Frontiers in Research, Engineering, and Design in&nbsp;<span class="wordmark-accent">AI</span></p>
    <p class="hero-affiliation"><a href="https://www.cedars-sinai.edu/health-sciences-university.html" target="_blank" rel="noopener">@ Cedars-Sinai Health Sciences University</a></p>
  </div>
</div>

<figure class="hero-quote">
  <blockquote>“Beyond mountains, there are mountains.”</blockquote>
  <figcaption>Haitian proverb</figcaption>
</figure>

<div class="intro-card">
  <div class="intro-card-content">
    <img src="/assets/images/frontpageimage_long.jpg" alt="Research visualization" class="intro-card-image">
    <div class="intro-card-text">
      <p>The FREDA (Frontiers in Research, Engineering, and Design in AI) Lab is based in the <a href="https://www.cedars-sinai.edu/health-sciences-university/research/departments-institutes/computational-biomedicine.html" target="_blank" rel="noopener">Department of Computational Biomedicine</a> at <a href="https://www.cedars-sinai.edu/health-sciences-university.html" target="_blank" rel="noopener">Cedars-Sinai Health Sciences University</a>.</p>

      <p>We build AI systems that prepare clinical data for research, predict patient outcomes, and generate hypotheses that researchers can test. We use electronic health records (EHRs), including clinical notes and imaging, to study adverse clinical outcomes such as complications after spine surgery and risks related to substance use. For biomedical discovery, we use curated knowledge sources, like knowledge graphs, to help AI agents draw on existing evidence and identify ideas worth investigating.</p>

      <p>We also build systems to study agentic AI workflows themselves, running experiments to understand which design choices improve performance and when those systems need expert human review, promoting AI-human collaboration. We make the steps these systems take traceable so researchers can inspect and reproduce the work.</p>
    </div>
  </div>
</div>

<div class="research-highlights">
  <h2>Research focus</h2>

  <div class="research-focus-item">
    <h3>Agentic AI for clinical data engineering</h3>
    <ul>
      <li>Identify data quality problems, extract information from multimodal data, and turn raw EHR records into analysis-ready datasets.</li>
      <li>Record data transformations so researchers can review and reproduce how each dataset was built.</li>
    </ul>
  </div>

  <div class="research-focus-item">
    <h3>Clinical risk prediction</h3>
    <ul>
      <li>Develop models to predict adverse clinical outcomes.</li>
      <li>Evaluate how well risk estimates hold up across diverse patient groups.</li>
    </ul>
  </div>

  <div class="research-focus-item">
    <h3>AI evaluation and experimentation</h3>
    <ul>
      <li>Run controlled experiments to measure how model choice, prompts, tools, skills, and division of labor affect reliability, reproducibility, and cost.</li>
      <li>Build and compare agent workflows with <a href="https://github.com/EpistasisLab/ASAREE" target="_blank" rel="noopener">ASAREE</a>, a platform we co-developed for systematic experimentation.</li>
    </ul>
  </div>

  <div class="research-focus-item">
    <h3>Biomedical hypothesis generation</h3>
    <ul>
      <li>Use AI agents and biomedical knowledge graphs to identify patterns and propose testable hypotheses.</li>
      <li>Use <a href="https://github.com/EpistasisLab/memstara" target="_blank" rel="noopener">Memstara</a> to generate hypotheses from the biomedical literature and evaluate them against clinical data.</li>
    </ul>
  </div>

  <div class="research-focus-item">
    <h3>Clinical natural language processing (NLP)</h3>
    <ul>
      <li>Extract evidence of substance use from clinical notes and hospital discharge summaries while accounting for context, such as whether a note describes current use, past use, or recovery.</li>
      <li>Develop annotation and phenotyping methods to <a href="https://mental.jmir.org/2024/1/e53366" target="_blank" rel="noopener">characterize opioid use disorder severity</a> and prepare clinical text for downstream research and prediction.</li>
    </ul>
  </div>

  <div class="research-focus-item">
    <h3>Computational genetics</h3>
    <ul>
      <li>Develop tools and methods such as <a href="https://arxiv.org/abs/2505.22746" target="_blank" rel="noopener">StarBASE-GP</a>, <a href="https://doi.org/10.1186/s13040-023-00331-3" target="_blank" rel="noopener">AutoQTL</a>, and <a href="https://doi.org/10.1186/s13040-024-00393-x" target="_blank" rel="noopener">PAGER</a> to investigate how gene–gene interactions (epistasis) and other non-additive genetic effects shape complex traits.</li>
    </ul>
  </div>
</div>

<div class="cta-section">
  <p><a href="/research/">Explore our research</a> · <a href="/publications/">View publications</a> · <a href="/people/">Meet the team</a> · <a href="mailto:philip.freda@csmc.edu">Get in touch</a></p>
</div>

<div class="visit-section">
  <h2>Visit Us Virtually</h2>
  <div class="location-cards">
    <a href="https://www.cedars-sinai.org/" class="location-card" target="_blank" rel="noopener">
      <img src="/assets/images/2023/02/about-hero1-v2.jpg" alt="Cedars-Sinai Medical Center">
      <span>Cedars-Sinai Medical Center</span>
    </a>
    <a href="https://www.pacificdesigncenter.com/" class="location-card" target="_blank" rel="noopener">
      <img src="/assets/images/2023/02/sfrances_130814_3830-768x512-1.jpg" alt="Pacific Design Center">
      <span>Pacific Design Center</span>
    </a>
    <a href="https://www.weho.org/" class="location-card" target="_blank" rel="noopener">
      <img src="/assets/images/2023/02/west-hollywood-california.jpg" alt="West Hollywood, CA">
      <span>West Hollywood, CA</span>
    </a>
  </div>
</div>
