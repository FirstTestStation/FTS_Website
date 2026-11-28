---
layout: page
show_meta: false
title: "Technical Information!"
subheadline: "OpenTAP software Plugins"
header:
   image_fullwidth: "Interconnect_pcb.jpeg"
permalink: "/plugins/"
---

## Purpose

Developing OpenTAP plugins for the basic instruments was not part of the original plan. Only the InterconnectIO Box plugin was planned. However, the OpenTAP Package Manager has no free plugins for these instruments, so I had to develop them myself. With AI assistance (Claude), plugin development is within reach of a test engineer with moderate software skills.

## Plugin

<ul>
    {% for post in site.categories.plugins %}
    <li><a href="{{ site.url }}{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a></li>
    {% endfor %}
</ul>