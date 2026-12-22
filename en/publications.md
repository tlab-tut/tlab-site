---
layout: bibliography_en
title: Publications
lang: en
permalink: /en/publications/
---

<p>This page contains the same publication records as the Japanese site, grouped by year and publication type. Existing English bibliographic details are retained.</p>

{% include reference_note_en.html %}

{% assign pubs = site.data.publications | sort: "year" | reverse %}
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
{% include reference_en.html record=pub %}
{% endfor %}
</ul>
{% endif %}

{% if internationals.size > 0 %}
<h4>International Conference Papers</h4>
<ul class="publication-list international">
{% for pub in internationals %}
{% include reference_en.html record=pub %}
{% endfor %}
</ul>
{% endif %}

{% if domestics.size > 0 %}
<h4>Domestic Conference Papers</h4>
<ul class="publication-list domestic">
{% for pub in domestics %}
{% include reference_en.html record=pub %}
{% endfor %}
</ul>
{% endif %}

</details>

{% endfor %}
