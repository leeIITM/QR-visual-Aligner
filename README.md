# QR Visual Aligner

Camera-guided target matching and alignment for an ArduPilot Copter in Gazebo simulation. The mission observes a reference QR pattern, searches a simulated field, and uses camera feedback to center over the matching target.

[![Gazebo simulation thumbnail](assets/demo_thumbnail.jpg)](assets/demo.mp4)

[Watch the full SITL recording](assets/demo.mp4) · [View the animated highlight](assets/demo_highlight.gif)

## How it works

The mission detects QR corners with OpenCV, warps the quadrilateral to a canonical square, and samples a 21 × 21 binary module grid. It compares the candidate grid with the reference across four right-angle rotations. A payload match can also identify the target when decoding succeeds. During alignment the controller projects the image offset into a local position estimate and sends position setpoints through MAVLink.

```mermaid
flowchart LR
  A["Gazebo camera"] --> B["ROS 2 image topic"]
  B --> C["OpenCV QR features"]
  C --> D["Reference match and image offset"]
  D --> E["Mission and alignment logic"]
  E --> F["ArduPilot SITL via MAVLink"]
```

## Repository layout

```text
assets/                    Demo video, preview GIF, and thumbnail
scripts/                   Mission, launch helpers, and waypoint utility
src/aerothon_sim/          ROS 2 package, Gazebo world, and QR models
```

Start with [the mission script](scripts/lawnmower_qr_mission.py) and [camera debug node](src/aerothon_sim/scripts/camera_pipeline_node.py).

## Simulation setup

The intended environment uses ROS 2 Humble, Gazebo Harmonic, ArduPilot Copter SITL, ros_gz_bridge, OpenCV, NumPy, and pymavlink. Review the machine-specific paths in the [Gazebo launcher](scripts/run_sim.sh), [SITL launcher](scripts/run_sitl.sh), and [mission launcher](scripts/run_mission.sh) before running them.

Build from the workspace root with `colcon build --symlink-install`. With SITL, Gazebo, and the camera bridge running, source ROS 2 and the workspace in a separate terminal and inspect the mission options with `python3 scripts/lawnmower_qr_mission.py --help`. The default image topic is `/camera/image_raw`. The clean-machine setup was inspected from source and remains to be run.

## Evidence and scope

The checked-in recording shows a simulated mission. The similarity value measures QR pattern agreement. Quantitative alignment claims would require raw telemetry, a ground-truth target position, and repeated trials. GitHub history records the workspace import and demo documentation under the portfolio owner’s account. Individual team responsibilities await confirmation.
