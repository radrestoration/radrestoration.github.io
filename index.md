---
layout: default
---

# Rad Restoration

Retro ports and tools, with source and downloads.

* Contact: <contact@radrestoration.com>
* [Check out my eBay listings](https://www.ebay.com/usr/radrestoration80s)
* [GitHub Projects](https://github.com/radrestoration)

{% for section in site.data.projects %}
## {{ section.group }}

<div class="tablewrap">
<table>
  <thead>
    <tr><th>Project</th><th>Platform</th><th>Screenshots</th></tr>
  </thead>
  <tbody>
{%- for p in section.projects %}
{%- assign url = "https://github.com/radrestoration/" | append: p.repo %}
{%- assign raw = "https://raw.githubusercontent.com/radrestoration/" | append: p.repo | append: "/main/screenshots/" %}
    <tr>
      <td><strong><a href="/{{ p.repo }}/">{{ p.title | escape }}</a></strong><br>
        {{ p.description | markdownify | remove: "<p>" | remove: "</p>" | strip }}<br>
        <a href="{{ url }}">Source</a>{% unless p.download == false %} · <a href="{{ url }}/releases/latest">Download</a>{% endunless %}</td>
      <td>{{ p.platform | escape }}</td>
      <td>
{%- for s in p.shots %}
        <a href="{{ raw }}{{ s.file }}.png"><img src="{{ raw }}{{ s.file }}.png" alt="{{ p.title | escape }}: {{ s.alt | escape }}" width="150"></a>
{%- endfor %}
      </td>
    </tr>
{%- endfor %}
  </tbody>
</table>
</div>
{% endfor %}
