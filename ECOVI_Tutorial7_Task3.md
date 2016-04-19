Prev: [7.2: Voxelgrid](ECOVI_Tutorial7_Task1) 
Next: [7.4: Merging RGB-D images on the basis of visual odometry with additional loop closure](ECOVI_Tutorial7_Task4)
## 

# ECOVI [7.3]: Merging RGB-D images on the basis of visual odometry

## 1. Tutorial objectives
In this tutorial we will focus on the problem called registration defined as alignment of various 3D point clouds into a consistent, complete model of the scene. The above definition comes from the computer vision community.

However, the roboticists also worked on similar problem for many years.
Assuming that a mobile robot possess sensors enabling him to perceive its environment (e.g. ultrasonic sensors) two problem arise:
   * localization of the robot, i.e. estimation of its position wrt to some global frame on the basis of readings of its sensors,
   * building a map of of an unknown environment by merging consecutive readings.
This in fact is a chicken-and-egg problem, because localization reguires a map and dualy, the map update requires knowledge regarding the robot pose
(and its even more complicated when we take into consideration that typically measures are quite noisy, hence some kind of filtering is also required).
That is why a problem called Simultaneous Localization And Mapping (SLAM in short) was formulated.
And in particular, when vision sensors (such as camera or LIDAR) are used, the problem is known as V-SLAM (from Visual SLAM).
Hence the correspondence of V-SLAM to the registration problem is clear.

The goal of this tutorial is to familiarize you with the V-SLAM problem and tackle the issues that might appear in case of noisy measures acquired with a cheap, commercial sensors (MS Kinect).

## 2. DisCODe task name
Spawn the [<b>ecovi:t7/GenerateMap</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t7/GenerateMap.xml) task.

## 3. DisCODe task components
<!--![](img/KinectPCViewer.png)

For more details regarding the structure please click [here](img/legend.png) -->

Components:
   * <b>Trigger</b> - triggers load of next files by both sequences
   * <b>SequenceRGB</b> - loads rgb images from file sequence 
   * <b>SequenceDepth</b> - loads depth images from file sequence 
   * <b>CameraInfo</b> - returns camera info required for conversion of depth into points with Cartesian coordinates
   * <b>Converter</b> - converts colour and depth images into colour point cloud
   * <b>SIFT</b> - extract SIFT features from colour image
   * <b>FeatureCloudConverter</b> - converts extracted SIFT features with corresponding depth into sparce cloud of point features
   * <b>InputVoxelGrid</b> - downscales the colour cloud
   * <b>Generator</b> - performs pairwise registration of a sequence of point clouds on the basis of visual odometry
   * <b>Writer</b> - enables save of resulting xyzrgb and xyzsift clouds to pcd files
   * <b>Window</b> - displays the resulting point cloud

## 4. Tutorial tasks

Run the task. Read description of the <b>Registration</b> module from the PCL documentation. 

   * <b>Explain the principle of the operation of pairwise registration</b>
   * <b>Analyze the resulting model of the scene</b>

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * Description of [Resistration](http://pointclouds.org/documentation/tutorials/registration_api.php) module in PCL
   * Wikipedia website regarding [SLAM](http://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping) 
   * S.Riisgaard and M.Blas. [SLAM for Dummies](http://ocw.mit.edu/courses/aeronautics-and-astronautics/16-412j-cognitive-robotics-spring-2005/projects/1aslam_blas_repo.pdf), A Tutorial Approach to Simultaneous Localization and Mapping 

## 
Prev: [7.2: Voxelgrid](ECOVI_Tutorial7_Task1) 
Next: [7.4: Merging RGB-D images on the basis of visual odometry with additional loop closure](ECOVI_Tutorial7_Task4)
