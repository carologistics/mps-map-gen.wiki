All dependencies for this repository that are not pre-packaged for Ubuntu already are maintained in the `dependencies.repos` file.

### Workspace Setup

After installing ROS2, create a fresh workspace and clone this repository and it's dependencies:
```bash
mkdir -p ~/ros2/mps_map_gen_ws/src
cd ~/ros2/mps_map_gen_ws/src
git clone https://github.com/carologistics/mps-map-gen.git
vcs import --recursive < ~/ros2/mps_map_gen_ws/src/mps-map-gen/dependencies.repos
```

### Building

```bash
cd ~/ros2/mps_maps_gen_ws
colcon build --symlink-install
```

