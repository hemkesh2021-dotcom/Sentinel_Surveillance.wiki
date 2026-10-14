# Dashboard and controls

> **Sentinel v2** only (v1's Flask dashboard is described in [docs/LEGACY_V1.md](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/LEGACY_V1.md)). Experimental
> alpha: see [Status and limitations](Status-and-limitations).

## Reaching it

The status page and dashboard listen on **127.0.0.1:18090** on the device (`--status-port`; 0 turns it off). Use an
SSH tunnel from your workstation: `ssh -N -L 18090:127.0.0.1:18090 <user>@<device>`, then open
`http://127.0.0.1:18090/dashboard` (`/` is the same page). Nothing listens on another interface.

## Pages

- **Dashboard** (`/dashboard`): the camera first, recognition beside it, incidents below; a sidebar (a rail on wide
  screens, a drawer on phones).
- **Incident page** (`/incidents/<id>`): what happened, the snapshot (view or download), the acknowledgment line, alert
  delivery and the lifecycle. **Read only:** acknowledging is `sentinel incident ack` while monitoring is stopped.
- **`/status.json`**: the runtime's status for scripts; it never encodes pictures.

## Panels

| Panel | Shown | What it does |
|---|---|---|
| **Live view** | with `--live-preview` | the newest frame, encoded only while someone is watching; when no newer picture arrives the last one stays, dimmed and marked as an old frame |
| **Recognition** | face recognition in a validation run | per tracked person: *Known · current match*, *Known · retained* (with the rule that keeps it), *Uncertain*, or *Unknown* (**not a stranger verdict**); no names or identity IDs |
| **Incidents** | always | the loaded incidents, with filters; each links to its page and snapshot (`--snapshots`) |
| **System health**, **Alert delivery** | always | the runtime's components and the outbox |
| **Ask about the live picture** | with `--chat` | a question about the newest live frame, answered by the local scene model; each answer names its frame and turns *historical* once that frame is no longer live. **Unavailable unless chat is admitted** (it is not, in this alpha); it can never acknowledge, change rules, control the camera or identify anyone |
| **Features** | with `--feature-controls` | pause and resume face recognition, scene analysis, chat, the live view and snapshots at runtime, after unlocking with this run's control key (a file in the run's data directory, readable only by its owner; never shown on the page). Core monitoring has no switch, and nothing is loaded, admitted or restarted from here. A reload locks the panel again |
| **Appearance** | always | light or dark theme, seven palettes (Carbon & Cream by default), density, picture fit or actual size, and hiding the Ask, health and alert sections; saved in this browser only |

## When the page is not current

The page updates in place. If updates stop (the tunnel closes, the runtime stops, a hidden tab returns), it says
**NOT CURRENT** rather than showing old states as live, and a current claim such as *Known · current match* is not
shown as current. Without JavaScript the page is read only and turns NOT CURRENT.
