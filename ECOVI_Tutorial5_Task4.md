## 
Prev: [5.3: Load RGB-D images from files and transform them into Point Clouds](ECOVI_Tutorial5_Task3) 
Next: [5.5: Detect plane in the point clouds acquired from Kinect](ECOVI_Tutorial5_Task5)

# ECOVI [5.4]: Fit plane to points from a generated cloud

## 1. Tutorial objectives

Use RANSAC for selection of points lying on one plane.

## 2. DisCODe task name
Spawn the [<b>ecovi:t5/GeneratorRANSACPlane</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t5/GeneratorRANSACPlane.xml) task.

## 3. DisCODe task structure
![](img/GeneratorRANSACPlane.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Source</b> - generator of point clouds containing a plane with random noised position of selected points
   * <b>RANSAC</b> - uses RANSAC parametrized with equation forming a plane
   * <b>Viewer</b> - displays two XYZ point cloud: inliers and outliers

## 4. Tutorial tasks
Use RANSAC for detection of a plane. Play with the parameters of the generated cloud.


## 5. Materials
   * [RANSAC](http://en.wikipedia.org/wiki/Ransac) - a wikipedia website


## 
Prev: [5.3: Load RGB-D images from files and transform them into Point Clouds](ECOVI_Tutorial5_Task3) 
Next: [5.5: Detect plane in the point clouds acquired from Kinect](ECOVI_Tutorial5_Task5)

