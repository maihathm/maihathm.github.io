---
layout: page
permalink: /news/
title: news
description: "Điểm tin AI mỗi ngày: paper, mã nguồn mở và tin đáng chú ý, tóm tắt và nhận xét bằng tiếng Việt và tiếng Anh. · A daily AI digest of papers, open-source projects and news, summarized with a short take in Vietnamese and English."
nav: true
nav_order: 2
---

{% assign items = site.news | sort: "date" | reverse %}
{% for n in items %}
<div style="margin-bottom:1.1rem">
  <a href="{{ n.url | relative_url }}"><b>{{ n.title | escape }}</b></a><br>
  <span style="opacity:.75">{{ n.date | date: "%Y-%m-%d" }}{% if n.description %} · {{ n.description | escape }}{% endif %}</span>
</div>
{% endfor %}
