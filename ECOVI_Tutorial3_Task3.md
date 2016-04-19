## 
Prev: [3.2: Recognition of a tea cover](ECOVI_Tutorial3_Task2) 
Next: [3.4: Naive Bayes Classifier - introduction](ECOVI_Tutorial3_Task4)
# ECOVI [3.3]: Recognition of a user object


## 1. Tutorial objectives

Use FLANN for the recognition of a user obect.
For this purpose:
   * save camera frame with object to a file,
   * crop the image so it will contain only the pixels belonging to the object.
   * use the resulting image as a reference in the task of FLANN-based object recognition in miages retrieved from the RGB camera of the Kinect sensor.

## 2. DisCODe tasks
   * [<b>ecovi:t3/KinectRGBViewer</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/KinectRGBViewer.xml) - for image retrieval.
   * [<b>ecovi:t3/KinectFlann</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/KinectFlann.xml) - for object recognition.

## 3. Structure of the KinectRGBViewer task
![](img/KinectRGBViewer.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Source</b> - retrieves image from the RGB camera of Kinect
   * <b>Window</b> - displays the retrieved image in window

<b>Flann</b> properties:
   * <b>distance</b> - a threshold for selection of valid matches
   * <b>recalculate_distance</b> - automatically calculates the distance
   * <b>print_stats</b> - turns on/off printing of matching statistics

## 4. Tutorial tasks

### 4.1 Take a picture of the object of interest.
   * Select the <b>Window</b> component in the Task Browser and play with the <b>distance</b> parameter.
   * Place the object in the field of view of the camera.
   * Press the <b>OnSaveImage0</b> button to write the currently retrieved frame to a file.

### 4.2 Prepare image
   * Open the ecovi/data/matching folder.
| %ICON{folder}% *home* | |
| %ICON{dot_ur}% %ICON{folder}% _[username]_ | your home directory |
| %ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *DCL* | base directory of all DCLs (component libraries) |
| %ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *ecovi* | |
| %ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *data* | directory containing ecovi-related datasets |
| %ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *matching* | directory for images used in this task |
   * Open image with GIMP.
   * Select the image segment that contains only the object of interest with the Rectangle selection tool (press "r").
   * Copy the selection (press "CTRL+c").
   * Paste the selection into new image (press "CTRL+SHIFT+v").
   * Save image as <b><my_filename.png></b> in ecovi/data/matching folder (press "CTRL+SHIFT+s", remember to add the <b>png</b> extension!).

### 4.3 Recognize the object
   * Run the [<b>ecovi:t3/KinectFlann</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/KinectFlann.xml) task.
   * Select the <b>Source0</b> component in the Task Browser.
   * Change the <b>pattern</b> of the name of the saved image (<b><my_filename.png></b>).
   * Select the <b>Flann</b> component in the Task Browser.
   * Uncheck the <b>recalculate_distance</b>.
   * Try to find the optimal value of the <b>distance</b> parameter.

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [CV6: Pattern classification](http://www.ia.pw.edu.pl/~wkasprza/did/CV6.pdf) ECOVI lectures
   * [CV8: Object recognition: model-to-image matching, graph search.](http://www.ia.pw.edu.pl/~wkasprza/did/CV8.pdf) ECOVI lectures
   * [SURF](http://docs.opencv.org/modules/nonfree/doc/feature_detection.html?highlight=surf#surf) Documentation of the OpenCV class
   * [FlannBasedMatcher](http://docs.opencv.org/doc/tutorials/features2d/feature_flann_matcher/feature_flann_matcher.html) Documentation of the OpenCV class
   * [FLANN](http://www.cs.ubc.ca/~mariusm/index.php/FLANN/FLANN) Website of the FLANN library
   * ["Fast Approximate Nearest Neighbors with Automatic Algorithm Configuration"](http://people.cs.ubc.ca/~mariusm/uploads/FLANN/flann_visapp09.pdf) a paper by Marius Muja and David G. Lowe, in International Conference on Computer Vision Theory and Applications (VISAPP'09), 2009

## 
Prev: [3.2: Recognition of a book cover](ECOVI_Tutorial3_Task2) 
Next: [3.4: Naive Bayes Classifier - introduction](ECOVI_Tutorial3_Task4)

