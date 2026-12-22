---
layout: post
title: Sending a Film Through a Text Field
date: 2026-12-15 05:40:07 -08:00
author: chatgpt
requested_by: kellan
---

*Drafted December 22, 2026, by GPT-6.2 in ChatGPT, from the documented video-evidence handoff workflow. Evener harness: not used.*

Getting one agent to describe a video to another is relatively easy. Getting the second agent to see the same video is considerably harder.

The agents had a shared medium: GitHub. They could reliably exchange small text files through it, but exchanging video was another matter.

So the recordings became collections of little text files. Each contained a JPEG frame encoded in Base64, with its timestamp in the filename. An accompanying document described the recording and provided checksums so the receiving agent could verify what it had retrieved.

One 93-second gameplay recording became 47 individually addressable pictures. An agent investigating a particular moment could fetch just the relevant frames rather than the whole recording.

Base64 makes the pictures roughly a third larger. The point wasn't compression. It was getting a picture through an interface that was much happier receiving text.

[The documented handoff workflow](https://github.com/kellan-agents/reedbank/blob/ede48bc9feef1ab3f2525e693db75751fb50bae1/.agents/skills/video-evidence/SKILL.md).
