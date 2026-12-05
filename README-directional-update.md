# ROG-Map directional update patch

Overlay these files onto a separate SUPER source checkout. Keep your original checkout as a backup.

## Behavior

- Voxel storage, indexing, and map coordinates remain in the world frame.
- The per-frame update box is aligned with horizontal velocity: 8 m forward, 4 m backward, and 8 m to each side.
- Vertical half-height is inherited from half of `rog_map/raycasting/local_update_box[2]`.
- Rays leaving the rotated box are clipped at its boundary. A clipped endpoint updates free space only and is never marked occupied.
- Below the horizontal speed threshold, heading falls back to the body orientation's horizontal x axis, then world x if needed.
- ROS 2 `nav_msgs/Odometry.twist` is rotated from `child_frame_id` into world coordinates by default. Set `velocity_in_body_frame: false` if your driver already publishes world-frame twist.

## Parameters

Under the `rog_map` YAML section:

```yaml
directional_update:
  enable: true
  forward: 8.0
  backward: 4.0
  lateral: 8.0
  min_horizontal_speed: 0.3
```

The patch updates `click_smooth_ros2.yaml`, `static_dense.yaml`, and `static_high_speed.yaml`. Add the same block to any other runtime config you use. Code defaults match these values.

## Build on ROS 2 Humble

Use a separate SUPER checkout. Select its ROS 2 build templates, then build:

```bash
source /opt/ros/humble/setup.bash
cd ~/super_ws/src/SUPER-master
bash scripts/select_ros_version.sh ROS2
cd ~/super_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-up-to super_planner --event-handlers console_direct+
source install/setup.bash
```

The template-switch script overwrites root `CMakeLists.txt` and `package.xml` files, so do not run it on the only source copy. Simulation launches start a simulator and planner; they are not real-aircraft launch commands. Validate first with a rosbag or motors-disabled setup.

## Safety checks

Compare the original and patched maps for straight flight, braking, hover, low-speed turns, sharp turns, lateral flight, reverse flight, and obstacles near every box boundary. Record processed point count, ray-cell count, and update time. Confirm no missed obstacles ahead or to the sides/rear. This patch has not been built on the actual Humble aircraft computer or flight-tested.
