---
layout: page
title: other venture(s)
permalink: /ventures/
description: shenanigans and side quests outside of work.
nav: true
nav_order: 7
_styles: |
  .venture-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 1rem; }
  .venture-card { display: flex; gap: 0.85rem; align-items: flex-start; border: 1px solid var(--global-divider-color); border-radius: 6px; padding: 1rem 1.1rem; background: var(--global-card-bg-color); color: var(--global-text-color); }
  a.venture-card:hover { border-color: var(--global-theme-color); text-decoration: none; }
  .venture-emoji { font-size: 1.6rem; line-height: 1; }
  .venture-card h2 { font-size: 1.05rem; margin: 0 0 0.25rem; }
  a.venture-card h2 { color: var(--global-theme-color); }
  .venture-card p { margin: 0; font-size: 0.9rem; color: var(--global-text-color-light); }
  .venture-soon { display: inline-block; margin-top: 0.4rem; font-size: 0.75rem; padding: 0.05rem 0.5rem; border-radius: 999px; border: 1px solid var(--global-divider-color); color: var(--global-text-color-light); }
---

<div class="venture-list">
  {% for v in site.data.ventures %}
    {% if v.url and v.url != "" %}
      {% if v.url contains "://" %}
        <a class="venture-card" href="{{ v.url }}" target="_blank" rel="noopener noreferrer">
      {% else %}
        <a class="venture-card" href="{{ v.url | relative_url }}">
      {% endif %}
    {% else %}
      <div class="venture-card">
    {% endif %}
        <span class="venture-emoji" aria-hidden="true">{{ v.emoji }}</span>
        <div>
          <h2>{{ v.title }}</h2>
          <p>{{ v.blurb }}</p>
          {% unless v.url and v.url != "" %}<span class="venture-soon">link coming soon</span>{% endunless %}
        </div>
    {% if v.url and v.url != "" %}
      </a>
    {% else %}
      </div>
    {% endif %}
  {% endfor %}
</div>
