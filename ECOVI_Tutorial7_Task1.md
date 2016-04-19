## 
Next: [7.2: Voxelgrid](ECOVI_Tutorial7_Task2)

# ECOVI [7.1]: Statistical outlier removal

## 1. Tutorial objectives

In this tutorial you will learn about one of point cloud filters named <b>Statistical outlier filter</b>.
It useful for removing points with noisy depth measures.


## 2. DisCODe task name
Spawn the [<b>ecovi:t7/RGBD2PCStatisticalOutlierFilterSequenceViewer</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t7/RGBD2PCStatisticalOutlierFilterSequenceViewer.xml) task.

## 3. DisCODe task components
<!--![](img/KinectPCViewer.png)

For more details regarding the structure please click [here](img/legend.png) -->

Components:
   * <b>Trigger</b> - triggers load of next files by both sequences
   * <b>SequenceRGB</b> - loads rgb images from file sequence 
   * <b>SequenceDepth</b> - loads depth images from file sequence 
   * <b>CameraInfo</b> - returns camera info required for conversion of depth into points with Cartesian coordinates
   * <b>Converter</b> - converts depth into point cloud
   * <b>StatisticalOutlierRemoval</b> - filter
   * <b>Window</b> - displays the resulting point cloud

Main properties of the <b>StatisticalOutlierRemoval</b> component:
   * <b>MeanK</b>
   * <b>StddevMulThresh</b>
   * <b>negative</b>

## 4. Tutorial tasks

Run the task. Read description of the <b>StatisticalOutlierRemoval</b> filter from the PCL documentation. Set different combinations of parameters of the filter:
   * <b>MeanK</b> - 1,10,20,50,100
   * <b>StddevMulThresh</b> - 1,0.1,0.01,0.01
   * <b>negative</b> - on,off

<b>Explain the principle of the operation of filter</b>

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [Statistical outlier](http://pointclouds.org/documentation/tutorials/statistical_outlier.php) description in PCL


## 
Next: [7.2: Voxelgrid](ECOVI_Tutorial7_Task2)