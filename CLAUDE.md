# CLAUDE.md

Ground-Fusion++ (IROS 2025, arXiv 2507.08364): modular SLAM for ground robots. A LiDAR-inertial odometry (LIO) is the main
source of the pose; when it is degenerate the output switches to the visual-inertial-wheel odometry (VIO, Ground-Fusion). ROS 1 Noetic.

## Layout

- `Ground-Fusion++/lio/` (package `groundfusion2`, node `groundfusion2_eskf`): continuous-time LIO derived from CT-LIO plus the fusion.
  `src/liw/lio/lidarodom.cpp`: `checkLocalizability()` (singular values of the plane normals), switching in `ProcessMeasurements()`,
  time slices in `getMeasureMents()` (they end at image times: at least three images per LiDAR scan are needed).
- `Ground-Fusion++/vins_estimator/` (package `vins`, node `vins_node`): Ground-Fusion (ICRA 2024) with small changes.
- `Ground-Fusion++/mesh/` (package `im_mesh`): ImMesh rendering, needs an OpenGL 3.3 display.
- `Ground-Fusion++/rs_to_velodyne/`: adds ring and time to the RoboSense clouds of M2DGR-plus.
- `Ground-Fusion++/lio/launch/run_*.launch`: one launch file per dataset (M3DGR, M2DGR-plus, M2DGR, HILTI22).
- VIO configs in `Ground-Fusion++/config/realsense/`, LIO configs in `Ground-Fusion++/lio/config/`.
- `gnss_comm/`, `livox_ros_driver/`: dependencies.

Topics: `/laser_pose` is the fused output, `/orin_laser_pose` the LIO alone, `/text` the state of the switch, `<output_path>/vio.txt` the VIO.

## Docker

- `Ground-Fusion++/docker/Dockerfile` (upstream): expects a prepared folder; `docker/build_upstream.sh` prepares it and builds `groundfusion2:latest`.
- `docker/Dockerfile.demo`: headless demo on top of that image. `docker/run_demo.sh` plays the M2DGR-plus "anomaly" bag through
  `run_m2dgrp.launch`, with and without disturbed LiDAR scans, computes the ATE and prints the result of each criterion (C1, C2); the exit code covers C1 only, `STRICT=1` both.
- `docker/run_mesh.sh`: fusion plus the mesh node in a virtual display with software OpenGL; saves screenshots.
- `docker/run_lio_only.sh`: the LIO alone on an M2DGR bag with LiDAR and IMU, with grey images as time trigger.

```bash
JOBS=4 ./docker/build_upstream.sh
docker build -f docker/Dockerfile.demo -t ground-fusion2:demo docker
docker run --rm -v <data>:/data:ro ground-fusion2:demo
```
