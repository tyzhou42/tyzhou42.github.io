---
permalink: /
title: ""
excerpt: "Tianyang Zhou — PhD student at CMU Heinz College. Reliability, efficiency, and interpretability of LLMs and LLM agents."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<a id="about"></a>

I am Tianyang Zhou (周天阳 in Chinese), a second-year PhD student in **Information Systems and Management** at [Heinz College](https://www.heinz.cmu.edu/), [Carnegie Mellon University](https://www.cmu.edu/), advised by Prof. [Leman Akoglu](https://www.andrew.cmu.edu/user/lakoglu/).

My research focuses on the **reliability, efficiency, and interpretability of foundation models**, particularly large language models (LLMs) and LLM agents. I am especially interested in how agents can learn and improve from feedback, through both self-refinement of their workflows and RL post-training, to better tackle complex real-world tasks.

Before CMU, I completed my Bachelor of Economics and Finance at [Tsinghua University](https://www.tsinghua.edu.cn/en/), with a minor in Statistics.

<hr />

<a id="news"></a>

## News

- **Dec 2026** — Our paper [*When Less Compute Is More: Adaptive Early Exit Improves Pretrained Outlier Detection*](https://openreview.net/forum?id=4HiVB5eVlZ) was accepted to **ICLR 2027**!
- **Sep 2026** — Released a first-author preprint, [*When Less Compute Is More: Adaptive Early Exit Improves Pretrained Outlier Detection*](https://arxiv.org/abs/2609.32898).
- **May 2026** — Released a first-author preprint, [*Structured Prompt Optimization Meets Reinforcement Learning for Global and Local Interpretability over Complex Text*](https://arxiv.org/abs/2605.29076).
- **Mar 2026** — Co-authored a survey, [*Confidence as Control: A Survey of Confidence Utilization in Large Language Models*](https://kilthub.cmu.edu/articles/preprint/Confidence_as_Control_A_Survey_of_Confidence_Utilization_in_Large_Language_Models/33990781?file=69396660).
- **Aug 2025** — Started my PhD at the [Heinz College](https://www.heinz.cmu.edu/), Carnegie Mellon University, advised by Prof. [Leman Akoglu](https://www.andrew.cmu.edu/user/lakoglu/).

<hr />

<a id="publications"></a>

## Publications

{% if site.publication_category %}
  {% for category in site.publication_category %}
    {% assign title_shown = false %}
    {% for post in site.publications reversed %}
      {% if post.category != category[0] %}{% continue %}{% endif %}
      {% unless title_shown %}
### {{ category[1].title }}
        {% assign title_shown = true %}
      {% endunless %}
{% include archive-single.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% for post in site.publications reversed %}
{% include archive-single.html %}
  {% endfor %}
{% endif %}

<hr />

<a id="education"></a>

## Education

- **Ph.D. in Information Systems and Management**, Carnegie Mellon University — Heinz College, 2025 – present
  - Advisor: Prof. Leman Akoglu
- **Bachelor of Economics and Finance**, Tsinghua University, 2021 – 2025
  - Minor in Statistics

<hr />

<a id="contact"></a>

## Contact

- Email: [tzhou3@andrew.cmu.edu](mailto:tzhou3@andrew.cmu.edu)
- GitHub: [@tyzhou42](https://github.com/tyzhou42)
- Google Scholar: [Tianyang Zhou](https://scholar.google.com/citations?user=dmgL6coAAAAJ&hl=en)
- ORCID: [0009-0006-6122-7745](https://orcid.org/0009-0006-6122-7745)
- LinkedIn: [tianyang-zhou](https://www.linkedin.com/in/tianyang-zhou/)
<!-- TODO: add Twitter/X if desired -->
