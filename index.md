
---
layout: default
title: Home
---

<div class="hero">
  <h1>Ideas, observations<br>
  &amp; everything in between.</h1>
</div>

<div class="section-heading">
  <span>LATEST WRITING</span>
</div>

<div class="article-list">
  {% for post in site.posts limit:5 %}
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
</div>

<p><a href="{{ '/posts/' | relative_url }}">View all posts →</a></p>
