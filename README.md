# ORB-SLAM Warehouse Copter

Robotics final project: an indoor quadcopter in Gazebo that flies **without GPS**,
using **ORB-SLAM3 stereo** on a simulated **OAK-D Lite**. It flies a route past two
warehouse racks and counts the stock with **ArUco tags**.

- **Simulator:** Gazebo Harmonic, Depot warehouse world
- **Flight controller:** ArduPilot SITL (ArduCopter), iris quadcopter
- **Localization:** ORB-SLAM3 stereo, fed to ArduPilot's EKF3 through MAVROS in place of GPS
- **Platform:** Ubuntu 22.04, ROS 2 Humble

## Mission

1. Take off from the pad. ORB-SLAM3 starts with the pad as its origin.
2. Fly a fixed route through the aisle between the **barrel rack** and the **box rack**,
   scanning each rack at two heights.
3. Detect the ArUco tags on the racks. Each tag ID maps to an item type and quantity,
   and the count is compared with the true inventory.
4. Return to the pad and land. Loop closure corrects drift when the drone sees the
   start again.

ORB-SLAM3 maps the warehouse during the same flight, and its pose replaces GPS.

```
Gazebo ──ros_gz_bridge──► /oakd/left, /oakd/right ──► ORB-SLAM3 (stereo) ──► camera pose
                                    │                                              │
                                    └──► tag counter (ndelok)               slam_to_mavros
                                                                                   │
mission (mabur) ──setpoints──► MAVROS ◄────────── /mavros/vision_pose/pose ◄───────┘
                                 │
                           ArduPilot SITL (EKF3) ◄──► Gazebo (ardupilot_gazebo plugin)
```

## Plan and status

| Step | Status |
|---|---|
| World, iris + OAK-D Lite model, stereo cameras | ✅ done |
| ORB-SLAM3 built and tracking in the sim | ✅ done |
| Roll oscillation fixed (`sim/config/iris_oakd.parm`) | ✅ done |
| ArUco tags on the racks (`sim/models/aruco_tag_*`, true inventory in `sim/config/inventory.yaml`) | ✅ done |
| ORB-SLAM3 publishes tracking state, camera pose and map points | ✅ done |
| Drone pose and TF from the SLAM pose (`mabur`: `slam_to_mavros`) | ✅ done |
| 1. Test flight: check SLAM accuracy against Gazebo ground truth (see Checking accuracy) | ⬜ next |
| 2. Waypoint mission with GPS on (`mabur`: MAVROS + mission node + waypoints) | ⬜ |
| 3. GPS off: SLAM pose to ArduPilot's EKF3 through MAVROS, same mission | ⬜ |
| 4. Tag detection and counting (`ndelok`) | ⬜ in progress (in parallel) |
| 5. Optional: dense 3D map (OctoMap), path planning (Nav2 planner) | ⬜ |

## Repositories

This repo is the **workspace**: README and simulation assets. Each package has its own
repo, included under `src/` as a git submodule.

| Repo | Contents |
|---|---|
| this repo | `sim/` (world, models, ArduPilot params), `src/` (submodules) |
| [ORB_SLAM3_ROS2](https://github.com/mouisbeton/ORB_SLAM3_ROS2) (`humble`) | fork of zang09/ORB_SLAM3_ROS2: the ORB-SLAM3 ROS 2 node, with our fixes |
| [mabur](https://github.com/mouisbeton/mabur) | SLAM-to-MAVROS bridge, waypoint mission, configs (incl. the ORB-SLAM3 camera config) |
| [ndelok](https://github.com/mouisbeton/ndelok) | ArUco tag detection and inventory counting |
| [ORB_SLAM3](https://github.com/mouisbeton/ORB_SLAM3) | fork of UZ-SLAMLab/ORB_SLAM3 with our fixes. Built in `~/ORB_SLAM3`, **outside** the workspace |

```
fp_copter/
├── README.md
├── sim/
│   ├── worlds/warehouse.sdf          Depot + iris_oakd
│   ├── models/iris_oakd/             iris + OAK-D Lite + ArduPilot plugin
│   ├── models/oakd_lite_stereo/      OAK-D Lite: left/right mono + rgb cameras
│   └── config/iris_oakd.parm         extra ArduPilot params
└── src/                              submodules
    ├── orbslam3_ros2/                ORB_SLAM3_ROS2, humble
    ├── mabur/
    └── ndelok/
```

## Setup (once per laptop)

### 0. Prerequisites

- ROS 2 Humble, Gazebo Harmonic and the Harmonic ROS bridge:
  `sudo apt install ros-humble-ros-gzharmonic`
- MAVROS: `sudo apt install ros-humble-mavros ros-humble-mavros-extras`, then
  `sudo /opt/ros/humble/lib/mavros/install_geographiclib_datasets.sh`
- ArduPilot SITL (`~/ardupilot`) and the
  [ardupilot_gazebo](https://github.com/ArduPilot/ardupilot_gazebo) plugin, set up as in
  their READMEs, so `GZ_SIM_SYSTEM_PLUGIN_PATH` and `GZ_SIM_RESOURCE_PATH` point at it
- Build tools: `sudo apt install libeigen3-dev libboost-serialization-dev libssl-dev libopencv-dev python3-scipy`

### 1. Pangolin v0.8 (ORB-SLAM3's viewer)

```bash
cd ~ && git clone -b v0.8 https://github.com/stevenlovegrove/Pangolin.git && cd Pangolin
./scripts/install_prerequisites.sh required
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_PANGOLIN_PYTHON=OFF -DBUILD_EXAMPLES=OFF -DBUILD_TOOLS=OFF
cmake --build build -j6
sudo cmake --install build
```

### 2. ORB-SLAM3 (our fork, in `~/ORB_SLAM3`)

```bash
cd ~ && git clone https://github.com/mouisbeton/ORB_SLAM3.git && cd ORB_SLAM3
cmake -S Thirdparty/DBoW2 -B Thirdparty/DBoW2/build -DCMAKE_BUILD_TYPE=Release && cmake --build Thirdparty/DBoW2/build -j6
cmake -S Thirdparty/g2o   -B Thirdparty/g2o/build   -DCMAKE_BUILD_TYPE=Release && cmake --build Thirdparty/g2o/build -j6
cmake -S Thirdparty/Sophus -B Thirdparty/Sophus/build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF -DBUILD_EXAMPLES=OFF
sudo cmake --install Thirdparty/Sophus/build
(cd Vocabulary && tar -xf ORBvoc.txt.tar.gz)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j6
```

Use `-j6` or less: ORB-SLAM3's `build.sh` runs `make -j` without a limit, which can run
out of memory on a laptop.

### 3. Workspace

```bash
git clone --recurse-submodules https://github.com/mouisbeton/fp_copter.git ~/fp_copter
cd ~/fp_copter
colcon build --symlink-install
```

If you cloned without `--recurse-submodules`, run `git submodule update --init` to fetch
the packages.

The ORB-SLAM3 node looks for the library in `~/ORB_SLAM3`. If yours is elsewhere, set
`ORB_SLAM3_ROOT_DIR` before building.

### 4. Make the world and models findable

Add to `~/.bashrc` (after the ardupilot_gazebo lines):

```bash
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:$HOME/fp_copter/sim/models:$HOME/fp_copter/sim/worlds
```

`iris_oakd` includes `iris_with_standoffs` from ardupilot_gazebo, so ardupilot_gazebo's
models must be on the path too.

### Working with the submodules

Each package in `src/` is its own git repo. `fp_copter` records one commit of each.

```bash
# Get the latest version of every package
git pull && git submodule update --remote

# Before editing a package: switch from the recorded commit to its branch
cd src/mabur && git checkout main            # orbslam3_ros2: git checkout humble

# After pushing a package change: record the new commit in fp_copter
cd ~/fp_copter && git add src/mabur && git commit -m "Update mabur" && git push
```

## Running

Each in its own terminal:

```bash
# 1. Gazebo
gz sim -v4 -r warehouse.sdf

# 2. ArduPilot SITL, with our params
sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON --console --map \
  --add-param-file=$HOME/fp_copter/sim/config/iris_oakd.parm

# 3. Stereo images Gazebo -> ROS 2
ros2 run ros_gz_bridge parameter_bridge \
  /oakd/left/image_raw@sensor_msgs/msg/Image[gz.msgs.Image \
  /oakd/right/image_raw@sensor_msgs/msg/Image[gz.msgs.Image

# 4. ORB-SLAM3 stereo ('false' = images are already rectified)
source ~/fp_copter/install/setup.bash
ros2 run orbslam3 stereo ~/ORB_SLAM3/Vocabulary/ORBvoc.txt \
  $(ros2 pkg prefix mabur)/share/mabur/config/orbslam3_stereo.yaml false \
  --ros-args -r camera/left:=/oakd/left/image_raw -r camera/right:=/oakd/right/image_raw
```

ORB-SLAM3 takes 10-30 s to load its vocabulary, then opens the Current Frame and map
viewer windows. To fly, type in the MAVProxy console:

```
mode guided
arm throttle
takeoff 2
```

Then right-click the MAVProxy map and choose **Fly To**. Fly slowly.

ORB-SLAM3 publishes:

| Topic | Type | When |
|---|---|---|
| `/orb_slam3/tracking_state` | `std_msgs/String` | every image pair: `OK`, `NOT_INITIALIZED`, `RECENTLY_LOST`, `LOST`, … |
| `/orb_slam3/camera_pose` | `geometry_msgs/PoseStamped` | every image pair while tracking is `OK`: left camera pose |
| `/orb_slam3/map_points` | `sensor_msgs/PointCloud2` | once per second, while something subscribes: all map points |

Pose and map points are in frame `orb_map`: the left camera's optical frame (x right,
y down, z forward) at the first tracked image.

To turn the camera pose into the drone's pose, run in another terminal:

```bash
ros2 run mabur slam_to_mavros
```

It publishes `/mabur/slam_pose` and `/mabur/slam_path`: the drone body (`base_link`, x
forward, y left, z up) in frame `map`, whose origin is the drone's take-off spot and heading.
It also publishes the TF frames `map -> base_link`, `map -> orb_map` and
`base_link -> oakd_*_optical_frame`. In RViz, set the fixed frame to `map` and add TF,
Path (`/mabur/slam_path`) and PointCloud2 (`/orb_slam3/map_points`).

### Checking accuracy

Gazebo publishes the drone's true pose on the Gazebo topic `/model/iris_oakd/ground_truth`.
Hover the drone and compare it with the SLAM pose:

```bash
gz topic -e -n 1 -t /model/iris_oakd/ground_truth     # true pose, Gazebo world frame
ros2 topic echo --once /mabur/slam_pose               # SLAM pose, map frame
```

The `map` frame starts at the take-off spot and the drone starts facing +x, so the SLAM
position should be the true position minus the take-off position. Read the take-off
position from the ground truth once the drone rests on the pad, before taking off
(about `-6 0 0.2`). Example: start `(-6.0, 0.0, 0.2)`, now `(-2.0, 0.5, 2.2)`, so the SLAM
pose should read about `(4.0, 0.5, 2.0)`.

Compare while hovering: the two readings are taken at slightly different moments.

## Notes

- **Real-time factor:** with SITL disconnected, Gazebo runs at about 40-50% (the ArduPilot
  plugin waits for SITL every step). Once SITL connects it runs at its pace. Camera
  rendering also slows it on weaker GPUs. Everything runs on sim time, so a low RTF makes
  a flight slower but doesn't change the result.
- **Roll gains:** the iris has about half the roll inertia of its pitch inertia, so the
  default rate gains made it oscillate in roll (±0.5°) and shook the camera.
  `iris_oakd.parm` lowers them (roll now ±0.06°).
- **Simulated camera:** OAK-D Lite left/right mono 640×480 @ 30 Hz, HFOV 73°, baseline
  75 mm, no distortion (fx = fy = 432.5, cx = 320, cy = 240); rgb 640×360 @ 15 Hz.
  Mounted 0.11 m forward and 0.02 m below the iris base, facing forward.
- **ORB-SLAM3 fixes (our fork):** C++14 instead of C++11, `-march=native` removed (it can
  cause crashes when libraries are built with different flags), and a crash in
  `Settings.cc` when printing settings for rectified stereo configs. Added
  `System::GetAllMapPoints()` so the map can be published to ROS.
- **ORB-SLAM3_ROS2 changes (our fork):** stereo and RGB-D nodes deleted themselves at startup
  (`shared_ptr(this)` passed to message_filters), the library path is taken from `$HOME`,
  and the installed nodes keep the paths to ORB-SLAM3 and Pangolin. The stereo node
  publishes the tracking state, camera pose and map points (see Running).

## Credits and licenses

- **Depot** world model: OpenRobotics, Gazebo Fuel, CC-BY 4.0 (loaded from Fuel at startup)
- **OAK-D Lite mesh:** Rudis Laboratories, BSD-3-Clause (`sim/models/oakd_lite_stereo/LICENSE`)
- **iris_oakd** ArduPilot plugin configuration: from
  [ArduPilot/ardupilot_gazebo](https://github.com/ArduPilot/ardupilot_gazebo), LGPL-3.0
- **ORB-SLAM3:** UZ-SLAMLab, GPL-3.0
- **ORB_SLAM3_ROS2:** zang09
