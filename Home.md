# Sentinel

Sentinel watches one camera from an NVIDIA Jetson Orin Nano: person detection and tracking, zone rules, incidents
with snapshots, restart-safe alerts and a local dashboard. Face recognition and scene analysis with a local
vision-language model are optional lanes, still under validation.

> **Sentinel v2.0.0-alpha.1 is an EXPERIMENTAL pre-release.** It is not production-accepted, and feature admission is a
> separate decision: face recognition stays `PENDING_VALIDATION` and chat is not admitted. Read
> [Status and limitations](Status-and-limitations) before relying on anything here.

## Which Sentinel?

| | Sentinel v2 (this wiki) | Legacy v1 (the original prototype) |
|---|---|---|
| Where | branch `alpha-candidate-2026-10`, tag `v2.0.0-alpha.1` | `master`, and the v1 files on every branch |
| Code | the `sentinel` package in `src/sentinel/` | `surveillance4_1.py`, `dashboard.py`, `build_face_db.py`, `start_sentinel.sh` |
| Setup | [Getting started](Getting-started) | [docs/LEGACY_V1.md](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/LEGACY_V1.md) (or `master`'s README) |
| State | experimental alpha, tested and partly device-checked | the working prototype, unchanged |

v2 does not read v1's `face_db.pkl` or `.env`; the two are separate.

## Pages

- [Getting started](Getting-started): portable development, and what the device checks used
- [Dashboard and controls](Dashboard-and-controls): the pages, panels and switches
- [Status and limitations](Status-and-limitations): what is implemented, device-checked and pending

## Links

- [Release v2.0.0-alpha.1](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-alpha.1) and its [release notes](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/RELEASE_NOTES_v2.0.0-alpha.1.md)
- [README](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/README.md) · [alpha notes](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/ALPHA_CANDIDATE_NOTES.md) ·
  [implementation status (the evidence, by session)](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/IMPLEMENTATION_STATUS.md)
