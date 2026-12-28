---
title: "This website"
date: 2026-12-13
category: personal
tags: [jekyll, github-pages, web]
summary: "How this site is built, and an honest account of where AI assistance fits into it."
pdf: /files/site-build-conversation.pdf
pdf_title: "Full build conversation"
---

This site is a static Jekyll site hosted on GitHub Pages. Adding a project means dropping one markdown file into `_projects/` and, optionally, one PDF into `files/` — the homepage grid, the category sections, and the embedded PDF viewer all build themselves from the front matter. There is no CMS, no database, and no build pipeline to maintain. Projects are grouped into three categories: Personal, Research, and Academic.

## How it was built

I built this with Claude (Anthropic's Opus 5 model) over several sessions. I specified what I wanted the site to do, chose the stack with its input, and worked through the GitHub Pages configuration, the Jekyll templates, the styling, and a few deployment problems in conversation with it. The complete transcript — my requests, its responses, the wrong turns, and the fixes — is attached above. I'm publishing it as it is in itself a project I undertook and find it is worth providing a short description of

## Responsible AI Disclosure

The templates, layouts, and CSS in this repository were written by Claude to my specification. It should also be understood that the project write ups works differ from my use of AI to create this website:

- **The source material is mine.** The documents, the investigations, the coursework, and the systems described here are my own work.
- **The drafting is collaborative.** I supply the source documents and sometimes a drafted markdown file where I explain the context, what I built, and why. Claude drafts and revises the markdown from that material.
- **I review every file before it goes live.** Nothing is published that I haven't read and corrected not only grammatically but to match the intent and scope of each project truthfully.
- **Nothing here describes work I didn't do.** The facts, the decisions, and the reasoning in each write-up are mine. How they are assembled is AI assisted.
