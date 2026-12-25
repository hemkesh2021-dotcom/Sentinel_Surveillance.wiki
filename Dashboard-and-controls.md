# Dashboard and controls

[Watch the Beta 2 dashboard GIF](https://raw.githubusercontent.com/hemkesh2021-dotcom/Sentinel_Surveillance/1b27eef87f3fe4c5a30b517529bc4ca898d33e49/docs/media/dashboard-tour.gif) · [Try a simulated doorway](https://hemkesh2021-dotcom.github.io/sentinel-site/#doorway) · [Follow the installer guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/packaging/beta-install/QUICKSTART.md)

The GIF shows the working Beta 2 interface with a generated scene, scripted chat and an example snapshot. The interactive [browser dashboard](https://hemkesh2021-dotcom.github.io/sentinel-site/dashboard.html) uses Beta 1 with synthetic data. Neither demo connects to your camera.

## Connect and start

Finish [Getting started](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Getting-started) first. These commands assume the default installation directories and a device record you built on your own Jetson.

1. **On your computer**, open a terminal. Replace `USER` and `JETSON` with your Jetson login and address. Keep the tunnel open.

   ```bash
   ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:18090:127.0.0.1:18090 USER@JETSON
   ```

2. **On the Jetson**, use a second, plain SSH session. Run the launcher and keep this terminal open.

   ```bash
   bash ~/sentinel-beta/package/start.sh --device-artifacts ~/sentinel-beta-data/config/device-artifacts.json
   ```

3. Check the profile and memory reading. Enter your camera’s stream URL only at the hidden prompt. For a new core installation, use the substream. Type **START** at the final prompt when you are ready to open the camera.
4. On your computer, open [the local dashboard](http://127.0.0.1:18090/dashboard). Confirm **Page current** and **LIVE** before judging the image. A ready detector alone does not prove frames are arriving.

By default, a session stops 60 minutes after readiness. For an open-ended core session, append `--until-stopped` to the same launch command. Startup and memory limits still apply. Closing the browser leaves the session running. The launcher does not restart after a fault or reboot.

## Draw a doorway zone

Mark the floor so a person walking past stays outside the zone and someone stepping through enters it.

1. In **Live view**, turn on **Zones**. Look at the point at the bottom center of a tracked box. Keep the floor and the person’s feet in view. A box cut off at the bottom of the picture fails this point test.
2. Select **Edit zones**. Use **Hold this picture** to freeze the image in your browser while monitoring continues.
3. Choose **Draw a zone** and drag a box over the floor where a person steps through. Or choose **Add a box**. Move the corners to follow the floor in perspective. Drag inside the shape to move it as a whole.
4. Name it `Doorway`. Keep **Enabled from the next launch** selected. Use the arrow keys to adjust a corner by one camera pixel, or Shift and an arrow for ten. **Fine adjustment** also works without a keyboard.
5. Read the draft verdict. If the picture has scrolled away, choose **Show the picture**. The dots show recent foot samples. A person standing still can produce many dots.
6. In **Settings → Features**, unlock the controls for this run. Use **Save for the next launch** and check the saved list. **The current run keeps its original rules.**
7. [Stop cleanly](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls#stop-cleanly), start again and confirm `Doorway` appears under the active zones. Return to live view and check the marked point during a pass and a step inside.

The dashboard saves the complete zone list in `live.zones.json` beside `live.yaml`. When present, that list takes precedence over the YAML zones. A saved zone can be disabled. Editing its name or shape creates a new rule revision. After moving a camera, use **Clear samples** and check the framing again.

## Read an incident

Open **Incidents → Preview → Open the full incident**. Check the opening observation, the rule revision, the time in the zone and any coverage gaps. A snapshot appears only when enabled and available. The tester profile leaves snapshots and external notifications off.

In the synthetic GIF, Track 32 enters at 09:21:04 UTC. The one-second rule opens the case at 09:21:05. The recorded time inside is 4.9 seconds. These times describe that example.

| Label | How to interpret it |
| --- | --- |
| Presence | One continuous stay by a track that met the rule’s minimum duration |
| At least N visits | The minimum separate visits supported by the observations. Further presences may be continuations. |
| Seen entering or leaving | Sentinel followed the movement across the boundary. Losing a track alone cannot establish departure. |
| Inward or outward | A confirmed crossing of an optional threshold line. A crossing is counted separately from opening a case. |
| Coverage gap | Part of the interval lacked usable observations. A quiet record cannot rule out movement during that gap. |

Visit counts cannot identify the number of distinct people. **Earlier runs** opens previous cases read-only. Monitoring and validation histories are separate. Look in validation history for Setup B cases because face recognition is experimental.

To acknowledge an incident, first stop monitoring and follow the [single-writer incident workflow](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/docs/ALPHA_FLOW.md). The incident page and Ask are read-only for this action.

## Ask about a frame or a record

Look at the [chat support label](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations#visual-chat) and the source shown beside the answer.

| Question or action | What Sentinel uses |
| --- | --- |
| “What is in the doorway?” | The local vision-language model and a specific frame |
| “What happened in the last 10 minutes?” | Local history and incident records, with available coverage |
| “Who is in the room?” | Track and recognition records, when available |
| “Were any alerts triggered?” | Incident and delivery records. A recorded event alone does not establish delivery. |
| **Same picture** or **Latest picture** | A follow-up on the held frame or a refreshed frame |
| **Zoom into a region** or **Scan visible room** | A digital crop or four overlapping parts of the same frame. The camera stays still. |

Only supported question patterns use the records path. Scene analysis has priority and can interrupt chat. Held pictures expire. Automatic refresh is optional and can pause. Check the frame time, especially if the page says **NOT CURRENT**, **STALE** or **OFFLINE**. A model can be wrong. Ask cannot change zones, move a camera, acknowledge an incident or send a notification.

## Appearance and control keys

**Appearance** changes the theme, palette, density and picture size in your browser. **Features** pauses or resumes features that started with the run.

For a private installation, use the exact `cat` command printed by the launcher under **Feature controls key**. Run it in a separate, private SSH terminal once the observation is ready. The file is inside that run’s `db` directory. Enter the key only in the local dashboard. Keep it out of screenshots and issues. Reloading the page locks controls again. A new run has a different key.

## Recognition and identity retention

Face recognition and track-once retention are experimental. With the default experimental setup, two clear matches can establish a name. ByteTrack can carry the association on one continuously measured track without repeating the same face comparison every second. The panel distinguishes a retained association from a fresh match.

Crossings, ambiguous ownership, missing measurements, an enrollment change or a new stream can clear the association. A reused track number does not inherit the earlier match. **Unknown** does not mean stranger. Never use a displayed name to grant access. See section 6 of the [guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/packaging/beta-install/QUICKSTART.md) for consent, enrollment and withdrawal.

## Position a camera

Manual ONVIF positioning is experimental and separate from monitoring. Check section 11 of the [guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/packaging/beta-install/QUICKSTART.md) for compatibility.

1. Stop monitoring, disable automatic following in the camera app and close competing controllers. Keep the SSH tunnel open.
2. On the Jetson run `bash ~/sentinel-beta/package/start.sh --position`. Typing **POSITION** permits contact with the camera. Use a local device service URL without credentials. Enter the ONVIF user and password at the hidden prompts. Prefer HTTPS.
3. Open [the positioning page](http://127.0.0.1:18090/) and enter the temporary session key. Watch the view in the camera app. Check **Stop** before moving. Use small steps. Zoom and Home appear only when supported.
4. Verify the framing and zoom before ending the session. Press Enter in the terminal, then type **ALIGNED** only if the view matches. If uncertain, leave monitoring off and check the camera directly.

No detection, recording or recognition runs during positioning. Recheck the zone after any movement.

## Stop cleanly

Press **Ctrl-C once** in the launcher terminal and wait for `OBS_exit` before closing the tunnel. A clean stop reports `clean=yes` and `OBS_exit=0`. If you lost the launcher terminal, use `bash ~/sentinel-beta/package/stop.sh` in a Jetson shell. If you used the package’s headless preparation, restore the desktop afterward with `bash ~/sentinel-beta/package/prepare-headless.sh --restore`.

A guard stop reports `OBS_exit=1`. Read the stop reason before restarting. The [status guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations) explains the checks and their limits.
