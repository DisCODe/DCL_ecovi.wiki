## 
Prev: [3.1: Matching with FLANN - a classical example](ECOVI_Tutorial3_Task1) 
Next: [3.3: Recognition of a user object](ECOVI_Tutorial3_Task3)
# ECOVI [3.2]: Recognition of a tea cover


## 1. Tutorial objectives

Recognition of a tea cover in the images received from the RGB camera of Kinect.

## 2. DisCODe task name

Spawn the [<b>ecovi:t3/KinectFlann</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/KinectFlann.xml) task.

## 3. DisCODe task structure
![](img/KinectFlann.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Source0</b> - retrieves image from the RGB camera of Kinect
   * <b>Source1</b> - retrieves image from files
   * <b>ClrCnv1,ClrCnv1</b> - convert RGB images to grayscale
   * <b>SURF0,SURF1</b> - extract SURF features from images
   * <b>Flann</b> - perform matching of descriptors with the use of FLANN algorithm
   * <b>Window</b> - displays the retrieved image in window

<b>Flann</b> properties:
   * <b>distance</b> - a threshold for selection of valid matches
   * <b>recalculate_distance</b> - automatically calculates the distance
   * <b>print_stats</b> - turns on/off printing of matching statistics

## 4. Tutorial tasks
Place the tea box in the field of view of the camera.
Select the <b>Flann</b> component in the Task Browser and play with the <b>distance</b> parameter.

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [CV6: Pattern classification](http://www.ia.pw.edu.pl/~wkasprza/did/CV6.pdf) ECOVI lectures
   * [CV8: Object recognition: model-to-image matching, graph search.](http://www.ia.pw.edu.pl/~wkasprza/did/CV8.pdf) ECOVI lectures
   * [SURF](http://docs.opencv.org/modules/nonfree/doc/feature_detection.html?highlight=surf#surf) Documentation of the OpenCV class
   * [FlannBasedMatcher](http://docs.opencv.org/doc/tutorials/features2d/feature_flann_matcher/feature_flann_matcher.html) Documentation of the OpenCV class
   * [FLANN](http://www.cs.ubc.ca/~mariusm/index.php/FLANN/FLANN) Website of the FLANN library
   * ["Fast Approximate Nearest Neighbors with Automatic Algorithm Configuration"](http://people.cs.ubc.ca/~mariusm/uploads/FLANN/flann_visapp09.pdf) a paper by Marius Muja and David G. Lowe, in International Conference on Computer Vision Theory and Applications (VISAPP'09), 2009


## 
Prev: [3.1: Matching with FLANN - a classical example](ECOVI_Tutorial3_Task1) 
Next: [3.3: Recognition of a user object](ECOVI_Tutorial3_Task3)

