---
layout: page
title: Home
---

<div class="home-intro">

  <div class="hero">

    <p class="eyebrow">WELCOME TO MY BLOG</p>

    <h1>Ideas, notes<br>
    &amp; everything in between.</h1>

    <p class="hero-description">
      Hello and welcome to my blog. I write about my professional journey,
      my experiences abroad, learnings, interests and sometimes posts photos
      I take during my travels.
      Thank you for visiting.
    </p>

  </div>

</div>

<div class="section-heading">
  <span>LATEST WRITING</span>
  <span class="view-all">
    <a href="{{ '/posts/' | relative_url }}">VIEW ALL ARTICLES →</a>
  </span>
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
        {{ post.excerpt | strip_html | truncate: 180 }}
      </div>

      <a class="read-more" href="{{ post.url | relative_url }}">
        Read article →
      </a>

    </article>
  {% endfor %}
</div>