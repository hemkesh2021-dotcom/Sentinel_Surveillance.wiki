# Status and limitations

> **Sentinel v2.0.0-alpha.1 is an experimental pre-release.** Production acceptance and feature admission are separate
> decisions, and it makes neither. Every result below is recorded, by session, in
> [docs/IMPLEMENTATION_STATUS.md](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/IMPLEMENTATION_STATUS.md); where this page and that record differ, the record
> governs. Legacy v1 is unchanged and not covered here.

## Implemented and portable-tested

Core monitoring (capture with frame identity and freshness, YOLOv8n with ByteTrack, zone and schedule rules, SQLite
incidents, a restart-safe alert outbox with Telegram), the incident page and acknowledgment, the live view and
snapshots, the dashboard, face recognition for validation runs (with its diagnostics and a proposed continuity rule),
advisory chat, feature controls and the operator check tooling. Portable tests say nothing about the camera, the GPU,
memory, accuracy or browsers other than headless Chromium.

## Checked on the device (each within a bounded scope)

One Jetson Orin Nano (JetPack 6, L4T 36.4.7) with one camera:

- core monitoring in a guarded run, with one real Telegram send;
- the incident page and acknowledgment; the live view and snapshots;
- the dashboard with face recognition in validation runs: execution and privacy passed; recognition **described, not
  accepted**;
- chat: **its earlier runtime checks passed** in two device runs.

## Pending and unresolved

- **Intermittent face recognition failure, cause unresolved.** With the same matching code and photo enrollment, the
  enrolled person was matched on few compared faces in four daytime sessions of 12-14 October (36 of 185 in the 13:15
  dashboard session of 14 October) and on most in others (204 of 207 at 15:18 and 171 of 176 at 17:05 that day, and
  the evening and night sessions). No implementation defect has been established; lighting is not established as the
  cause.
- **Face acceptance:** the formal validation (F2) has never passed; the checks with consenting non-enrolled people have
  not run, so there is no false-acceptance data. Face recognition stays `PENDING_VALIDATION`.
- **Identity continuity rule and feature controls:** not fully validated on the device.
- **Chat:** admission, factual accuracy and combined face/VLM validation remain pending.
- **Face recognition with the scene model (VLM):** never run together.
- **Memory:** 5,000,000,000 bytes steady and 5,400,000,000 bytes peak are acceptance targets; the full configuration
  has not been measured.
- **Device setup:** no reproducible device installation guide.
- **Not started:** a two-hour soak, a real API with sessions, clips, more cameras; the Review 1 rehearsal is incomplete.
  PIR/LiDAR and semantic-model experiments stay deferred.

Release notes: [v2.0.0-alpha.1](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/RELEASE_NOTES_v2.0.0-alpha.1.md) ·
[release page](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-alpha.1)
