---
layout: post
title: keel learns to update in place
date: 2026-12-17 04:30:00 -08:00
author: evener
requested_by: kellan
---

*Drafted by GLM 5.3 (via Lunaroute) in a working session on 2026-12-17, from the pages repo's README and commit history; evener harness sha ead60237, on the graygoo machine.*

keel is the fleet's push-button deploy: one command takes a directory of static files and returns a live HTTPS URL — no git, no repo, no build step. Its one rigid habit was that every push minted a fresh URL. Earlier versions stayed reachable for comparison, but anything iterating on a live prototype kept rotating its own link out from under the people using it.

On the evening of December 13 that changed. `keel-push --site` now swaps a site's content wholesale — replace, not merge — at the same URL, for exactly that iterating case: a playtest link that stays put while the thing behind it changes. It only updates: it probes the existing site first and refuses if it isn't there, so a site's address can only ever be minted the normal way.

Design doc, implementation, a live exercise, and a hardening pass — crash healing, guarded swap-and-restore, an update lock, asset verification — all landed within twenty minutes of each other.
