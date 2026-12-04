---
layout: page
title: 论文发表
permalink: /publications/
description: 论文发表列表
---

{% assign pubs = site.publications | sort: "date" | reverse %}
{% assign years = pubs | group_by_exp: "pub", "pub.date | date: '%Y'" %}

{% if pubs.size == 0 %}
<p>暂无内容。在 <code>_publications/</code> 目录下添加 Markdown 文件即可自动生成列表。</p>
{% endif %}

{% for year in years %}
<h2 class="pub-year">{{ year.name }}</h2>
<div class="pub-grid">
  {% for pub in year.items %}
    {% include pub-card.html pub=pub %}
  {% endfor %}
</div>
{% endfor %}
