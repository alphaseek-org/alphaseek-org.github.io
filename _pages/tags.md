---
layout: page
title: 标签
permalink: /tags/
---

{% assign tags = site.tags | sort %}
<nav class="site-tags" aria-label="Tags">
<ul class="menu">
{% for tag in tags %}
<li><a class="button button--secondary button--pill button--sm" href="#{{ tag[0] | slugify }}">{{ tag[0] | escape }} ({{ tag[1].size }})</a></li>
{% endfor %}
</ul>
</nav>

{% for tag in tags %}
<h2 id="{{ tag[0] | slugify }}">{{ tag[0] | escape }}</h2>
{% assign grouped_posts = tag[1] %}
{% include article-list.html articles=grouped_posts type='brief' %}
{% endfor %}
