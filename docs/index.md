---
layout: default
title: Home
main_class: sections
---

<div class="intro">
  <h1>{{ site.title | escape }}</h1>
  <div class="greeting">
    <p>{{ site.intro | escape }}</p>
    <ul class="profiles">
      {%- for profile in site.profiles %}
      <li><a href="{{ profile.url | escape }}" target="_blank" rel="noopener" aria-label="{{ profile.label | escape }} (opens in a new tab)" title="{{ profile.label | escape }}">{% include icon-{{ profile.icon }}.svg %}</a></li>
      {%- endfor %}
    </ul>
  </div>
</div>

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

[{{ site.email }}](mailto:{{ site.email }})
