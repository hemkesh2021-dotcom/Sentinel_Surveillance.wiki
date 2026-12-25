# Getting started with Sentinel Beta 2

For a first run, use **core monitoring**. It detects and tracks people, checks zones, records incidents locally and serves the dashboard. It needs a camera and a detector engine built on your Jetson. You can leave face enrollment, llama.cpp and the chat model out.

If you only want to explore the interface, [watch the 67-second dashboard GIF](https://raw.githubusercontent.com/hemkesh2021-dotcom/Sentinel_Surveillance/1b27eef87f3fe4c5a30b517529bc4ca898d33e49/docs/media/dashboard-tour.gif) or [try the doorway simulation](https://hemkesh2021-dotcom.github.io/sentinel-site/#doorway) in a browser.

## 1. Check your platform

Read sections 1 and 2 of the [Beta 2 installer guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/packaging/beta-install/QUICKSTART.md) before installing. The reference system is a Jetson Orin Nano Super developer kit with 8 GB, L4T R36.4.7, JetPack 6.2.1 packages, CUDA 12.6, TensorRT 10.3.0, cuDNN 9, Python 3.10 and an upgraded Ubuntu 24.04 userland.

Stock JetPack 6 on Ubuntu 22.04 is **unverified**. If preflight reports **NOT VERIFIED**, consult the guide for the supported opt-in cases and `--accept-unverified-platform`. Other devices have no general compatibility or memory guarantee.

**Upgrading from Beta 1?** Stop the previous run and keep a separate copy of your configuration, enrollment and records. Extract r10 in a new folder. Reinstalling preserves existing settings, so review the selected features and zones before launch. Beta 1 ignores zones saved by the new editor. See [storage and upgrades](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Architecture#storage-and-upgrades).

## 2. Download and verify the installer

Choose both tester assets from the [v2.0.0-beta.2 prerelease](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-beta.2). The automatic source archives are for developers.

| Item | Beta 2 |
| --- | --- |
| Installer | [sentinel-personal-beta-949da67-mod4d6bbc1-r10.tar.gz](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/download/v2.0.0-beta.2/sentinel-personal-beta-949da67-mod4d6bbc1-r10.tar.gz) |
| Checksum | [sentinel-personal-beta-949da67-mod4d6bbc1-r10.tar.gz.sha256](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/download/v2.0.0-beta.2/sentinel-personal-beta-949da67-mod4d6bbc1-r10.tar.gz.sha256) |
| Size | 1,204,286 bytes · 148 files |
| Application | `2.0.0b2` · installer revision 10 |
| Package commit | [`890e65e`](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/commit/890e65e8bd6eea99456c62503ceec67b0058498d) |

Expected archive SHA-256

```text
0b526aeb02577aa9d99569ca3ecaaad5ca78d26df92044f75fb5d8adb0d31ff0
```

In a new directory on the Jetson containing only those two files, verify the checksum before extraction. The commands below stop at the first failure.

```bash
sha256sum -c sentinel-personal-beta-949da67-mod4d6bbc1-r10.tar.gz.sha256 &&
tar -xzf sentinel-personal-beta-949da67-mod4d6bbc1-r10.tar.gz &&
cd sentinel-personal-beta-949da67-mod4d6bbc1-r10 &&
bash preflight.sh
```

If the checksum fails, stop and download the matching pair again. Preflight reads the platform without opening a camera.

## 3. Prepare core monitoring

Use a normal user account. Work through sections 3–8 of the [installer guide](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/packaging/beta-install/QUICKSTART.md) one step at a time. The table assumes the default directories.

| Stage | What to do |
| --- | --- |
| Install | After preflight, run `bash install.sh` in the extracted directory. It installs the package without starting a service. |
| Prepare Python | Change to `~/sentinel-beta/package` and run `bash setup-env.sh`. Run the remaining commands from this directory. |
| Fetch assets | Run `bash fetch-assets.sh` for the detector weights. The archive contains no engine, weights, gallery or camera credentials. |
| Build the detector | Read the memory requirements in section 5. Run `bash guarded-build.sh --check engine`. When ready, run `bash guarded-build.sh engine` and follow the prompts. |
| Check configuration | Run `bash configure.sh`. The new default uses the camera’s substream. Review `~/sentinel-beta-data/config/live.yaml`. You can draw a zone later. |
| Record files | Run `bash record-artifacts.sh` after the build. Keep the resulting file on this Jetson. |

After changing the selected features or rebuilding an engine, move the previous record aside and record the new files. The script refuses to overwrite an existing record.

## 4. Check your own build

Your Jetson needs its own device record. The default checks expect the exact reference device’s files. Use the documented opt-in route with your own builds.

```bash
cd ~/sentinel-beta/package
bash check.sh --device-artifacts ~/sentinel-beta-data/config/device-artifacts.json
```

Look for **`BETA_CHECK=passed`** and the expected profile. For a new core installation, expect `BETA_CHECK_PROFILE=core`. The message `artifact_verification=passed` confirms the recorded files match. The accompanying `resource_validation=pending` means speed, memory use and stability on this device remain unverified.

A `STOP:` line identifies a failed check. Resolve it before launching. This check opens no camera and runs no model.

## 5. Start and find a first incident

[Open the SSH tunnel and start monitoring](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls#connect-and-start). Enter the camera address only at the hidden prompt. Typing **START** at the final monitoring prompt allows the camera to open.

[Draw a doorway zone](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls#draw-a-doorway-zone), save it and restart. Verify it appears under the active zones before testing a visit. If nobody crosses a configured zone, tracking can be active without producing a zone incident.

For optional features, use sections 6 and 7 of the guide. The [visual chat support decision](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Status-and-limitations#visual-chat) applies to the specific reference setup. Personal device records cannot grant that status. See the [third-party notices](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/packaging/beta-install/THIRD_PARTY_NOTICES.md) for the licenses of downloaded components.

## Portable development

Use the tagged source and Python 3.10 or newer. These tests can run without a Jetson, GPU, camera or model. Some browser tests require Chromium.

```bash
git clone --branch v2.0.0-beta.2 https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance.git
cd Sentinel_Surveillance
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest
sentinel config validate config/default.yaml
sentinel --version
```

Expect `sentinel 2.0.0b2`. For contributions, branch from current `master` and read [CONTRIBUTING.md](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/master/CONTRIBUTING.md).

## Getting help

[Report an installation problem](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/issues/new?template=installation-issue.md) with the package revision, platform, selected features and a short redacted error. Keep camera URLs, credentials, control keys, photos, galleries, recordings and full logs out of public posts. Use [private security reporting](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/security/policy) for vulnerabilities.
