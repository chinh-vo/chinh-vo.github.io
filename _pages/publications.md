---
layout: personal
permalink: /publications/
title: Publications
description: Journal articles and conference presentations on trade, technology, agriculture and rural development.
nav: true
nav_order: 2
---

<section class="section shell">
  <h2>Journal articles</h2>
  <ul class="rows">
    {% for item in site.data.publications.articles %}{% include publication_row.liquid item=item %}{% endfor %}
  </ul>
</section>

<section class="section shell">
  <h2>Conference presentations</h2>
  <ul class="rows">
    {% for item in site.data.publications.talks %}{% include publication_row.liquid item=item %}{% endfor %}
  </ul>
</section>
