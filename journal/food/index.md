---
layout: journal
title: Food diaries
subtitle: A city-by-city collection of restaurant reviews.
section: food
permalink: /journal/food/
---
{% assign reviews = site.pages | where: 'journal_kind', 'restaurant' %}
{% assign cities = reviews | group_by: 'city' | sort: 'name' %}
<p class="tier-legend"><strong>My restaurant tiers:</strong> S — exceptional · A — great · B — not great · C — the worst</p>
{% if reviews.size == 0 %}<p class="empty">No restaurant reviews yet.</p>{% endif %}
{% for city in cities %}
<h2>{{ city.name }}</h2><div class="cards">
{% for item in city.items %}<a class="card" href="{{ item.url | relative_url }}">{% if item.cover %}<img src="{{ item.cover | relative_url }}" alt="{{ item.cover_alt | default: item.title | escape }}">{% endif %}<div class="restaurant-title"><h3>{{ item.title }}</h3>{% if item.tier %}<span class="tier tier-{{ item.tier | downcase }}" aria-label="{{ item.tier }} tier">{{ item.tier }} tier</span>{% endif %}</div><p>{{ item.cuisine }}{% if item.rating %} · {{ item.rating }}/10{% endif %}</p></a>{% endfor %}
</div>
{% endfor %}