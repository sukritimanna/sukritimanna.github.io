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
   No venue chip, no accent bars. Keeps a descending counter per section
   (newest paper gets highest number, oldest = 1) — matches CV style.

   IF YOU ADD A PAPER, bump the counter-reset value for its section
   below to (total_entries + 1):
     preprints  →  current total 15, counter-reset = 16
     inpress    →  current total 2,  counter-reset = 3
     journals   →  current total 54, counter-reset = 55
     conferences→  current total 5,  counter-reset = 6
     outreach   →  current total 1,  counter-reset = 2
     patents    →  current total 1,  counter-reset = 2
*/

/* Use the page's full natural width; no artificial narrowing. */

/* Hide the venue chip (<abbr> tag). The journal name already appears in
   italics inline via jekyll-scholar's periodical rendering, so the chip is
   redundant. The left column itself stays — cover-image previews on
   cover-article entries render there. */
.publications ol.bibliography .abbr > abbr { display: none; }

/* On entries WITHOUT a cover-image preview, hide the (now-empty) left
   column and give the citation the full width. Uses the :has() selector
   on the <figure> element that al-folio inserts for a preview; falls back
   to leaving the column in place in older browsers. */
.publications ol.bibliography > li .col.abbr:not(:has(figure)):not(:has(img)) {
  display: none;
}
.publications ol.bibliography > li:not(:has(.col.abbr figure)):not(:has(.col.abbr img)) > div[id] {
  flex: 0 0 100% !important;
  max-width: 100% !important;
}

/* Cover-image thumbnail on cover-article entries. Small, left-aligned. */
.publications ol.bibliography .abbr .preview,
.publications ol.bibliography .abbr img.preview,
.publications ol.bibliography .abbr figure img {
  max-width: 110px;
  width: 100%;
  height: auto;
  margin-top: 0.25rem;
  border-radius: 2px;
}

/* Reverse-chronological counter: decrements for each entry. */
.publications--section { counter-reset: pubcounter; }
.publications--preprints   { counter-reset: pubcounter 16; }
.publications--inpress     { counter-reset: pubcounter 3;  }
.publications--journals    { counter-reset: pubcounter 55; }
.publications--conferences { counter-reset: pubcounter 6;  }
.publications--outreach    { counter-reset: pubcounter 2;  }
.publications--patents     { counter-reset: pubcounter 2;  }

.publications--section ol.bibliography {
  list-style: none;
  padding-left: 2.75em;
}
.publications--section ol.bibliography > li {
  counter-increment: pubcounter -1;
  position: relative;
  margin-bottom: 1.25rem;
  padding-bottom: 1.25rem;
  border-bottom: 1px solid var(--global-divider-color);
}
.publications--section ol.bibliography > li:last-child {
  border-bottom: none;
}
.publications--section ol.bibliography > li::before {
  content: counter(pubcounter) ".";
  position: absolute;
  left: -2.5em;
  top: 0.15em;
  font-weight: 600;
  font-size: 0.85rem;
  color: #742a2a;  /* cardinal — warm accent, structural index */
  min-width: 2em;
  text-align: right;
}

/* Paper titles — navy, slightly heavier weight. First thing the eye lands on.
   When the title is wrapped in a link (DOI / arXiv / url), the link inherits
   the title's color. */
.publications ol.bibliography > li .title {
  color: var(--global-theme-color);
  font-weight: 600;
}
.publications ol.bibliography > li .title a,
.publications ol.bibliography > li .title a:hover {
  color: inherit;
  text-decoration: none;
}
.publications ol.bibliography > li .title a:hover {
  text-decoration: underline;
}

/* Venue (journal name) in cardinal italic.  Chemistry-citation style. */
.publications ol.bibliography > li .periodical em {
  color: #742a2a;
  font-style: italic;
}

/* Turn the DOI / arXiv / Bib / HTML / PDF buttons into plain text-style
   bracketed links so each entry reads as one flowing citation rather than
   a stack of chip-shaped buttons. */
.publications ol.bibliography > li .links {
  margin-top: 0.35rem;
  font-size: 0.85rem;
  line-height: 1.6;
  color: var(--global-text-color-light);
}
.publications ol.bibliography > li .links a.btn {
  display: inline;
  padding: 0;
  margin: 0;
  border: none !important;
  background: none !important;
  box-shadow: none !important;
  font-size: 0.85rem;
  font-weight: 400;
  color: var(--global-theme-color);
  text-transform: none;
  letter-spacing: 0;
  line-height: 1.6;
}
/* Prefix each inline link with "[" and suffix with "]" via CSS, so the
   underlying button markup stays untouched but reads as "[DOI] [arXiv]
   [BibTeX]" on the page. Labels like "Bib" are rewritten to "BibTeX"
   via CSS content replacement where possible. */
.publications ol.bibliography > li .links a.btn::before { content: "["; color: var(--global-text-color-light); }
.publications ol.bibliography > li .links a.btn::after  { content: "] "; color: var(--global-text-color-light); }

/* Hide hover boxes / underlines inside buttons so they look like text. */
.publications ol.bibliography > li .links a.btn:hover {
  color: #742a2a;
  background: none !important;
  text-decoration: underline;
}

/* Replace the "Bib" button text with "BibTeX" via a swap using visibility.
   Since the text "Bib" is set in the liquid template, we leave it. "Bib"
   reads fine as shorthand and the full word isn't worth the fragile swap. */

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
  margin-bottom: 2.5rem;
  color: var(--global-text-color-light);
  font-size: 0.95rem;
  line-height: 1.6;
}

</style>

<div class="publications-intro">
My name is underlined. <sup>†</sup>&#8239;denotes shared first authorship; <sup>⊠</sup>&#8239;denotes corresponding author. Selected papers are highlighted on the <a href="/">homepage</a>. See <a href="https://scholar.google.com/citations?user=Ag2wffgAAAAJ">Google Scholar</a> for the most up-to-date record and metrics.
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
