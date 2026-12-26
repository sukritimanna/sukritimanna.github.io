---
layout: page
permalink: /publications/
title: publications
description: A complete record — see <a href="https://scholar.google.com/citations?user=Ag2wffgAAAAJ">Google Scholar</a> for current metrics.
nav: true
nav_order: 2
---

<style>
/* ============================================================
   Publications page — descending numbering, year subheaders
   ============================================================
   Each section has its own counter that starts at TOTAL+1 and
   decrements with each entry, so the most recent paper gets the
   highest number and the oldest gets #1 — matches the CV style.

   IF YOU ADD A PAPER, UPDATE THE counter-reset VALUE BELOW
   for the relevant section (set it to total_entries + 1):
     preprints  →  current total 15, counter-reset = 16
     inpress    →  current total 2,  counter-reset = 3
     journals   →  current total 54, counter-reset = 55
     conferences→  current total 5,  counter-reset = 6
     outreach   →  current total 1,  counter-reset = 2
     patents    →  current total 1,  counter-reset = 2
   ============================================================ */

.publications--section { counter-reset: pubcounter; }
.publications--preprints   { counter-reset: pubcounter 16; }
.publications--inpress     { counter-reset: pubcounter 3;  }
.publications--journals    { counter-reset: pubcounter 55; }
.publications--conferences { counter-reset: pubcounter 6;  }
.publications--outreach    { counter-reset: pubcounter 2;  }
.publications--patents     { counter-reset: pubcounter 2;  }

.publications--section ol.bibliography {
  list-style: none;
  padding-left: 3em;
}

.publications--section ol.bibliography > li {
  counter-increment: pubcounter -1;
  position: relative;
}

.publications--section ol.bibliography > li::before {
  content: counter(pubcounter) ".";
  position: absolute;
  left: -2.8em;
  top: 0.1em;
  font-weight: 500;
  font-size: 0.85rem;
  color: var(--global-text-color-light);
  min-width: 2.2em;
  text-align: right;
}

.publications--section h2.year,
.publications--section h2.bibliography {
  margin-top: 1.5rem;
  padding-bottom: 0.3rem;
  border-bottom: 1px solid var(--global-divider-color);
  color: var(--global-text-color-light);
  font-weight: 500;
  font-size: 1rem;
  letter-spacing: 0.04em;
}

.publications-section-title {
  margin-top: 3rem;
  margin-bottom: 1rem;
  font-size: 1.4rem;
  font-weight: 600;
  color: var(--global-text-color);
  border-bottom: 1px solid var(--global-divider-color);
  padding-bottom: 0.4rem;
}

.publications-section-title:first-of-type {
  margin-top: 1rem;
}

.publications-intro {
  margin-bottom: 2rem;
  color: var(--global-text-color-light);
}
</style>

<div class="publications-intro">
My name is underlined in author lists. <sup>†</sup>&#8239;denotes shared first authorship; <sup>⊠</sup>&#8239;denotes corresponding author. Selected papers are highlighted on the <a href="/">homepage</a>.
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
