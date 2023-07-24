## Moveit Setup
Now that ROS Noetic has been installed we can clone and build the repo

1. Firstly ensure the latest versions of the packages are installed: 
```
rosdep update
sudo apt update
sudo apt dist-upgrade
```

2. Next install the following installation tools alongside a compiler cache, **ccache** with the following command:
```
sudo apt install clang-format-10 ccache 
```
The cache must then be explicitly setup using the following command which allows ccache to be automatically used  with all supported compilers.
```
echo 'export PATH=/usr/lib/ccache:$PATH' >> $HOME/.bashrc
source ~/.bashrc
```

3. Clone the workspace directly from this repo
```
git clone https://github.com/Splashed13/ws_moveit.git
```

4. Build the Moveit packages, the build can take anywhere between 5-20minutes to finish. **If the build is not successful at first simply re-run the command below as it will only build the unbuilt packages, repeat this until all packages are successfully built.**:
```
rosdep install -y --from-paths . --ignore-src --rosdistro noetic
catkin config --extend /opt/ros/${ROS_DISTRO} --cmake-args -DCMAKE_BUILD_TYPE=Release -DPYTHON_EXECUTABLE=/usr/bin/python3
catkin build
```
If build problem still occur please try to fetch the latest release candidates from the [ROS testing repositories](http://wiki.ros.org/TestingRepository) instead:
```
sudo sh -c 'echo "deb http://packages.ros.org/ros-testing/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt update
```
Source the moveit workspace: 
```
source ~/ws_moveit/devel/setup.bash
```