---
title: Building the skeleton of this website
description: TODO one or two sentences. What I wanted (a small guide site), what I asked the LLM for, and what I got.
author: Benoît Pasquier
date: 2026-12
tools: [Claude Code, VitePress, GitHub Pages]
categories: [coding]
---

# {{ $frontmatter.title }}

{{ $frontmatter.description }}

<CategoryTags :categories="$frontmatter.categories" />

## Why a website, and why not build it by hand

TODO: who the guide is for, and why I had neither the web skills nor the time to set one up myself.

## Step 1: Describe what I wanted

TODO: what I gave the LLM to start from (audience, the pages I had in mind, the tone), and what I left for it to decide (VitePress, layout, deployment).

## Step 2: Get a skeleton, then iterate

TODO: what came out of the first pass (pages, navigation, GitHub Pages deploy), and the small rounds of changes after it (dropping the sidebar, the contribute page, the Stories section and its category tags).

## What the LLM did, and what I did

TODO: the split. The LLM wrote the scaffolding and the plumbing; the content and the opinions are mine. Say which parts I rewrote or threw away.

## What did not work first time

TODO: one or two concrete snags (for example, Mermaid diagrams in the dev server) and how they were sorted out.

## Why does this use of LLMs work?

- **TODO: low stakes, easy to check.** I can see in the browser whether a page is right.
- **TODO: a skeleton, not the content.**
- **TODO: a third point.**

You can find all the files in the [academic-llm-guide repository on GitHub](https://github.com/briochemc/academic-llm-guide), and [build the site locally](/build-locally).
