---
layout: page
permalink: /reading/
title: reading
description: Những paper mình đã và đang đọc.
nav: true
nav_order: 4
---

{% for p in site.data.reading %}
<div style="margin-bottom:1.2rem">
  <b>{% if p.url != "" %}<a href="{{ p.url }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</b><br>
  <span style="opacity:.75">{{ p.authors | join: ", " }}{% if p.venue != "" %} · {{ p.venue }}{% endif %}{% if p.year %} {{ p.year }}{% endif %}</span>
  {% if p.summary != "" %}<br>{{ p.summary }}{% endif %}
</div>
{% endfor %}
