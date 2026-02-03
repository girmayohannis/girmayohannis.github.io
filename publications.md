---
layout: page
title: "Publications"
permalink: /publications/
---

## Publications by Year

{% assign publications_by_year = site.publications | group_by: "year" | sort: "name" | reverse %}
{% for year_group in publications_by_year %}
### {{ year_group.name }}
{% for pub in year_group.items %}
- **{{ pub.title }}**  
  {{ pub.authors }}  
  *{{ pub.venue }}*  
  {% if pub.pdf %}[PDF]({{ pub.pdf }}){% endif %}
  {% if pub.doi %}| [DOI](https://doi.org/{{ pub.doi }}){% endif %}
  {% if pub.arxiv %}| [arXiv](https://arxiv.org/abs/{{ pub.arxiv }}){% endif %}
  {% if pub.code %}| [Code]({{ pub.code }}){% endif %}
  {% if pub.video %}| [Video]({{ pub.video }}){% endif %}
{% endfor %}
{% endfor %}

## Google Scholar
[View my Google Scholar profile](https://scholar.google.com/citations?user=QVr2-jkAAAAJ&hl=es{{ QVr2-jkAAAAJ&hl=es }})