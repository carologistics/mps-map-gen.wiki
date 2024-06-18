### Launch mps_map_gen

```bash
ros2 launch mps_map_gen mps_map_gen.launch.py
```

- namespace: namespace for the node
- get_data_from_refbox: if true, listen to refbox to get data, otherwise listen to tf tree.
  - peer_address: address where the refbox broadcasts to
  - recv_port_magenta: port of team magenta, where the refbox sends information to
  - recv_port_cyan: port of team cyan, where the refbox sends information to
  - recv_port_public: public send port of the refbox
  - team_name: name of the team to publish map information to
  - crypto_key: crypto key of the team (used to decrypt information send over team peer)
  - proto_path: path to the protobuf msg definitions (defaults to the messages provided by [the rcll-protobuf](https://github.com/carologistics/rcll-protobuf) ROS2 helper packages)
- publish_wait_pos: if true, publish useful waiting positions
- map_client: name of the map client to connect to
- field_width: initial field width in meters (may be overridden by information from the refbox)
- field_height: initial field height in meters (may be overridden by information from the refbox)
- approach_dist: distance between machine border and tf pose for alignment.

