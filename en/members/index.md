---
layout: page
title: Members
permalink: /en/members/
lang: en
---

{% assign members = site.pages | where: "layout", "member" %}
{% assign roles = "faculty,postdoc,doctoral,master,undergrad,alumni" | split: "," %}
{% for r in roles %}
  {% assign group = members | where: "role", r | sort: "order" %}
  {% if group.size > 0 %}
<h2>{% case r %}{% when "faculty" %}Faculty{% when "postdoc" %}Postdoctoral Researchers{% when "doctoral" %}Doctoral Students{% when "master" %}Master’s Students{% when "undergrad" %}Undergraduate Students{% when "alumni" %}Alumni{% endcase %}</h2>
<div class="member-grid">
  {% for m in group %}
  {% assign english_name = m.name_en | strip %}
  {% assign profile = site.pages | where: "layout", "member_en" | where: "source_member", m.id | first %}
  <div class="member-card">
    <a href="{{ profile.url | default: m.url | relative_url }}">
      <img src="{{ m.image_thumb | relative_url }}" alt="{% if english_name != '' %}{{ english_name | escape }}{% else %}{{ m.name_ja | escape }}{% endif %}">
      <h3>{% if english_name != '' %}{{ english_name }}{% else %}<span lang="ja">{{ m.name_ja }}</span>{% endif %}</h3>
    </a>
    {% if m.position %}<p>{% case m.position %}{% when "准教授" %}Associate Professor{% when "教授" %}Professor{% when "researcher" %}Researcher{% else %}{{ m.position }}{% endcase %}</p>{% endif %}
  </div>
  {% endfor %}
</div>
  {% endif %}
{% endfor %}
