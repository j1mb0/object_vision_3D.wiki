#Requirements
Our vision software was developed using the following:  
*Ubuntu 14.04  
*[ROS Indigo Igloo](http://wiki.ros.org/indigo/Installation/Ubuntu)  

Please set up both of these on your machine. Effort is being made to make this ROS package compatible with Kinetic Kame.

We used the [Intel Realsense R200](https://github.com/intel-ros/realsense) camera for the depth sensor. Any depth sensor that has been integrated into ROS can be used, so long as it publishes registered point clouds to the /camera/depth/points topic. If it publishes to another topic, you will need to adjust the code respectively. 

#Building PCL 3D Recognition Framework  
Our ROS package uses a lot of resources from the PCL 3D Recognition Framework contained within the PCL Applications. This means users must build PCL from source,




