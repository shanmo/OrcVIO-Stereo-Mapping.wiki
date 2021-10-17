## SDK setup steps 

- Intel RealSense SDK Installation
   * before `./scripts/patch-realsense-ubuntu-lts.sh`, need to disable secure boost in BIOS
   * need to change `cmake / -DBUILD_EXAMPLES=true` to `cmake -DBUILD_EXAMPLES=true ..`
- ROS Wrapper for Intel RealSense Devices Installation
- Testing the installed Software

## object detection setup 

- use [this repo](https://github.com/leggedrobotics/darknet_ros)
- need to UNDO the change of this [pull request](https://github.com/leggedrobotics/darknet_ros/pull/321), ie need to use `cam_image = cv_bridge::toCvCopy(msg, sensor_msgs::image_encodings::BGR8);`
- also need to change the published bounding box timestamp from `ros::Time::now()` to image timestamp, follow [this repo](https://github.com/shanmo/darknet-ros-wecacuee-yolov4/blob/main/darknet_ros/src/YoloObjectDetector.cpp)
- object mapping requires consistent object detection, so it's better to use YOLO3 or YOLO4, instead of YOLO2-tiny
- in ros wrapper, run `roslaunch sort_ros sort_ros_test_d455.launch` to obtain the rosbag with object detections 

## references 

- https://www.mouser.com/applications/getting-started-with-realsense-d455/
- https://blog.csdn.net/qq_40186909/article/details/113104595
- https://github.com/HKUST-Aerial-Robotics/VINS-Fusion/pull/140