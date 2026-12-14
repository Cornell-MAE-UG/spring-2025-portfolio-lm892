---
layout: default
title: Lindsey McBride - Portfolio
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% for project in site.projects %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.image | relative_url }}" alt="{{ project.url }}" />
          <p>{{ project.url }}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>
