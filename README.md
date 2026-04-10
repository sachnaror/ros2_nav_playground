# ros2_nav_playground

Auto-created project repository.

## Setup

pip install -r requirements.txt

## Run

python main.py


# Start simulation
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

# Start navigation
ros2 launch nav2_bringup navigation_launch.py

# Start RViz
ros2 launch nav2_bringup rviz_launch.py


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
ros2_nav_playground/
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


Browser UI (React / JS)
    ↓ (WebSocket)
rosbridge_server
    ↓
ROS2 Topics (scan, map, cmd_vel, tf)
    ↓
Nav2 Stack
    ↓
Gazebo (headless simulation)


