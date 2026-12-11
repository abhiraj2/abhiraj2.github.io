---
layout: page
title: top 10 movies
permalink: /ventures/movies/
description: the ten I keep coming back to.
nav: false
og_image: /assets/img/og-movies.jpg
_styles: |
  .movie-grid { list-style: none; padding: 0; margin: 1rem 0 0; display: grid; grid-template-columns: repeat(auto-fill, minmax(170px, 1fr)); gap: 2rem 1.25rem; }
  .movie { display: flex; flex-direction: column; }
  .movie-posters { position: relative; aspect-ratio: 2 / 3; transition: transform 0.2s ease; }
  .movie:hover .movie-posters { transform: translateY(-4px); }
  @media (prefers-reduced-motion: reduce) { .movie-posters { transition: none; } .movie:hover .movie-posters { transform: none; } }
  .movie-posters img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; border-radius: 6px; border: 1px solid var(--global-divider-color); box-shadow: 0 4px 14px rgba(0, 0, 0, 0.18); }
  .movie-posters.stacked img:first-child { z-index: 1; }
  .movie-posters.stacked img + img { transform: translate(0, -2%) rotate(3deg) scale(0.88); transform-origin: bottom right; }
  .movie-posters.stacked img:first-child { transform: translate(-4%, 1%) rotate(-2deg) scale(0.88); }
  .movie-title { margin: 0.8rem 0 0; font-size: 1rem; font-weight: 700; line-height: 1.3; }
  .movie-meta { display: block; font-size: 0.8rem; color: var(--global-text-color-light); }
  .movie-quote { margin: 0.55rem 0 0; padding-left: 0.6rem; border-left: 2px solid var(--global-theme-color); font-size: 0.85rem; font-style: italic; color: var(--global-text-color); }
  .movie-quote cite { display: block; margin-top: 0.2rem; font-size: 0.75rem; font-style: normal; color: var(--global-text-color-light); }
  .movie-back { margin-top: 2.5rem; font-size: 0.9rem; }
  @media (max-width: 575.98px) {
    .movie-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.5rem 0.9rem; }
  }
---

<ul class="movie-grid">
  {% for m in site.data.movies %}
    <li class="movie">
      <div class="movie-posters{% if m.posters.size > 1 %} stacked{% endif %}">
        {% for p in m.posters %}
          <img src="{{ p | prepend: '/assets/img/movies/' | relative_url }}" alt="{% if forloop.first %}{{ m.title }} poster{% endif %}" width="250" height="375" loading="lazy" decoding="async">
        {% endfor %}
      </div>
      <h2 class="movie-title">{{ m.title }}</h2>
      <span class="movie-meta">{{ m.year }} · {{ m.director }}</span>
      {% if m.quote %}
        <blockquote class="movie-quote">“{{ m.quote }}”{% if m.by %}<cite>— {{ m.by }}</cite>{% endif %}</blockquote>
      {% endif %}
    </li>
  {% endfor %}
</ul>

<p class="movie-back"><a href="{{ '/ventures/' | relative_url }}">← other venture(s)</a></p>
