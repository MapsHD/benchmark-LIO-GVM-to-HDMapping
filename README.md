## Hint

Please change branch to [Bunker-DVI-Dataset-reg-1](https://github.com/MapsHD/benchmark-LIO-GVM-to-HDMapping/tree/Bunker-DVI-Dataset-reg-1) for quick experiment.


# benchmark-LIO-GVM-to-HDMapping

Runs [LIO-GVM](https://github.com/Ji1Xingyu/lio_gvm) on a ROS 1 bag and converts
the output to an [HDMapping](https://github.com/MapsHD/HDMapping) session.

## Prerequisites

- Docker
- A ROS 1 bag file with a LiDAR topic and a `sensor_msgs/Imu` topic. The LiDAR
  message depends on `lidar_type` in the parameter file:

| `lidar_type` | LiDAR message |
|--------------|---------------|
| `1` (Livox) | `livox_ros_driver/CustomMsg` |
| `2` (Velodyne), `3` (Ouster) | `sensor_msgs/PointCloud2` |

The default parameter file (`mid360.yaml`) expects a Livox Mid-360 bag with
`/livox/lidar` (`livox_ros_driver/CustomMsg`) and `/livox/imu`.

## Step 1 — Clone with submodules

```bash
git clone https://github.com/MapsHD/benchmark-LIO-GVM-to-HDMapping.git --recursive -b Bunker-DVI-Dataset-reg-1
cd benchmark-LIO-GVM-to-HDMapping
```

If you cloned without `--recursive`, run `git submodule update --init --recursive`
(LIO-GVM itself contains the `ikd-Tree` submodule).

## Step 2 — Build the Docker image

```bash
docker build -t lio-gvm_noetic .
```

This installs:
- Ubuntu 20.04 + ROS 1 Noetic, PCL, OpenCV, Ceres, Eigen, TBB
- Livox-SDK and `livox_ros_driver` (Livox message types)
- catkin workspace with `lio_gvm` (from the `src/lio_gvm` submodule),
  the benchmark parameter and launch files from `patches/`, and `lio-gvm-to-hdmapping`

## Step 3 — Run the pipeline

```bash
chmod +x docker_session_run-ros1-lio-gvm.sh
./docker_session_run-ros1-lio-gvm.sh /path/to/input.bag /path/to/output/dir
```

With no arguments, a GUI file selector is used (requires `zenity`).

To use your own sensor, copy `patches/config/mid360.yaml`, set its topics,
`lidar_type`, `scan_line` and extrinsics (`extrinsic_T`, `extrinsic_R`), point a
launch file in `patches/launch/` to it and rebuild the image.

**What happens:**

The script opens a Docker container with a tmux session containing three panes
on window 0 and a `control` window:

| Pane | Role |
|------|------|
| 0 | `roslaunch lio_gvm mapping_mid360.launch rviz:=true use_sim_time:=true` — LIO-GVM and RViz |
| 1 | `rosbag record /cloud_registered /Odometry` |
| 2 | `rosbag play <bag> --clock` — plays your bag |

When playback finishes, the control window stops the recorder and kills all
nodes. A second Docker run then converts the recorded bag
(`recorded-lio-gvm.bag`) into the HDMapping session format.

## Step 4 — Open in HDMapping

Output files appear in `<output_dir>/output_hdmapping-lio-gvm/`:

```
lio_initial_poses.reg
poses.reg
scan_lio_0.laz
...
session.json
trajectory_lio_0.csv
...
```

Open `session.json` with the
[multi_view_tls_registration_step_2](https://github.com/MapsHD/HDMapping)
application.

## Notes on LIO-GVM

The benchmark records:

| Topic | Type | Meaning |
|-------|------|---------|
| `/Odometry` | `nav_msgs/Odometry` | the IMU body pose in the world frame |
| `/cloud_registered` | `sensor_msgs/PointCloud2` | the points of each scan in the world frame |


**Changes to LIO-GVM:** none in the source code. The benchmark only adds a
parameter file (`patches/config/mid360.yaml`) and a launch file
(`patches/launch/mapping_mid360.launch`), copied into the `lio_gvm` package
during `docker build`.
