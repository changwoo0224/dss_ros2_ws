# DSS ROS2 Bridge - AI Coding Agent Instructions

## Project Overview

This is a ROS2 bridge that translates sensor data from a Unreal-based CARLA/DSS simulator (via NATS messaging) into standard ROS2 topics. The architecture follows a one-node-per-sensor pattern to isolate data flows and enable independent deployment.

**Key data flow**: DSS (Unreal) → NATS Server (4222) → dss_ros2_bridge Nodes → ROS2 Topics

## Architecture & Components

### Sensor Bridge Nodes
Five independent nodes in [src/](src/) convert NATS messages to ROS2 topics:
- **Image Bridge** ([DSSToROSImage.cpp](src/dss_ros2_bridge/src/DSSToROSImage.cpp)): JPEG NATS frames → `sensor_msgs/Image` on `/dss/sensor/camera/rgb`
- **IMU Bridge** ([DSSToROSIMU.cpp](src/dss_ros2_bridge/src/DSSToROSIMU.cpp)): Proto accelerometer/gyro → `/dss/sensor/imu`
- **LiDAR Bridge** ([DSSToROSPointCloud.cpp](src/dss_ros2_bridge/src/DSSToROSPointCloud.cpp)): Point data → `/dss/sensor/lidar3d`
- **GPS Bridge** ([DSSToROSGps.cpp](src/dss_ros2_bridge/src/DSSToROSGps.cpp)): Lat/lon/alt → `/dss/sensor/gps/fix`
- **Clock Bridge** ([DSSToROSClock.cpp](src/dss_ros2_bridge/src/DSSToROSClock.cpp)): Simulation time → `/clock`

All nodes are launched together via [launch/launch.py](launch/launch.py), sharing `use_sim_time: True` to sync with DSS.

### Critical Integration Points
- **Protobuf Schema** ([proto/dss.proto](proto/dss.proto)): Defines all NATS message structures (DSSImage, DSSGPS, DSSVector3, etc.)
- **NATS Subscription Pattern**: Each node subscribes to its NATS topic and deserializes protobuf messages
- **Timestamp Handling**: All messages use `DSSHeader` with double-precision seconds (not ROS timestamps initially)
- **Default Gateway Detection**: [defaultGateway.cpp](src/dss_ros2_bridge/src/defaultGateway.cpp) auto-discovers NATS server IP for container deployments

## Development Workflows

### Build
```bash
cd /home/dss/ros2_ws
colcon build --packages-select dss_ros2_bridge
```
Uses C++17, CMake 3.5+, and links Protobuf 3.15 from `/usr/local/lib/cmake/protobuf`.

### Run/Debug
```bash
# Launch all nodes (requires NATS server at default gateway:4222)
ros2 launch dss_ros2_bridge launch.py

# Verify individual topics
ros2 topic echo /dss/sensor/imu
ros2 topic hz /dss/sensor/camera/rgb
```

### Message Generation
- Custom ROS2 message: [msg/DssControl.msg](msg/DssControl.msg) (steer, throttle, brake)
- Generated interfaces via [CMakeLists.txt](CMakeLists.txt) lines 29-34 (rosidl_generate_interfaces)

## Key Patterns & Conventions

### NATS Subscription Model
Each bridge node follows this pattern (see [DSSToROSImage.cpp](src/dss_ros2_bridge/src/DSSToROSImage.cpp) lines 20-30):
1. Initialize NatsClient struct with connection pool
2. Subscribe to NATS topic with callback handler
3. Deserialize protobuf in callback
4. Publish converted ROS2 message

**Critical**: Callbacks run in NATS thread context; use thread-safe patterns for ROS2 publishers.

### Timestamp Conversion
Protobuf messages carry `DSSHeader.stamp` as `double` (seconds since epoch). Convert to ROS nanoseconds:
```cpp
rclcpp::Time ros_stamp(
    static_cast<int64_t>(stamp_sec * 1e9),  // proto double → nanoseconds
    RCL_ROS_TIME
);
```

### Image Codec Pipeline
[DSSToROSImage.cpp](src/dss_ros2_bridge/src/DSSToROSImage.cpp) lines 40-65:
1. JPEG bytes from protobuf → OpenCV decode (cv::imdecode)
2. BGR → RGB color space conversion (required!)
3. Flatten to flat RGB8 buffer for sensor_msgs/Image

## Dependencies & Constraints

- **ROS2**: rclcpp, sensor_msgs, geometry_msgs, nav_msgs, visualization_msgs
- **External Libraries**:
  - NATS C++ client (`libnats-dev` from apt)
  - Protobuf 3.15+ (system provides 3.12.4; must install 3.15 from source to `/usr/local`)
  - OpenCV (for JPEG image decoding)
  - nlohmann-json3-dev (JSON header library)
- **Build Notes**:
  - If system protobuf < 3.15: Compile protobuf 3.15 from source; CMake will auto-detect at `/usr/local/lib/cmake/protobuf`
  - Always regenerate `.pb.cc`/`.pb.h` with the active protoc: `protoc --cpp_out=./src proto/dss.proto`
- **NATS Topics** (see [docs/TOPICS.md](docs/TOPICS.md)):
  - `dss.sensor.imu`, `dss.sensor.gps`, `dss.sensor.camera.rgb`, `dss.sensor.lidar`, `dss.simTime.clock`

## When Modifying This Codebase

1. **Adding a new sensor**: Create new `DSSToROS<SensorName>.cpp`, follow image bridge pattern, regenerate protobuf if schema changes
2. **Changing message formats**: Update [proto/dss.proto](proto/dss.proto), run protobuf generation, rebuild nodes
3. **Debugging NATS connection**: Check default gateway detection and verify NATS server is running at `nats://<gateway>:4222`
4. **Timestamp misalignment**: Ensure both DSS and ROS2 use `use_sim_time: True` in launch params
5. **Multi-threading issues**: NATS callbacks run in background threads; use atomic/mutex for shared state with ROS2 timer callbacks
