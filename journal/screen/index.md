---
layout: journal
title: The screening room
subtitle: Films and series watched, remembered and sometimes reviewed.
section: screen
permalink: /journal/screen/
---
{% assign entries = site.pages | where: 'journal_kind', 'screen' %}
{% if entries.size == 0 %}<p class="empty">No titles logged yet.</p>{% endif %}
{% assign types = entries | group_by: 'format' %}
{% for type in types %}
<h2>{{ type.name }}</h2><div class="cards">
{% for item in type.items %}<a class="card" href="{{ item.url | relative_url }}"><h3>{{ item.title }}</h3><p>{{ item.status }}{% if item.rating %} · {{ item.rating }}/10{% endif %}{% if item.period %} · {{ item.period }}{% endif %}</p></a>{% endfor %}
</div>
{% endfor %}