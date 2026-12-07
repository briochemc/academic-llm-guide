---
title: Building this website
description: How this small website was made from scratch.
author: Benoît Pasquier
date: 2026-12
tools: [Claude Code, VitePress, GitHub Pages]
categories: [coding]
---

# {{ $frontmatter.title }}

{{ $frontmatter.description }}

<CategoryTags :categories="$frontmatter.categories" />

## A website instead of plain docs

We started a monthly group discussion about using genAI tools at the CCRC.
And, at first, I thought I should write notes and collect them cleanly into some markdown or PDF files, to share with everyone.
But then I thought I could use an LLM to build a website that would be much easier to navigate, and more fun to consult.

## Building the website

Perhaps the easiest task I have given an LLM. I told it to use a framework (Vitepress), which I knew from using it for the documentation of one of my Julia packages ([AIBECS](https://juliaocean.github.io/AIBECS.jl/stable/)).
I described the structure and the purpose.
And that was pretty much it.
The site deploys on GitHub pages for free, so there's not much else to do...

## Except it's just a skeleton!

Making this website into something useful requires users like me (and YOU!) to contribute examples, ideas, updates, corrections, etc.
This is the only way that it will become truly useful.
So get in touch if you want to add anything here!

See also the [How to contribute](/contribute) page.



You can find all the files in the [academic-llm-guide repository on GitHub](https://github.com/briochemc/academic-llm-guide), and [build the site locally](/build-locally).
