##
Prev: [1.1: Sequence viewer](ECOVI_Tutorial1_Task1) 
Next: [1.3: Morphology](ECOVI_Tutorial1_Task3)
# ECOVI [1.2]: Blur



## 1. Tutorial objectives

Apply a simple image processing operation - blur. 

## 2. DisCODe task name

Spawn the [<b>ecovi:t1/Blur</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t1/Blur.xml) task.

## 3. DisCODe task structure
![](img/Blur.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>Blur</b> - performs the gaussian blur operation
   * <b>Window</b> - displays the retrieved image in window

<b>Blur</b> properties:
   * kernel:<b>width</b> - width of the kernel (must be an odd number)
   * kernel:<b>height</b> - height of the kernel (must be an odd number)
   * sigma:<b>x</b> - standard deviation accodring to x image axis
   * sigma:<b>y</b> - standard deviation accodring to y image axis

## 4. Result
After spawning of the task a sequence of blurred images will be displayed.


## 5. Tutorial tasks
Select the <b>Blur</b> component in the Task Browser (widget on the lefloopt side of the GUI).
   * Change the gaussian kernel standard deviation in X and Y directions, observe the results.


## 6. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [GaussianBlur](http://docs.opencv.org/modules/imgproc/doc/filtering.html?highlight=blur#void%20GaussianBlur%28InputArray%20src,%20OutputArray%20dst,%20Size%20ksize,%20double%20sigmaX,%20double%20sigmaY,%20int%20borderType%29) Documentation of the OpenCV function

##
Prev: [1.1: Sequence viewer](ECOVI_Tutorial1_Task1) 
Next: [1.3: Morphology](ECOVI_Tutorial1_Task3)

