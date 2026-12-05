---
layout: page
title: Home
---

<div class="profile-strip">

  <img src="{{ '/assets/images/profile-photo.jpg' | relative_url }}" alt="Portrait of Usman">

  <div class="profile-strip-text">

    <h1>Dr Usman Sikander</h1>

    <p class="profile-role">Chartered Engineer</p>

    <p class="profile-role">Advanced Composites | Materials Science | Sustainable Manufacturing</p>

    <p class="profile-role">Based in the United Kingdom</p>

  </div>

</div>

<div class="home-about">

  <p>
    This is a space for sharing ideas, experiences and observations.
    From professional reflections and lessons learned to travel,
    photography and the occasional random thought, you'll find a
    little bit of everything here.
  </p>

  <a href="{{ '/about/' | relative_url }}">More about me →</a>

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
