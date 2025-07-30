---
layout: default
title: "Blog - leask.org.uk"
description: "Blog posts and articles by James Leask"
---

# Blog

{% for post in site.posts %}
<article class="post-preview">
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <p class="post-meta">
    <time datetime="{{ post.date | date_to_xmlschema }}">
      {{ post.date | date: "%B %-d, %Y" }}
    </time>
    {% if post.categories %}
      • {{ post.categories | join: ", " }}
    {% endif %}
  </p>
  <p>{{ post.description | default: post.excerpt }}</p>
  <a href="{{ post.url | relative_url }}" class="read-more">Read more →</a>
</article>
{% endfor %} 