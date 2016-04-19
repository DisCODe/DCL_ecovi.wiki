##
Prev: [1.6: Color classification in the HSV colour space](ECOVI_Tutorial1_Task6)
# ECOVI [1.7]: Baboon nose


## 1. Tutorial objectives

Tune the parameters of the several image processing operations in order to obtain the best result. 

## 2. DisCODe task name

Spawn the [<b>ecovi:t1/HSVMorphology</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t1/HSVMorphology.xml) task.

## 3. DisCODe task structure
![](img/HSVMorphology.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>ColorConverter</b> - converts the colour spaces from one to another
   * <b>HSVClassifier</b> - performs the colour classification in the HSV space
   * <b>Morphology</b> - applies the morphological operator
   * <b>Window</b> - displays the processed image in window

## 4. Result
Binary images, with white pixels constituting the foreground (object) and black ones belonging to the background.


## 5. Tutorial tasks
Play with the properties of the <b>HSVClassifier</b> and <b>Morphology</b> components.

## 6. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * Description of [HSV colour space](http://en.wikipedia.org/wiki/HSV_color_space)
   * Description of [mathematical morphology](http://en.wikipedia.org/wiki/Mathematical_morphology)
   * [morphologyEx](http://docs.opencv.org/modules/imgproc/doc/filtering.html?highlight=morphology#void%20morphologyEx%28InputArray%20src,%20OutputArray%20dst,%20int%20op,%20InputArray%20kernel,%20Point%20anchor,%20int%20iterations,%20int%20borderType,%20const%20Scalar&%20borderValue%29) Documentation of the OpenCV function

##
Prev: [1.6: Color classification in the HSV colour space](ECOVI_Tutorial1_Task6)

