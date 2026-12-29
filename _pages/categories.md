---
layout: page
title: 分类
permalink: /categories/
---

{% assign categories = site.categories | sort %}
{% for category in categories %}
<h2 id="{{ category[0] | slugify }}">{{ category[0] | escape }}</h2>
{% assign grouped_posts = category[1] %}
{% include article-list.html articles=grouped_posts type='brief' %}
{% endfor %}
