# Fishbot 自主导航与自动巡检机器人（第7章）

## 功能包说明
- fishbot_description：6.5 节 Gazebo 仿真模型与 ros2_control 差速控制器
- fishbot_navigation2：Navigation 2 配置、参数与启动文件（含 room.pgm/yaml 地图）
- fishbot_application：7.4 节 Python 导航接口（init_robot_pose / get_robot_pose / nav_to_pose / waypoint_follower）
- fishbot_application_cpp：7.4 节 C++ 单点导航程序 nav2pose
- autopatrol_interfaces：自定义语音服务接口 SpeachText.srv
- autopatrol_robot：7.5 节自动巡检节点（循环导航 + 语音播报 + 拍照）

## 依赖安装
sudo apt install ros-humble-slam-toolbox ros-humble-navigation2 ros-humble-nav2-bringup
sudo apt install ros-humble-nav2-simple-commander ros-humble-cv-bridge python3-opencv
sudo apt install python3-pip espeak-ng ros-humble-tf-transformations
sudo pip3 install espeakng transforms3d

## 编译
cd ~/chap7_ws
colcon build
source install/setup.bash

## 运行
终端1：ros2 launch fishbot_description gazebo_sim.launch.py
终端2：R=/fishbot_diff_drive_controller/cmd_vel_unstamped
       ros2 run topic_tools relay /cmd_vel $R
终端3：ros2 launch fishbot_navigation2 navigation2.launch.py
      （RViz 里先用 2D Pose Estimate 设初始位姿）
终端4：cd ~/patrol_images && ros2 launch autopatrol_robot autopatrol.launch.py

