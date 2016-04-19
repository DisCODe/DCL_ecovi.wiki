## 
Prev: [2.2: 2D edge extraction](ECOVI_Tutorial2_Task2) 
Next: [2.4: Harris corner detector](ECOVI_Tutorial2_Task4)
# ECOVI [2.3]: Canny edge detection


## 1. Tutorial objectives

Familiarization with the Canny operator.

## 2. DisCODe task name

Spawn the [<b>ecovi:t2/Canny</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t2/Canny.xml) task.

## 3. DisCODe task structure
![](img/Canny.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves the image from sequence
   * <b>ColorConverter</b> - transforms the colour image into grayscale
   * <b>Blur</b> - blurs the image in order to reduce the noise
   * <b>Canny</b> - performs Canny-based edges detection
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

<b>Canny</b> properties:
   * <b>kernelSize</b> - size of the kernel of the Gaussian filter
   * <b>lowerThreshold</b> - the first threshold for the hysteresis procedure
   * <b>upperThreshold</b> - the second threshold for the hysteresis procedure (Canny suggested a ratio of lower:upper threshold of 3:1)

## 4. Tutorial tasks
Select the <b>Canny</b> component and try to tune the component properties (thresholds) in order to retrieve only the "important" edges.


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [Canny](http://opencv.willowgarage.com/documentation/cpp/imgproc_feature_detection.html?highlight=canny#Canny) (Documentation of the OpenCV function)
   * [Example of Canny utilization](http://docs.opencv.org/doc/tutorials/imgproc/imgtrans/canny_detector/canny_detector.html) (OpenCV example)

## 
Prev: [2.2: 2D edge extraction](ECOVI_Tutorial2_Task2) 
Next: [2.4: Harris corner detector](ECOVI_Tutorial2_Task4)

