---
layout: single
title: "Sitemap"
permalink: /sitemap/
author_profile: false
toc: true
meta_title: "Sitemap | Faveo Docs"
description: "Browse all the installation, configuration and maintenance guides in the Faveo documentation in one place."
---

All the pages in the Faveo documentation, in one place.

{% capture listed %}|{% endcapture %}
{% for section in site.data.navigation.docs %}{% if section.children %}
## {{ section.title }}

{% for item in section.children %}{% if item.url %}- [{{ item.title | strip }}]({{ item.url | relative_url }})
{% capture listed %}{{ listed }}{{ item.url | append: '/' | replace: '//', '/' }}|{% endcapture %}{% endif %}{% endfor %}
{% endif %}{% endfor %}

## More guides

{% assign guides = site.docs | sort: "title" %}
{% for guide in guides %}{% unless guide.sitemap == false %}{% capture key %}|{{ guide.url | append: '/' | replace: '//', '/' }}|{% endcapture %}{% unless listed contains key %}- [{{ guide.title | strip }}]({{ guide.url | relative_url }})
{% capture listed %}{{ listed }}{{ guide.url | append: '/' | replace: '//', '/' }}|{% endcapture %}{% endunless %}{% endunless %}{% endfor %}
