---
layout: default
title: About Me
permalink: /about/
main_class: sections
---

<h1 class="intro">About Me</h1>

---

## Experience

<div class="entry" markdown="1">
![](/assets/images/bloomberg.png){: width="48" height="48"}

### Software Engineer, Bloomberg

March 2025 to Present · New York, New York
</div>

<div class="entry" markdown="1">
![](/assets/images/the-trade-desk.png){: width="48" height="48"}

### Software Engineer Intern, The Trade Desk

May 2024 to August 2024 · New York, New York
</div>

<div class="entry" markdown="1">
![](/assets/images/amazon-robotics.svg){: width="48" height="48"}

### Software Engineer Intern, Amazon Robotics

January 2023 to June 2023 · North Reading, Massachusetts
</div>

---

## Education

<div class="entry" markdown="1">
![](/assets/images/northeastern.png){: width="48" height="48"}

### Master of Science in Computer Science, Northeastern University

January 2022 to December 2024
</div>

---

## Contact

<ul class="contact">
  <li><a href="mailto:{{ site.email }}">{% include icon-email.svg %}{{ site.email }}</a></li>
  {%- for profile in site.profiles %}
  <li><a href="{{ profile.url | escape }}" target="_blank" rel="noopener" aria-label="{{ profile.label | escape }} (opens in a new tab)">{% include icon-{{ profile.icon }}.svg %}{{ profile.label | escape }}</a></li>
  {%- endfor %}
</ul>
