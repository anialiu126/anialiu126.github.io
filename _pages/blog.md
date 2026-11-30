---
layout: default
permalink: /talks/
title: Talks
nav: true
nav_order: 1
hero_image_light: talks-light.webp
hero_image_dark: talks-dark.webp
hero_subtitle: Talks, visits &amp; outreach
hero_pos: center 45%
hero_credit_light: "Image: <a href='https://commons.wikimedia.org/wiki/File:Formulas_on_an_old_blackboard_(Unsplash).jpg' target='_blank' rel='noopener'>Roman Mager</a> · CC0"
hero_credit_dark: "Image: <a href='https://commons.wikimedia.org/wiki/File:Formulas_on_an_old_blackboard_(Unsplash).jpg' target='_blank' rel='noopener'>Roman Mager</a> · CC0"
---

{% comment %}
  All posts in full, newest first, as one continuous stream.
  Each entry has an anchor (/talks/#<slug>); the standalone post pages still exist.
{% endcomment %}
<div class="post talk-stream">
  {% for post in site.posts %}
    {% assign anchor = post.anchor | default: post.title | slugify %}
    <article class="talk-entry" id="{{ anchor }}">
      <div class="talk-entry__meta">
        <div class="talk-entry__date">{{ post.date | date: '%b %Y' }}</div>
        {% if post.categories.size > 0 %}<div class="talk-entry__cat">{{ post.categories | join: ', ' }}</div>{% endif %}
      </div>
      <div class="talk-entry__main">
        <h2 class="talk-entry__title">
          <a href="#{{ anchor }}">{{ post.title }}</a>
          <a class="talk-entry__link" href="#{{ anchor }}" aria-label="Link to this post" title="Link to this post"><i class="fa-solid fa-link fa-xs"></i></a>
        </h2>
        <div class="talk-entry__body">
          {{ post.content }}
        </div>
      </div>
    </article>
  {% endfor %}
</div>
