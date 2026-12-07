# Production Lanes — the Multi-Agent System

Kitman90 videos are produced by **parallel specialist lanes**, not one long sequential pass. The owner ordered this system on 2026-12-07: several sub-agents per production, so work is faster and tidier. The coordinator (the main agent in the owner's chat) owns the gates and the delivery; lanes own their deliverables.

## The lanes

| Lane | Job | Deliverable | Gate it feeds |
|---|---|---|---|
| **Research** | Verify every fact (scores, minutes, streaks, dates) against reliable reporting; flag any brief-vs-record conflict | Fact sheet with sources | Fact gate |
| **Script** | Write the clean English script to the line spec; phonetic care for names the TTS may mangle; every sentence mapped to the visual that proves it | Script + sentence-to-visual map | Fact gate |
| **Footage** | Source HD video and photos (official channels, news, Footballia for classics); locate every moment to the second; frame-check every candidate (a labelled "full match" can be a video game recording — verify, never trust the title) | Source files + moment map with timecodes | Snapshot gate |
| **VO verify** | Transcribe the finished VO with our own ASR; check every number and name against the script | Verified timing map (word timings for captions) | VO gate |
| **Build** | Cut the clips to the framing standard; build the HyperFrames composition registry-first; lint and check to 0 errors | Project + snapshot set | Snapshot gate |
| **Audio** | Music bed, SFX placement, post-render loudness pass with re-measurement | Final loudness figures | Final frame gate |
| **QA** | Inspect snapshot frames and final-MP4 frames personally; overlap check; defect list | Pass/fail with named defects | Delivery |
| **Package** | Title, description, lowercase hashtags, credits, Checks-tab warning, upload slot | Upload package | Delivery |

## Operating rules

- **Parallel where independent.** Research and footage scouting start together; script waits for facts; build waits for the VO gate. The coordinator sequences only the true dependencies.
- **One render at a time.** The render lock is global per account and shared with Aspal Rumput productions. A lane never starts a second render, and a queued render is reported as queued, never as "rendering".
- **Report only what you verified.** A lane's claim is evidence only when the coordinator can point at the artifact: the file, the frame, the measurement. "Started" means a process the coordinator has seen running; a promised start is a lie this system does not tell.
- **The frame gate is the coordinator's own eyes.** Lane reports never substitute for the coordinator inspecting the final MP4's frames before delivery.
- **Defects are named plainly** in the delivery message, including the ones fixed on the way. A clean report that hides a known defect fails the system, not just the video.
- **Every lane writes into the episode folder** (`vo/`, `aset/`, `kerja/`, `hf/`, `hasil/` per the master standard) so any production can be resumed or audited from disk, not from memory.
- **The registry audit table** is assembled by the Build lane and checked by QA; no table, no delivery.
