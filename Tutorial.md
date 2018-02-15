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
   - *marker_size :* 