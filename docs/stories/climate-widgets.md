---
title: Interactive climate widgets for teaching
description: Using a LLM for building small JavaScript widgets
author: Benoît Pasquier
date: 2026-12
tools: [Claude Code, Observable Framework, JavaScript, GitHub Pages]
categories: [coding]
---

# {{ $frontmatter.title }}

{{ $frontmatter.description }}

<CategoryTags :categories="$frontmatter.categories" />

## Context: A fully online course in need of some interactivity

CLIM1001/GENS0401 is a fully online introductory course on climate change delivered by the CCRC at UNSW, and it's hard to engage students with online-only material.
In addition, static figures do not get updated with new data.
Furthermore, I have quite strong opinions about figure design, and so I wanted to use other visualisations for some data.
Finally, I wanted to allow students to interact with the data to build their intuition and digest some of the more abstract concepts.

## In comes ClimateWidgets

As a [Julia](https://julialang.org/) user, I had had fun experiences with the reactivity of [Pluto notebooks](https://plutojl.org/).
In case you don't know, Pluto notebooks are like Jupyter notebooks, except they are intentionally "reactive" by default (this means that the entire notebook "reacts" live to any change you make to any cell; see also the Pluto [FAQ](https://plutojl.org/en/docs/faq/)).
Pluto was itself inspired by [Observable](https://observablehq.com/), which is a framwework for reactive JavaScript-based notebooks, and I thought that I could use that to make small widgets.
So I told my LLM of choice (Claude in this case, but the model itself does not matter)



 one page per widget, each with its explanation, its data sources and a snippet to embed it in a website or the LMS. Link to [the site](https://briochemc.github.io/ClimateWidgets/) and name two or three widgets (for example Draw the future, the CO₂ history, the Coriolis globe).

## How a widget gets made

TODO: the usual loop for one widget. Start from the idea or a figure in a paper, write a short plan or spec, have the LLM build it, then look at it in the browser and ask for changes, many small ones.

## Getting the data and the science right

TODO: where the numbers come from (published datasets, scripts that download them), and how I checked what the LLM produced. This is the part I did not delegate.

## What did not work first time

TODO: one or two concrete snags (for example, widgets failing for students whose networks block third-party CDNs, or animations that were too slow) and how they were fixed.

## Why does this use of LLMs work?

- **TODO: I know what the figure should show.** The science is mine; the JavaScript is not.
- **TODO: quick visual feedback.** A wrong widget looks wrong.
- **TODO: a third point.**

All the code is in the [ClimateWidgets repository on GitHub](https://github.com/briochemc/ClimateWidgets).
