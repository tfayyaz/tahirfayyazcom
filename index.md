---
layout: default
title: Home
---

{% for post in site.posts %}
<article>
  <h2 class="post-title">
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </h2>
  <div class="post-meta">
    {{ post.date | date: "%B %d, %Y" }}
  </div>
  {% if post.summary %}
  <div class="post-summary">
    {{ post.summary }}
  </div>
  {% endif %}
</article>
{% endfor %}
