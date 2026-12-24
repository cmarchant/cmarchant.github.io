---
layout: default
---

# {{ site.developer }}

Apps for iPhone, iPad, Mac and Android.

<ul class="apps">
{% assign apps = site.pages | where: "app_home", true | sort: "app_name" %}
{% for app in apps %}
  <li><a href="{{ app.url | relative_url }}">{{ app.app_name }}</a><br>{{ app.summary }}
  <br><small><a href="{{ app.url | append: 'privacy/' | relative_url }}">Privacy</a> · <a href="{{ app.url | append: 'support/' | relative_url }}">Support</a></small></li>
{% endfor %}
</ul>
