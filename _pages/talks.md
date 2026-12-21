---
layout: archive
title: "Events and talks"
permalink: /talks/
lead: "Conference talks, invited talks and the events and seminars I organize at TU/e."
---

{% comment %} Content lives in _data/talks.yml (shared with the location map). {% endcomment %}

<h2 id="map">Map of talks, visits and career</h2>

<p class="section-intro">Where I have studied, worked, visited research groups and given talks. Click a marker for details.</p>

{% include site-map.html on_events=true %}

## Organized events

<p class="section-intro">Abstracts and speaker bios of the cross-sectoral and industry talks are on the <a href="{{ '/talks/seminars/' | relative_url }}">seminar series page</a>.</p>

{% include event-timeline.html items=site.data.talks.organized prefix="E" %}

## Talks

{% include event-timeline.html items=site.data.talks.talks prefix="K" %}
