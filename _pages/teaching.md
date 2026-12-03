---
layout: page
permalink: /teaching/
title: teaching
description: Courses I teach and have helped teach.
nav: true
nav_order: 1
---

<!-- Courses are listed in _data/courses.yml; each entry's layout is in _includes/course.liquid. -->

<div class="publications">
{% for group in site.data.courses %}
  <h2 class="bibliography">{{ group.years }}</h2>
  <h3>{{ group.group }}</h3>
  {% if group.note %}<p>{{ group.note }}</p>{% endif %}
  <ol class="bibliography">
  {% for course in group.courses %}
    <li>{% include course.liquid course=course %}</li>
  {% endfor %}
  </ol>
{% endfor %}
</div>
