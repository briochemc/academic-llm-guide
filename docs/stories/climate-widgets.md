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


For my first attempt I thought I could turn this figure, that used to be in the course, into an actual "game":

![](https://private-user-images.githubusercontent.com/4486578/616612640-a78bd8a1-a255-4030-ae33-ef7359bcf482.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTY2MjYwNjgsIm5iZiI6MTc5NjYyNTc2OCwicGF0aCI6Ii80NDg2NTc4LzYxNjYxMjY0MC1hNzhiZDhhMS1hMjU1LTQwMzAtYWUzMy1lZjczNTliY2Y0ODIucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MTIwNyUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMDdUMDY0MjQ4WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9OTgyOTM2YzJjNjQ1YmMyMmQxYzRmMGRhYWEwYTZjMjBmMGFlNGM0YTVjY2Y3YzdlZTVjYzY3MjBjNDNkY2Y3OSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.nkzpx2WePI3rDt7V5xye2zrlXC6Un_ZDdKIAdxT6IFE)

That was part of a really cool psychology study by [Sterman (2008)](https://www.science.org/doi/10.1126/science.1162574), where people interviewed had to draw CO<sub>2</sub> stocks and emissions.
It made it clear that estimating flows from stocks is not intuitive to most.
It came along with this other figure showing the most common answer:

![](https://private-user-images.githubusercontent.com/4486578/616612639-90bbb9a8-3e76-48c0-97d1-68617f1835a2.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTY2MjYwNjgsIm5iZiI6MTc5NjYyNTc2OCwicGF0aCI6Ii80NDg2NTc4LzYxNjYxMjYzOS05MGJiYjlhOC0zZTc2LTQ4YzAtOTdkMS02ODYxN2YxODM1YTIucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MTIwNyUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMDdUMDY0MjQ4WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ZWZkYzE4YmQxYjBiYjFkYzVlY2IzNTJkMzM5YzZhNTc5ZWRiZmUwYzJhYWJkODA2N2FjMWQwOGZlODZjNTExNyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.-w6xdSgSx7n_5gPAOKpcbQBlmAMfdmTsJd1yNXcU5pU)


As a [Julia](https://julialang.org/) user, I had fun experiences with the reactivity of [Pluto notebooks](https://plutojl.org/).
In case you don't know, Pluto notebooks are like Jupyter notebooks, except they are intentionally "reactive" by default (this means that the entire notebook "reacts" live to any change you make to any cell; see also the Pluto [FAQ](https://plutojl.org/en/docs/faq/)).
Pluto was itself inspired by [Observable](https://observablehq.com/), which is a framwework for reactive JavaScript-based notebooks, and I thought that I could use that to make "good" interactive figures to replace the "bad" static figures.
So I asked the LLM to build this for me, based on a ["draw me" observable notebook](https://observablehq.com/@d3/draw-me) I had found after a little internet seach.
The result was this widget:

<div id="draw-the-future" style="background: #fff; color: #1a1a1a; color-scheme: light; padding: 16px; border-radius: 8px; overflow-x: auto;"></div>

<script setup>
import { onMounted } from "vue";

onMounted(async () => {
  const lib = "https://briochemc.github.io/ClimateWidgets/lib/draw-the-future/";
  const { createClimateWidget } = await import(/* @vite-ignore */ lib + "widget.js");
  const [co2, pco2] = await Promise.all(
    ["co2_all.json", "pco2_all.json"]
      .map(f => fetch(lib + "data/" + f).then(r => r.json()))
  );
  const host = document.getElementById("draw-the-future");
  host.replaceChildren(createClimateWidget({ co2, pco2 }));
});
</script>

Try it out for yourself!

And then I kept adding widgets to embed them into the CLIM1001/GENS0401 course on Moodle. Feel free to take a look at [all the widgets](https://briochemc.github.io/ClimateWidgets/) if you want!


## How a widget gets made

- Start from the idea or a figure in a paper, and write a short plan or "spec" for it.
- Think carefully the data needed, and use the LLM to decide what will work or not. Determine if it will need a lot of data, and if it will need to be downloaded or hardcoded, and if it will need to be updated by hand, etc. Tell the LLM to document where the numbers come from (published datasets, papers, scripts that download them, etc.).
- Iterate with the LLM until you are happy with the data and the looks of your app. Then show it to an expert if possible to double check it, and polish as required.
- Throughout, you must think carefully about the profile of who will use the app. First-year students have a different profile from a PhD and a career scientist.
- If possible, add some hand holding: an animation, or some instructions that fade out as the user interacts with the app.

All the code is in the [ClimateWidgets repository on GitHub](https://github.com/briochemc/ClimateWidgets).
