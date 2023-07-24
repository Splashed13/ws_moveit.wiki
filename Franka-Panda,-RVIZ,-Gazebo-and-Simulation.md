# Simulation

The repo contains a number of packages to provide functionality for the pick and place simulations in RVIZ and Gazebo. The purpose of RVIZ is to provide a planning environment (planning scene) for the Franka Panda Arm such that the motion planning algorithms can avoid collisions and plan feasible paths for the robot. The actual path planning is encapsulated within the planning_interface class. Robot states, trajectories and path planning are all handled by the move_group_interface for C++ or moveit_commander for Python. 

## Franka Panda Arm and Gripper

The Franka Panda is a 7-degrees-of-freedom robotic arm known for its high-quality design, human-like precision, sensitivity, and direct torque control. The accompanying gripper is capable of finely controlled and adaptive grasping. The visual model is defined by the panda.urdf.xacro provided in the Franka ROS [package](https://github.com/Splashed13/ws_moveit/tree/main/src/franka_ros) which has been adapted from [here](https://github.com/frankaemika/franka_ros) and adjusted to suit the purposes of visual feedback from a simulated RGBD camera. 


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

