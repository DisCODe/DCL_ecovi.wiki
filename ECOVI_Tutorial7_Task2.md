Prev: [7.1: Statistical outlier removal](ECOVI_Tutorial7_Task1) 
Next: [7.3: Merging RGB-D images on the basis of visual odometry](ECOVI_Tutorial7_Task3)
## 

# ECOVI [7.2]: Voxelgrid

## 1. Tutorial objectives

In this tutorial you will learn about another  point cloud filter, i.e. <b>Voxelgrid</b>.
It useful for downsampling of the point cloud.


## 2. DisCODe task name
Spawn the [<b>ecovi:t7/RGBD2PCVoxelGridSequenceViewer</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t7/RGBD2PCVoxelGridSequenceViewer.xml) task.

## 3. DisCODe task structure
<!--![](img/KinectPCViewer.png)-->

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Trigger</b> - triggers load of next files by both sequences
   * <b>SequenceRGB</b> - loads rgb images from file sequence 
   * <b>SequenceDepth</b> - loads depth images from file sequence 
   * <b>CameraInfo</b> - returns camera info required for conversion of depth into points with Cartesian coordinates
   * <b>Converter</b> - converts depth into point cloud
   * <b>Voxelgrid</b> - filter
   * <b>Window</b> - displays the resulting point cloud

Main properties of the <b>Voxelgrid</b> component:
   * <b>LeafSize.x,y,z</b> - size of the voxel along x,y and z axes respectively

## 4. Tutorial tasks

Run the task. Read description of the <b>Voxelgrid</b> filter from the PCL documentation. Set different combinations of leaf sizes.

<b>Explain the principle of the operation of filter</b>

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [Voxelgrid](http://pointclouds.org/documentation/tutorials/voxel_grid.php) description in PCL

## 
Prev: [7.1: Statistical outlier removal](ECOVI_Tutorial7_Task1) 
Next: [7.3: Merging RGB-D images on the basis of visual odometry](ECOVI_Tutorial7_Task3)