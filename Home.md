# Sentinel Beta 2

Sentinel follows people from one RTSP camera on an NVIDIA Jetson. Draw a zone over the floor by a door, then open an incident to see when someone entered, what triggered the case and whether Sentinel saw them leave.

**[Get v2.0.0-beta.2](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-beta.2)** · [Try the doorway walkthrough](https://hemkesh2021-dotcom.github.io/sentinel-site/#doorway) · [Install on a Jetson](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Getting-started) · [Release notes](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/docs/RELEASE_NOTES_v2.0.0-beta.2.md)

The current prerelease is **Beta 2**, installer revision **10**, application `2.0.0b2`. Start with core monitoring. It needs no face enrollment or language model.

## Watch the dashboard

[![The Beta 2 dashboard tracks a simulated person, displays a scripted visual chat answer, opens the incident snapshot and adjusts a zone.](https://raw.githubusercontent.com/hemkesh2021-dotcom/Sentinel_Surveillance/1b27eef87f3fe4c5a30b517529bc4ca898d33e49/docs/media/dashboard-tour.gif)](https://raw.githubusercontent.com/hemkesh2021-dotcom/Sentinel_Surveillance/1b27eef87f3fe4c5a30b517529bc4ca898d33e49/docs/media/dashboard-tour.gif)

[Open the 67-second GIF at full size](https://raw.githubusercontent.com/hemkesh2021-dotcom/Sentinel_Surveillance/1b27eef87f3fe4c5a30b517529bc4ca898d33e49/docs/media/dashboard-tour.gif) · [Explore the website](https://hemkesh2021-dotcom.github.io/sentinel-site/)

The recording uses the Beta 2 dashboard with a computer-generated doorway and scripted answers. No personal footage, face gallery or live model was used. The [standalone interactive dashboard](https://hemkesh2021-dotcom.github.io/sentinel-site/dashboard.html) still shows the **Beta 1 interface** with synthetic data.

## What to try

| Goal | Where to start |
| --- | --- |
| See why a case opens | Try **Walk past** and **Step inside** in the [doorway simulation](https://hemkesh2021-dotcom.github.io/sentinel-site/#doorway). Watch the point at the bottom of the box. |
| Monitor a doorway | [Save a zone and restart](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls#draw-a-doorway-zone). Check which zones are active in the new run. |
| Understand a visit | [Review the opening observation](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls#read-an-incident), check for gaps and reopen a case from an earlier run. |
| Ask about a picture | [Compare the two chat setups](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations#visual-chat). Setup B chat is supported by extension on the reference configuration. Setup A remains pending. |
| Move a compatible camera | [Use manual positioning](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls#position-a-camera). Stop monitoring first and check alignment afterward. |
| Build or contribute | [Run the portable tests](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Getting-started#portable-development) or [explore the architecture](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Architecture). |

Face recognition and identity retention remain **experimental**, including in Setup B. See [Status and limitations](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations) for the earlier live trial, the current build and what still needs testing.

## Find a version

| Version | Downloads and source | Use |
| --- | --- | --- |
| **v2.0.0-beta.2** | [Release and installer](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-beta.2) · [Tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2) | Current supervised beta, r10 |
| v2.0.0-beta.1 | [Release and installer](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-beta.1) · [Tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.1) | Earlier beta, r9 |
| v2.0.0-alpha.2 | [Release](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-alpha.2) · [Tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-alpha.2) | October checkpoint |
| v2.0.0-alpha.1 | [Release](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-alpha.1) · [Tagged source](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-alpha.1) | First v2 alpha |
| Legacy v1 | [v1.1.0](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v1.1.0) · [Legacy guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/master/docs/LEGACY_V1.md) | Latest stable release, separate Flask application |

Use the [development branch](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/master) for current work and a release tag to reproduce a specific version. The v2 package uses `src/sentinel/` and the `sentinel` command. The root-level Flask scripts and pickle gallery belong to v1.

[Join the Beta 2 discussion](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/discussions/8) · [Report an installation problem](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/issues/new?template=installation-issue.md) · [Report a security issue privately](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/security/policy)
