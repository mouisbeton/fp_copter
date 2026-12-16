# Commands, in order

Each in its own terminal, with the workspace sourced. GPS off, flying on ORB-SLAM3.

**1. Gazebo, bridge, MAVROS** (`gui:=false` for no Gazebo window)

```bash
ros2 launch mabur sim.launch.py
```

**2. ArduPilot SITL** (opens its own window)

```bash
ros2 launch mabur sitl.launch.py
```

**3. ORB-SLAM3 and SLAM pose to ArduPilot** (drone on the pad; wait for `EKF origin set` and `Receiving poses`)

```bash
ros2 launch mabur slam.launch.py
```

**4. 2D grid and RViz**

```bash
ros2 launch mabur viz.launch.py
```

**5. Tag detection and counting** (Ctrl+C after landing prints the inventory)

```bash
ros2 launch ndelok ndelok.launch.py
```

**6. Mission** (last: it takes off immediately)

```bash
ros2 run mabur mission --ros-args -p waypoints_file:=waypoints_V2.yaml
```

**Emergency landing:** type `mode land` in the SITL window.

**GPS on:** add `gps:=true` to both 2 and 3.

## Without the launch files

The same, one node per terminal:

**1. Gazebo**

```bash
gz sim -r warehouse.sdf
```

**2. ArduPilot SITL** (for GPS on, leave out the `iris_oakd_nogps.parm` line)

```bash
SIM=$(realpath $(ros2 pkg prefix mabur)/../../sim)
cd ~/ardupilot && sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON --console --map -w \
  --add-param-file=$SIM/config/iris_oakd.parm \
  --add-param-file=$SIM/config/iris_oakd_nogps.parm
```

**3. Bridge**

```bash
ros2 run ros_gz_bridge parameter_bridge \
  /oakd/left/image_raw@sensor_msgs/msg/Image[gz.msgs.Image \
  /oakd/right/image_raw@sensor_msgs/msg/Image[gz.msgs.Image \
  /oakd/rgb/image_raw@sensor_msgs/msg/Image[gz.msgs.Image \
  /oakd/rgb/camera_info@sensor_msgs/msg/CameraInfo[gz.msgs.CameraInfo \
  /clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock
```

**4. MAVROS**

```bash
ros2 launch mavros apm.launch fcu_url:=udp://:14550@ namespace:=mavros
```

**5. ORB-SLAM3** (drone on the pad)

```bash
ros2 run orbslam3 stereo ~/ORB_SLAM3/Vocabulary/ORBvoc.txt \
  $(ros2 pkg prefix mabur)/share/mabur/config/orbslam3_stereo.yaml false \
  --ros-args -r camera/left:=/oakd/left/image_raw -r camera/right:=/oakd/right/image_raw
```

**6. SLAM pose to ArduPilot** (wait for `EKF origin set`; for GPS on, use `send_to_mavros:=false`)

```bash
ros2 run mabur slam_to_mavros --ros-args -p send_to_mavros:=true
```

**7. 2D grid**

```bash
ros2 run mabur grid_map
```

**8. RViz**

```bash
rviz2 -d $(ros2 pkg prefix mabur)/share/mabur/config/mabur.rviz
```

**9. Tag detection and counting** (Ctrl+C after landing prints the inventory)

```bash
ros2 launch ndelok ndelok.launch.py \
  inventory_file:=$(realpath $(ros2 pkg prefix mabur)/../../sim)/config/inventory.yaml
```

**10. Mission** (last: it takes off immediately)

```bash
ros2 run mabur mission --ros-args -p waypoints_file:=waypoints_V2.yaml
```
