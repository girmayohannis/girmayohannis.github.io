---
layout: home
title: "Home"
---

# Welcome to My Academic Website

I am an **Assistant Professor** in the **Department of Computer Science** at **University Name**.

## Research Interests
- Artificial Intelligence
- Machine Learning
- Natural Language Processing
- Human-Computer Interaction

## Recent News
- **Jan 2024**: Paper accepted at AAAI 2024
- **Dec 2023**: Awarded NSF grant for AI research
- **Nov 2023**: Presented at NeurIPS 2023

## Quick Links
- [Download CV](/assets/cv.pdf)
- [Google Scholar](https://scholar.google.com)
- [GitHub](https://github.com)

---

### Recent Publications
{% for pub in site.publications limit:3 %}
- **{{ pub.title }}** ({{ pub.year }})  
  {{ pub.authors }}  
  *{{ pub.venue }}*  
  [PDF]({{ pub.pdf }}) | [DOI](https://doi.org/{{ pub.doi }})
{% endfor %}

[View all publications →](/publications)