FROM osrf/ros:humble-desktop

WORKDIR /root/ros2_ws

COPY src ./src
COPY requirements.txt .
COPY apt_requirements.txt .

RUN apt-get update && \
    tr -d '\r' < apt_requirements.txt | xargs apt-get install -y && \
    rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y python3-pip && \
    pip install --no-cache-dir -r requirements.txt

RUN /bin/bash -c "source /opt/ros/humble/setup.bash && colcon build"

RUN echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc && \
    echo "source /root/ros2_ws/install/setup.bash" >> ~/.bashrc

CMD ["bash"]
