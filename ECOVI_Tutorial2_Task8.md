## 
Prev: [2.7: Calibration of camera (OpenCV dataset) ](ECOVI_Tutorial2_Task7) 
Next: [2.9: Calibration of the Kinect camera](ECOVI_Tutorial2_Task9)
# ECOVI [2.8]: Calibration of camera (Robotics Lab dataset)


## 1. Tutorial objectives

Perform the camera calibration using the image dataset acquired in the Robotics Laboratory.

## 2. DisCODe task name

Spawn the [<b>ecovi:t2/CalibrationRoboticsLab</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t2/CalibrationRoboticsLab.xml) task.

## 3. DisCODe task structure
![](img/CalibrationRoboticsLab.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves the image from sequence
   * <b>CameraInfo</b> - removes the image distortion basing on the possessed CameraInfo data
   * <b>Undistort</b> - removes the image distortion basing on the possessed CameraInfo data
   * <b>Chessboard</b> - localizes the characteristic points (internal vertices) of the chessboard
   * <b>Calib</b> - performs calibration basing on the collected calibration data
   * <b>Window</b> - displays the images

Useful <b>Sequence</b> handlers:
   * <b>Next Image</b> - loads the next image from the sequence

Useful <b>Calib</b> handlers:
   * <b>add_Object3D</b> - adds currently retrieved chessboard to the calibration dataset
   * <b>clear_dataset</b> - clears the possessed calibration dataset
   * <b>perform_calibration</b> - performs the calibration and sends the computed CameraInfo to the Undistort component

## 4. Tutorial tasks
For this purpose:
   * use the <b>add_Object3D</b> (<b>Calib</b> component) for every image with correctly detected chessboard
   * use the <b>Next Image</b> (<b>Sequence</b> component) for navigation in the image sequence
   * press the <b>perform_calibration</b> (<b>Calib</b> component) button when the collection of the calibration dataset is finished to perform the calibration. The result right after will be sent to the CameraInfo 

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * Chapter 11: "Camera models and calibration" (pages 270-404) from "Learning OpenCV. Computer Vision with the OpenCV Library", Gary Bradski and Adrian Kaehler, O'Reilly Media, 2008
   * [findChessboardCorners](http://docs.opencv.org/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html?highlight=camera%20calibration#findchessboardcorners) (Documentation of the OpenCV function) 
   * OpenCV reference manual regarding the [calibration problem](http://opencv.willowgarage.com/documentation/cpp/camera_calibration_and_3d_reconstruction.html)
   * A [movie](http://www.youtube.com/watch?v=DrXIQfQHFv0) presenting the OpenCV-based chessboard localization


## 
Prev: [2.7: Calibration of camera (OpenCV dataset) ](ECOVI_Tutorial2_Task7) 
Next: [2.9: Calibration of the Kinect camera](ECOVI_Tutorial2_Task9)

