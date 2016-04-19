##
Prev: [1.4: Grayscale thresholding](ECOVI_Tutorial1_Task4) 
Next: [1.6: Color classification in the HSV colour space](ECOVI_Tutorial1_Task6)
# ECOVI [1.5]: Color classification in the RGB colour space


## 1. Tutorial objectives

Find the best threshold for a sequence of colour images.

## 2. DisCODe task name

Spawn the [<b>ecovi:t1/RGBClassification</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t1/RGBClassification.xml) task.

## 3. DisCODe task structure
![](img/RGBClassification.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>RGBClassifier</b> - performs the colour classification
   * <b>Window</b> - displays the processed image in window

<b>RGBClassifier</b> properties:
   * <b>threshold.low, threshold.high</b> - lower and upper limit of values classified as foreground (for r,g,b channels)

<b>Sequence</b> properties:
   * <b>auto_next_image</b> - Next image loading mode: next vs triggered. When unchecked,the sequence will return next image only when the <b>Next Image</b> button is pressed in GUI

## 4. Result
Binary images, with white pixels constituting the foreground (object) and black ones belonging to the background.


## 5. Tutorial tasks
Pause the sequence (turn the <b>auto_next_image</b> checkbox off), select one object/colour and play with the <b>RGBClassifier</b> thresholds in order to receive the resulting image with the pixels belonging only to this object. Run the sequence once again and check the results of the threshold application on other images.


## 6. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * Description of [RGB colour space](http://en.wikipedia.org/wiki/RGB_color_space)

##
Prev: [1.4: Grayscale thresholding](ECOVI_Tutorial1_Task4) 
Next: [1.6: Color classification in the HSV colour space](ECOVI_Tutorial1_Task6)

