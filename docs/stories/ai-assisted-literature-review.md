---
title: An AI-assisted literature review workflow
description: A six-step workflow that uses AI to widen and interrogate your reading of the literature, without replacing it.
author: Neil Malan
date: 2026-12
tools: [Google Scholar, Zotero, Gemini Notebook]
categories: [papers]
---

# {{ $frontmatter.title }}

{{ $frontmatter.description }}

<CategoryTags :categories="$frontmatter.categories" />

## The task

I first used this approach to understand the modelling choices and parameter values in a group of 30 papers that used the GOTM-FABM framework (a 1D water-column model coupled to biogeochemical models), but it is very simple and general, extendable to most literature review tasks that tackle a sepcific, defined question.

## The workflow

Steps 1, 2, 4 and 5 are the usual process in finding and understanding literature on a new topic or question. Steps 3 and 6 are where AI adds value - allowing us to be more thorough, and understand the field more deeply.

### 1. Search as usual

Start with the reference lists of papers you already know, and browse [Google Scholar](https://scholar.google.com) to get an idea of what the seminal or influential studies on the topuc are.

### 2. Start a Zotero collection

Create a collection for the topic in [Zotero](https://www.zotero.org) and add all the papers on the topic or questions you have found, with their PDFs.

### 3. Ask an AI to find connected papers <Badge type="tip" text="AI" />

Give the AI of your choice your reference list and your topic, and ask it to find connected papers, ranked by importance. Require it to cross-check every DOI.

::: warning AI tools can invent references
Check that each DOI points to the paper the AI says it does before adding it to your collection.
:::

### 4. Download the PDFs to your computer

This is the manual step, although Zotero can retrieve some PDFs for you.

### 5. Skim the papers as usual

Get familiar with them, become curious, make a mental list of things you are not sure about. Do this before step 6, so that you can judge the answers you get and ask good questions of the LLM.

### 6. Interrogate your knowledge in Gemini Notebook <Badge type="tip" text="AI" />

Put the PDFs you are permitted to upload into a [Gemini Notebook](https://notebooklm.google) (formerly NotebookLM) and question it about the literature you have gathered.

::: warning Check that you are allowed to upload each PDF
Being able to read a paper, through the Library or even as open access, does not automatically mean you may upload it to an AI tool. UNSW's [AI legal and compliance fact sheet](https://www.unsw.edu.au/content/dam/images/myit/2026-08-ai/2026-08-artificial-intelligence-legal-and-compliance-fact-sheet.pdf) warns that doing so without the copyright owner's permission risks infringement, so make sure you are comfortable with what you are sharing.
:::

### 7. Remember that the goal is to increase *your* knowledge and understanding. Can an LLM produce a summary of the literature in any length you like? Yes. Is it helpful if it doesn't get read, or if you don't learn anything? No, the AI simply reduces the admin load, and moves the friction to where it is most productive (us learning concepts and understanding papers, rather than shuffling papers around)

This workflow is adapted from my [research student resources](https://nmalan.github.io/resources.html#literature) page.
