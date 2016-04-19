## 
Prev: [2.4: Harris corner detector](ECOVI_Tutorial2_Task4) 
Next: [2.6: Comparison of features](ECOVI_Tutorial2_Task6)
# ECOVI [2.5]: Scale Invariant Feature Transform 


## 1. Tutorial objectives

Analysis of the result of SIFT extraction.

## 2. DisCODe task name

Spawn the [<b>ecovi:t2/SIFT</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t2/SIFT.xml) task.

## 3. DisCODe task structure
![](img/SIFT.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves the image from sequence
   * <b>ColorConverter</b> - transforms the colour image into grayscale
   * <b>SIFT</b> - extracts SIFT features
   * <b>Window</b> - displays the retrieved image in window

Useful <b>Sequence</b> handlers:
   * <b>onLoadNextImage</b> - loads the next image from the sequence

## 4. Tutorial tasks
Observe and discuss which image reqions generate SIFTs and which do not.


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [SIFT](http://docs.opencv.org/modules/nonfree/doc/feature_detection.html?highlight=sift#SIFT%20:%20public%20Feature2D) (Documentation of the OpenCV class)
   * [Introduction to SIFT](http://www.cs.ubc.ca/~lowe/keypoints/) (by David Lowe)

## 
Prev: [2.4: Harris corner detector](ECOVI_Tutorial2_Task4) 
Next: [2.6: Comparison of features](ECOVI_Tutorial2_Task6)

