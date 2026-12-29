# Lab 3 Exercise

## Build

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-up-to robot_perception
source install/setup.bash
```

## Question 1: New detector object

Added a potted plant to `robot_perception/worlds/perception.sdf`.

```bash
ros2 launch robot_perception simulation.launch.py
ros2 run teleop_twist_keyboard teleop_twist_keyboard
ros2 run robot_perception detector_node.py --ros-args -p "classes:=[58]"
```

The potted plant appears with a box in `/detections/overlay`, and other objects are ignored.

## Question 2: Stop only for people

`stop_classes` accepts COCO class IDs. `[]` stops for all classes, while `[0]` stops only for
people.

```bash
ros2 launch robot_perception safety_stop.launch.py stop_on:=masks stop_classes:="[0]"
```

The robot passes the other object in its way and stops in front of the person.

## Question 3: Mapping

Start mapping and teleop:

```bash
ros2 launch turtlebot3_sim mapping.launch.py
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

### Map without a loop

The robot travelled through `turtlebot3_world` once, stopped away from the start, and did not
revisit a previous location.

```bash
cd ~/ros2_ws/src/<your-repository>/maps
ros2 run nav2_map_server map_saver_cli -f no_loop
```

Saved as `maps/no_loop.pgm` and `maps/no_loop.yaml`.

### Map with a loop

The robot travelled around the world, returned to the start, and travelled around it once more.

```bash
cd ~/ros2_ws/src/<your-repository>/maps
ros2 run nav2_map_server map_saver_cli -f with_loop
```

Saved as `maps/with_loop.pgm` and `maps/with_loop.yaml`.

### Comparison

The no-loop map has weaker alignment of some wall sections and pillar positions because the
robot's estimated position accumulated errors without seeing the start again.

Returning to the start in the with-loop map lets `slam_toolbox` recognize a previous location
and correct that accumulated error. This loop closure makes the walls straighter and the
pillar positions more consistent.