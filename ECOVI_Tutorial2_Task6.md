## 
Prev: [2.5: Scale Invariant Feature Transform ](ECOVI_Tutorial2_Task5) 
Next: [2.7: Calibration of camera (OpenCV dataset)](ECOVI_Tutorial2_Task7)
# ECOVI [2.6]: Comparison of features - a case study 


## 1. Tutorial objectives

Compare the work of Harris, SIFT and SURF feature detectors on real scenes and objects.

## 2. DisCODe task name

Spawn the [<b>ecovi:t2/FeatureComparison</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t2/FeatureComparison.xml) task.

## 3. DisCODe task structure
![](img/FeatureComparison.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves the image from sequence
   * <b>ColorConverter</b> - transforms the colour image into grayscale
   * <b>Blur</b> - blurs the image in order to reduce the noise
   * <b>Harris</b> - extracts corners
   * <b>SIFT</b> - extracts SIFT features
   * <b>Window</b> - displays the images with the extracted features

## 4. Tutorial tasks
Observe and discuss differences between the Harris, SIFT and SURF feature detectors.


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [Harris](http://opencv.willowgarage.com/documentation/cpp/imgproc_feature_detection.html?highlight=canny#cv-cornerharris) (Documentation of the OpenCV function)
   * [Example of Harris detector utilization](http://docs.opencv.org/doc/tutorials/features2d/trackingmotion/harris_detector/harris_detector.html) (OpenCV example)
   * [SIFT](http://docs.opencv.org/modules/nonfree/doc/feature_detection.html?highlight=sift#SIFT%20:%20public%20Feature2D) (Documentation of the OpenCV class)
   * [Introduction to SIFT](http://www.cs.ubc.ca/~lowe/keypoints/) (by David Lowe)

## 
Prev: [2.5: Scale Invariant Feature Transform ](ECOVI_Tutorial2_Task5) 
Next: [2.7: Calibration of camera (OpenCV dataset)](ECOVI_Tutorial2_Task7)

