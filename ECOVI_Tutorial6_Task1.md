## 
Next: [6.2: Recognize object by grouping of correspondences](ECOVI_Tutorial6_Task2)

# ECOVI [6.1]: Generate object model from textures

## 1. Tutorial objectives

In this tutorial you will learn how to generate models of textured cuboids.
Those models consist of two clouds of two types:
   * <b>XYZRGB</b> - dense colour cloud constituing of six cuboid faces
   * <b>XYZSIFT</b> - sparse cloud of SIFT features
Important is that nnly the sparse features cloud is important from the point of view of the object recognition, whereas the dense one is used mainly for visualization purposes.
The task enables you to write the resulting two point cloud to separate files (PCD format).

The model is created on the basis of a configuration file (JSON format), whis stores:
   * <b>the real dimensions of the cuboid</b> (width, height and depth in mm)
   * <b>names of files containing textures for its sides</b> (namely front, back, top, bottom, front and back)

Additionally, the model generator enables you to change the resolution of the model, i.e. set number of cloud points generated for every mm of the object. This parameter also affects the texture from which SIFT features are extracted, hence their number and positions in Cartesian space.

## 2. DisCODe task name
Spawn the [<b>ecovi:t6/GenerateCuboidRGBSIFTPointClouds</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t6/GenerateCuboidRGBSIFTPointClouds.xml) task.

## 3. DisCODe task structure
<!--![](img/KinectPCViewer.png)-->

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Generator</b> - responsible for generation of the model on the basis of model description file
   * <b>Writer</b> - writes resulting point clouds to separate files
   * <b>WindowPCL</b> - displays the model clouds

Main properties of the <b>Generator</b> component:
   * <b>resolution</b> - number of points of the cloud for every mm of the model

## 4. Tutorial tasks

Generate a model of the exemplary cuboid - a tea box. Play with its parameters, i.e. change its resolution and observe the results.

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.


## 
Next: [6.2: Recognize object by grouping of correspondences](ECOVI_Tutorial6_Task2)
