- Following [D455 for VINS](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion/pull/140), the image resolution is changed from default to `640 x 480` 
- The intrinsics from camera info rostopic 
```
header: 
  seq: 1344
  stamp: 
    secs: 1634090156
    nsecs: 930184841
  frame_id: "camera_infra1_optical_frame"
height: 480
width: 640
distortion_model: "plumb_bob"
D: [0.0, 0.0, 0.0, 0.0, 0.0]
K: [387.31207275390625, 0.0, 319.5294189453125, 0.0, 387.31207275390625, 239.9105682373047, 0.0, 0.0, 1.0]
R: [1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]
P: [387.31207275390625, 0.0, 319.5294189453125, 0.0, 0.0, 387.31207275390625, 239.9105682373047, 0.0, 0.0, 0.0, 1.0, 0.0]
binning_x: 0
binning_y: 0
roi: 
  x_offset: 0
  y_offset: 0
  height: 0
  width: 0
  do_rectify: False
```