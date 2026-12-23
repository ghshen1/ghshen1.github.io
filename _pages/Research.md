---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
accepted_papers:
  - title: "Suppress or Relearn? Feature Geometry for Robustness to Spurious Correlations"
    publication_year: 2027
    venue: International Conference on Learning Representations (ICLR)
    citation: >-
      Ruizhi Deng and Guohao Shen (2027).
      “Suppress or Relearn? Feature Geometry for Robustness to Spurious Correlations.”
      <i>International Conference on Learning Representations (ICLR)</i>. Accepted.
---
<div class="publication-index">
  <input type="checkbox" id="show-publication-citations" aria-controls="publication-list">
  <label for="show-publication-citations">Show full citations</label>
  <p class="publication-key"><sup>#</sup> Equal contribution. <sup>*</sup> Corresponding author.</p>
  <ul id="publication-list" class="publication-list">
    {% for post in page.accepted_papers %}
      {% include publication-entry.html %}
    {% endfor %}
    {% for post in site.publications reversed %}
      {% include publication-entry.html %}
    {% endfor %}
    {% for post in site.preprints reversed %}
      {% include publication-entry.html %}
    {% endfor %}
  </ul>
</div>

- - -

Research Grants
======

<ul>
  {% for grant in site.data.research.grants %}
    <li>
      {{ grant.name | escape_once }}, awarded by the {{ grant.funder | escape_once }},{% if grant.years %} {{ grant.years | replace: "–", "-" }},{% endif %} {{ grant.role }}.{% if grant.amount %} Amount: {{ grant.amount }}.{% endif %}
      <ul><li>Title: {{ grant.title | escape_once }}</li></ul>
    </li>
  {% endfor %}
</ul>

Honors
======

<ul>
  {% for honor in site.data.research.honors %}
    {% unless honor.cv_only %}
      <li style="word-break: keep-all">
        {{ honor.year }} {{ honor.name | escape_once }}{% if honor.paper %}&nbsp;·&nbsp;<a href="{{ honor.paper | escape_once }}" aria-label="Award-winning paper">Paper</a>{% endif %}
      </li>
    {% endunless %}
  {% endfor %}
</ul>

Service
======
Associate Editor for
* Journal of Forecasting
  
Reviewer for
* Journal of the Royal Statistical Society: Series B
* Journal of the American Statistical Association
* Journal of Machine Learning Research
* Operations Research
* Bernoulli
* Statistica Sinica
* Statistics and Computing
* Journal of Multivariate Analysis
* Computational Statistics & Data Analysis
* International Conference on Learning Representations (ICML)
* Neural Information Processing Systems (NeurIPS)

Invited Talks
======

<ul>
  {% for talk in site.data.research.talks %}
    <li>{{ talk.title | escape_once }}{% if talk.month %}, {{ talk.month }}{% endif %} {{ talk.year }}{% if talk.location %} · {{ talk.location | escape_once }}{% endif %}</li>
  {% endfor %}
</ul>
