
# Ubuntu 24.04 with ROS 2 Jazzy
FROM ros:jazzy-ros-base-noble AS ros-base

ENV DEBIAN_FRONTEND=noninteractive

SHELL ["/bin/bash", "-c"]

# Development tools and OpenVINS dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    build-essential \
    cmake \
    python3-colcon-common-extensions \
    libeigen3-dev \
    libopencv-dev \
    libopencv-contrib-dev \
    libboost-all-dev \
    libceres-dev \
    ros-jazzy-cv-bridge \
    ros-jazzy-image-transport \
    ros-jazzy-message-filters \
    ros-jazzy-tf2-geometry-msgs \
    ros-jazzy-visualization-msgs \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/ros_ws

CMD ["bash"]

# Gazebo Harmonic and ROS 2 integration
FROM ros-base AS gazebo

RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-jazzy-ros-gz \
    && rm -rf /var/lib/apt/lists/*

CMD ["bash"]

# ArduPilot SITL and Gazebo integration
FROM gazebo AS sitl

ARG ARDUPILOT_REV=b7c08d4dbc69f58f5636642698b63a9130725db6
ARG ARDUPILOT_GAZEBO_REV=f116b03552d05c8d0b0bed5ed67033a1183121d1
ARG BUILD_JOBS=2

ENV GZ_VERSION=harmonic

# System and Gazebo plugin dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    sudo \
    wget \
    lsb-release \
    ca-certificates \
    python3-venv \
    rapidjson-dev \
    pkg-config \
    libgstreamer1.0-dev \
    libgstreamer-plugins-base1.0-dev \
    libgl1-mesa-dri \
    libegl-mesa0 \
    ros-jazzy-gz-cmake-vendor \
    ros-jazzy-gz-common-vendor \
    ros-jazzy-gz-rendering-vendor \
    ros-jazzy-gz-sim-vendor \
    && rm -rf /var/lib/apt/lists/*

# ArduPilot prerequisites must be installed as a non-root user
RUN useradd -m -s /bin/bash ardupilot \
    && echo "ardupilot ALL=(ALL) NOPASSWD:ALL" \
        > /etc/sudoers.d/ardupilot \
    && chmod 0440 /etc/sudoers.d/ardupilot

USER ardupilot

ENV USER=ardupilot \
    HOME=/home/ardupilot

WORKDIR /home/ardupilot

# Fetch pinned ArduPilot source and submodules
RUN git clone --no-checkout \
        https://github.com/ArduPilot/ardupilot.git \
    && git -C ardupilot checkout --detach "${ARDUPILOT_REV}" \
    && git -C ardupilot submodule update \
        --init --recursive -j "${BUILD_JOBS}"

# Install SITL prerequisites without unnecessary GUI tools
# or embedded firmware toolchains
RUN cd ardupilot \
    && AP_DOCKER_BUILD=1 \
       SKIP_AP_GRAPHIC_ENV=1 \
       DO_AP_STM_ENV=0 \
       DO_PYTHON_VENV_ENV=0 \
       Tools/environment_install/install-prereqs-ubuntu.sh -y

# Build ArduCopter SITL
RUN source /home/ardupilot/venv-ardupilot/bin/activate \
    && cd ardupilot \
    && ./waf configure --board sitl \
    && ./waf copter -j "${BUILD_JOBS}"

# Fetch the official Gazebo plugin
RUN git clone --no-checkout \
        https://github.com/ArduPilot/ardupilot_gazebo.git \
    && git -C ardupilot_gazebo checkout \
        --detach "${ARDUPILOT_GAZEBO_REV}"

# Build against the existing ROS Jazzy Gazebo libraries
RUN source /opt/ros/jazzy/setup.bash \
    && cmake \
        -S ardupilot_gazebo \
        -B ardupilot_gazebo/build \
        -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    && cmake --build ardupilot_gazebo/build \
        --parallel "${BUILD_JOBS}"

ENV PATH="/home/ardupilot/ardupilot/Tools/autotest:${PATH}" \
    GZ_SIM_SYSTEM_PLUGIN_PATH="/home/ardupilot/ardupilot_gazebo/build" \
    GZ_SIM_RESOURCE_PATH="/home/ardupilot/ardupilot_gazebo/models:/home/ardupilot/ardupilot_gazebo/worlds"

RUN mkdir -p /home/ardupilot/sitl-state

CMD ["bash"]

# OpenVINS feasibility build
FROM ros-base AS openvins

# Candidate revision from OpenVINS PR #500
ARG OPENVINS_REV=0bd027a997f3ca911b3df504d20b00b60f371b31

# Limit compilation parallelism to reduce memory usage
ARG BUILD_JOBS=2

RUN mkdir -p src/open_vins \
    && git -C src/open_vins init \
    && git -C src/open_vins remote add origin \
        https://github.com/rpng/open_vins.git \
    && git -C src/open_vins fetch --depth=1 origin "${OPENVINS_REV}" \
    && git -C src/open_vins checkout --detach FETCH_HEAD \
    && git -C src/open_vins rev-parse HEAD

RUN source /opt/ros/jazzy/setup.bash \
    && CMAKE_BUILD_PARALLEL_LEVEL="${BUILD_JOBS}" \
       MAKEFLAGS="-j${BUILD_JOBS}" \
       colcon build \
        --executor sequential \
        --packages-up-to ov_msckf \
        --event-handlers console_direct+ \
        --cmake-args -DCMAKE_BUILD_TYPE=Release

RUN echo "source /opt/ros_ws/install/setup.bash" >> /root/.bashrc

CMD ["bash"]
