---
layout: default
title: Live demos
permalink: /live-demos/
lead: Four demo stores, one for each Forma preset.
---

All four stores are one nopCommerce multi-store installation running Forma {{ site.theme_version }}. Their data resets every night at 03:17 UTC.

<ul class="demos">
  {%- for demo in site.data.demos %}
  {%- assign img = site.data.images[demo.image] %}
  <li>
    <img src="{{ '/assets/images/' | append: demo.image | append: '.jpg' | relative_url }}" alt="{{ demo.alt | escape }}" width="{{ img.w }}" height="{{ img.h }}"{% if forloop.index > 2 %} loading="lazy"{% elsif forloop.first %} fetchpriority="high"{% endif %} decoding="async">
    <h2><a href="{{ demo.url }}">{{ demo.name }}</a></h2>
    <p>{{ demo.trade }}<br>Preset: <strong>{{ demo.preset }}</strong><br><span class="demos__url">{{ demo.url | remove: 'https://' | remove: '/' }}</span></p>
  </li>
  {%- endfor %}
</ul>

To see how each preset is set, read [Presets]({{ '/look-and-feel/#presets' | relative_url }}).
