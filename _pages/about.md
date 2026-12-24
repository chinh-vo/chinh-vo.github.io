---
layout: personal
title: Home
permalink: /
nav: true
nav_order: 1
---

{% assign me = site.data.profile %}

<section class="hero shell">
  <h1>{{ me.name }}</h1>
  <p class="hero-role">{{ me.role }}<br>{{ me.affiliation }}</p>
  <p class="hero-copy">{{ me.intro }}</p>
  <div class="hero-links">
    <a class="text-link" href="{{ '/publications/' | relative_url }}">Publications</a>
    <a class="text-link" href="{{ '/cv/' | relative_url }}">CV</a>
    <a class="text-link" href="mailto:{{ me.email }}">Email</a>
  </div>
</section>

<section class="section shell about">
  <img src="{{ me.photo | relative_url }}" alt="Portrait of {{ me.name }}" width="413" height="551">
  <div>
    <h2>{{ me.about_heading }}</h2>
    {% for paragraph in me.about %}
    <p>{{ paragraph }}</p>
    {% endfor %}
  </div>
</section>

<section class="section shell">
  <h2>Research interests</h2>
  <div class="topics">
    {% for topic in me.research %}
    <article>
      <h3>{{ topic.title }}</h3>
      <p>{{ topic.text }}</p>
    </article>
    {% endfor %}
  </div>
</section>

{% assign thesis = site.data.dissertation %}

<section class="section shell">
  <h2>Dissertation</h2>
  <div class="thesis">
    <h3>{{ thesis.title }}</h3>
    <p>{{ thesis.summary }}</p>
  </div>
  <ul class="rows">
    {% for essay in thesis.essays %}
    <li class="row">
      <div>
        <h3>{{ essay.title }}</h3>
        <p>{{ essay.text }}</p>
      </div>
      <div class="row-meta"><span>{{ essay.data }}</span></div>
    </li>
    {% endfor %}
  </ul>
</section>

<section class="section shell">
  <h2>Recent publications</h2>
  <ul class="rows">
    {% assign selected = site.data.publications.articles | where: "selected", true %}
    {% for item in selected %}{% include publication_row.liquid item=item %}{% endfor %}
  </ul>
  <a class="text-link" href="{{ '/publications/' | relative_url }}">All publications and talks</a>
</section>
