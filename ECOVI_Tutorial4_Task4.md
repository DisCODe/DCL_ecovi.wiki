## 
Prev: [4.3: Load RGB-D images from hard drive](ECOVI_Tutorial4_Task3)
# ECOVI [4.4]: Segmentation of RGB-D images

## 1. Tutorial objectives

Run the multimodal segmentation of RGB-D images acquired from Kinect. Play with the parameters of the segmentation procedure.

## 2. DisCODe task name
Spawn the [<b>ecovi:t4/RGBDSegmentation</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t4/RGBDSegmentation.xml) task.

## 3. DisCODe task structure
![](img/RGBDSegmentation.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>CameraNUI</b> - captures images from the PrimeSense-based sensors
   * <b>DepthConverter</b> - converts the depth map into Cartesian units (depth expressed in meters)
   * <b>NormalEstimator</b> - estimates normal vectors for a given point basing on its neighbourhood
   * <b>Segmentation</b> - performs the multi-modal segmentation
   * <b>Window</b> - displays the retrieved RGB-D image in window

Useful <b>Segmentation</b> properties:
   * <b>ang_diff</b> - parameter used for comparison of normal vectors (in degrees, ranges from 0 to 180)
   * <b>dist_diff</b> - parameter used for comparison of depths (in meters)
   * <b>color_diff</b> - parameter used for comparison of colors, which is done by calculating the Euclidean distance between the normalized RGB values (i.e. R/L, G/L, B/L, where L means luminance)
   * <b>threshold</b> - final threshold used for point comparison - if sum of all tests is lower, then points belongs to same segment

## 4. Tutorial tasks
Run the multi-modal image segmentation. 
Play with segmentation properties and observe the results. 

## 5. Materials
   * [Image segmentation](http://en.wikipedia.org/wiki/Image_segmentation#) - a wikipedia website
   * M. Stefańczyk, W. Kasprzak: [Multimodal Segmentation of Dense Depth Maps and Associated Color Information](http://link.springer.com/chapter/10.1007%2F978-3-642-33564-8_75), International Conference on Computer Vision and Graphics, ICCVG 2012, Springer





## 
Prev: [4.3: Load RGB-D images from hard drive](ECOVI_Tutorial4_Task3)

