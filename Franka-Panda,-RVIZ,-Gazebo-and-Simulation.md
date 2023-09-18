# Simulation

The repo contains a number of packages to provide functionality for the pick and place simulations in RVIZ and Gazebo. The purpose of RVIZ is to provide a planning environment (planning scene) for the Franka Panda Arm such that the motion planning algorithms can avoid collisions and plan feasible paths for the robot. The actual path planning is encapsulated within the planning_interface class. Robot states, trajectories and path planning are all handled by the move_group_interface for C++ or moveit_commander for Python. 

# Franka Panda Arm, Gripper, Plugins and Perception

## Franka Panda Arm Gazebo integration
The Franka Panda is a 7-degrees-of-freedom robotic arm known for its high-quality design, human-like precision, sensitivity, and direct torque control. The accompanying gripper is capable of finely controlled and adaptive grasping. The visual model is defined by the panda.urdf.xacro provided in the Franka ROS [package](https://github.com/Splashed13/ws_moveit/tree/main/src/franka_ros) which has been adapted from [here](https://github.com/frankaemika/franka_ros) and adjusted to suit the purposes of visual feedback from a simulated RGBD camera via this realsense_gazebo [plugin](https://github.com/m-tartari/realsense_gazebo_plugin) and [description](https://github.com/m-tartari/realsense_gazebo_description) for gazebo. 

The [panda_moveit_config](https://github.com/ros-planning/panda_moveit_config) package provides a MoveIt configuration for the Franka Emika Panda robotic arm. It includes settings for kinematics, robot description, joint limits, and planning scenes, making it essential for motion planning, visualization, and interfacing with the Panda arm in a ROS environment.

Noteworthy adjustments to the configuration files in the above packages from their original repos to enable simulation in Gazebo are as follows (note: moveit tutorials regarding [gazebo integration](https://ros-planning.github.io/moveit_tutorials/doc/gazebo_simulation/gazebo_simulation.html) cover a majority of these changes):

1. ~~Fix the robot to the world coordinate system~~ (Default in Franka Description) 
2. ~~Add damping to the joint specifications~~ (Default in Franka Description)
3. Added inertia matrices and masses to the links where the inertial properties are taken from identification results published in **_Identification of the Franka Emika PandaRobot With Retrieval of Feasible Parameters Using Penalty-Based Optimization_** with the values located in [src/franka_ros/franka_description/robots/common/inertial.yaml](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/common/inertial.yaml) using the macro `interial_props` from the [utils.xacro](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/common/utils.xacro) file. 

[src/franka_ros/franka_description/robots/common/franka_arm.xacro](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/common/franka_arm.xacro)
```
    <!-- if gazebo arguement is true add interial properties using xacro macro for link 0-7 -->
    <xacro:if value="${gazebo}">
      <xacro:inertial_props name="link0"/>
      <xacro:inertial_props name="link1"/>
      <xacro:inertial_props name="link2"/>
      <xacro:inertial_props name="link3"/>
      <xacro:inertial_props name="link4"/>
      <xacro:inertial_props name="link5"/>
      <xacro:inertial_props name="link6"/>
      <xacro:inertial_props name="link7"/>
    </xacro:if>
```
[src/franka_ros/franka_description/robots/common/franka_hand.xacro](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/common/franka_hand.xacro)
```
  <xacro:if value="${gazebo}">
        <xacro:inertial_props name="hand" />
    </xacro:if>
```
4. Added friction and colorize the link the macro below added to [src/franka_ros/franka_description/robots/common/utils.xacro](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/common/utils.xacro)
```
  <!-- Colourize and add friction to the links -->
  <xacro:macro name="panda_gazebo" params="arm_id">
  <xacro:macro name="arm_gazebo" params="link">
          <gazebo reference="${link}">
              <material>Gazebo/White</material>
              <mu1>0.2</mu1>
              <mu2>0.2</mu2>
          </gazebo>
      </xacro:macro>
      <xacro:macro name="hand_gazebo" params="link">
          <gazebo reference="${link}">
              <material>Gazebo/Grey</material>
              <mu1>0.2</mu1>
              <mu2>0.2</mu2>
          </gazebo>
      </xacro:macro>
      <xacro:macro name="hand_gazebo_no_friction" params="link">
          <gazebo reference="${link}">
              <material>Gazebo/Grey</material>
          </gazebo>
      </xacro:macro>
      <xacro:arm_gazebo link="${arm_id}_link0"/>
      <xacro:arm_gazebo link="${arm_id}_link1"/>
      <xacro:arm_gazebo link="${arm_id}_link2"/>
      <xacro:arm_gazebo link="${arm_id}_link3"/>
      <xacro:arm_gazebo link="${arm_id}_link4"/>
      <xacro:arm_gazebo link="${arm_id}_link5"/>
      <xacro:arm_gazebo link="${arm_id}_link6"/>
      <xacro:hand_gazebo link="${arm_id}_link7"/>
      <xacro:hand_gazebo link="${arm_id}_link8"/>
      <xacro:hand_gazebo link="${arm_id}_hand"/>
      <xacro:hand_gazebo_no_friction link="${arm_id}_rightfinger"/>
      <xacro:hand_gazebo_no_friction link="${arm_id}_leftfinger"/>
  </xacro:macro>

```
The above `panda_gazebo` macro is called in [src/franka_ros/franka_description/robots/panda/panda.urdf.xacro](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/panda/panda.urdf.xacro) with the following lines:
```
<xacro:include filename="$(find franka_description)/robots/common/utils.xacro"/>

<!-- xacro:Franka_Robot <args> -->

<xacro:panda_gazebo arm_id="$(arg arm_id)" />
```

The friction for the fingers are set with a macro `gazebo-friction` taking different friction coefficient values and may require further argument [tuning in utils.xacro](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/common/utils.xacro) to ensure stable grasping. 

```
<xacro:gazebo-friction link="${arm_id}_leftfinger" mu="1.13" />
<xacro:gazebo-friction link="${arm_id}_rightfinger" mu="1.13" />
```

5. Configure gazebo_ros_control, transmissions and actuators; ros control [documentation](https://classic.gazebosim.org/tutorials?tut=ros_control) 

For the gazebo:=true tag the ros control arguments and parameters are set from macros within [src/franka_ros/franka_description/robots/common/franka_robot.xacro](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/franka_ros/franka_description/robots/common/franka_robot.xacro) 

6. Ensure correct ros_controllers.yaml see [src/panda_moveit_config/config/ros_controllers.yaml](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/panda_moveit_config/config/ros_controllers.yaml) values are sourced from this [blog post](https://erdalpekel.de/?p=55).

7. Ensure correct [ros_controllers.launch](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/panda_moveit_config/launch/ros_controllers.launch) 
```
<!-- Load and start the controllers -->
<node name="controller_spawner" pkg="controller_manager" type="spawner" respawn="false" output="screen"
   args="$(arg transmission)_joint_trajectory_controller joint_state_controller panda_hand_controller panda_arm_controller" />
```

## Plugin and Perception 
The simulation environment allows for PointCloud2 messages containing XYZRGB data to be published to the topic `/camera/depth/color/points` allowing .pcd files to be created with the `point_cloud_subscriber` node. Camera configuration parameters can be set notably `parent="link*" and origin xyz="" rpy""` are used to set the camera pose (pose frame at the depth camera sensor.. iirc) whilst `align_depth=bool` when true causes the depth images resolution and FOV to align with the color images(1920x1080) parameters. Other published topics include `depth` and `color` data. 

> **Note:** Investigate YOLOv8 to perform segmentation and pose extraction such that the option for object selection via a user prompt is a possibility. 

### realsense_gazebo_ packages

The simulation will use gazebo plugins that simulate the RGBD capabilities of the realsense D435 intel cameras. The plugins are a tweaked version of a forked library by pal-robotics [realsense_gazebo_plugin](https://github.com/m-tartari/realsense_gazebo_plugin) that uses models from [realsense_gazebo_description](https://github.com/m-tartari/realsense_gazebo_description). The camera is called from within the `panda.urdf.xacro` with launch arguments `use_camera1` or `use_camera2`. 

This setup alone publishes PointCloud2 messages from a scene view which can then be visualised in RVIZ to aid motion planning. Functionally the scene view camera serves to guide the end effector over to point of interest where the end effector ideally arrives vertically at a height of at least 0.2m above the object. 

### D435 Intel Realsense Camera
The Intel RealSense D435 is a stereo depth camera that is commonly used in robotics for tasks such as object detection, localization, and navigation the following are some of the key specifications (datasheet [here](https://www.intel.com/content/dam/support/us/en/documents/emerging-technologies/intel-realsense-technology/Intel-RealSense-D400-Series-Datasheet.pdf)):

* **Depth Field of View (FOV):** The D435 has a depth field of view of 86° x 57° (horizontal x vertical).
* **Color Field of View (FOV):** The color field of view is slightly less, around 69.4° x 42.5°.
* **Depth Range:** The minimum depth range is around 0.1m to 0.2m depending on the setting, with the maximum range going up to several meters ([0.1m](https://github.com/Splashed13/ws_moveit/blob/430f03fc818d8aefa5e1dfb3b23f76f5706f2003/src/realsense_gazebo_description/urdf/_d435.gazebo.xacro#L188) selected in simulation so the flange camera can capture meaningful depth images).
* **Resolution:** The D435 supports multiple resolutions, including but not limited to 1280 x 720 and 640 x 480. The depth resolution is up to 1280 x 720, and color resolution is up to 1920 x 1080.
* **Frame Rate:** The frame rate for both depth and color streams can range from 15 FPS to 90 FPS, depending on the resolution. Higher frame rates are supported at lower resolutions.
* **Depth Accuracy:** The depth accuracy is typically within a few percent of the actual distance, but it depends on lighting conditions, the distance from the camera, and the characteristics of the scene.
* **Connectivity:** The D435 uses a USB 3.0 Type-C connector for data and power.
* **Operating Systems:** The D435 supports a variety of operating systems including Linux, Windows, and Android.
* **Software:** The RealSense SDK 2.0 is the primary software for interacting with the D435. This provides a wide range of functionalities, including accessing the depth and color data streams, configuring the camera, and performing basic processing on the depth data.
* **Power Consumption:** The D435 consumes around 1.5W of power when streaming depth and color at 30 FPS.

### Perception MoveIt and Occupancy Map Updater
MoveIt provides perception packages that allow the construction of collision scene in the form of an Occupancy Map- YAML configuration files are required to set the parameters of the [Occupancy Map Updater](https://ros-planning.github.io/moveit_tutorials/doc/perception_pipeline/perception_pipeline_tutorial.html) service. The following config file was added to enable the perception sensor plugin to convert the pointcloud data from the realsense D435 camera [sensors_d435_pointcloud.yaml](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/panda_moveit_config/config/sensors_d435_pointcloud.yaml). 

Next the [sensor_manager.launch.xml](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/panda_moveit_config/launch/sensor_manager.launch.xml) file is edited such that a sensor type of 'pointcloud' can be specified (depth image data for sensor_manager parameters not set yet but 'depthmap' image is also an option for sensor type once configured). 


```
<launch>

  <!-- Params for 3D sensors config: '' | pointcloud | depthmap -->
  <arg name="sensor_type" default="" />
  <rosparam if="$(eval arg('sensor_type')  != '')" command="load" file="$(find panda_moveit_config)/config/sensors_d435_$(arg sensor_type).yaml" />

  <!-- Params for the octomap monitor -->
  <param name="octomap_frame" type="string" value="D435_camera1_depth_optical_frame" />
  <param name="octomap_resolution" type="double" value="0.0125" />
  <param name="max_range" type="double" value="5.0" />

  <!-- Load the robot specific sensor manager; this sets the moveit_sensor_manager ROS parameter -->
  <arg name="moveit_sensor_manager" default="panda" />
  <include file="$(dirname)/$(arg moveit_sensor_manager)_moveit_sensor_manager.launch.xml" />

</launch>
```


## Launch Files
There are two main launch files `run_gazebo.launch` and `run_sim.launch` that take setup arguments, default arguments will launch empty simulation worlds. 
* To run a gazebo scene with a single table and cube the launch argument `spawn_world1:=true` is used.
* Two tables and 3 cubes (pick and place environment) use the launch arguments `spawn_world3:=true`. 
* The number of cameras is set with `use_camera1:=true` or `use_camera2:=true`.




## RVIZ

The following command will launch RVIZ with the Franka Panda model on its own without gazebo integration. It relies on the configuration and launch files provided by the _**franka_ros**_ and _**panda_moveit_config**_ packages.  

```
roslaunch panda_moveit run_sim.launch 
```

### Pick and Place (Python)
Initially Python code was written to perform the pick and place operations with all functionality captured in RVIZ. The python pick and place script is run with rosrun in a separate terminal after `roslaunch panda_moveit run_sim.launch` has been run:

```
rosrun panda_moveit pick_and_place.py
```

![arm4](https://user-images.githubusercontent.com/71549279/219283672-5038713b-be5f-4694-a2b1-368e434a1e52.gif)

### Useful Commands
A diagnostic utility in the MoveIt ROS package that prints detailed information about the robot model and planning scene. It shows data such as joint and link names, allowed collision matrices, end-effector details, and kinematic chains, among other properties. This tool is useful for verifying that MoveIt's internal representation of the robot, derived from URDF and SRDF files, is correct and for debugging any inconsistencies.
```
rosrun moveit_ros_planning moveit_print_planning_model_info
```
