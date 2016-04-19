## 
Prev: [5.1: Display Point Clouds acquired from Kinect](ECOVI_Tutorial5_Task1) 
Next: [5.4: Fit plane to points from a generated cloud](ECOVI_Tutorial5_Task4)

# ECOVI [5.3]: Load RGB-D images from files and transform them into Point Clouds

## 1. Tutorial objectives

Load point clouds from files containing RGB-D images previously acquired from Kinect.

## 2. DisCODe task name
Spawn the [<b>ecovi:t5/RGBD2PCSequenceViewer</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t5/RGBD2PCSequenceViewer.xml) task.

## 3. DisCODe task structure
![](img/RGBD2PCLoader.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>DepthSeq</b> - retrieves depth images from files
   * <b>InfoProv</b> - provides camera intrinsics, used in the process of generation of point clouds
   * <b>Converter</b> - converts depth map into point cloud
   * <b>Viewer</b> - displays the retrieved XYZ point cloud

## 4. Tutorial tasks
Load RGB-D images and transform them into point clouds.


## 
Prev: [5.1: Display Point Clouds acquired from Kinect](ECOVI_Tutorial5_Task1) 
Next: [5.4: Fit plane to points from a generated cloud](ECOVI_Tutorial5_Task4)

