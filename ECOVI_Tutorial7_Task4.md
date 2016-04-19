Prev: [7.3: Merging RGB-D images on the basis of visual odometry](ECOVI_Tutorial7_Task3) 
Next: [7.5: Register your own RGB-D sequence and generate a map](ECOVI_Tutorial7_Task5)
## 

# ECOVI [7.4]: Merging RGB-D images on the basis of visual odometry with additional loop closure

## 1. Tutorial objectives

In the previous tutorial we merged several views together with the use of visual odometry, i.e. estimation of motion of the sensor based on features extracted from images. However, the resulting model of the environment was partially inconsistent due to the so called drift of the sensor, i.e. errors of the pose estimation that were in fact summed.

This problem might be overcomed by finding so called loops, i.e. using the pairwise registration for finding not only to the last frame, but to all previos frames and by a global optimization.


## 2. DisCODe task name
Spawn the [<b>ecovi:t7/GenerateMapWithLoopClosure</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t7/GenerateMapWithLoopClosure.xml) task.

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

Run the task. Read materials regarding the so-called <b>loop-closure</b>. 

   * <b>Explain the principle of the operation of loop closure</b>
   * <b>Analyze the resulting model of the scene</b>

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * J.Sprickerhof, A.Nüchter, K.Lingemann, J.Hertzberg. ["A Heuristic Loop Closing Technique for Large-Scale 6D SLAM"](http://www.google.pl/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0CCIQFjAA&url=http%3A%2F%2Fhrcak.srce.hr%2Ffile%2F112984&ei=pQTFVPD4Fc_Yar3ggtgJ&usg=AFQjCNG-65bgXKsDcvSAkfdtoXo9jE9EbA&sig2=ZaQi9WC8PEmkQKb7CZL8Pg&bvm=bv.84349003,d.d2s&cad=rja), AUTOMATIKA: časopis za automatiku, mjerenje, elektroniku, računarstvo i komunikacije 52.3 (2011): 199-222.
   * F.Lu and E.Milios, [Globally consistant range scan alignment for environmental mapping](http://www.google.pl/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCUQFjAA&url=http%3A%2F%2Fwww-robotics.usc.edu%2F~gaurav%2FCS547%2Fmilios_map.pdf&ei=YwfFVJ-BD4itaZmJgvAC&usg=AFQjCNFpow2tJsJNYCmDUqXun3nlPgj30Q&sig2=xE_BEdBPPlA270fl6wfbrg&bvm=bv.84349003,d.d2s), Auton. Robots, vol. 4, pp. 333–349, 1997

## 
Prev: [7.3: Merging RGB-D images on the basis of visual odometry](ECOVI_Tutorial7_Task3) 
Next: [7.5: Register your own RGB-D sequence and generate a map](ECOVI_Tutorial7_Task5)
