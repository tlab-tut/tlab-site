---
layout: page
title: Publications
lang: en
permalink: /en/publications/
---

<p>This list currently includes works published in English. The <a href="{{ "/publications/" | relative_url }}" hreflang="ja">Japanese publications page</a> includes the complete list.</p>

{% assign pubs = site.data.publications | where: "language", "en" | sort: "year" | reverse %}
{% assign years = pubs | map: "year" | uniq %}


{% for y in years %}

{% if forloop.first %}
<details class="accordion" open>
{% else %}
<details class="accordion">
{% endif %}

<summary><strong>{{ y }}</strong></summary>

{% assign yearly = pubs | where: "year", y %}

{% assign journals = yearly | where: "type", "journal" %}
{% assign internationals = yearly | where: "type", "international" %}
{% assign domestics = yearly | where: "type", "domestic" %}

{% if journals.size > 0 %}
<h4>Journal Papers</h4>
<ul class="publication-list journal">
{% for pub in journals %}
<li class="publication-item">
  {{ pub.authors }},
  “{{ pub.title }},”
  <strong>{{ pub.venue }}</strong>,
  {% if pub.volume %}{{ pub.volume }}{% endif %}{% if pub.number %}({{ pub.number }}){% endif %}{% if pub.pages %}, pp.{{ pub.pages }}{% endif %}, {{ pub.year }}.
  {% if pub.doi %}
  <br><span class="doi">DOI: <a href="{{ pub.doi }}">{{ pub.doi }}</a></span>
  {% endif %}
</li>
{% endfor %}
</ul>
{% endif %}

{% if internationals.size > 0 %}
<h4>International Conference Papers</h4>
<ul class="publication-list international">
{% for pub in internationals %}
<li class="publication-item">
  {{ pub.authors }},
  “{{ pub.title }},”
  <strong>{{ pub.venue }}</strong>,
  {% if pub.volume %}{{ pub.volume }}{% endif %}{% if pub.number %}({{ pub.number }}){% endif %}{% if pub.pages %}, pp.{{ pub.pages }}{% endif %}, {{ pub.year }}.
  {% if pub.doi %}
  <br><span class="doi">DOI: <a href="{{ pub.doi }}">{{ pub.doi }}</a></span>
  {% endif %}
</li>
{% endfor %}
</ul>
{% endif %}

{% if domestics.size > 0 %}
<h4>Domestic Conference Papers</h4>
<ul class="publication-list domestic">
{% for pub in domestics %}
<li class="publication-item">
  {{ pub.authors }},
  “{{ pub.title }},”
  <strong>{{ pub.venue }}</strong>,
  {% if pub.volume %}{{ pub.volume }}{% endif %}{% if pub.number %}({{ pub.number }}){% endif %}{% if pub.pages %}, pp.{{ pub.pages }}{% endif %}, {{ pub.year }}.
  {% if pub.doi %}
  <br><span class="doi">DOI: <a href="{{ pub.doi }}">{{ pub.doi }}</a></span>
  {% endif %}
</li>
{% endfor %}
</ul>
{% endif %}

</details>

{% endfor %}
