---
layout: page
title: Posts
permalink: /posts/
---

<div class="posts-intro">
  <p>Here you'll find all my writing, covering experiences, reflections, ideas and things I've found interesting along the way.</p>
</div>

<div class="posts-archive">

  {% for post in site.posts %}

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
        {{ post.excerpt | strip_html | truncate: 220 }}
      </div>

      <a class="read-more" href="{{ post.url | relative_url }}">
        Read article →
      </a>

    </article>

  {% endfor %}

</div>
