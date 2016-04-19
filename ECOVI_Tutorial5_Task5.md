## 
Prev: [5.4: Fit plane to points from a generated cloud](ECOVI_Tutorial5_Task4) 
Next: [5.6: Fit sphere to points from a generated cloud](ECOVI_Tutorial5_Task6)
# ECOVI [5.5]: Detect plane in the point clouds acquired from Kinect

## 1. Tutorial objectives

Use RANSAC for selection of points lying on a plane.

## 2. DisCODe task name
Spawn the [<b>ecovi:t5/KinectRANSACPlane</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t5/KinectRANSACPlane.xml) task.

## 3. DisCODe task structure
![](img/KinectRANSACPlane.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Source</b> - retrieves image from PrimeSense-based sensors
   * <b>Converter</b> - converts depth map into point cloud
   * <b>RANSAC</b> - uses RANSAC parametrized with equation forming a plane
   * <b>Viewer</b> - displays two XYZ point cloud: inliers and outliers

## 4. Tutorial tasks
Use RANSAC for detection of a plane. Play with the parameters of the generated cloud.


## 5. Materials
   * [RANSAC](http://en.wikipedia.org/wiki/Ransac) - a wikipedia website

## 
Prev: [5.4: Fit plane to points from a generated cloud](ECOVI_Tutorial5_Task4) 
Next: [5.6: Fit sphere to points from a generated cloud](ECOVI_Tutorial5_Task6)
