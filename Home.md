# EE 5900: Introduction to Robotics
## Project 3: Perception - Map Building
### Team Members
[Roger Gomes](https://github.com/RogerGomes29)  
[Ian Wakely](https://github.com/raveious)  
[Prithvi Kambhampati](https://github.com/PrithviKambhampati)  

### Introduction  
The code in this repository contains ROS packages that spawns the ClearPath Jackal robot in the Gazebo Simulation Environment with a LMS Sick 111 front laser configuration in order to explore a given Gazebo world "Project3" and map it using the gmapping package that provides a laser-based SLAM (Simultaneous Localization and Mapping) to create a 2-D occupancy grid map from laser and pose data collected by the Jackal. The move_base package in the navigation stack in ROS has been leveraged for this purpose that allows the Jackal to try to reach a goal within the map simply with laser and odometry data. The exploration of the map by Jackal has been carried out in a randomized fashion using two algorithms one that randomly calculates a set of possible destination co-ordinates on the map from the current position of the Jackal which are located from it at a radius of 1m and the other algorithm explores the Project3 world using the laser scan data as a source for primary obstacle avoidance and general navigation during its random walk to create a 2-D grid map from its laser and pose data. Both the algorithm works in conjunction to explore the "Project3" world. 

##Algorithm Implementation
**Random Selection of 2D Navigation Goals**  
A ROS Service node - d3_points_service (Dynamically Distributed Destinations) has been implemented which serves as a randomizer that calculates a set of destination co-ordinates on the "Project3" world map at a radius of 1m around the current location of Jackal. This is obtained by using the ROS "tf" library's TransformListener that is used to obtain transform points of the two coordinate frames ('map' and 'base_link') at any desired point in time based on Jackal's current location on the map. This is further used to calculate the desired set of destination way-points as a PoseStamped message type. Amongst the list of PoseStamed destinations that is returned any one set of points is chosen as a 2D navigation goal and is used further with the help of the implementation of actionlib's SimpleAction Client and  MoveBaseAction for sending the appropriate PoseStamped messages as destination goals.  

**Utilization of LaserScan Data for Obstacle and Collision Avoidance with rotations at a random angle at set Time Intervals**  
The LMS Sick 111 front laser's LaserScan data is primarily used by the gmapping package for creating a 2-D occupancy grid map from laser and pose data collected by the Jackal. For the purpose of the project out of the total available detection angle of 270 degrees, we have chosen to work with 180 degrees of scan detection further breaking it up into 720 discrete parts with each part having an angle increment of 25 degree between them. Further for the purpose of navigation, and obstacle and collision avoidance beams at angles of 0, 180, 360, 540 and 720 respectively are taken and labeled as right, right diagonal, front, left diagonal and left beams respectively. In addition to this, after every 75 seconds the Jackal is commanded to rotate at a random angle. A relative angle is chosen randomly and the Jackal is commanded to rotate till the time its current angle is exactly equal to the random computed relative angle. The general navigation and obstacle avoidance takes place when the obstacle ahead is less than 1m. The scenarios handled here include detection of obstacles at a distance of 1m for both left and right diagonal laser beams.

##Challenges Faced
Challenges faced include using the actionlib's SimpleAction Client and MoveBaseAction for publishing the PoseStamped 2d Navigation goals to Jackal. For the implementation of Obstacle and Collision Avoidance algorithm understanding the LaserScan data message obtained from callback was quite daunting

##Running the Code
After cloning this repository, follow the below mentioned steps to setup the development environment.  
```  
$ cd catkin_ws/src  
$ catkin_init_workspace  
$ cd ..  
$ git submodule init  
$ git submodule update  
```  

Finally, you can the project can be built as follows.  

```  
$ catkin_make  
$ source devel/setup.bash  
```  

##Credits
D3 Navigation Implementation: [Ian Wakely](https://github.com/raveious)  
Obstacle and Collision Avoidance and Navigation: [Prithvi Kambhampati](https://github.com/PrithviKambhampati)  
Service Integration, Testing, Launch File, Documentation: [Roger Gomes](https://github.com/RogerGomes29)


