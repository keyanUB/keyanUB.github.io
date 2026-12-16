---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - resume
---

{% assign cv_url = "/files/Keyan_CV_public.pdf" | relative_url %}

<div class="cv-page">
  <p><a href="{{ cv_url }}">Open Keyan Guo's CV (PDF)</a></p>

  <div class="cv-preview">
    <div class="cv-preview__header">
      <h2>CV Preview</h2>
    </div>
    <iframe
      class="cv-preview__frame"
      src="{{ cv_url }}"
      title="Keyan Guo's curriculum vitae"
    ></iframe>
  </div>
</div>
