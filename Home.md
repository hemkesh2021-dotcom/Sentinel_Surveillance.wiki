# Sentinel v2.0.0-beta.1

Sentinel runs single-camera monitoring on an NVIDIA Jetson Orin Nano Super (8 GB):
YOLOv8n/TensorRT person detection, ByteTrack tracking, zone rules, local incidents, optional alerts and a live dashboard.
Optional face recognition uses YuNet and Facenet512; scene analysis and visual chat use **LFM3-VL-2B** through llama.cpp.

**Current beta:** [v2.0.0-beta.1](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-beta.1),
published 16 November 2026. It includes revision 9 of the tester installer.
The beta is an experimental pre-release: recognition, identity retention and chat keep their existing validation
labels. See [Status and limitations](Status-and-limitations) for what has actually been checked.

## Start here

- **Understand the project:** [Project website](https://hemkesh2021-dotcom.github.io/sentinel-site/) — a visual walkthrough from camera observation to local incident.
- **Try it in your browser:** [Interactive dashboard demo](https://hemkesh2021-dotcom.github.io/sentinel-site/dashboard.html) — synthetic scenes, scripted answers and clickable controls; no Jetson or camera needed. This demonstrates the interface, not model performance.
- **Install on your Jetson:** [Getting started](Getting-started) — download, checks, setup sequence and the step that opens the camera.
- **Use the dashboard:** [Dashboard and controls](Dashboard-and-controls) — recognition, scrolling Ask, Settings, tunnel and clean stop.
- **Understand the system:** [Architecture](Architecture) — local processing, records, model answers and optional alerts.
- **Check the evidence:** [Status and limitations](Status-and-limitations) — device observations, CI and remaining work.

## Dashboard preview

![Sentinel beta dashboard tour](https://raw.githubusercontent.com/hemkesh2021-dotcom/Sentinel_Surveillance/0bec764236e11c3d88df7530b9e989ba8351ece8/docs/media/dashboard-tour.gif)

The real dashboard rendered with synthetic demonstration data; no camera or model ran for this recording.
The examples illustrate the interface, not measured recognition or answer quality.
[Light and dark screenshots](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance#dashboard-preview).

## Find a version

| Version | Where to find it | Purpose |
|---|---|---|
| **v2.0.0-beta.1** | [Release and installer](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-beta.1) · [tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.1) | Current beta; application package `2.0.0b1` |
| Current development | [`master`](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/master) | Includes documentation updates made after the beta tag |
| v2.0.0-alpha.2 | [Release](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-alpha.2) · [tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-alpha.2) | October review checkpoint |
| v2.0.0-alpha.1 | [Release](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-alpha.1) · [tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-alpha.1) | First v2 experimental alpha |
| Legacy v1 | [v1.1.0 release](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v1.1.0) · [legacy guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/master/docs/LEGACY_V1.md) | Original prototype; remains GitHub's latest stable release |

The obsolete candidate branches were removed after their commits were included in `master`.
**The alpha tags, releases and source downloads remain available.** Use those links instead of deleted branch URLs.
v2 uses `src/sentinel/` and the `sentinel` command; v1's root-level scripts, Flask dashboard,
`.env` and pickle gallery are a separate implementation.

[Beta release notes](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.1/docs/RELEASE_NOTES_v2.0.0-beta.1.md) ·
[README](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance#readme) ·
[Evidence by session](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/master/docs/IMPLEMENTATION_STATUS.md)

*Wiki updated for beta.1 on 17 November 2026.*
