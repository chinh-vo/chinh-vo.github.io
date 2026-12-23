---
layout: personal
permalink: /cv/
title: CV
description: Education, professional experience, awards and skills.
nav: true
nav_order: 4
---

{% assign cv = site.data.cv %}

{% if site.data.profile.cv_pdf %}

<p class="shell pdf-link"><a class="text-link" href="{{ site.data.profile.cv_pdf | relative_url }}">Download PDF</a></p>
{% endif %}

<section class="section shell">
  <h2>Education</h2>
  <ul class="rows">
    {% for item in cv.education %}{% include cv_row.liquid item=item %}{% endfor %}
  </ul>
</section>

<section class="section shell">
  <h2>Work experience</h2>
  <ul class="rows">
    {% for item in cv.work %}{% include cv_row.liquid item=item %}{% endfor %}
  </ul>
</section>

<section class="section shell">
  <h2>Fellowships and awards</h2>
  <ul class="rows compact">
    {% for item in cv.awards %}{% include cv_row.liquid item=item %}{% endfor %}
  </ul>
</section>

<section class="section shell">
  <h2>Skills</h2>
  <ul class="rows compact">
    {% for item in cv.skills %}{% include cv_row.liquid item=item %}{% endfor %}
  </ul>
</section>
