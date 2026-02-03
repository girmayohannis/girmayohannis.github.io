---
layout: page
title: "About"
---

## Biography

Your biography goes here. Describe your academic background, research interests, and professional experience.

## Education

{% for edu in site.education %}
- **{{ edu.degree }}**  
  {{ edu.university }}, {{ edu.year }}
{% endfor %}

## Professional Experience

- **Assistant Professor**, University Name (2020–Present)
- **Postdoctoral Researcher**, Previous University (2018–2020)
- **PhD Researcher**, Graduate University (2014–2018)

## Awards and Honors

- Best Paper Award, Conference Name (2023)
- NSF CAREER Award (2022)
- Outstanding Dissertation Award (2020)

## Skills

**Technical Skills:** Python, TensorFlow, PyTorch, NLP, Computer Vision  
**Languages:** English (Native), Spanish (Intermediate)

## Download

[Curriculum Vitae (PDF)](/assets/cv.pdf)