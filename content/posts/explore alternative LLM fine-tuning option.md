---
title: "Exploring altenative LLM fine-tuning options"
date: 2026-06-25T00:00:00+00:00
slug: "AI-Network-Notes"
tags: ["AI in Network Engineering", "Network Engineering Continuing Education"]
draft: true
---

## The problem
As of January 26, OpenAI has opted to start deprecating its support for Model fine tuning. 
I originally stumbled on this issue while working throught Eric Chou's "AI in Network Engineering", a great read and one I've really enjoyed so far. 

After finding the issue, I logged an issue with Eric and started hunting for an alternative. 

Below should be considered more "ongoing notes" than a holistic solution. 

## Frontier Labs and the pulling of rugs
A quick search revealed Anthropic, my current prefered frontier lab option, has never really supported fine tuning, well not atleast for customers like myself. 

OpenAI is obviously out. 

Grok.. didnt bother to check, maybe its worth a check at a later date

Would you consider Google a frontier lab? I lean towards no.. they do seem to support some fine tuning options. 

But this whole situation got me thinking. 

OpenAI demonstrated apptly that at any time a rug could be pulled and I could loose access to a valuable tools. So I opted to explore my options for fine tuning models I have local control of. 

## Opting for Ollama

This was an easy choice. 
Eric's book already touched on leveraging local LLM's, specifally Ollama and llama models. so why re-invent the wheel? and finding official documentation on fine tuning models was trivial.. all a good sign. 

## Apple Silicon Privledge

MLX is an machine learning framework tuned specifically for apple silicon. MLX-LM is a python package built to interact with MLX. 

!link to mlx basic video here
https://www.youtube.com/watch?v=UbzOBg8fsxo

Its great to goof around with, and I have an affinity for running stuff like this locally. But my little macbook air will chug on anything even mildly. but to learn the basics its great. 



