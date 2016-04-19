## 
Prev: [2.3: Canny operator](ECOVI_Tutorial2_Task3) 
Next: [2.5: Scale Invariant Feature Transform ](ECOVI_Tutorial2_Task5) 
# ECOVI [2.4]: Harris corner detector


## 1. Tutorial objectives

Familiarization with Harris-Stephens interest point extraction.

## 2. DisCODe task name

Spawn the [<b>ecovi:t2/Harris</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t2/Harris.xml) task.

## 3. DisCODe task structure
![](img/Harris.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves the image from sequence
   * <b>ColorConverter</b> - transforms the colour image into grayscale
   * <b>Harris</b> - performs Harris-Stephens-based extraction of the interest points
   * <b>Window</b> - displays the retrieved image in window

<b>Sequence</b> properties:
   * <b>auto_next_image</b> - next image loading mode: next vs triggered (i.e. the component returns ext image from the sequence only when the handler is activated e.g. by pressing the <b>Next Image</b> button in GUI)
   * <b>auto_streaming</b> - streaming mode: auto vs triggered (i.e. the component returns image only when the handler is activated e.g. by pressing the <b>Stream Image</b> button in GUI)
   * <b>loop</b> - after the last of the images from the sequence the component will start once again from returning the first one
   * <b>sort</b> - sort image sequence by their names
   * <b>read_on_init</b> - Loads images right during the component initialization
   * <b>directory</b> - directory containing the images sequence
   * <b>pattern</b> - sequence loads only files with nemes fitting to a given pattern (regular expression)

Selected <b>Sequence</b> handlers:
   * <b>Next Image</b> - loads the next image from the sequence

<b>Harris</b> properties:
   * <b>blockSize</b> - size of the considered neighborhood 
   * <b>apertureSize</b> - aperture parameter for the underlying Sobel operator
   * <b>k</b> - detector parameter (refer to the formula)
   * <b>thresh</b> - threshold used for selection of the detected points


## 4. Tutorial tasks
Select the <b>Harris</b> and try to change the component parameters in order to retrieve only the most "important" corners.


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [Harris](http://opencv.willowgarage.com/documentation/cpp/imgproc_feature_detection.html?highlight=canny#cv-cornerharris) (Documentation of the OpenCV function)
   * [Example of Harris detector utilization](http://docs.opencv.org/doc/tutorials/features2d/trackingmotion/harris_detector/harris_detector.html) (OpenCV example)

## 
Prev: [2.3: Canny operator](ECOVI_Tutorial2_Task3) 
Next: [2.5: Scale Invariant Feature Transform ](ECOVI_Tutorial2_Task5) 

