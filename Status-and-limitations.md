# Status and limitations for Beta 2

**[v2.0.0-beta.2](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/releases/tag/v2.0.0-beta.2) is a supervised prerelease.** The installer is revision 10, application version `2.0.0b2`. The package and the release tag point to [`890e65e`](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/commit/890e65e8bd6eea99456c62503ceec67b0058498d).

## What you can run

| Feature | Beta 2 status | What to check |
| --- | --- | --- |
| Core monitoring | Default for a new installation | One camera, detector, tracker, optional zones, local incidents and dashboard. No enrollment or language model required. |
| Doorway editor | Available in the dashboard | The preview shows what the draft would do. Saving changes the next launch. |
| Incident review | Available locally | Review the opening observation, minimum visits, uncertain returns, coverage gaps and earlier runs of the same kind. |
| Manual positioning | Experimental | A separate ONVIF session while monitoring is stopped. Controls depend on the device. |
| Visual chat | Supported by extension for the exact Setup B reference configuration | Check the launcher and the running dashboard. Other configurations remain in validation. |
| Face recognition and identity retention | Experimental even in Setup B | A retained identity is an earlier association. Incorrect matches, crossings and occlusion still need evaluation. |
| Snapshots and external notifications | Off in the tester profile | A case can exist without a snapshot or an external message. Model-only smoke or fire warnings stay local. |

## Visual chat

The launcher checks the hardware, system software, model files, engine, camera stream, features, settings and runtime. After startup, the dashboard checks whether the approved setup is actually in effect.

| | Setup A | Setup B |
| --- | --- | --- |
| Stream | 640 × 480 substream | One 2304 × 1296 main stream |
| Features | Scene analysis and visual chat, faces off | Scene analysis and visual chat with one enrollment and experimental face matching and track-once retention |
| Chat on this release | **Pending** | **Supported by extension** on the reference setup |
| History | Validation while chat is pending | Validation because face recognition is experimental |

Look for `chat_support=supported_by_extension` and **Visual chat · Supported by extension**. Only chat receives that status. A different device using `--device-artifacts FILE` can verify its files and still see `chat_support=validation_run`. The device record cannot grant support. A model answer is advisory and can be wrong.

### Why the label says “by extension”

The 24 December 2026 supervised trial ran on [`7c0fa5c`](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/commit/7c0fa5cc75020b6b2f54d5214bd04d8d9ae3dbcc). On 25 December the maintainer extended the Setup B decision once to this release. **There was no new live trial on the released build.** The two dashboard files changed zone layout and scrolling. Three more files implement and disclose the approval rule. The package’s `VERSION` lists all five files and their hashes. Another runtime change ends this extension.

The [release notes](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/docs/RELEASE_NOTES_v2.0.0-beta.2.md#visual-chat-what-is-and-is-not-claimed) link the decision to its original record. The earlier Setup A trial used `558ccc5` and remains historical evidence.

### What the earlier Setup B trial measured

The 30-minute run used one Jetson Orin Nano Super, L4T R36.4.7, kernel `5.15.148-tegra` and the pinned detector and LFM3-VL-2B files. Two readings agreed on all 47 checks and an independent audit passed.

| Measurement on `7c0fa5c` | Observed value |
| --- | --- |
| Questions answered | 201 |
| Incident reports on time | 5 of 5 |
| Lowest checkpoint frame rate | 19.61 fps |
| Peak system memory pressure | 4.547 GB, against a 4.8 GB stop threshold |
| Swap activity | None observed |
| Maximum scene wait | 1,501.5 ms, against a 2,000 ms limit |

**Timing exception.** The three questions chosen for the walking cues finished normally. Two real incidents interrupted different questions, one after a delayed step and one during an uncued crossing. The maintainer accepted those deviations for Setup B chat. Repeatable interruption on cue remains unverified.

## Release checks

These results belong to the [tagged build](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/tree/v2.0.0-beta.2). The Jetson tests used synthetic inputs. Counts are per interpreter, without adding overlapping groups together.

| Check | Result |
| --- | --- |
| [GitHub dashboard job](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/actions/runs/51820894861) | 4 passed |
| [GitHub portable suites](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/actions/runs/51820894859) on Python 3.10 and 3.12 | 7,029 passed and 159 skipped each |
| Required browser journey on the tag | 87 passed, including all 22 required cases |
| Jetson offline suites on Python 3.10 and 3.12 | 7,178 passed and 10 optional dependency skips each |
| Jetson package checks | 331 passed and 49 skips each in the test environment without the expected CUDA compiler path |
| Labelled replays | Required criterion met and all seven verifier cases matched on both interpreters |

The tag jobs passed on the first run. Separately, [the merge to master](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/actions/runs/51820782503) required retries on Python 3.10. Two timing-sensitive guard tests were investigated with synthetic delays. The unchanged job passed on its third attempt. The tests can still be sensitive to timing.

## What still needs evidence

- An independent installation and first incident on another Jetson. Stock JetPack 6 on Ubuntu 22.04 remains unverified.
- Visual answer accuracy, repeatable interruption on cue, memory recovery under pressure and long unattended runs.
- Face matching accuracy, wrong-identity retention, multiple people crossing, occlusion, lost or reused tracks and live revocation.
- Physical phone browser interaction. Desktop and emulated viewport checks cannot settle that question.
- Doorway counts under difficult framing, missing detections and outages. A visit entirely outside video coverage can be missed.

[Known limits in the release notes](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/blob/v2.0.0-beta.2/docs/RELEASE_NOTES_v2.0.0-beta.2.md#still-missing-nothing-here-is-claimed) · [Dashboard and controls](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/wiki/Dashboard-and-controls) · [Discuss Beta 2](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/discussions/8) · [Report security issues privately](https://github.com/hemkesh2021-dotcom/Sentinel_Surveillance/security/policy)
