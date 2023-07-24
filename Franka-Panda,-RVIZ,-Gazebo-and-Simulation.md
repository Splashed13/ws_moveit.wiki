# Simulation

The repo contains a number of packages to provide functionality for the pick and place simulations in RVIZ and Gazebo. The purpose of RVIZ is to provide a planning environment (planning scene) for the Franka Panda Arm such that the motion planning algorithms can avoid collisions and plan feasible paths for the robot. The actual path planning is encapsulated within the planning_interface class. Robot states, trajectories and path planning are all handled by the move_group_interface for C++ or moveit_commander for Python. 

## Franka Panda Arm, Gripper, Plugins

The Franka Panda is a 7-degrees-of-freedom robotic arm known for its high-quality design, human-like precision, sensitivity, and direct torque control. The accompanying gripper is capable of finely controlled and adaptive grasping. The visual model is defined by the panda.urdf.xacro provided in the Franka ROS [package](https://github.com/Splashed13/ws_moveit/tree/main/src/franka_ros) which has been adapted from [here](https://github.com/frankaemika/franka_ros) and adjusted to suit the purposes of visual feedback from a simulated RGBD camera via this realsense_gazebo [plugin](https://github.com/m-tartari/realsense_gazebo_plugin) and [description](https://github.com/m-tartari/realsense_gazebo_description) for gazebo. 

The [panda_moveit_config](https://github.com/ros-planning/panda_moveit_config) package provides a MoveIt configuration for the Franka Emika Panda robotic arm. It includes settings for kinematics, robot description, joint limits, and planning scenes, making it essential for motion planning, visualization, and interfacing with the Panda arm in a ROS environment.

Noteworthy adjustments to the configuration files in the above packages from their original repos to enable simulation in Gazebo are as follows (note: moveit tutorials regarding [gazebo integration](https://ros-planning.github.io/moveit_tutorials/doc/gazebo_simulation/gazebo_simulation.html) cover a majority of these changes):

1. ~~Fix the robot to the world coordinate system~~ 
2. ~~Add damping to the joint specifications~~ 
3. Add inertia matrices and masses to the links
4. Add friction and colorize the links
5. Configure gazebo_ros_control, transmissions and actuators
6. Adjust auto-generated ros_controllers.yaml
7. Adjust auto-generated ros_controllers.launch
  

## RVIZ

The following command will launch RVIZ with the Franka Panda model on its own without gazebo integration. It relies on the configuration and launch files provided by the _**franka_ros**_ and _**panda_moveit_config**_ packages.  

```
run_sim.sh 
```

### Pick and Place (Python)
Initially Python code was written to perform the pick and place operations with all functionality captured in RVIZ. The python pick and place script is run with rosrun in a separate terminal after `run_sim.sh` has been run:

```
rosrun panda_moveit pick_and_place.py
```

![arm4](https://user-images.githubusercontent.com/71549279/219283672-5038713b-be5f-4694-a2b1-368e434a1e52.gif)

