---
layout: page
title: burger list
permalink: /ventures/burgers/
description: every burger I try, reviewed.
nav: false
_styles: |
  .burger-section { margin-top: 2rem; }
  .podium { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 0.75rem; margin-top: 0.5rem; }
  .podium-card { display: block; border: 1px solid var(--global-divider-color); border-radius: 6px; padding: 0.9rem 1rem; background: var(--global-card-bg-color); color: var(--global-text-color); }
  .podium-card:hover { border-color: var(--global-theme-color); text-decoration: none; }
  .podium-card.first { border-left: 4px solid var(--global-theme-color); }
  .podium-medal { font-size: 1.5rem; line-height: 1; }
  .podium-rank { display: block; margin-top: 0.5rem; font-size: 0.75rem; color: var(--global-text-color-light); }
  .podium-name { display: block; font-size: 1.05rem; font-weight: 500; color: var(--global-theme-color); }
  .burger-list { list-style: none; padding: 0; margin: 0.5rem 0 0; }
  .burger-list li { display: grid; grid-template-columns: 13rem minmax(0, 1fr); column-gap: 1.25rem; padding: 0.6rem 0; border-bottom: 1px solid var(--global-divider-color); scroll-margin-top: 5rem; }
  .burger-list li:target { background: var(--global-code-bg-color); }
  .burger-list .burger-name { font-weight: 700; }
  .burger-list .burger-note { color: var(--global-text-color); }
  .burger-crown { margin-left: 0.3rem; }
  .to-try { columns: 3 12rem; column-gap: 1.5rem; padding-left: 1.1rem; margin-top: 0.5rem; }
  .to-try li { break-inside: avoid; padding: 0.1rem 0; }
  .burger-back { margin-top: 2rem; font-size: 0.9rem; }
  @media (max-width: 575.98px) {
    .podium { grid-template-columns: 1fr; }
    .burger-list li { grid-template-columns: 1fr; row-gap: 0.15rem; }
  }
---

{% assign b = site.data.burgers %}
{% assign medals = "🥇,🥈,🥉" | split: "," %}
{% assign ranks = "current best,second best,third best" | split: "," %}

<section>
  <h2>podium</h2>
  <div class="podium">
    {% for p in b.podium %}
      <a class="podium-card{% if forloop.first %} first{% endif %}" href="#{{ p.name | slugify }}">
        <span class="podium-medal" aria-hidden="true">{{ medals[forloop.index0] }}</span>
        <span class="podium-rank">{{ ranks[forloop.index0] }}</span>
        <span class="podium-name">{{ p.name }}</span>
      </a>
    {% endfor %}
  </div>
</section>

<section class="burger-section">
  <h2>tried ({{ b.tried | size }})</h2>
  <ul class="burger-list">
    {% for t in b.tried %}
      {% assign medal = "" %}
      {% for p in b.podium %}{% if p.name == t.name %}{% assign medal = medals[forloop.index0] %}{% endif %}{% endfor %}
      <li id="{{ t.name | slugify }}">
        <span class="burger-name">{{ t.name }}{% if medal != "" %}<span class="burger-crown" aria-label="podium">{{ medal }}</span>{% endif %}</span>
        <span class="burger-note">{{ t.note | default: "–" }}</span>
      </li>
    {% endfor %}
  </ul>
</section>

<section class="burger-section">
  <h2>still to try ({{ b.to_try | size }})</h2>
  <ul class="to-try">
    {% for name in b.to_try %}
      <li>{{ name }}</li>
    {% endfor %}
  </ul>
</section>

<p class="burger-back"><a href="{{ '/ventures/' | relative_url }}">← other venture(s)</a></p>
