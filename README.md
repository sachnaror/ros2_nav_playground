Robot Navigation Playground is a browser-based simulation lab to understand how robots move, sense and navigate.

It simulates core robotics concepts like LiDAR scanning, path planning (A*), costmaps, localization and robot control without requiring ROS or physical hardware.

Built with Python and WebSockets, this project helps developers and learners visualize how robot navigation systems work in real-time.


# robot-navigation-playground


# 1. Build
cd ros2_ws
colcon build
source install/setup.bash


# 2. Terminal 1 → Simulation
ros2 launch my_robot_gazebo gazebo.launch.py


# 3. Terminal 2 → Navigation
ros2 launch my_robot_navigation navigation.launch.py


# 4. Terminal 3 → Bringup / TF / RViz
ros2 launch my_robot_bringup bringup.launch.py


# 5. Terminal 4 → Browser bridge
ros2 launch rosbridge_server rosbridge_websocket_launch.xml


---------


Think of it like a self-driving robot inside a game:


	•	ROS 2 → brain + communication system
	•	Gazebo → virtual world (like GTA for robots)
	•	RViz → dashboard to see what robot “thinks”
	•	Nav2 → GPS + path planning + movement logic
	•	LiDAR → robot eyes (distance scanning)


---------


Real-world analogy (restaurant style)

	•	Gazebo → restaurant layout
	•	LiDAR → waiter’s eyes scanning tables
	•	Nav2 → manager planning best route
	•	RViz → CCTV screen showing everything
	•	Robot → waiter serving food


---------


 Core stack (important decisions)

	•	Backend: ROS 2 + Nav2
	•	Simulation: Gazebo (headless)
	•	Visualization: RViz OR browser via rosbridge
	•	Browser bridge: rosbridge + roslibjs
	•	Frontend: simple React or plain JS


---------


Gazebo → publishes sensor data
    ↓
LiDAR → /scan
    ↓
Nav2 → uses scan + map
    ↓
Planner → global + local path
    ↓
Controller → /cmd_vel
    ↓
Robot moves
    ↓
Browser UI → visualizes everything


-------

```
robot-navigation-playground/
│
├── docker/                     # Full container setup
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── ros2_ws/                   # ROS2 workspace
│   ├── src/
│   │
│   │   ├── my_robot_description/
│   │   │   ├── urdf/          # Robot URDF/Xacro
│   │   │   ├── meshes/
│   │   │   └── config/
│   │
│   │   ├── my_robot_bringup/
│   │   │   ├── launch/        # Launch files
│   │   │   └── config/
│   │
│   │   ├── my_robot_navigation/
│   │   │   ├── config/        # Nav2 configs
│   │   │   └── launch/
│   │
│   │   ├── my_robot_gazebo/
│   │   │   ├── worlds/        # Gazebo worlds
│   │   │   ├── models/
│   │   │   └── launch/
│   │
│   │   └── my_robot_interfaces/
│   │       └── msg/           # Optional custom msgs
│
│   └── install/ build/ log/
│
├── web_ui/                    # Browser app
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── ros/               # rosbridge connection
│   │   └── views/
│
├── rosbridge/                 # Bridge config
│   └── launch/
│
└── scripts/                   # helper scripts

```


-------

```
Browser UI (React / JS)
    ↓ (WebSocket)
rosbridge_server
    ↓
ROS2 Topics (scan, map, cmd_vel, tf)
    ↓
Nav2 Stack
    ↓
Gazebo (headless simulation)

```
