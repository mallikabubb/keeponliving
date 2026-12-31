---
layout: default
title: Home
---

<section class="article-index" aria-labelledby="article-list-title">
  <p class="eyebrow">The journal</p>
  <h1 id="article-list-title">Articles</h1>
  {% assign posts = site.posts | sort: "date" | reverse %}
  {% if posts.size > 0 %}
    <ul class="article-list">
      {% for post in posts %}
        <li>
          <a href="{{ post.url | relative_url }}">
            <span>{{ post.title | escape }}</span>
            <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
          </a>
        </li>
      {% endfor %}
    </ul>
  {% else %}
    <p class="empty-note">No articles yet.</p>
  {% endif %}
</section>
