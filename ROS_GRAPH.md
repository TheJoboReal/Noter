# ROS 2 Graph — ARES nest-targeting system

Generated from source on branch `hud_playground`. Two ROS 2 machines talk over the
drone Wi-Fi (DDS): a **ground-station laptop** (package `nest_targeting`) and a
**Raspberry Pi** on the drone (packages `payload_pi` + `range_finder`).

**How to read the arrows:** every arrow points in the direction of *data flow* —
`publisher → topic → subscriber`. A node with an arrow *into* a topic publishes it;
an arrow *out of* a topic to a node means that node subscribes. Dashed arrows are
service calls / out-of-repo consumers.

> Topic names are shown in absolute form (`/nest/roi`). Source files sometimes omit
> the leading `/` (e.g. `"nest/roi"`); in the default namespace ROS resolves these to
> the same absolute topic, so they are normalized here.

## Diagram

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 28, 'rankSpacing': 55, 'curve': 'basis'}}}%%
flowchart LR
  %% ---------- Ground station laptop ----------
  subgraph GS["Ground station laptop — package: nest_targeting"]
    cam_g["/nest_camera"]
    trk["/nest_tracker"]
    ctr["/nest_centering"]
    gctrl["/nest_gimbal_controller"]
    pctrl["/nest_pump_controller"]
    log["/nest_encoder_logger"]
    gui["/nest_gui"]
  end

  %% ---------- Raspberry Pi on the drone ----------
  subgraph PI["Raspberry Pi (drone) — payload_pi + range_finder"]
    cam_p["/camera_publisher"]
    gim["/gimbal"]
    pump["/pump_motor"]
    rng["/range_finder"]
  end

  ext["External mission script<br/>(drone autonomy)"]

  %% ---------- Topics ----------
  T_comp(["/camera/image/compressed<br/>CompressedImage"])
  T_img(["/nest/image<br/>Image"])
  T_roi(["/nest/roi<br/>Float32MultiArray"])
  T_sel(["/nest/select_roi<br/>Float32MultiArray"])
  T_err(["/nest/error<br/>Float32MultiArray"])
  T_track(["/nest/tracking<br/>Bool"])
  T_tstate(["/nest/tracker_state<br/>String"])
  T_pumprq(["/nest/pump_request<br/>Bool"])
  T_homereq(["/nest/home_request<br/>Bool"])
  T_cmdrel(["/gimbal/cmd_rel_deg<br/>JointState"])
  T_state(["/gimbal/state<br/>JointState"])
  T_goal(["/gimbal/goal<br/>JointState"])
  T_pumpcmd(["/pump_motor/cmd<br/>Bool"])
  T_range(["/range_finder/distance<br/>Int32"])
  T_offb(["/offboard/start<br/>Bool"])

  %% ---------- Video pipeline ----------
  cam_p --> T_comp
  T_comp --> cam_g
  T_comp --> gui
  cam_g --> T_img
  T_img --> trk

  %% ---------- Tracking / ROI ----------
  trk --> T_roi
  T_roi --> ctr
  T_roi --> gui
  gui --> T_sel
  T_sel --> trk

  %% ---------- Tracking status ----------
  trk --> T_track
  T_track --> gctrl
  T_track --> pctrl
  T_track --> gui
  trk --> T_tstate
  T_tstate --> gui

  %% ---------- Centering ----------
  ctr --> T_err
  T_err --> gctrl
  T_err --> log
  T_err --> gui

  %% ---------- Pump control ----------
  trk --> T_pumprq
  gui --> T_pumprq
  T_pumprq --> pctrl
  pctrl --> T_pumpcmd
  T_pumpcmd --> pump
  T_pumpcmd --> gui

  %% ---------- Home request ----------
  trk --> T_homereq
  gui --> T_homereq
  T_homereq --> trk
  T_homereq --> gctrl

  %% ---------- Gimbal control ----------
  gctrl --> T_cmdrel
  T_cmdrel --> gim
  T_cmdrel --> log
  gim --> T_state
  gim --> T_goal
  T_state --> gctrl
  T_state --> log
  T_state --> gui
  T_goal --> gctrl
  T_goal --> log
  gctrl -. "service /gimbal/home (Trigger)" .-> gim

  %% ---------- Range finder ----------
  rng --> T_range
  T_range --> gui

  %% ---------- Offboard (no in-repo consumer) ----------
  gui --> T_offb
  T_offb -.-> ext

  classDef extnode stroke-dasharray: 6 4;
  class ext extnode;
```

## Node reference

### Ground station (`nest_targeting`, launched by `launch/nest_targeting.launch.py`)

| Node | Source | Publishes | Subscribes | Service |
|---|---|---|---|---|
| `/nest_camera` | `nest_targeting/camera_node.py` | `/nest/image` (Image, bgr8) | `/camera/image/compressed` (CompressedImage) | — |
| `/nest_tracker` | `nest_targeting/tracker_node.py` | `/nest/roi`, `/nest/tracking`, `/nest/tracker_state`, `/nest/pump_request`, `/nest/home_request` | `/nest/image`, `/nest/select_roi`, `/nest/home_request` | — |
| `/nest_centering` | `nest_targeting/centering_node.py` | `/nest/error` | `/nest/roi` | — |
| `/nest_gimbal_controller` | `nest_targeting/gimbal_node.py` | `/gimbal/cmd_rel_deg` (JointState) | `/nest/error`, `/nest/tracking`, `/nest/home_request`, `/gimbal/state`, `/gimbal/goal` | **client** of `/gimbal/home` (Trigger) |
| `/nest_pump_controller` | `nest_targeting/pump_node.py` | `/pump_motor/cmd` (Bool) | `/nest/tracking`, `/nest/pump_request` | — |
| `/nest_encoder_logger` | `nest_targeting/logger_node.py` | — (writes CSV) | `/gimbal/state`, `/gimbal/goal`, `/gimbal/cmd_rel_deg`, `/nest/error` | — |
| `/nest_gui` | `nest_targeting/gui_node.py` | `/nest/select_roi`, `/nest/pump_request`, `/nest/home_request`, `/offboard/start` | `/camera/image/compressed`, `/range_finder/distance`, `/nest/roi`, `/nest/error`, `/nest/tracking`, `/nest/tracker_state`, `/gimbal/state`, `/pump_motor/cmd` | — |

### Raspberry Pi (`payload_pi` + `range_finder`, launched by `payload_pi/launch/pi_payload.launch.py`)

| Node | Source | Publishes | Subscribes | Service |
|---|---|---|---|---|
| `/camera_publisher` | `payload_pi/camera_node.py` | `/camera/image/compressed` (CompressedImage) | — | — |
| `/gimbal` | `payload_pi/gimbal_node.py` | `/gimbal/state`, `/gimbal/goal` (JointState) | `/gimbal/cmd_rel_deg` (JointState) | **server** of `/gimbal/home` (Trigger) |
| `/pump_motor` | `payload_pi/pump_node.py` | — (drives GPIO) | `/pump_motor/cmd` (Bool) | — |
| `/range_finder` | `range_finder/src/range_finder.py` | `/range_finder/distance` (Int32, mm) | — | — |

## Topic reference

| Topic | Type | Publisher(s) | Subscriber(s) | QoS (publisher) |
|---|---|---|---|---|
| `/camera/image/compressed` | sensor_msgs/CompressedImage | `/camera_publisher` | `/nest_camera`, `/nest_gui` | best-effort, depth 1 |
| `/nest/image` | sensor_msgs/Image | `/nest_camera` | `/nest_tracker` | best-effort, depth 1 |
| `/nest/roi` | std_msgs/Float32MultiArray `[x,y,w,h,img_w,img_h]` | `/nest_tracker` | `/nest_centering`, `/nest_gui` | best-effort, depth 1 |
| `/nest/select_roi` | std_msgs/Float32MultiArray `[x,y,w,h]` (0..1) | `/nest_gui` | `/nest_tracker` | reliable, depth 10 |
| `/nest/error` | std_msgs/Float32MultiArray `[ex,ey,norm_x,norm_y]` | `/nest_centering` | `/nest_gimbal_controller`, `/nest_encoder_logger`, `/nest_gui` | best-effort, depth 1 |
| `/nest/tracking` | std_msgs/Bool | `/nest_tracker` | `/nest_gimbal_controller`, `/nest_pump_controller`, `/nest_gui` | reliable, depth 10 |
| `/nest/tracker_state` | std_msgs/String | `/nest_tracker` | `/nest_gui` | reliable, depth 10 |
| `/nest/pump_request` | std_msgs/Bool | `/nest_tracker`, `/nest_gui` | `/nest_pump_controller` | reliable, depth 10 |
| `/nest/home_request` | std_msgs/Bool | `/nest_tracker`, `/nest_gui` | `/nest_tracker`, `/nest_gimbal_controller` | reliable, depth 10 |
| `/gimbal/cmd_rel_deg` | sensor_msgs/JointState | `/nest_gimbal_controller` | `/gimbal`, `/nest_encoder_logger` | best-effort, depth 1 |
| `/gimbal/state` | sensor_msgs/JointState | `/gimbal` | `/nest_gimbal_controller`, `/nest_encoder_logger`, `/nest_gui` | best-effort, depth 1 |
| `/gimbal/goal` | sensor_msgs/JointState | `/gimbal` | `/nest_gimbal_controller`, `/nest_encoder_logger` | best-effort, depth 1 |
| `/pump_motor/cmd` | std_msgs/Bool | `/nest_pump_controller` | `/pump_motor`, `/nest_gui` | reliable, depth 10 |
| `/range_finder/distance` | std_msgs/Int32 | `/range_finder` | `/nest_gui` | reliable, depth 10 |
| `/offboard/start` | std_msgs/Bool | `/nest_gui` | *(none in this repo — external mission script)* | reliable, depth 10 |
| `/gimbal/home` | std_srvs/Trigger (service) | — | `/gimbal` serves, `/nest_gimbal_controller` calls | n/a |

## Notes

- **`/offboard/start` is orphaned on this branch.** The old `off_board_node` (which
  consumed it and drove `/mavros/setpoint_position/local`) was removed. `/nest_gui`
  still publishes `/offboard/start` (`offboard_start_topic` param) to start/stop an
  **external** mission script; there is no subscriber checked into this repo.
- **`/nest/home_request` is looped.** `/nest_tracker` publishes it *and* subscribes to
  it (to reset its tracker state when a home is requested). `/nest_gui` also publishes
  it. `/nest_gimbal_controller` subscribes and, on `true`, calls the `/gimbal/home`
  service.
- **QoS.** Video/geometry/joint topics use `SENSOR_QOS`/`LIVE_QOS`
  (`BEST_EFFORT`, `KEEP_LAST`, depth 1 — see `nest_targeting/common.py` and
  `payload_pi/qos.py`). Bool control topics use the default reliable profile (depth 10).
  `/range_finder/distance` is published reliable but subscribed best-effort by the GUI
  (compatible: reliable pub satisfies best-effort sub).
- **Non-ROS side channels of `/nest_gui`:** it also runs an HTTP server (default
  `127.0.0.1:8080`, `gui/index.html`, MJPEG `/stream.mjpg`, SSE `/events`) and controls
  the Pi's nodes over **SSH** (`/api/pi` → `ssh <pi>` start/stop of
  `camera_publisher`, `gimbal`, `pump_motor`, `range_finder`). These are not ROS topics.
- **`/nest_encoder_logger`** is a pure sink: it subscribes to gimbal telemetry and
  writes a CSV (`~/.ros/nest_targeting_logs`), publishing nothing.