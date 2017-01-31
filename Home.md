# EE 5900: Introduction to Robotics
## Project 3: Perception - Map Building
### Team Members
[Roger Gomes](https://github.com/RogerGomes29)  
[Ian Wakely](https://github.com/raveious)  
[Prithvi Kambhampati](https://github.com/PrithviKambhampati)  

### Introduction  
The code in this repository contains ROS packages that spawns the ClearPath Jackal robot in the Gazebo Simulation Environment with a LMS Sick 111 front laser configuration in order to explore a given Gazebo world "Project3" and map it using the gmapping package that provides a laser-based SLAM (Simultaneous Localization and Mapping) to create a 2-D occupancy grid map from laser and pose data collected by the Jackal. The move_base package in the navigation stack in ROS has been leveraged for this purpose that allows the Jackal to try to reach a goal within the map simply with laser and odometry data. The exploration of the map by Jackal has been carried out in a randomized fashion using an algorithm that randomly calculates a set of possible destination co-ordinates on the map from the current position of the Jackal which are located from it at a radius of 1m. In addition to this while carrying out this random walk for the Project3 world exploration, the laser scan data is used for obstacle avoidance and general navigation.

##Algorithm Implementation
A ROS Service node - d3_points_service (Dynamically Distributed Destinations) has been implemented which serves as a randomizer that calculates a set of destination co-ordinates on the "Project3" world map at a radius of 1m around the current location of Jackal. This is obtained by using the ROS "tf" library's TransformListener that is used to obtain transform points of the two coordinate frames ('map' and 'base_link') at any desired point in time based on Jackal's current location on the map. This is further used to calculate the desired set of destination way-points as a PoseStamped message type. Amongst the list of PoseStamed destinations that is returned any one set of points is chosen as a 2D navigation goal and is used further with the help of the implementation of actionlib's SimpleAction Client and  MoveBaseAction for sending the appropriate PoseStamped messages as destination goals.

##Challenges Faced

##Credits



