# Simulation

The repo contains a number of packages to provide functionality for the pick and place simulations in RVIZ and Gazebo. The purpose of RVIZ is to provide a planning environment (planning scene) for the Franka Panda Arm such that the motion planning algorithms can avoid collisions and plan feasible paths for the robot. The actual path planning is encapsulated within the planning_interface class. Robot states, trajectories and path planning are all handled by the move_group_interface for C++ or moveit_commander for Python. 

## Franka Panda Arm, Gripper, Plugins

### Franka Panda Arm setup for Gazebo integration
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

### Plugins and Perception 
The simulation environment allows for PointCloud2 messages containing XYZRGB data to be published to the topic `/camera/depth/color/points` allowing .pcd files to be created with the `point_cloud_subscriber` node. Camera configuration parameters can be set notably `parent="link*" and origin xyz="" rpy""` are used to set the camera pose (pose frame at the depth camera sensor.. i think) whilst `align_depth=bool` when true causes the depth images to align with the color images with the resolution of the depth camera changed to match the resolution of the color camera (1920x1080) alongside the matching of FOVs. Other published topics include `depth` and `color` images. 

> **Note:** Investigate YOLOv8 to perform segmentation and pose extraction such that the option for object selection via a user prompt is a possibility. 

**realsense_gazebo_*** packages

The simulation will use gazebo plugins that simulate the RGBD capabilities of the realsense D435 intel cameras. The plugins are a tweaked version of a forked library by pal-robotics [realsense_gazebo_plugin](https://github.com/m-tartari/realsense_gazebo_plugin) that uses models from [realsense_gazebo_description](https://github.com/m-tartari/realsense_gazebo_description). The camera is called from within the `panda.urdf.xacro` with:

```
<!-- Scene view (D435 optimal range 0.3m-10m) -->
<xacro:if value="$(optenv INCLUDE_D435_CAMERA false)">
  <xacro:include filename="$(find realsense_gazebo_description)/urdf/_d435.urdf.xacro"/>
  <xacro:sensor_d435  parent="panda_link0" name="D435_camera1" topics_ns="D435_camera1" align_depth="true" visualize="true" enable_pointCloud="true" clip_distance="10">
    <origin xyz="0.0 0.4 0.425" rpy="0.0 0.26 -0.58875"/>
  </xacro:sensor_d435>
</xacro:if>
```

This setup alone publishes the PointCloud2 messages which can then be visualised in RVIZ ... 

**Perception MoveIt and Occupancy Map Updater**
MoveIt provides perception packages that allow the construction of collision scene in the form of an Occupancy Map- YAML configuration files are required to set the parameters of the [Occupancy Map Updater](https://ros-planning.github.io/moveit_tutorials/doc/perception_pipeline/perception_pipeline_tutorial.html) service. The following config file was added to enable the perception sensor plugin to convert the pointcloud data from the realsense D435 camera [sensors_d435_pointcloud.yaml](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/panda_moveit_config/config/sensors_d435_pointcloud.yaml). 

Next the [sensor_manager.launch.xml](https://github.com/Splashed13/ws_moveit/blob/1410d77eeebac72597f212093d5b6103ab063ae7/src/panda_moveit_config/launch/sensor_manager.launch.xml) file is edited such that a sensor type of 'pointcloud' can be specified. 


```
  <!-- Params for 3D sensors config: '' | pointcloud | depthmap -->
  <arg name="sensor_type" default="" />
  <rosparam if="$(eval arg('sensor_type')  != '')" command="load" file="$(find panda_moveit_config)/config/sensors_d435_$(arg sensor_type).yaml" />

  <!-- Params for the octomap monitor -->
  <param name="octomap_frame" type="string" value="D435_camera1_depth_optical_frame" />
  <param name="octomap_resolution" type="double" value="0.0125" />
  <param name="max_range" type="double" value="5.0" />
```


## Launch Files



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

