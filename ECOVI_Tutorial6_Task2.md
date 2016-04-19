## 
Prev: [6.1: Generate object model from textures](ECOVI_Tutorial6_Task1) 
Next: [6.3: Create your own model and use it for recognition](ECOVI_Tutorial6_Task3)

# ECOVI [6.2]: Recognize object by grouping of correspondences

## 1. Tutorial objectives

In this tutorial you will learn how to recognize 3D textured objects in point clouds.
The visualisation component displays both point clouds acquired from Kinect (dense colour and sparse feature clouds) along with clouds constituting the loaded model of the object.
It also displays the found correspondences along with a wired cuboid model representing the hypothesis (a convex hull build on top of groupped correspondences).


## 2. DisCODe task name
Spawn the [<b>ecovi:t6/RecognizeSOM</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t6/RecognizeSOM.xml) task.

## 3. DisCODe task structure
<!--![](img/RGBD2PCLoader.png)-->

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>SOMJSONReader</b> - responsible for loading the models from disk
   * <b>Source</b> - retrieves the RGB-D images from the Kineect sensor

   * <b>Converter</b> - converts depth map and colour image into dense colour point cloud
   * <b>FeatureCloudConverter</b> - converts depth map and a vector of found features into sparse feature cloud

   * <b>SIFTObjectModelMatcher</b> - recognizes instances of objects on the basis of geometric correspondence groupping

   * <b>Window</b> - displays the point cloud acquired from Kinect, the loaded model and the found correspondences
   * <b>Window2</b> - displays the RGB image acquired from Kinect

Main properties of the <b>SIFTObjectModelMatcher</b> component:
   * <b>cg_size</b> - size of cluster
   * <b>cg_thresh</b> - clustering threshold
   * <b>inlier_threshold</b> - threshold of the RANSAC filtering
   * <b>threshold</b> - threshold for filtering the intances
   * <b>model_out</b> - number of the model of the object passed to visualization module
   * <b>use_hough3d</b> - alternative groupping (with Hough voting, CURRENTLY NOT WORKING)

## 4. Tutorial tasks

Change the properties of <b>SIFTObjectModelMatcher</b> and observe the results.

## 
Prev: [6.1: Generate object model from textures](ECOVI_Tutorial6_Task1) 
Next: [6.3: Create your own model and use it for recognition](ECOVI_Tutorial6_Task3)
