Steps to follow in order to build the Docker ROS2 environment
=============================================================

Step 1: Pull a ROS 2 Docker Image
---------------------------------
docker pull osrf/ros:humble-desktop

Step 2: Run the Container (Test + Scripting)
--------------------------------------------
docker run -it --rm osrf/ros:humble-desktop

To persist data and enable GUI tools:
-------------------------------------
xhost +local:root
docker run -it --rm \
  --net=host \
  --env="DISPLAY" \
  --env="QT_X11_NO_MITSHM=1" \
  --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
  --name ros2_dev \
  osrf/ros:humble-desktop
xhost -local:root

Then inside the container run:
------------------------------
source /opt/ros/humble/setup.bash


Step 3: Build and Run Your Own Dockerfile
-----------------------------------------
Inside ros2_ws directory:
    docker build -t my_ros2_image .

Run the custom image:
    docker run -it --rm my_ros2_image

Inside the container:
    source /opt/ros/humble/setup.bash
    source install/setup.bash
    ros2 topic list


Step 4: Using Docker Compose
----------------------------
1. Create a docker-compose.yml in ros2_ws:
   Example content:
   ----------------------------------------
   version: "3.8"
   services:
     ros2:
       build: .
       container_name: ros2_dev
       image: my_ros2_env
       tty: true
       stdin_open: true
       volumes:
         - ./src:/root/ros2_ws/src
       command: bash
   ----------------------------------------

2. Build and start containers:
    docker-compose up --build

3. Start containers (if already built):
    docker-compose up

4. Stop and remove containers:
    docker-compose down


Step 5: Access the Container Terminal
-------------------------------------
- Attach to a running container:
    docker exec -it ros2_dev bash

- Exit the container shell:
    exit

- Stop and remove a detached container:
    docker stop ros2_dev


Step 6: Useful Docker Commands
-------------------------------
- List all running containers:
    docker ps

- List all containers (running + stopped):
    docker ps -a

- List all Docker images:
    docker images

- Remove an image:
    docker rmi <image_name_or_id>

- Remove a container:
    docker rm <container_name_or_id>
