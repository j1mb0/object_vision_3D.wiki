#Requirements
Our vision software was developed using the following:  
*Ubuntu 14.04  
*[ROS Indigo Igloo](http://wiki.ros.org/indigo/Installation/Ubuntu)

Please set up both of these on your machine. Effort is being made to make this ROS package compatible with Kinetic Kame.

We used the [Intel Realsense R200](https://github.com/intel-ros/realsense) camera for the depth sensor. Any depth sensor that has been integrated into ROS can be used, so long as it publishes registered point clouds to the /camera/depth/points topic. If it publishes to another topic, you will need to adjust the code respectively. 

#Building PCL 3D Recognition Framework  
Our ROS package uses a lot of resources from the PCL 3D Recognition Framework contained within the PCL Applications. This means users must build and install PCL from source with BUILD_apps and BUILD_apps_3d_rec_framework flags turned on.

1. Clone PCL Trunk down (1.8 or greater).    
                `git clone https://github.com/PointCloudLibrary/pcl pcl-trunk`
2. Make the build directory.  
     `cd pcl-trunk && mkdir build && cd build`
3. Prepare default build.  
     `cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo ..`
4. Configure the build with BUILD_apps  
     `ccmake ..`  
Look for the BUILD_apps parameter and turn it on.   
Then press [c] to configure.  
The BUILD_apps_3d_rec_framework parameter should appear with the other app parameters. We tested using only the BUILD_apps_3d_rec_framework turned on.   
Press [c] to configure again.  
Then press [g] to generate and exit.   
5. Build  
     `make -j2`
6. Go play ping pong or something. The build can take an hour. 
7. If you did not have any dependency errors, congratulations! If so, see below for help. 
8. Install  
     `sudo make -j2 install`

# Concerning Build Errors
We recently preformed a fresh install starting from Ubuntu. We had no dependency errors using 14.04. Our installation process was:
1. Fresh Ubuntu 14.04.
2. ROS Indigo Full Desktop install. 
3. Building PCL from source. 

This process had no dependency errors, which was actually quite the relief. One of our members had a nightmare situation with build errors due to dependencies failing late in the build. It kind of ruined his day. 

If you have a build error due to a dependency, please look at the [official build instructions from pcl](http://www.pointclouds.org/documentation/tutorials/compiling_pcl_posix.php) for a list of dependencies. For another view on building from source, this [guide by Larry Lisky](https://larrylisky.com/2014/03/03/installing-pcl-on-ubuntu/) might be useful. Keep in mind that guide is old and the versions are not the latest. 

#Setting up the package. 

We have a [13 minute video explaining this process](https://youtu.be/8A24E32j7WM), if instructions are not your thing. 

1. Clone our package into your ros workspace. 
`cd ~/catkin_ws/src`
`git clone https://github.com/j1mb0/object_vision_3D.git`
2. Build the package  
`cd ~/catkin_ws`  
`catkin_make`  
If it does not succeed, you did not build PCL 1.8 or greater from source correctly. 
3. Copy the model database to your root  
`cp -r ~/catkin_ws/src/object_vision_3D/model_db/ ~`  
This is required because it breaks if left in the source folder. Our conjecture is that is that file path was too long. We are looking into why and will give a real verified reason in the future.

#Running Package Nodes

* Run the node.  
`rosrun object_vision object_recognition`  
or   
`rosrun object_vision object_segmentation`
* If you need to change parameters, please run  
`rosrun rqt_reconfigure rqt_reconfigure`  
* Keep in mind that the training stage must complete before the ROS node is initialized and ready to use. If the model was previously trained, it will not re-train. 


