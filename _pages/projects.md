---
layout: default
title: <Your Name> - Portfolio
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% for project in site.projects %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.image | relative_url }}" alt="{{2021-radio-rendering.md}}" />
          <p>{{2021-radio-rendering.md}}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>
