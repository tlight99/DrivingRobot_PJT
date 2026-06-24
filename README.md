# DrivingRobot_PJT
주행로봇을 활용한 자율주행 프로젝트


공통
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash

각가 터미널 1 / 2 / 3/ 4
ros2 run motor_node motor_node

ros2 run aruco_publisher aruco_node --ros-args -p show_window:=true

ros2 run hand_gesture hand_gesture_node --ros-args -p show_window:=true

ros2 run state_machine_node state_machine_node
