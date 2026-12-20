# emu UGV repository

ROS 2 Foxy stack and embedded firmware for emu, a two-wheeled self-balancing UGV. Target is Jetson AGX Xavier / Ubuntu 20.04; the development host uses the `emu-dev` container.

## Workspaces and builds

- Main workspace: host `~/Projects/emu_ws`, container
  `/workspaces/emu_ws`.
- External ROS workspace: host `~/ros2_ws`, container `/workspaces/ros2_ws`.
  Treat both as one development area when diagnosing cross-package behavior.
- Do **not** build Foxy on the Ubuntu 22.04 host. Build in
  `emu-dev`, preferably package-by-package as UID/GID `1000:1000`.
- Build `ros2_ws` after sourcing only `/opt/ros/foxy/setup.bash`.
- Build `emu_ws` after sourcing `/opt/ros/foxy/setup.bash`, then
  `/workspaces/ros2_ws/install/setup.bash` when present; do not source the
  main workspace overlay before its build.
- At runtime source overlays in that same order. Prefer `HOME=/home/developer`
  (legacy images may require `HOME=/tmp`).
- Embedded firmware is maintained under `firmware/`. Build firmware using
  a dedicated embedded development environment on the host, separate from
  the ROS 2 Foxy container.

## Hardware and control architecture

- Jetson: perception, localization, planning, and position/velocity reference
  generation.
- MCU candidate: M5Stack AtomS3R or AtomS3R-Ext with Atomic CAN Base.
- Motors: Xiaomi CyberGear x2.
- IMU: BMI270 and BMM150.
- Motor communication: Classical CAN, 1 Mbps.
- Jetson-MCU communication: USB, protocol TBD.
- The MCU is responsible for IMU acquisition, attitude estimation, motor
  communication, pitch stabilization, low-level vehicle control, and
  fault handling.
- Cascaded control and LQR are candidate control methods. The detailed
  allocation of control functions between Jetson and MCU is TBD.
- The target control frequency is 200 Hz, with 500 Hz as the preferred goal.
- Keep the stabilization loop independent of Jetson communication timing.
- Evaluate actual control frequency, timing jitter, deadline misses,
  sensor data freshness, CAN response latency, and communication failures.
  Distinguish measured performance from estimated performance.

## Compatibility and dependencies

- Preserve ROS 2 Foxy compatibility and existing public ROS interfaces
  (topics, frames, message types, QoS, parameters, and launch interfaces)
  unless the task explicitly requires a change.
- Do not edit `/opt/ros/foxy` permanently. When an installed dependency needs a
  fix, use its source under `~/ros2_ws/src` and overlay-build it.
- Before editing packages under `~/ros2_ws/src`, inspect their status, branch,
  and remote; preserve unrelated changes.
- Do not modify the Patasmonkey workspace or shared dependencies without
  explicit approval.

## Code and change discipline

- Inspect git status before editing; keep changes minimal and task-focused;
  never discard unrelated user changes. Inspect the diff and run proportional
  builds/tests after editing when practical.
- Add deliberate, useful comments to new or materially changed code. Explain
  both non-obvious intent and the actual processing flow: inputs/units,
  filtering, coordinate transforms, intermediate values, branch/timeout
  conditions, and state updates. Also document algorithm assumptions,
  parameter/threshold semantics, data ownership or real-time performance
  choices, and safety-relevant behavior. Use module/class/function docstrings
  where they clarify an API or processing stage.
- README、docstring、コードコメントは日本語で記述する。ROS名、API名、変数名、
  数式、一般に定着した技術用語は英語表記を保ってよい。
- Do not add comments that merely restate obvious syntax. Keep comments current
  when changing behavior; code and comments must agree.
- Report modified files plus relevant build/test results.

## Hardware and Jetson access

- Never execute commands that can move the vehicle without explicit approval:
  non-zero velocity commands, motor actuation, CyberGear enable or calibration,
  stabilization control activation, autonomous motion, or any motion-capable
  calibration. Read-only diagnostics, logs, builds, and non-actuating ROS
  inspection are allowed.
- Perform initial stabilization tests with appropriate mechanical restraints
  and emergency stop provisions.
- Distinguish upper-level communication loss from IMU or motor communication
  failures when designing fault handling. Do not assume that disabling motors
  is always a safe response for a self-balancing vehicle.
- The Jetson SSH alias is TBD. Do not request, print, store, or alter SSH
  passwords or private keys.
- For a long-running ROS launch or rosbag recorder over SSH, keep the control
  session open until the remote launch and recorder have exited. Stop them with
  SIGINT on the remote process, wait for shutdown, and do not use local SSH
  session termination, broad `pkill`, or SIGKILL as the normal stop method.
- Before treating a recorded bag as complete, verify the recorder is stopped,
  `metadata.yaml` exists, and `ros2 bag info <bag-directory>` succeeds. For a
  detached launch, retain its exact remote PID and stop only that process tree.

## Session records

Group conversation records and reports by the exact session title by default.
Use stable topic folders for ongoing workstreams. Use:

- `notes/codex_sessions/<topic>/YYYYMMDD_HHMMSS_<brief-description>.md`
- `notes/reports/<topic>/<report-name>.md`

対話ログ用に `notes/sessions/` は作成しない。

Keep report figures and other required assets beside their report. Do not mix
records or reports from different sessions. These records, reports, and their
assets are local-only; do not add them to Git or publish them. For each completed
user request, when using a conversational coding assistant, save one record named:

    YYYYMMDD_HHMMSS_<brief-description>.md

Use the local creation time, including seconds, in the filename. If multiple
records are created within the same second, add a distinguishing suffix.

レポートの日時付きディレクトリ名も `YYYYMMDD_HHMMSS` とする。日時付き
ディレクトリがない場合はレポートファイル名に秒まで含める。閲覧用レポート・
対話ログはメインworkspaceの `~/Projects/emu_ws/notes` に保存する。

Include only the relevant user prompt(s), verbatim, and the exact final
response. Do not include internal reasoning or raw tool output; do not create a
record for an aborted request with no final response.

## Documentation

For Japanese documentation, reports, README files, and code comments:

- Follow the `technical-writing-ja` skill when available.
- Read `docs/writing/TERMINOLOGY.md` before writing.
- Follow `docs/writing/EXAMPLES.md` when available.
- Keep terminology consistent across packages and documents.
- Verify documentation against actual implementation and test results.
