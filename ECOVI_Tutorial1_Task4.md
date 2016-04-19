##
Prev: [1.3: Morphology](ECOVI_Tutorial1_Task3) 
Next: [1.5: Color classification in the RGB colour space](ECOVI_Tutorial1_Task5)
# ECOVI [1.4]: Grayscale thresholding


## 1. Tutorial objectives

Find the best binarization threshold for a sequence of grayscale images.

## 2. DisCODe task name

Spawn the [<b>ecovi:t1/Threshold</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t1/Threshold.xml) task.

## 3. DisCODe task structure
![](img/Threshold.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>Threshold</b> - performs the thresholding
   * <b>Window</b> - displays the processed image in window

<b>Threshold</b> properties:
   * <b>type</b> - type of thresholding (please chech the documentation of the [threshold](http://docs.opencv.org/modules/imgproc/doc/miscellaneous_transformations.html?highlight=threshold#double%20threshold%28InputArray%20src,%20OutputArray%20dst,%20double%20thresh,%20double%20maxval,%20int%20type%29) function)
   * <b>maxval</b> -  maximum value to use with the THRESH_BINARY and THRESH_BINARY_INV thresholding types.
   * <b>tresh</b> - treshold value, used for classification of pixels constituting the foreground and background basing on their intensities

## 4. Result
Binary images, with white pixels constituting the foreground (object) and black ones belonging to the background.


## 5. Tutorial tasks
Select the <b>Threshold</b> component in the Task Browser (widget on the lefloopt side of the GUI).
   * play with the value of the <b>thresh</b> in order to filter the chessboard squares from the background


## 6. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [threshold](http://docs.opencv.org/modules/imgproc/doc/miscellaneous_transformations.html?highlight=threshold#double%20threshold%28InputArray%20src,%20OutputArray%20dst,%20double%20thresh,%20double%20maxval,%20int%20type%29) Documentation of the OpenCV function

##
Prev: [1.3: Morphology](ECOVI_Tutorial1_Task3) 
Next: [1.5: Color classification in the RGB colour space](ECOVI_Tutorial1_Task5)

