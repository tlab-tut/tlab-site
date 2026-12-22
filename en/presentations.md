---
layout: bibliography_en
title: Presentations
lang: en
permalink: /en/presentations/
---

<p>This page lists the same presentations as the Japanese site, with English titles and venue names. Years, months, and the order within each category follow the original records.</p>

{% include reference_note_en.html %}

{% assign pres = site.data.presentations %}

{% assign years = pres | map: "year" | uniq | sort | reverse %}

{% for y in years %}

{% if forloop.first %}
<details class="accordion" open>
{% else %}
<details class="accordion">
{% endif %}

<summary><strong>{{ y }}</strong></summary>

{% assign yearly = pres | where: "year", y %}
{% assign internationals = yearly | where: "category", "international" %}
{% assign domestics = yearly | where: "category", "domestic" %}

{% if internationals.size > 0 %}
<h4>International Presentations</h4>
<ul>
{% for pub in internationals %}
{% include reference_en.html record=pub %}
{% endfor %}
</ul>
{% endif %}

{% if domestics.size > 0 %}
<h4>Domestic Conference Presentations</h4>
<ul>
{% for pub in domestics %}
{% include reference_en.html record=pub %}
{% endfor %}
</ul>
{% endif %}

</details>

{% endfor %}
