---
layout: page
title: Data Sets
lede: "Benchmark instances and supplementary material accompanying published research. Each page below is a permanent, citable supplementary webpage for the corresponding paper."
---

<div class="card-grid card-grid--datasets">
{% for d in site.data.datasets %}
<div class="card">
  <h3>{{ d.code }}</h3>
  <p>{{ d.paper }}</p>
  <div class="card__meta">{{ d.venue }}</div>
  {% if d.external_url %}
  <a class="card__link" href="{{ d.external_url }}" target="_blank" rel="noopener noreferrer" aria-label="Open {{ d.code }} data set (opens in a new tab)">Open data set</a>
  {% else %}
  <a class="card__link" href="{{ d.path | relative_url }}">Open data set</a>
  {% endif %}
</div>
{% endfor %}
</div>
