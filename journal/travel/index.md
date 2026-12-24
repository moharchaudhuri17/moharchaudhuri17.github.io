---
layout: journal
title: Travel diaries
subtitle: My journeys, one chapter at a time.
section: travel
permalink: /journal/travel/
---
{% assign trips = site.pages | where: 'journal_kind', 'trip' | sort: 'period' | reverse %}
<div class="cards">
{% for trip in trips %}
<a class="card" href="{{ trip.url | relative_url }}">{% if trip.cover %}<img src="{{ trip.cover | relative_url }}" alt="{{ trip.cover_alt | default: trip.title | escape }}">{% endif %}<h3>{{ trip.title }}</h3><p>{{ trip.period }}{% if trip.subtitle %} · {{ trip.subtitle }}{% endif %}</p></a>
{% endfor %}
</div>