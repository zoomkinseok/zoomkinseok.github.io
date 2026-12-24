---
layout: academic
permalink: /
title: "About"
description: "Minseok Joo is an integrated M.S.–Ph.D. student at Korea University and a member of the MLV Lab at KAIST, working on generative and geometric models for understanding and simulating the physical world, with a focus on video world models, video generation, and 3D vision."
redirect_from:
  - /about/
  - /about.html
---

<section id="about" class="about" aria-labelledby="about-heading">
  <h2 id="about-heading">About Me</h2>
  <p>I am an integrated M.S.–Ph.D. student at Korea University, advised by <a href="https://scholar.google.com/citations?hl=en&amp;user=LfBoJt8AAAAJ&amp;view_op=list_works&amp;sortby=pubdate">Prof. Hyunwoo J. Kim</a>, and a member of the <a href="https://mlvlab.github.io/#/home">Machine Learning and Vision (MLV) Lab</a> at KAIST. My research focuses on generative and geometric models for understanding and simulating the physical world, with particular interests in <strong>video world models</strong>, <strong>video generation</strong>, and <strong>3D vision</strong>.</p>
  <p>I am currently exploring how video world models can stay consistent over long horizons by leveraging 3D geometric priors and memory. My broader goal is to develop world models that can understand, simulate, and interact with dynamic physical environments.</p>
  <p class="about-seeking"><strong>I am open to research internship opportunities</strong>, especially in video world models, physical AI, and 3D vision.</p>
  <p>Please feel free to <a href="mailto:{{ site.author.email }}">get in touch</a> about internships, collaborations, or other research opportunities. You can also find my <a href="{{ site.author.cv_url | relative_url }}" target="_blank" rel="noopener" aria-label="CV (PDF, opens in a new tab)">CV</a> here.</p>
</section>

<section id="news" class="news" aria-labelledby="news-heading">
  <h2 id="news-heading">News</h2>
  {% assign news_visible = 6 %}
  <ul class="news-list">
    {% for item in site.data.news limit: news_visible %}
    <li><span class="news-date">{% if item.date_label %}{{ item.date_label }}{% else %}{{ item.date | date: "%b %Y" }}{% endif %}</span><span class="news-text">{{ item.text }}</span></li>
    {% endfor %}
  </ul>
  {% if site.data.news.size > news_visible %}
  <details class="news-more">
    <summary><span class="news-more-closed">Show older news ({{ site.data.news.size | minus: news_visible }})</span><span class="news-more-open">Hide older news</span></summary>
    <ul class="news-list">
      {% for item in site.data.news offset: news_visible %}
      <li><span class="news-date">{% if item.date_label %}{{ item.date_label }}{% else %}{{ item.date | date: "%b %Y" }}{% endif %}</span><span class="news-text">{{ item.text }}</span></li>
      {% endfor %}
    </ul>
  </details>
  {% endif %}
</section>

<section id="publications" aria-labelledby="publications-heading">
  <div class="section-heading">
    <h2 id="publications-heading">Publications</h2>
    <a href="{{ site.author.googlescholar | escape }}">Google Scholar ↗</a>
  </div>
  {% include publication-list.html selected_view=true %}
</section>

<section id="service" class="service" aria-labelledby="service-heading">
  <h2 id="service-heading">Academic Service</h2>
  <dl class="service-list">
    <dt>Conference Reviewer</dt>
    <dd>CVPR 2026, ICML 2026, ECCV 2026, NeurIPS 2026, ICLR 2027</dd>
  </dl>
</section>
