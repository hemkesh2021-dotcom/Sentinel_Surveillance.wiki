# How Sentinel works

Sentinel Beta 2 processes one camera stream on a Jetson. The default path runs a person detector, follows tracks, evaluates zone rules and keeps incidents on the device. The dashboard reuses the same capture.

## From camera to incident

```mermaid
flowchart TB
    CAMERA["One RTSP camera"] --> CAPTURE
    subgraph JETSON["NVIDIA Jetson"]
        CAPTURE["Capture and frame buffers"]
        TRACK["YOLOv8n with TensorRT and ByteTrack"]
        RULES["Zone rules and incident decisions"]
        STATE["Track state and recent history"]
        QUEUE["Bounded observation queue"]
        DB[("SQLite incidents and outbox")]
        FACE["YuNet and Facenet512"]
        GALLERY[("Sealed gallery")]
        MODEL["LFM3-VL-2B via llama.cpp"]
        UI["Dashboard and status server"]
        ALERT["Alert delivery worker"]
        CAPTURE --> TRACK
        TRACK --> RULES
        TRACK --> STATE
        RULES --> QUEUE --> DB
        CAPTURE --> UI
        STATE --> UI
        DB --> UI
        TRACK -.-> FACE
        GALLERY -.-> FACE
        FACE -.-> STATE
        CAPTURE -.-> MODEL
        MODEL -.-> RULES
        MODEL -.-> UI
        DB -.-> ALERT
    end
    UI <-->|SSH tunnel| BROWSER["Operator browser"]
    ALERT -.-> TELEGRAM["Telegram"]
```

Dashed links show optional features. The tester profile leaves external notifications and snapshots off. Manual positioning uses a separate, supervised ONVIF session while monitoring is stopped.

### A doorway example

1. ByteTrack follows one person as Track 32. The dashboard draws a box and the point used by the rule on the corresponding frame.
2. The bottom center of the box enters the doorway polygon. A one-second rule waits for a full second inside before it opens a case.
3. The incident keeps the opening observation, source time and rule revision. Further evidence can extend the case. An optional snapshot comes from the opening frame.
4. The record distinguishes a measured departure from a lost track. Coverage gaps and uncertain returns remain visible. A minimum visit count cannot tell you how many different people were there.

[Watch the dashboard GIF](https://raw.githubusercontent.com/hemkesh2021-dotcom/Sentinel_Surveillance/1b27eef87f3fe4c5a30b517529bc4ca898d33e49/docs/media/dashboard-tour.gif) · [Try the simulation](https://hemkesh2021-dotcom.github.io/sentinel-site/#doorway) · [Configure the rule](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls#draw-a-doorway-zone)

## Storage and upgrades

Each launch has its own folder under `~/sentinel-beta-data/observe/` by default. The dashboard keeps monitoring history separate from validation history.

- **Normal writes.** Rule observations enter `db/observation-spool.db` before the incident database records them. A successful write clears the queued item.
- **Interrupted writes.** When the incident database is temporarily unavailable, the queue preserves committed observations in order. After an interruption, a later launch of the same kind can write them to the original run with their original times. Recovered observations have no reconstructed picture and send no catch-up alert.
- **Limits.** The disk queue allows 16 MiB of data plus a 4 MiB log. If it cannot accept a write, up to 256 observations can wait in memory. An abrupt stop can lose these. Further observations can be dropped. Check recording health and loss counts on the dashboard.
- **Database upgrades.** Before the first write that upgrades an older incident database, Sentinel makes and verifies a copy in `upgrade-backups/`. If it cannot verify the copy, the upgrade stops. The copy preserves the pre-upgrade state only. Use the [recovery instructions](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/packaging/beta-install/QUICKSTART.md) before attempting a rollback.

## Identity and visual chat

**Recognition is optional and experimental.** A face can belong to at most one person track at a time. Ambiguous associations stay unresolved. A confirmed identity can follow a continuously measured track. Loss of continuity, a new stream, an enrollment change or conflicting evidence can clear it. A track number alone cannot transfer identity to a new person.

**Visual questions** use the shared on-device vision-language model. Scene monitoring has priority over chat. Zoom crops a held frame and Scan examines four overlapping regions. Both stay within that frame. A model-only smoke or fire advisory remains local.

**Records questions** use supported patterns, track state, bounded in-memory history and fixed read-only queries. Answers can report coverage gaps, event times and delivery outcomes. The model cannot acknowledge cases or control the camera.

The [Setup B extension](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations#visual-chat) covers chat only. It depends on the released runtime and reference configuration. Personal device records identify files and do not establish model accuracy or memory headroom.

## Dashboard and supervision

The dashboard binds to the Jetson’s loopback interface. The operator reaches it over an SSH tunnel. Appearance is a browser preference. Feature switches and saved zone changes require the current run’s control key. Zone edits become active at the next launch.

The launcher supervises the process with an external memory guard. The strict policy remains the default. The guard can stop a session for memory pressure, swap activity or a gap in sampling. Open-ended monitoring keeps these safeguards and does not start a service at boot.

## Further reading

Why can a doorway rule open a case while a visual question is still running? Hemkesh explains how the detector and tracker keep working while the slower model processes a frame in [Your slowest model shouldn’t make your fastest decisions](https://dev.to/hemkesh2021dotcom/your-slowest-model-shouldnt-make-your-fastest-decisions-lessons-from-an-edge-ai-camera-on-a-jetson-5ep6), also available on [Hashnode](https://hemkesh.hashnode.dev/slowest-model-fastest-decisions-edge-ai-jetson).

For a hands-on example, [compare a walk past the doorway with a step inside](https://hemkesh2021-dotcom.github.io/sentinel-site/#doorway). The simulation shows the role of the tracked point and the minimum time inside. The [release evidence](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations#release-checks) covers the separate tests of the implementation.

## Source map

| Responsibility | Beta 2 source |
| --- | --- |
| Camera frames and freshness | [media](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/media) |
| Detection and tracking | [inference](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/inference) · [tracking](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/tracking) |
| Identity and gallery | [identity](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/identity) |
| Zones and crossings | [rules](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/rules) · [overlay](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/src/sentinel/zone_overlay.py) |
| Incidents and recovery | [incidents](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/incidents) · [storage](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/storage) |
| Model, chat and support checks | [scene](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/scene) · [records](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/src/sentinel/chat_evidence.py) |
| Dashboard | [server](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/src/sentinel/status_page.py) · [web interface](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/src/sentinel/web) |
| Manual positioning | [PTZ adapter](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/src/sentinel/ptz.py) |
| Installation and supervision | [tester package](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2/packaging/beta-install) · [memory guard](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/benchmarks/runner/step5_guard.py) |

[Tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2) · [Installation](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Getting-started) · [Status and limitations](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations)
