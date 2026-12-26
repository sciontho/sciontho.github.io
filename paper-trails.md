---
layout: page
title: Paper trails
permalink: /paper-trails/
---

Welcome to **Paper Trails** — a space for short, accessible summaries of scientific papers. Over time, I hope this will become a small library of visual summaries of papers I have enjoyed reading!

---

<div class="view-toggle">
  <button class="toggle-btn active" onclick="showPaperView('grid')">Grid view</button>
  <button class="toggle-btn" onclick="showPaperView('scroll')">Scroll view</button>
</div>

<!-- GRID VIEW -->
<div id="paper-grid" class="paper-grid">

  <figure class="paper-card">
    <a href="https://www.biorxiv.org/content/10.64898/2026.08.09.743789v2.full"
       target="_blank" rel="noopener noreferrer">
      <img src="/assets/paper-trails/chen-et-al-2026.png"
           alt="Visual summary of Chen et al. 2026">
    </a>

    <figcaption>
      <strong>How does a neuron remember its domain of origin?</strong>

      <p>
        Turns out, an accessibility trace persists at the factor’s own
        locus, keeping it poised for re-expression.
      </p>

      <p class="paper-reference">
        Chen et al. (2026) |
        <a href="https://www.biorxiv.org/content/10.64898/2026.08.09.743789v2.full"
           target="_blank" rel="noopener noreferrer">
          Read the paper
        </a>
      </p>
    </figcaption>
  </figure>

</div>

<!-- SCROLL VIEW -->
<div id="paper-scroll" class="paper-scroll" style="display:none;">

  <figure>
    <a href="https://www.biorxiv.org/content/10.64898/2026.08.09.743789v2.full"
       target="_blank" rel="noopener noreferrer">
      <img src="/assets/paper-trails/chen-et-al-2026.png"
           alt="Visual summary of Chen et al. 2026">
    </a>

    <figcaption>
      <strong>How does a neuron remember its domain of origin?</strong>

      <p>
        Turns out, an accessibility trace persists at the factor’s own
        locus, keeping it poised for re-expression.
      </p>

      <p class="paper-reference">
        Chen et al. (2026) |
        <a href="https://www.biorxiv.org/content/10.64898/2026.08.09.743789v2.full"
           target="_blank" rel="noopener noreferrer">
          Read the paper
        </a>
      </p>
    </figcaption>
  </figure>

</div>

<script>
function showPaperView(view) {
  document.getElementById('paper-grid').style.display =
    view === 'grid' ? 'grid' : 'none';

  document.getElementById('paper-scroll').style.display =
    view === 'scroll' ? 'block' : 'none';

  document.querySelectorAll('.view-toggle .toggle-btn').forEach(function(button) {
    button.classList.toggle(
      'active',
      button.textContent.trim().toLowerCase() === view
    );
  });
}
</script>
