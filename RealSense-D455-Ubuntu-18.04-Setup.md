## steps 

- Intel RealSense SDK Installation
   * before `./scripts/patch-realsense-ubuntu-lts.sh`, need to disable secure boost in BIOS
   * need to change `cmake / -DBUILD_EXAMPLES=true` to `cmake -DBUILD_EXAMPLES=true ..`
- ROS Wrapper for Intel RealSense Devices Installation
- Testing the installed Software

## references 

- https://www.mouser.com/applications/getting-started-with-realsense-d455/
- https://blog.csdn.net/qq_40186909/article/details/113104595
- https://github.com/HKUST-Aerial-Robotics/VINS-Fusion/pull/140