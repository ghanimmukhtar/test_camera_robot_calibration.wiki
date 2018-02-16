In this tutorial we will show how to do a complete calibration between kinect v2 vision sensor and the crustcrawler robot arm. We start by defining the main parameters, what do they mean, where to find them and how to change them. Then the procedure for those specific devices is described.

# Parameters

All the main files are in the *data* and *launch* folders, they are presented here :
- *camera_param_<baxter><crustcrawler><test>.xml :*

   This files hold information regarding the camera characteristics like image height, width, camera matrix ... etc. They are in the *data* folder. The idea is to use *camera_param_test* with kinect v2 and any of the others with kinect v1. To load the appropriate file we need to uncomment the corresponding line in *test_camera_robot_calibration.launch* in the launch folder, for example when we are using kinect v2 the launch file looks like this : 
  ```
  <launch>  
    <rosparam command="load" file="$(find test_camera_robot_calibration)/launch/params/global_params.yml" ns="calibration_parameters"/>
    <!-- <param name="camera_file_path" value="$(find test_camera_robot_calibration)/data/camera_param_baxter.xml" /> -->
    <!-- <param name="camera_file_path" value="$(find test_camera_robot_calibration)/data/camera_param_crustcrawler.xml" /> -->
    <param name="camera_file_path" value="$(find test_camera_robot_calibration)/data/camera_param_test.xml" />

    <!-- <node name="test_camera_robot_calibration_node" pkg="test_camera_robot_calibration" type="test_camera_robot_calibration" output="screen" args="launch-prefix= gdb -ex run -r-args"/> -->
    <node name="test_camera_robot_calibration_node" pkg="test_camera_robot_calibration" type="test_camera_robot_calibration" output="screen"/> 
  </launch>
  ```
- *global_params.yml :* 

   This file is in *params* folder inside the *launch* folder and it include the following parameters : 
   - *marker_size :* As the name indicates, this parameter shows, approximately, what size is the used QR code.
   - *robot :* Determine which robot is being calibrated (put it as *baxter* if you calibrating the BAXTER robot and as *crustcrawler* if you are doing that one.
   - *baxter_arm :* If we are working with BAXTER robot this shows which arm we are using. Put *left* if left arm is to be used to fix the marker or *right* if it is the right arm.
   - *camera :* This shows which camera is used as the 3D vision sensor. Put *kinect_v2* if Kinect v2 is used, put *kinect_freenect* if Kinect v1 that runs with *freenect_launch* is the one used, or put *kinect_openni* if you are using Kinect v1 that runs with *openni2_launch*. The differences are mainly about the topic names.
   - *epsilon :* It is a distance parameter, it is used to make sure to not get several times the same marker position, so it is a measure to ensure that the marker, and consequently the end effector, have moved sufficiently from latest measured point before taking another measurement to be entered into the overdetermined matrix.
   - *number_of_points :* Determine the number of measurements to be taken before solving the overdetermined system. The least number of points is 4 but it is always advised to put more. 

- *planner_params.yaml :* 

   This file is in *params* folder inside the *launch* folder and it includes some parameters related to Moveit, the most important are :
   - *   babbling_group :* The name given here should be identical to the move group of the robotic arm as defined in the accompanied move_group_config, look at *[crustcrawler_moveit_config](https://github.com/robotsthatdream/crustcrawler_dream/tree/master/crustcrawler_moveit_config)* for more details on that. The parameter name came from the fact that this *.yaml* file is used with the *[babbling_experiment](https://project.isir.upmc.fr/redmine/projects/babbling_arm_exp/wiki)* which could be used with several robots.
   - *babbling_arm :* Same as before but it was added initially to be used with dual arm robot (BAXTER and PR2)
   - *secondary_arm :* Same as before but it was added initially to be used with dual arm robots.

For the *crustcrawler* arm those three parameters are to put as *crustcrawler_arm* when we are using *[crustcrawler_moveit_config](https://github.com/robotsthatdream/crustcrawler_dream/tree/master/crustcrawler_moveit_config)*.

- *test_camera_robot_calibration.launch :*

   This file is in the *launch* folder and it launches the main node to do the calibration, and loads all the per-determined parameters files. 

-  *automatic_calibration_test.launch :*  

   This file is in the *launch* folder and it launches the robot mover (for now only crustcralwer mover) to move the arm randomly around in front of the vision sensor to automatically capture the per-determined in the parameters. If we want to use this automatic version of the calibration we have to input the correct initial orientation that will make sure that the marker is in the FoV of the vision sensor. As an example, for the configuration shown in the image below : 

![automatic camera robot calibration with crustcrawler](https://github.com/ghanimmukhtar/test_camera_robot_calibration/blob/master/photos/orientation.JPG) 

The quaternion values are taken from Moveit! and put in *automatic_camera_robot_calibration.cpp*, so if the setup changes one will need to get another appropriate values and put them there. 

# Example running automatic camera robot calibration

  - Parameters configuration : 

  | parameter | value |
  | --- | --- |
  | marker_size | 0.04 |
  | robot | crustcrawler |
  | camera | kinect_v2 |
  | epsilon | 0.04 |
  | number_of_points | 10 |
  | babbling_group | crustcrawler_arm |
  | babbling_arm | crustcrawler_arm |
  | secondary_arm | crustcrawler_arm |

  - Fix the marker on end effector : 

   To do this we use *[crustcrawler_moveit_config_grasping](https://github.com/robotsthatdream/crustcrawler_dream/tree/master/crustcrawler_moveit_config_grasping)* to control the gripper to hold tightly the marker. The instruction are given below : 
   - Start robot controller, open a terminal : 
     ```
     cd catkin_ws
     source devel/setup.bash
     roslaunch cool_crustcrawler_controller cool_crustcrawler_controller.launch
     ``` 

    - Start moveit group, so open another terminal and  : 
      ```
      cd catkin_ws
      source devel/setup.bash
      roslaunch crustcrawler_moveit_config_grasping demo.launch simulation:=false kinect2:=false
      ```

    - Then using moveit Rviz interface move the arm to extended pose and then move the gripper to open position and fix the marker on it. The open position is choose in such a way to make it hold the marker (with the size shown in the picture above) to the gripper tight enough so that it doesn't fall during the movements. If you change marker size and want to change the openness of the gripper you can put the appropriate values in *[crustcrawler.srdf](https://github.com/robotsthatdream/crustcrawler_dream/blob/master/crustcrawler_moveit_config_grasping/config/crustcrawler.srdf)*.

 
  - Do the calibration : 
    
    After the marker is fixed to the end effector it is time to do the real calibration, it goes as follows : 

    - Open five terminals, navigate to catkin workspace and source the ```devel/setup.bash``` in all of them then in the first one : 
    ```
    roslaunch crustcrawler_hw dynamixels_moveit.launch
    ```

    Second one : 
    ```
    rosrun crustcrawler_interface joint_trajectory_action_server.py
    ```

    Third one : 
    ```
    roslaunch crustcrawler_moveit_config demo.launch simulation:=false kinect2:=false
    ```

    Fourth one : 
    ```
    roslaunch test_camera_robot_calibration test_camera_robot_calibration.launch
    ```
    wait till there is an image showing the camera view stable.

    Fifth one : 
    ```
    roslaunch test_camera_robot_calibration automatic_calibration_test.launch 
    ```
    after it launches, it will ask you to press enter when you are ready, so do that.


After the process finishes, measurements are taken to a number equal to the parameter *number_of_points* you see the results in the fourth terminal, it looks as follows (at the end of it) : 
```
   