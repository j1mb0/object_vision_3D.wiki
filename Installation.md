#Requirements
Our vision software was developed using the following:  
*Ubuntu 14.04  
*[ROS Indigo Igloo](http://wiki.ros.org/indigo/Installation/Ubuntu)

Please set up both of these on your machine. Effort is being made to make this ROS package compatible with Kinetic Kame.

We used the [Intel Realsense R200](https://github.com/intel-ros/realsense) camera for the depth sensor. Any depth sensor that has been integrated into ROS can be used, so long as it publishes registered point clouds to the /camera/depth/points topic. If it publishes to another topic, you will need to adjust the code respectively. 

#Building PCL 3D Recognition Framework  
Our ROS package uses a lot of resources from the PCL 3D Recognition Framework contained within the PCL Applications. This means users must build and install PCL from source with BUILD_apps and BUILD_apps_3d_rec_framework flags turned on.

1. Clone PCL Trunk down (or a stable source, we used trunk).    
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





[These are the base instructions on how to build from source](http://www.pointclouds.org/documentation/tutorials/compiling_pcl_posix.php). We will follow the same process, but with some slight modifications. The full instructions for building from source are below, 


