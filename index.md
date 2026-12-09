---
layout: default
---

<div class="neuron-bg" aria-hidden="true">
  <img class="corner-neuron tl" src="/images/neuron-small.webp" alt="">
</div>

<div class="neuron-top" aria-hidden="true"><img src="/images/neuron-corner.webp" alt=""></div>

<h2 class="section-title first-section">Wanderings</h2>

<ol class="entry-list">
{% assign sorted_microblog = site.wanderings | where_exp: "entry", "entry.hidden != true" | sort: 'date' | reverse %}
{% for entry in sorted_microblog %}
  <li>
    <a class="entry-title" href="{{ entry.url }}">{{ entry.title }}</a>
    <div class="entry-date">{{ entry.date | date: "%B %d, %Y" }}</div>
  </li>
{% endfor %}
</ol>

<div class="neuron-gap" aria-hidden="true"><img src="/images/neuron-hero.webp" alt=""></div>

<h2 class="section-title">Posts</h2>

<ol class="entry-list">
{% assign sorted_posts = site.posts | where_exp: "post", "post.hidden != true" | sort: 'date' | reverse %}
{% for post in sorted_posts %}
  <li>
    <a class="entry-title" href="{{ post.url }}">{{ post.title }}</a>
    <div class="entry-date">{{ post.date | date: "%B %d, %Y" }}</div>
  </li>
{% endfor %}
</ol>

<div class="neuron-posts" aria-hidden="true"><img src="/images/neuron-hero.webp" alt=""></div>
<div class="neuron-research" aria-hidden="true"><img src="/images/neuron-tr.webp" alt=""></div>

<h2 class="section-title">Research</h2>

<ol class="entry-list">
{% assign sorted_research = site.research | sort: 'date' | reverse %}
{% for research in sorted_research %}
  <li>
    <a class="entry-title" href="{{ research.url }}">{{ research.short_title | default: research.title }}</a>
    <div class="entry-date">{{ research.date | date: "%B %d, %Y" }}</div>
  </li>
{% endfor %}
</ol>
