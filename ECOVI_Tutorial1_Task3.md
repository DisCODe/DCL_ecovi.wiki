##
Prev: [1.2: Blur](ECOVI_Tutorial1_Task2) 
Next: [1.4: Grayscale thresholding](ECOVI_Tutorial1_Task4)
# ECOVI [1.3]: Morphology


## 1. Tutorial objectives

Apply one of a several types of morphological operators. 

## 2. DisCODe task name

Spawn the [<b>ecovi:t1/Morphology</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t1/Morphology.xml) task.

## 3. DisCODe task structure
![](img/Morphology.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>Morphology</b> - applies the morphological operator
   * <b>Window</b> - displays the processed image in window

<b>Morphology</b> properties:

   * <b>type</b> - type of operators (morphological opening, closure, tophat, blackhat, gradient)
   * <b>iterations</b> - number of iterations

## 4. Result
Images with the selected morphological operators applied.


## 5. Tutorial tasks
Select the <b>Morphology</b> component in the Task Browser (widget on the lefloopt side of the GUI).
   * Change the type of a morphological operation, play with number of iterations.


## 6. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * Description of [mathematical morphology](http://en.wikipedia.org/wiki/Mathematical_morphology)
   * [morphologyEx](http://docs.opencv.org/modules/imgproc/doc/filtering.html?highlight=morphology#void%20morphologyEx%28InputArray%20src,%20OutputArray%20dst,%20int%20op,%20InputArray%20kernel,%20Point%20anchor,%20int%20iterations,%20int%20borderType,%20const%20Scalar&%20borderValue%29) Documentation of the OpenCV function

##
Prev: [1.2: Blur](ECOVI_Tutorial1_Task2) 
Next: [1.4: Grayscale thresholding](ECOVI_Tutorial1_Task4)

