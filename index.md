---
layout: default
title: Home
---

<section class="intro">
  <p class="eyebrow">A journal for the in-between</p>
  <h1>Keep going.<br><span>Keep noticing.</span></h1>
  <p class="intro-copy">A quiet corner for thoughts on life as it is: the hard
  days, the small joys, and everything that helps us find our way through.</p>
  <a class="text-link" href="{{ '/about/' | relative_url }}">A little about this space <span aria-hidden="true">→</span></a>
</section>

<section class="journal" aria-labelledby="journal-title">
  <div class="section-heading">
    <p class="eyebrow">The journal</p>
    <h2 id="journal-title">Recent notes</h2>
  </div>

  {% assign posts = site.posts | sort: "date" | reverse %}
  {% if posts.size > 0 %}
    <div class="post-list">
      {% for post in posts %}
        <article class="post-card">
          <p class="post-date">{{ post.date | date: "%B %-d, %Y" }}</p>
          <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
          {% if post.excerpt %}
            <p class="post-excerpt">{{ post.excerpt | strip_html | strip_newlines | truncate: 180 }}</p>
          {% endif %}
          <a class="text-link" href="{{ post.url | relative_url }}">Read note <span aria-hidden="true">→</span></a>
        </article>
      {% endfor %}
    </div>
  {% else %}
    <p class="empty-note">The first note is on its way. Check back soon.</p>
  {% endif %}
</section>
