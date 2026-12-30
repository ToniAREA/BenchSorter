# BenchSorter

**A vision-guided robotic workbench that learns to identify, handle and organize small parts.**

> **Project status:** concept / pre-prototype. The illustrations are engineering sketches, not tested CAD files or a ready-to-build commercial product.

![BenchSorter learning workstation](docs/blueprints/01-workstation.svg)

## Why BenchSorter?

Small workshops accumulate mixed screws, nuts, washers, connectors and electronic components. BenchSorter explores whether a low-cost robotic arm, a camera and supervised machine learning can turn a tray of mixed parts into a structured inventory.

The first objective is not maximum throughput. It is to build a repeatable, measurable learning cycle on an ordinary workbench, using readily available hardware and printable parts wherever practical.

## The learning station

![Six-position calibration sheet](docs/blueprints/02-learning-sheet.svg)

The initial station uses a fixed overhead camera, an input tray, a small robotic arm with a gripper and an A4 landscape sheet divided into **six numbered cells** (2 rows × 3 columns). Proposed cell size: 80 × 80 mm, with unobtrusive millimetre grid and more visible centimetre divisions. A printed calibration scale and corner fiducials help correct perspective and estimate dimensions.

1. Select an isolated object in the input tray; begin with loosely spread parts rather than a dense pile.
2. Pick it up with the gripper and deposit it in the next free cell.
3. Check that the entire object lies within a single cell, with no overlap, clipping or second object. Reject ambiguous placements and oversized items, including cables spanning multiple cells.
4. When five or six valid positions are occupied, move the arm clear and take one overhead image. Preserve the full image and the six cropped regions.
5. Send the image to a vision model (for example via an authorized multimodal API), asking it to propose a label for each occupied cell. Labels remain *provisional*, including uncertain sizes and categories.
6. Send a Telegram review summary: numbered image crops, proposed names and an approve / correct / reject interface. A reviewer validates individual samples or the batch; no sample becomes training truth without validation.
7. Save the verified labels, measurements, image references, calibration version and placement metadata.
8. Return the parts to the input tray and begin another cycle. Initially empty the sheet by hand; later explore a guarded tilting platform or removable cassette that remixes parts automatically.

The resulting dataset contains new orientations, not necessarily new physical objects. Track physical-object IDs where feasible and separate training and test samples by physical part and capture session. Otherwise near-identical views could inflate accuracy.

### What gets learned?

- **Recognition:** classify visually distinguishable parts and estimate geometry with a known scale.
- **Grasping:** record the attempted approach, grip result, dropped parts and successful placements separately from object labels. Teleoperated demonstrations can provide useful examples for a learned policy.
- **Unknowns:** abstain and request correction; never invent exact thread pitch, electrical rating or material from appearance. A calibrated top view gives planar dimensions, not necessarily height, thread pitch or tolerance.
- **Verification:** test on withheld objects, lighting changes and orientations. Compare local classifiers and deterministic geometry; report precision, reject rate, pick success, placement success and cycle time.

## Hardware candidates

| Project | Why consider it | Trade-off |
| --- | --- | --- |
| [SO-101 / SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) | Preferred first prototype. Printable arm, six smart servos including gripper, integration with the [LeRobot stack](https://huggingface.co/docs/lerobot/so101). Leader/follower teleoperation allows recording demonstrations. | Validate reachable area, grip geometry, backlash and repeatability on small parts before selecting it. |
| [PAROL6](https://github.com/Source-robotics/PAROL6-Desktop-robot-arm) | Six-axis desktop arm with stepper drives, industrial-style mechanics and Python control; [maker specifications](https://docs.source-robotics.com/PAROL-docs/1/03-technical-data/specifications/) list 434 mm to the standard pneumatic gripper TCP and 0.1 mm repeatability. | More complex and costly, with different gripper and power requirements; manufacturer specifications are not independent BenchSorter test results. |
| [Thor](https://github.com/AngelLM/Thor) | Open 3D-printable six-axis design, G-code integration with familiar CNC/3D-printing workflows; [documentation](https://thor.angel-lm.com/documentation/). | More mechanical assembly and integration work; verify accuracy and actual reach. |

For a planar pick-and-place task, four controlled motion axes plus a gripper may be sufficient if the gripper orientation is maintained. An extra wrist axis can align the gripper with long screws; six motion axes make reaching more varied poses easier. The SO-101 has five motion joints plus its gripper, rather than six independent motion axes.

Do not procure hardware solely from this list: first assess workspace geometry, usable torque and accuracy, gripper finger thickness, tiny-part handling, mechanical protection and driver compatibility. The initial prototype uses only light, non-hazardous solid parts.

## Software architecture

| Layer | Proposed technology |
| --- | --- |
| Capture & calibration | Raspberry Pi 4, Picamera2/libcamera, OpenCV, printed scale and fiducials |
| Motion & sensing | Arm-specific driver, calibrated poses, homing, state feedback, gripper feedback if available |
| Workflow | Python state machine, explicit timeouts, recoverable failures and manual controls |
| Dataset | Local image files + SQLite metadata; immutable original images and reviewed labels |
| Vision | OpenCV for geometry and cell occupancy; optional multimodal model for candidate labels; lightweight local detector/classifier after validation |
| Review | Telegram bot (private authorized chat), or local web review; per-cell approval / correction |
| Training | A workstation for training and evaluation; versioned model export for edge inference |
| Inventory | Stable part category IDs, storage locations and verified deposit events |

Keep motion independent from AI suggestions: a high-level classifier proposes a category; deterministic bounded motion code checks poses and executes only authorized moves. Optional cloud labeling must not expose customer images or credentials. Start with local processing and manual review if a cloud API is unavailable.

### Suggested data record

- capture ID, timestamp, sheet ID, cell number, crop file path and original photograph
- calibration version, planar dimensions with uncertainty
- proposed category, verified category, confidence, reviewer decision and notes
- physical-object identity where known, pick/placement attempt IDs, model version
- failure reason (overlap, outside cell, ambiguous type, missed grasp, dropped item)

No bot token, API key, personal photograph or client identifier belongs in the repository.

## Future: modular robotic storage

![Concept for robotic storage](docs/blueprints/03-storage.svg)

The learning arm remains at the workbench. A separate storage mechanism could move horizontally and vertically across a cabinet, then place a classified item in a numbered container. Its simplest form is a Cartesian gantry and transfer stage rather than a second full articulated arm.

- Assign each bin a stable ID and a configurable category.
- Use a handoff tray or shuttle to transfer parts between recognition and storage.
- Count an item only after a deposit is verified. Record uncertainty, jam and bin-full events; allow manual reconciliation.
- Keep the storage protocol separate from the arm protocol so a second arm or gantry can be added later without rewriting recognition.

## Roadmap

| Phase | Deliverable | Acceptance criterion (proposed) |
| --- | --- | --- |
| 0 — Camera only | Print sheet; capture and crop six test objects manually. | All six cell IDs correct and invalid overlaps rejected in a controlled test. |
| 1 — Motion | Pick isolated large test parts and place them in designated cells. | Reliable, safe supervised placement; record failures. |
| 2 — Dataset loop | Batch candidate labels and Telegram review; manual reset. | All approved examples traceable to original images; uncertain samples remain unvalidated. |
| 3 — Local vision | Train classifier/geometry baseline and evaluate held-out physical parts. | Measured performance versus baseline; abstain on low confidence. |
| 4 — Repeatable learning | Optional guarded tilting/reset platform and supervised iterative data capture. | No movement on fault, obstruction or missing confirmation. |
| 5 — Inventory | Fixed bins first; later investigate XY storage gantry and inter-station transfer. | Verified deposits reconcile with inventory counts. |

## Safety and scope

This is a supervised workshop research prototype, not a certified industrial system. Secure the mechanics, limit motion and force, physically isolate moving parts, fit an accessible emergency stop and use safe power isolation for maintenance. No unattended running until hazards are assessed and protections validated. Keep fingers clear of the gripper and use suitable ESD handling before touching electronic components. Do not mix sharp, energized, fragile or hazardous parts into initial tests.

## Project participation

Suggestions for small-part handling, calibration, repeatable dataset generation and affordable robotics are welcome through GitHub Issues. Experiments, prototypes and lessons learned will be documented here as the project develops.

**Licensing:** this public concept repository does not yet select a reuse license for original content. Linked third-party designs and software retain their own licenses; review them before modifying, distributing or using them commercially.

