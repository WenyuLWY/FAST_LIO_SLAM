# FROM osrf/ros:noetic-desktop-full
FROM nvidia/opengl:1.0-glvnd-devel-ubuntu20.04

ARG DEBIAN_FRONTEND=noninteractive

RUN apt update && apt upgrade -y
RUN apt-get update && apt-get install -y lsb-release curl wget ca-certificates git gnupg

RUN sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
RUN curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | apt-key add -
RUN apt-get update && apt-get install -y ros-noetic-desktop-full
RUN apt-get install -y python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential python3-catkin-tools 
RUN echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc   
RUN echo "export DISABLE_ROS1_EOL_WARNINGS=1" >> ~/.bashrc   
RUN apt install -y gdb python3-pip 
RUN apt install -y libomp-dev libpcl-dev libceres-dev libeigen3-dev 
RUN apt install -y ros-noetic-hector-trajectory-server ros-noetic-tf2-sensor-msgs ros-noetic-gtsam

# ros workspace
RUN mkdir -p /root/catkin_ws/src && \
    cd /root/catkin_ws && \
    bash -c "source /opt/ros/noetic/setup.bash && catkin build" && \
    # bash -c "source /opt/ros/noetic/setup.bash && catkin_make" && \
    echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc


WORKDIR /root
#localziation
#FASTLIO
RUN git clone https://github.com/Livox-SDK/livox_ros_driver.git catkin_ws/src
RUN git clone https://github.com/Livox-SDK/Livox-SDK.git Livox-SDK && \
    cmake -S Livox-SDK -B Livox-SDK/build && \
    cmake --build Livox-SDK/build && \
    cmake --install Livox-SDK/build
    

RUN echo "#!/bin/bash" > /root/start.sh && \
    echo "cd /root/catkin_ws" >> /root/start.sh && \
    echo "source /opt/ros/noetic/setup.bash" >> /root/start.sh && \
    # echo "catkin config --cmake-args -DCMAKE_BUILD_TYPE=Debug" >> /root/start.sh && \
    echo "catkin build -j" >> /root/start.sh && \ 
    # echo "catkin config --buildlist msp" >> /root/start.sh && \
    # echo "catkin_make" >> /root/start.sh && \ 
    echo "source ~/catkin_ws/devel/setup.bash" >> /root/start.sh && \
    echo "exec \"\$@\"" >> /root/start.sh && \
    chmod +x /root/start.sh
   
# ENV XDG_RUNTIME_DIR=/tmp/runtime-root
RUN mkdir -p /tmp/runtime-root && chmod 700 /tmp/runtime-root

ENTRYPOINT ["/root/start.sh"]

CMD ["/bin/bash"]
