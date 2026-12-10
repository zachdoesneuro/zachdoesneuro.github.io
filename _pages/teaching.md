---
layout: page
permalink: /teaching/
title: teaching
description: Courses I teach and have helped teach.
nav: true
nav_order: 1
---

<!-- Courses are listed in _data/courses.yml; each entry's layout is in _includes/course.liquid. -->

## Teaching philosophy

<!-- Click-to-read panel: a native <details> element, styled in _sass/_custom.scss (.teaching-philosophy). -->
<details class="teaching-philosophy" markdown="1">
<summary>Read my teaching philosophy</summary>

Neuroscience is more than a collection of anatomical facts and laboratory techniques; it is a framework for understanding the human condition. My interdisciplinary training in biology, neuroscience, and religion informs my philosophy of teaching as one centered on holistic inquiry and the belief that complex scientific concepts can be accessible to everyone, provided both instructor and learner put in effort. My goal is to ensure that every student, regardless of their geographic location, receives a rigorous and engaging educational experience that prepares them for the evolving demands of the scientific workforce. Neuroscience is one of the most quickly changing scientific fields, so instruction in neuroscience must focus not only on establishing a baseline understanding of core scientific concepts, but also on the ability to synthesize and critically evaluate our rapidly changing information landscape.

I believe that foundational success in graduate education requires mastering metacognition, the ability to understand and iteratively improve one's own learning process. Specific metacognitive learning strategies I use in my day-to-day teaching include using delayed recall study methods, tasking students to draft exam questions, complete homework assignments under exam conditions, and practice teaching course materials to peers in small groups. I am committed to developing course content that fosters self-regulated learning and provides students with the tools to navigate a complex curriculum independently.

The students I teach are either employed full time while preparing to apply to Ph.D. and M.D. programs or balancing laboratory rotations and coursework as a current first-year Ph.D. student. My approach to digital instruction is informed by my experiences as an undergraduate during the 2020 emergency transition to remote learning and subsequent semesters of online instruction. While the challenges of learning in an asynchronous environment are considerable, the flexibility and autonomy granted to students in these courses and opportunities for creative instructional delivery by faculty open doors for learners unable to access a traditional in-person didactic experience. When students appear to be struggling, I reach out instead of waiting. In an online asynchronous course, a student who is falling behind can quietly disappear. I contact students directly when I see them struggling to meet deadlines or master course content, and I offer both drop-in and appointment-based Zoom office hours with weekend availability, so that meeting with me fits around a work schedule. In an online environment without synchronous face-to-face interaction, these strategies are even more critical.

I assess mastery, not recall. Every assignment and exam is designed to show that students can use what they learned. For example, in my neuroanatomy courses, students go beyond memorizing a map of brain regions and tracts and are tasked with explaining how a specific lesion produces a specific change in behavior and inferring where a lesion is in the nervous system when given a list of symptoms.

</details>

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
