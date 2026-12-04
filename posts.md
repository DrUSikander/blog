
---
layout: page
title: Posts
permalink: /posts/
---

<p>All my writing in one place.</p>

<div class="article-list">
  {% assign articles = site.posts %}

  {% if articles.size > 0 %}
    {% for post in articles %}
      <article class="article-item">
        <p class="article-date">
          {{ post.date | date: "%d %B %Y" }}
        </p>

        <h2>
          <a href="{{ post.url | relative_url }}">
            {{ post.title }}
          </a>
        </h2>

        <div class="article-excerpt">
          {{ post.excerpt }}
        </div>

        <a class="read-more" href="{{ post.url | relative_url }}">
          Read post →
        </a>
      </article>
    {% endfor %}
  {% else %}
    <p>No posts published yet. Check back soon.</p>
  {% endif %}
</div>
