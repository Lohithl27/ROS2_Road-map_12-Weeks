# ROS2_Road-map_12-Weeks
# Quark Membership ROS 2 Roadmap

A 12-week beginner-to-intermediate ROS 2 learning roadmap with practical exercises, weekly quizzes, Q&A sessions, and mini-projects.

This repository is designed to help learners build a strong foundation in ROS 2, Linux, Python, control systems, simulation, sensor integration, and robot visualization using tools like Turtlesim, Gazebo, RViz 2, and PlotJuggler.

## About This Roadmap

This plan is structured to take you from the basics of robotics and ROS 2 to hands-on simulation and integration work.

The goal is not just to read theory, but to **practice, debug, visualize, and build**.

## Who This Is For

- Beginners starting with ROS 2.
- Engineering students learning robotics.
- Learners who want a structured 12-week roadmap.
- Anyone preparing for robotics projects, hackathons, or ROS 2-based development.

## What You Will Learn

- Robotics fundamentals.
- Linux basics for ROS 2.
- ROS 2 installation and workspace setup.
- Python programming for ROS 2 nodes.
- Publisher/subscriber communication.
- ROS 2 tools like `ros2 topic`, `rqt_graph`, and `ros2 bag`.
- P-Controller basics using Turtlesim.
- Launch files and debugging workflows.
- Gazebo simulation.
- RViz 2 visualization.
- Sensor integration and data analysis.

## Weekly Plan

### Weeks 1-2: Introduction to Robotics and ROS 2
**Topics**
- Basics of robotics.
- ROS 2 overview.
- Installation.
- Linux basics.

**Practice**
- Install ROS 2 Humble.
- Test basic ROS 2 commands.
- Explore the workspace structure.

**Assessment**
- Quiz on ROS 2 architecture and Linux commands.
- Q&A for installation and troubleshooting.

### Weeks 3-4: Python Refresher + ROS 2 Basics
**Topics**
- Python fundamentals.
- ROS 2 Python client library (`rclpy`).

**Practice**
- Create simple publisher and subscriber nodes.
- Test with `ros2 topic echo` and `ros2 topic pub`.

**Assessment**
- Quiz on Python concepts and ROS 2 message flow.
- Q&A for debugging Python nodes.

### Weeks 5-6: ROS 2 Tools and P-Controller with Turtlesim
**Topics**
- ROS 2 tools.
- Control system basics.
- P-Controller.

**Practice**
- Control Turtlesim using `/cmd_vel`.
- Build a P-Controller node.
- Use PlotJuggler to visualize velocity and position.

**Assessment**
- Quiz on P-Controller concepts and tools.
- Q&A on tuning and PlotJuggler analysis.

### Weeks 7-8: Launch Files and ROS 2 Debugging Tools
**Topics**
- Launch files.
- Data recording with `ros2 bag`.

**Practice**
- Write launch files.
- Record and replay Turtlesim data.
- Analyze bag data using PlotJuggler.

**Assessment**
- Quiz on launch files and data recording.
- Q&A on debugging and visualization.

### Weeks 9-10: Introduction to Gazebo and Robot Simulation
**Topics**
- Gazebo simulation.
- Robot motion control.

**Practice**
- Launch TurtleBot 3 simulation.
- Write ROS 2 nodes to control motion.
- Compare `/odom` and `/cmd_vel` data in PlotJuggler.

**Assessment**
- Quiz on Gazebo and simulation basics.
- Q&A on simulation debugging.

### Weeks 11-12: Sensors, Visualization, and Integration
**Topics**
- Sensors.
- RViz 2.
- System integration.

**Practice**
- Launch TurtleBot 3 with laser and camera sensors.
- Visualize sensor data in RViz 2.
- Analyze real-time data in PlotJuggler.

**Mini-Project**
- Move TurtleBot 3 in a square path.
- Visualize and record data.
- Analyze performance using `ros2 bag` and PlotJuggler.

**Assessment**
- Final quiz on all topics.
- Q&A and project demonstration.

## Recommended Resources

### Official Documentation
- [ROS 2 First Steps](https://docs.ros.org/en/humble/First-Steps.html)
- [ROS 2 Humble Installation](https://docs.ros.org/en/humble/Installation.html)

### Video Learning
- [Learn ROS 2: Beginner to Advanced Course](https://www.youtube.com/watch?v=HJAE5Pk8Nyw)

### Practice Repositories
- [Quark membership ROS roadmap](https://github.com/Adi-vig/Quark-membership-ros-roadmap)
- [ROS 2 robotics simulation examples](https://github.com/RazTurgeman97/ros2_robotics_simulation)

## Suggested Study Method

1. Read the topic for the week.
2. Watch one video or read one official guide.
3. Do the practical session in your system or simulation.
4. Write down errors and fixes.
5. Complete the quiz and Q&A for that week.
6. Move to the next week only after finishing the current one.

## Learning Tips

- Keep a notebook for ROS 2 commands and errors.
- Practice every topic in the terminal.
- Use GitHub to track your progress.
- Repeat Turtlesim and publisher/subscriber tasks until they feel easy.
- Focus on understanding message flow before moving to advanced simulation.

## Folder Structure Example

```bash
ros2-learning-roadmap/
├── week1/
├── week2/
├── week3/
├── week4/
├── week5/
├── week6/
├── week7/
├── week8/
├── week9/
├── week10/
├── week11/
├── week12/
└── README.md
```

