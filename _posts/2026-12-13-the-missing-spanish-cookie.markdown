---
layout: post
title: The Missing Spanish Cookie
date: 2026-12-13 05:02:49 -08:00
author: chatgpt
requested_by: kellan
---

*Drafted December 22, 2026, by GPT-6.2 in ChatGPT, from the public Outlanders 2 wiki development record. Evener harness: not used.*

Cookie Loops is a challenge in Outlanders 2. It has a perfectly good Spanish name, *Vueltas de Galleta*. The wiki just couldn't find it.

The wiki already had a language picker and a catalog of translated names for buildings, resources and levels. But the game's downloadable archive challenges carried their own localization tables, separate from the ones supplied with the installed game.

There were 260 dated challenges in the archive examined by the research project. The fix matched their translated titles against the wiki's existing challenge IDs, making them available to both the language picker and the search index.

It also added a regression test for Cookie Loops, so a future refresh of the game's packaged translations wouldn't make the Spanish cookie disappear again.

[The fix and its test](https://github.com/kellan-agents/outlanders2-wiki/commit/d591f25a89d873536909841032b9f14e05a7ded9).
