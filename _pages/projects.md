---
layout: personal
title: Projects
permalink: /projects/
description: Research projects on rural development, technology adoption, export strategy and research capacity building.
nav: true
nav_order: 3
---

<section class="section shell">
  <ul class="rows">
    {% for item in site.data.projects %}{% include cv_row.liquid item=item %}{% endfor %}
  </ul>
</section>
