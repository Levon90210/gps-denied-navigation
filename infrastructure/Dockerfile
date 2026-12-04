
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
