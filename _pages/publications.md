---
layout: personal
permalink: /publications/
title: Publications
description: Dissertation, journal articles and conference presentations on investment, trade, technology and rural development.
nav: true
nav_order: 2
---

{% assign thesis = site.data.dissertation %}

<section class="section shell">
  <h2>Dissertation</h2>
  <ul class="rows">
    <li class="row">
      <div>
        <h3>{{ thesis.title }}</h3>
        <p>{{ thesis.subtitle }}</p>
        <ol class="points">
          {% for essay in thesis.essays %}
          <li>{{ essay.title }}</li>
          {% endfor %}
        </ol>
      </div>
      <div class="row-meta"><span>{{ thesis.date }}</span></div>
    </li>
  </ul>
</section>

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
