---
layout: page
permalink: /publications/
title: publications
description: ""
nav: true
nav_order: 2
---

<style>
/* Publications page — plain, dense presentation (Coley-style).
   No numbered counter, no venue chip, no accent bars. The content
   is the only thing on the page. */

/* Narrower column than al-folio default — closer to a journal reference list. */
.post .publications { max-width: 720px; }

/* Hide the venue chip (abbr). The journal name already appears in italics
   inline via jekyll-scholar's periodical rendering. */
.publications ol.bibliography .abbr { display: none; }

/* Give the entry its horizontal room back after dropping the chip column. */
.publications ol.bibliography > li > div[id] {
  flex: 0 0 100% !important;
  max-width: 100% !important;
}

/* No counter, no padding to leave room for a counter. */
.publications--section ol.bibliography {
  list-style: none;
  padding-left: 0;
}
.publications--section ol.bibliography > li {
  margin-bottom: 1.25rem;
  padding-bottom: 1.25rem;
  border-bottom: 1px solid var(--global-divider-color);
}
.publications--section ol.bibliography > li:last-child {
  border-bottom: none;
}

/* Year subheaders rendered by jekyll-scholar — small grey label, not a feature. */
.publications--section h2.year,
.publications--section h2.bibliography {
  margin-top: 2rem;
  margin-bottom: 0.75rem;
  padding: 0;
  border: none;
  color: var(--global-text-color-light);
  font-weight: 500;
  font-size: 0.95rem;
  letter-spacing: 0.04em;
}

/* Section titles — plain text, no color, no underline. */
.publications-section-title {
  margin-top: 3.5rem;
  margin-bottom: 1.5rem;
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--global-text-color);
  border: none;
  padding: 0;
}
.publications-section-title:first-of-type { margin-top: 1.5rem; }

.publications-intro {
  max-width: 720px;
  margin-bottom: 2.5rem;
  color: var(--global-text-color-light);
  font-size: 0.95rem;
  line-height: 1.6;
}

/* Tighter buttons on each entry, still readable. */
.publications ol.bibliography > li .links a.btn {
  font-size: 0.72rem;
  padding: 0.15rem 0.6rem;
}
</style>

<div class="publications-intro">
My name is underlined. Selected papers are highlighted on the <a href="/">homepage</a>. See <a href="https://scholar.google.com/citations?user=Ag2wffgAAAAJ">Google Scholar</a> for the most up-to-date record and metrics.
</div>

<h2 class="publications-section-title">Preprints &amp; Under Review</h2>
<div class="publications publications--section publications--preprints">
{% bibliography -q @*[category=preprint] %}
</div>

<h2 class="publications-section-title">Accepted / In Press</h2>
<div class="publications publications--section publications--inpress">
{% bibliography -q @*[category=inpress] %}
</div>

<h2 class="publications-section-title">Peer-Reviewed Journal Articles</h2>
<div class="publications publications--section publications--journals">
{% bibliography -q @*[category=journal] %}
</div>

<h2 class="publications-section-title">Conference Proceedings</h2>
<div class="publications publications--section publications--conferences">
{% bibliography -q @*[category=conference] %}
</div>

<h2 class="publications-section-title">Education &amp; Outreach</h2>
<div class="publications publications--section publications--outreach">
{% bibliography -q @*[category=outreach] %}
</div>

<h2 class="publications-section-title">Patents</h2>
<div class="publications publications--section publications--patents">
{% bibliography -q @*[category=patent] %}
</div>
