# Registry First — the HyperFrames Registry Law

Locked by the owner on 2026-12-02 and hardened on 2026-12-04 after a production rewrote registry mechanisms by hand and claimed them as registry use. That is banned here.

## The law

1. **Editing is HyperFrames only**, and text, data, and effect treatments come from the **official HyperFrames registry** (448 entries: ~210 blocks + ~238 components, listed with `npx hyperframes catalog`).
2. An entry counts as "used" only when it is **installed with `hyperframes add <name>`** (in this VM, where the online registry times out, copying the entry from the local registry clone at `~/workspace/hyperframes/registry/` is the same files by the same route) and **used as its original composition**.
3. What may change on an installed entry: **the data and text, a portrait re-layout, timing and position, and repointing CDN references (GSAP, fonts) to self-hosted local files** — the VM's headless browser cannot reach the CDNs, so self-hosting is mandatory, not optional.
4. What may **never** happen: rewriting an entry's mechanism as hand code and calling it registry use. Hand code ("glue") is allowed only for what no entry covers: footage handling, the music/SFX bed, caption timing from the transcript, and sticking the timeline together. Every glue element in a report is labelled glue.
5. **Survey the catalog first.** Before building, search the catalog by category for the beats the video needs. A beat with no fitting entry must name its nearest candidate and why it was rejected.

## Known verdicts (standing)

- **headline-slam** — USED, whole, for headline claims (bus blockade episode: 6 mounts). Its accent token reads the composition's `--brand` variable, so the accent word takes the club color without touching the component.
- **badge-pop** — REJECTED for text labels: it is a notification-bell badge, not a label. Scorer labels are glue until a real label entry is found.
- **count-up** — REJECTED permanently: running counters are banned on this channel (master standard).
- **caption-\* (karaoke family)** — REJECTED for the narrated line: word-by-word reveal conflicts with the locked whole-chunk caption rule.
- **Old-format blocks** are staged at 1920×1080 and do **not** scale into a portrait host on their own; they need a manual re-layout from source before they are fit for this channel. New-format components are resolution-free and work in the 4:5 picture directly.
- Entries shaped like demo pages (glitch, flash-through-white, cinematic-zoom "blueprints") are not drop-in transitions; do not plan beats around them without a spike test.

## The audit table (mandatory in every production report)

| Registry entry | Verdict | Where / why |
|---|---|---|
| headline-slam | used whole | headline claims, data/text only changed |
| badge-pop | rejected | notification bell, not a text label |
| count-up | rejected | running counters banned |
| ... | ... | every surveyed entry for this video |

A report without this table is incomplete and the video is not delivered.
