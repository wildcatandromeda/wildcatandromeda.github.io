---
layout: page
title: Writings
permalink: /writings/
---

{% assign months = site.posts | group_by_exp: "post", "post.date | date: '%B %Y'" %}
{% for month in months %}
<h2 class="section-label">{{ month.name }}</h2>
<ul class="post-list">
  {% for post in month.items %}
  <li><a href="{{ post.url }}">{{ post.title }}</a><time>{{ post.date | date: "%b %-d" }}</time></li>
  {% endfor %}
</ul>
{% endfor %}
