---
layout: page
title: Posts
permalink: /posts/
---

Here you'll find all my writing.

{% for post in site.posts %}
  <article>
    <p>{{ post.date | date: "%d %B %Y" }}</p>
    <h2>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </h2>
    {{ post.excerpt }}
  </article>
{% endfor %}