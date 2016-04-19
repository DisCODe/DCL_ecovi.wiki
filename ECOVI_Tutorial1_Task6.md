##
Prev: [1.5: Color classification in the RGB colour space](ECOVI_Tutorial1_Task5) 
Next: [1.7: Baboon nose](ECOVI_Tutorial1_Task7)
# ECOVI [1.6]: Color classification in the HSV colour space


## 1. Tutorial objectives

Find the best threshold for a sequence of colour images.

## 2. DisCODe task name

Spawn the [<b>ecovi:t1/HSVClassification</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t1/HSVClassification.xml) task.

## 3. DisCODe task structure
![](img/HSVClassification.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>ColorConverter</b> - converts the colour spaces from one to another
   * <b>HSVClassifier</b> - performs the colour classification in the HSV space
   * <b>Window</b> - displays the processed image in window

<b>HSVClassifier</b> properties:
   * <b>threshold.low, threshold.high</b> - lower and upper limit of values classified as foreground (for h,s,v channels)

## 4. Result
Binary images, with white pixels constituting the foreground (object) and black ones belonging to the background.


## 5. Tutorial tasks
Select the <b>HSVClassifier</b> component in the Task Browser (widget on the lefloopt side of the GUI).
   * 


## 6. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * Description of [HSV colour space](http://en.wikipedia.org/wiki/HSV_color_space)

##
Prev: [1.5: Color classification in the RGB colour space](ECOVI_Tutorial1_Task5) 
Next: [1.7: Baboon nose](ECOVI_Tutorial1_Task7)

