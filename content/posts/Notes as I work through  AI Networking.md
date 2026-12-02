---
title: "Notes as I work through AI Networking"
date: 2026-06-08T00:00:00+00:00
slug: "AI-Network-Notes"
tags: ["AI in Network Engineering", "Network Engineering Continuing Education"]
draft: true
---


## Disclaimer
I will continue to update this. both with technical details as well as my own thoughts and opinions. My thinking often morphs as I learn a new technology and I thought it would be interesting to capture this process in near real time. Much like many of the ramblings on this page, this is for my own personal benefit and note taking. 

## Terminology
Temprature - Randomness of response. Zero will be dull, 2 or close to it will be highly random and basically trash. 

Max Tokens - length of response. 

Top P - "Diversity" Also controls randomness of response, Also called "nucleus sampling" High Top P means the model will consider a wider "range" of possible next words in a response.

## Institutional Blockers to AI experimention
Soap boxing / rambling below

First off I totally understand rational hesitation to AI adoption
This is the wild west, were barely wrapping our heads around the technology before a new, scarier, and more promising model is released. There seem to be few moderates. most seem to either believe this is all vapor ware, a harbinger of doom. Some think its the universal silver bullet that can solve all problems, or as the germans would say a ["Eierlegende Wollmilchsau"](https://de.wikipedia.org/wiki/Eierlegende_Wollmilchsau)

Employers should emphasis creating safe lab spaces that to a certain extent mimic production only in as much that its as close as an approximation without risking leaking anything confidentional. For most organizations applications used, network topologies, and utilized technologies really shouldnt be considered sensitive. 

Its better to let your engineers do what they do best before a vendor swoops in and sells you a false 
