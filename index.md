---
layout: default
---

Welcome. This is where I write about whatever is top of mind.

<h2 class="section-label">Recent</h2>
<ul class="post-list">
  {% for post in site.posts limit: 10 %}
  <li><a href="{{ post.url }}">{{ post.title }}</a><time>{{ post.date | date: "%b %-d" }}</time></li>
  {% endfor %}
</ul>
{% if site.posts.size > 10 %}<p class="back"><a href="/writings/">All writings &rarr;</a></p>{% endif %}
