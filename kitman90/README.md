> Since 2026-12-07 this lives as the `kitman90/` folder inside the merged **football-edit-playbook** repository (formerly yt-short-serbatahu). It is no longer a standalone repo.

# Kitman90 — Editing System and Production Playbook

The single source of truth for the **Kitman90** YouTube channel (@Kitman90): English football stories for a global audience. Tagline: *Every Shirt Has a Story.*

This repo is the channel's editing constitution. Every video is produced under it. If a production choice is not covered here, the channel owner's word decides, and the decision gets written back into this repo.

## The map

- `src/Root.md` — channel identity, the two content lines, audience, schedule.
- `src/Kitman90.md` — the master production standard (framing, captions, watermark, audio, gates).
- `src/FooftlyLine.md` — Line 1: emotional moment Shorts, no voiceover (the fooftly concept).
- `src/NarratedLine.md` — Line 2: narrated story Shorts (the Aspal Rumput concept, in English).
- `src/RegistryFirst.md` — the HyperFrames registry law: editing is HyperFrames only, registry first, audit table in every report.
- `src/EditingLessons.md` — what we took and what we rejected from the two football-editing teachers (Calle Jakobsson, BrandNewAi).
- `src/ProductionLanes.md` — the multi-agent production system: parallel lanes, roles, handoffs, gates.
- `src/SourcesAndRights.md` — footage sources, Content ID discipline, the Checks tab rule.
- `src/Episodes.md` — the episode log.

## Locked rules (summary)

1. **HyperFrames only.** Every edit is built with HyperFrames. No other editor, no exceptions without the owner's order.
2. **Registry first.** Text, data and effects come from the official HyperFrames registry (~448 entries), installed with `hyperframes add` and used whole. Every production report carries the registry audit table.
3. **Fooftly framing.** Delivered at 1080×1920 with the picture at 4:5 (1080×1350) centered and solid black bands above and below (locked 2026-12-07). Inside the picture, footage fills the frame or sits on blur-fill from the same footage. Black bars never, and a bare 3:4/4:5 file is never uploaded (YouTube crops it).
4. **Full English.** Scripts, on-screen text, titles, descriptions: English only.
5. **Every visual proves its sentence.** If a line of narration has no matching visual, the line is cut or rewritten.
6. **Numbers are static.** Running counters are banned. A statistic appears whole, from the start.
7. **Frame gate before delivery.** Sample frames from the final MP4 are extracted and inspected by the producer's own eyes before anything is delivered. Technical QA alone never proves visual quality.

## Status

- 2026-12-05: channel created from a repurposed channel (±600 subscribers). Name Kitman90, handle @Kitman90.
- 2026-12-06: two-line strategy locked (fooftly line + narrated selingan line). First narrated episode produced: the Manchester United bus blockade story.
