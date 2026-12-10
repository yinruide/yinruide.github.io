---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
_styles: >
  .cv-download { display: inline-block; margin-bottom: 1rem; padding: 0.4rem 1.1rem; border: 1px solid var(--global-theme-color);
  border-radius: 4px; color: var(--global-theme-color); font-weight: 500; text-decoration: none; }
  .cv-download:hover { background-color: var(--global-theme-color); color: var(--global-hover-text-color); text-decoration: none; }
  .cv-pdf { display: block; width: 100%; height: 85vh; min-height: 640px; border: 1px solid var(--global-divider-color); border-radius: 4px; }
---

{% assign cv_pdf = '/assets/pdf/Ruide_Yin_CV.pdf' | relative_url %}

<a class="cv-download" href="{{ cv_pdf }}" download="Ruide_Yin_CV.pdf"><i class="fa-solid fa-file-pdf"></i>&nbsp; Download PDF</a>

{% comment %} view=FitH fits the page to the frame width; navpanes=0 hides the viewer's thumbnail sidebar {% endcomment %}
<iframe class="cv-pdf" src="{{ cv_pdf }}#view=FitH&amp;navpanes=0" title="Ruide Yin CV (PDF)"></iframe>
