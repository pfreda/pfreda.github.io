---
layout: default
title: People
---

<div class="people-section">

<div class="person-card principal-investigator">
  <div class="person-image">
    <img src="/assets/images/2023/02/headshot3.jpg" alt="Philip J. Freda, Jr., Ph.D., M.S." class="headshot-img">
    <div class="nasa-names clickable" onclick="openLandsatModal()" title="Click to learn more about these NASA images">
      <img src="/assets/images/Philip.png" alt="Philip spelled in NASA satellite imagery" class="nasa-name-img">
      <img src="/assets/images/Freda.png" alt="Freda spelled in NASA satellite imagery" class="nasa-name-img">
    </div>
  </div>
  <div class="person-info">
    <h2>Philip J. Freda, PhD, MS</h2>
    <p class="person-title">Principal Investigator, FREDA Lab</p>
    <p class="person-affiliation">Assistant Professor<br>Department of Computational Biomedicine<br>Cedars-Sinai Health Sciences University</p>

    <div class="person-bio">
      <p>Phil is a clinical informatician who develops AI methods to turn electronic health records (EHRs) into research datasets that human teams can inspect and reproduce. He builds models to predict adverse clinical outcomes from multimodal data and uses clinical notes to characterize substance use, assess the severity of opioid use disorder, and improve predictions of opioid-related outcomes. He studies how to evaluate teams of AI agents and where human input and review can improve their work. He also explores how agents can help researchers generate testable hypotheses from curated biomedical knowledge.</p>

      <p>Phil earned his Ph.D. at Kansas State University, where he studied thermal biology and evolutionary genetics in fruit flies. During postdoctoral training at the University of Pennsylvania’s Perelman School of Medicine and Cedars-Sinai Medical Center, he developed and applied AI and machine learning methods across diverse clinical domains. He continues to develop methods for studying how gene–gene interactions and other non-additive genetic effects shape complex traits.</p>

      <p>Outside the lab, Phil enjoys exploring Los Angeles with his wife, photographing nature and wildlife, gaming, watching the Eagles, and finding the next great meal.</p>
    </div>

    <div class="person-interests">
      <h3>Research Interests</h3>
      <ul>
        <li>Agentic AI for clinical data engineering and reproducible EHR datasets</li>
        <li>Clinical risk prediction in spine surgery and substance use research</li>
        <li>Experimental evaluation of agentic AI workflows and human–AI collaboration</li>
        <li>Biomedical hypothesis generation using literature and knowledge graphs</li>
        <li>Clinical natural language processing and substance use phenotyping</li>
        <li>Epistasis and non-additive genetic variation in complex traits</li>
      </ul>
    </div>

    <div class="person-links">
      <a href="mailto:philip.freda@csmc.edu" class="btn">Email</a>
      <a href="https://scholar.google.com/citations?user=1NaI6RgAAAAJ&hl=en" class="btn" target="_blank" rel="noopener">Google Scholar</a>
      <a href="https://www.linkedin.com/in/philipfreda" class="btn" target="_blank" rel="noopener">LinkedIn</a>
    </div>

    <div class="person-pages">
      <h3>More About Phil</h3>
      <div class="person-page-links">
        <a href="/cv/" class="page-link-card">
          <img class="page-link-icon" src="/assets/images/people-icons/cv.png" alt="" width="48" height="48">
          <span class="page-link-title">CV</span>
          <span class="page-link-desc">Academic curriculum vitae</span>
        </a>
        <a href="/education/" class="page-link-card">
          <img class="page-link-icon" src="/assets/images/people-icons/education.png" alt="" width="48" height="48">
          <span class="page-link-title">Education</span>
          <span class="page-link-desc">Academic background & training</span>
        </a>
        <a href="/teaching/" class="page-link-card">
          <img class="page-link-icon" src="/assets/images/people-icons/teaching.png" alt="" width="48" height="48">
          <span class="page-link-title">Teaching</span>
          <span class="page-link-desc">Courses & science outreach</span>
        </a>
        <a href="/photography/" class="page-link-card">
          <img class="page-link-icon" src="/assets/images/people-icons/photography.png" alt="" width="48" height="48">
          <span class="page-link-title">Photography</span>
          <span class="page-link-desc">Nature & wildlife photography</span>
        </a>
        <a href="/timeline/" class="page-link-card">
          <img class="page-link-icon" src="/assets/images/people-icons/road.png" alt="" width="48" height="48">
          <span class="page-link-title">The Road So Far</span>
          <span class="page-link-desc">Career timeline & milestones</span>
        </a>
      </div>
    </div>
  </div>
</div>

</div>

<div class="join-section">
  <h2>Collaborate With Us</h2>
  <p>We're always open to collaborations with researchers, clinicians, and industry partners who share our passion for clinical AI, NLP, and improving healthcare through data-driven insights. If you have an interesting problem or dataset and think there might be synergy with our work, <a href="mailto:philip.freda@csmc.edu">let's talk</a>.</p>
</div>

<!-- NASA Landsat Modal -->
<div id="landsatModal" class="landsat-modal" onclick="closeLandsatModal()">
  <div class="modal-content" onclick="event.stopPropagation()">
    <span class="close-btn" onclick="closeLandsatModal()">&times;</span>
    <h2 class="modal-title">Your Name in Landsat</h2>
    <div class="modal-images">
      <img src="/assets/images/Philip.png" alt="Philip in Landsat" class="modal-image">
      <img src="/assets/images/Freda.png" alt="Freda in Landsat" class="modal-image">
    </div>
    <p>With this online interactive, users can type in their name then view and export the graphic of that name spelled out in Earth features found in Landsat images.</p>
    
    <h3>About</h3>
    <p>The satellite images used in this interactive are part of Landsat's extensive record, spanning more than 50 years. These Landsat satellite images were sourced from NASA Earth Observatory, NASA Worldview, USGS EarthExplorer, and ESA Sentinel Hub.</p>
    
    <div class="modal-action">
      <a href="https://science.nasa.gov/mission/landsat/outreach/your-name-in-landsat/" class="btn" target="_blank" rel="noopener">Try it yourself</a>
    </div>
  </div>
</div>

<script>
  function openLandsatModal() {
    document.getElementById('landsatModal').classList.add('show');
    document.body.style.overflow = 'hidden'; 
  }
  function closeLandsatModal() {
    document.getElementById('landsatModal').classList.remove('show');
    document.body.style.overflow = '';
  }
  
  document.addEventListener('keydown', function(event) {
    if (event.key === 'Escape') {
      closeLandsatModal();
    }
  });
</script>
