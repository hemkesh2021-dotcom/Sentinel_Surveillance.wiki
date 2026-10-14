# Getting started

> These steps are for **Sentinel v2** (tag `v2.0.0-alpha.1`). For the legacy v1 prototype see
> [docs/LEGACY_V1.md](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/LEGACY_V1.md). v2 is an [experimental alpha](Status-and-limitations).

## Portable development (verified by CI on every push)

Python 3.10 or newer; no camera, GPU or model needed.

```bash
git clone --branch v2.0.0-alpha.1 https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance.git
cd Sentinel_Surveillance
python -m venv .venv && . .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest                              # browser tests run when a Chromium-family browser is found
sentinel config validate config/default.yaml
sentinel --version                            # sentinel 2.0.0a1
```

CI runs the same tests on Python 3.10 and 3.12, and the legacy v1 dashboard tests separately.

## On the device: what the recorded checks used

**There is no complete, reproducible device installation guide yet.** This section lists only what the recorded
device checks used; anything not listed is not documented.

- One Jetson Orin Nano with JetPack 6 (L4T 36.4.7) and one RTSP camera, reached from a workstation over SSH.
- An existing Python environment holding the device libraries (TensorRT, Ultralytics, OpenCV and, for face
  recognition, DeepFace). It was built for v1; building one for v2 is not documented.
- A profiled `yolov8n.engine` (TensorRT), built for v1 (see the legacy [BUILD.md](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/BUILD.md)).
- The camera URL typed into the shell, never stored in a file:

  ```bash
  read -rs SENTINEL_RTSP_URL && export SENTINEL_RTSP_URL
  LD_PRELOAD=/usr/lib/aarch64-linux-gnu/nvidia/libcuda.so.1 PYTHONPATH=src <device-python> -m sentinel.cli \
    run <config>.yaml --data-dir <data-dir> --engine <path>/yolov8n.engine --live-preview --snapshots
  ```

  `config/default.yaml` is the core-only starting point. The checks ran under the memory guard
  (`benchmarks/runner/step5_guard.py`) with `--workload-thp-disable --post-load-release`, and used their own
  configuration files, which are not in the repository. `sentinel run --help` lists every option.
- The dashboard listens on 127.0.0.1 only. From the workstation:
  `ssh -N -L 18090:127.0.0.1:18090 <user>@<device>`, then open `http://127.0.0.1:18090/dashboard`
  (see [Dashboard and controls](Dashboard-and-controls)).
- Stop with Ctrl-C or SIGTERM. To acknowledge an incident, stop monitoring first, then run
  `sentinel incident ack --data-dir <data-dir> <incident-id>` (the database has one writer; see
  [docs/ALPHA_FLOW.md](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-alpha.1/docs/ALPHA_FLOW.md)).

## Optional lanes

Face recognition (`--face`), scene analysis (`--scene`) and chat (`--chat`) each need an enabled, admitted adapter
in the configuration. **None is admitted for normal use in this alpha**; the device checks ran face recognition only in
guarded validation runs (`--face-validation`). Enrollment is `sentinel identity enroll`, from 2-8 photos of one
consenting person (the photos are deleted afterwards); the gallery is sealed with the passphrase in
`SENTINEL_IDENTITY_PASSPHRASE`. Never commit galleries, photos, footage or credentials.
