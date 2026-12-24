# Week 1: Setup and turtlesim

## What happens when I press an arrow key?

1. The `/teleop_turtle` node reads the key press.
2. It publishes a `geometry_msgs/msg/Twist` message to the `/turtle1/cmd_vel` topic.
3. The `/turtlesim` node subscribes to that topic, receives the message and moves the turtle.

The two nodes do not know about each other. They only share the topic.

## Useful commands

- `ros2 node list`: show running nodes
- `ros2 topic list`: show topics
- `ros2 topic echo /turtle1/cmd_vel`: print messages live
