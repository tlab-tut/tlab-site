---
layout: page
title: News
lang: en
permalink: /en/news/
---

[← Home]({{ '/en/' | relative_url }})

{% assign news = site.pages | where: "layout", "news_en" | sort: "date" | reverse %}
<ul class="news-list">
  {% for article in news %}
  <li><a href="{{ article.url | relative_url }}">{{ article.title | escape }}</a> <small>({{ article.date | date: "%Y-%m-%d" }})</small></li>
  {% endfor %}
</ul>
