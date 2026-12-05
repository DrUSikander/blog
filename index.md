---
layout: page
title: Home
---

<div class="hero">

  <p class="eyebrow">WELCOME TO MY BLOG</p>

  <h1>Ideas, notes<br>
  &amp; everything in between.</h1>

  <p class="hero-description">
    Hello and welcome to my blog. I write about my professional journey, 
    my experiences abroad, learnings, interests and sometimes posts photos 
    I take during my travels. 
    &amp;
    Thank you for visiting. 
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
