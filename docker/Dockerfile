# # docker/Dockerfile

# # Base ROS2 image (Humble is stable)
# FROM ros:humble

# # Avoid prompts
# ENV DEBIAN_FRONTEND=noninteractive

# # Install core tools
# RUN apt-get update && apt-get install -y \
#     python3-pip \
#     git \
#     curl \
#     nano \
#     tmux \
#     && rm -rf /var/lib/apt/lists/*

# # Install Gazebo + Nav2 + rosbridge
# RUN apt-get update && apt-get install -y \
#     ros-humble-gazebo-ros-pkgs \
#     ros-humble-navigation2 \
#     ros-humble-nav2-bringup \
#     ros-humble-rosbridge-server \
#     && rm -rf /var/lib/apt/lists/*

# # Setup ROS environment
# RUN echo "source /opt/ros/humble/setup.bash" >> /root/.bashrc

# # Create workspace
# WORKDIR /ros2_ws

# # Default command
# CMD ["bash"]
