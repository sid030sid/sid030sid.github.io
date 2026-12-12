<h2 id="projects" style="margin: 2px 0px -15px;">Projects</h2>

<div class="publications">
<ol class="bibliography">

{% assign featured_1 = site.data.projects.main | where: "homePagePosition", 1 %}
{% assign featured_2 = site.data.projects.main | where: "homePagePosition", 2 %}
{% assign featured_3 = site.data.projects.main | where: "homePagePosition", 3 %}
{% for position in (1..3) %}
{% if position == 1 %}
{% assign link = featured_1 | first %}
{% elsif position == 2 %}
{% assign link = featured_2 | first %}
{% else %}
{% assign link = featured_3 | first %}
{% endif %}
{% if link %}
{% assign item_anchor = link.anchor | default: link.title | slugify %}

<li id="{{ item_anchor }}">
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    {% if link.image %} 
    <img src="{{ link.image | relative_url }}" class="teaser img-fluid z-depth-1" style="width=100;height=40%">
    {% if link.conference_short %} 
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
    {% endif %}
  </div>
  <div class="col-sm-9" style="position: relative;padding-right: 15px;padding-left: 20px;">
      <div class="title">{{ link.title }}</div>
      <div class="author">{{ link.authors }}</div>
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    <div class="links">
      {% if link.pdf %} 
      <a href="{{ link.pdf | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>
      {% endif %}
      {% if link.code %} 
      <a href="{{ link.code | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.page %} 
      <a href="{{ link.page | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
      {% endif %}
      {% if link.demo_video %} 
      <a href="{{ link.demo_video | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Demo</a>
      {% endif %}
      {% if link.bibtex %} 
      <a href="{{ link.bibtex | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
      {% endif %}
      {% if link.notes %} 
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %} 
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>
<br>

{% endif %}
{% endfor %}

</ol>
</div>

{% assign featured_count = featured_1.size | plus: featured_2.size | plus: featured_3.size %}
{% if site.data.projects.main.size > featured_count %}
<div style="text-align: right; margin-top: 10px;">
  <a href="{{ '/projects/' | relative_url }}" style="background-color: transparent; border: none; padding: 0; font-size: 14px; color: #0969da; text-decoration: none; cursor: pointer;">View all projects →</a>
</div>
{% endif %}
