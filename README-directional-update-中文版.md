# ROG-Map 定向更新补丁

将这些文件覆盖到一个单独的 SUPER 源码检出目录中。请保留原始检出目录作为备份。

## 行为说明

- 体素存储、索引和地图坐标仍使用世界坐标系。
- 每帧更新盒根据水平速度方向对齐：前方 8 m、后方 4 m，左右两侧各 8 m。
- 垂直半高沿用 `rog_map/raycasting/local_update_box[2]` 的一半。
- 射线离开旋转后的更新盒时，会在盒子边界处截断。被截断的端点只更新空闲空间，绝不会标记为占据。
- 水平速度低于阈值时，航向依次回退到机体朝向的水平 x 轴；若该方向不可用，则使用世界坐标系的 x 轴。
- 默认情况下，ROS 2 的 `nav_msgs/Odometry.twist` 会从 `child_frame_id` 旋转到世界坐标系。如果你的驱动程序发布的 twist 已经处于世界坐标系，请设置 `velocity_in_body_frame: false`。

## 参数

在 YAML 的 `rog_map` 部分中添加：

~~~yaml
directional_update:
  enable: true
  forward: 8.0
  backward: 4.0
  lateral: 8.0
  min_horizontal_speed: 0.3
~~~

此补丁会更新 `click_smooth_ros2.yaml`、`static_dense.yaml` 和 `static_high_speed.yaml`。请将相同配置块添加到你使用的其他运行时配置中。代码默认值与以上参数一致。

## 在 ROS 2 Humble 上构建

请使用单独的 SUPER 检出目录。选择其 ROS 2 构建模板，然后执行构建：

~~~bash
source /opt/ros/humble/setup.bash
cd ~/super_ws/src/SUPER-master
bash scripts/select_ros_version.sh ROS2
cd ~/super_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-up-to super_planner --event-handlers console_direct+
source install/setup.bash
~~~

模板切换脚本会覆盖根目录下的 `CMakeLists.txt` 和 `package.xml` 文件，因此不要在唯一一份源码副本上运行它。仿真启动命令会启动模拟器和规划器；它们不是实机启动命令。请先使用 `rosbag` 或禁用电机的配置进行验证。

## 安全检查

请针对以下情况比较原始地图和打补丁后的地图：直线飞行、制动、悬停、低速转弯、急转弯、横向飞行、倒飞，以及靠近更新盒各边界的障碍物。记录处理点数、射线经过的栅格数和更新时间。确认前方、侧方和后方的障碍物均未被漏检。

此补丁尚未在实际搭载 Humble 的飞控计算机上构建，也未经飞行测试。
