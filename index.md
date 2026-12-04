
---
layout: page
title: Home
---

<div class="hero">

  <p class="eyebrow">WELCOME TO MY BLOG</p>

  <h1>Ideas, observations<br>
  &amp; everything in between.</h1>

  <p class="hero-description">
    A personal space for thoughts, reflections, experiences
    and things worth sharing.
  </p>

</div>

<div class="section-heading">
  <span>LATEST WRITING</span>
</div>

<div class="latest-posts">
  {% for post in site.posts limit:3 %}
    <article class="latest-post">

      <p class="post-meta">
        {{ post.date | date: "%d %B %Y" }}
      </p>

      <h2>
        <a href="{{ post.url | relative_url }}">
          {{ post.title }}
        </a>
      </h2>

      <div class="post-excerpt">
        {{ post.excerpt }}
      </div>

      <a class="read-more" href="{{ post.url | relative_url }}">
        Read article →
      </a>

    </article>
  {% endfor %}
</div>
