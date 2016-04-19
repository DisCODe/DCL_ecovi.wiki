## 
Next: [1.2: Blur](ECOVI_Tutorial1_Task2)
# ECOVI [1.1]: Sequence Viewer


## 1. Tutorial objectives

Spawn a task responsible for loading a sequence of images from files.
Play with the properties of the Sequence component.

## 2. DisCODe task name

Spawn the [<b>ecovi:t1/SequenceViewer</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t1/SequenceViewer.xml) task.

## 3. DisCODe task structure
![](img/SequenceViewer.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>Window</b> - displays the retrieved image in window

<b>Sequence</b> properties:
   * <b>auto_streaming</b> - Streaming mode: auto vs triggered. When unchecked, the component returns image only when the <b>Stream Image</b> button is pressed in GUI
   * <b>auto_next_image</b> - Next image loading mode: next vs triggered. When unchecked,the sequence will return next image only when the <b>Next Image</b> button is pressed in GUI
   * <b>loop</b> - Loading mode: images loaded in the loop
   * <b>sort</b> - Sort image sequence by their names
   * <b>read_on_init</b> - Returns image right after start
   * <b>directory</b> - directory containing the images sequence
   * <b>pattern</b> - sequence loads only files with names fitting to a given pattern (regular expression)


## 4. Result
After spawning of the task a sequence of images will be displayed.



## 5. Tutorial tasks
Select the <b>Sequence</b> component in the Task Browser (widget on the lefloopt side of the GUI).

### 5.1 Switch to another sequence of images
   * Change <b>directory</b> from <b>opencv_classics</b> to <b>opencv_other</b>
   * Change <b>pattern</b> to <b>.*\.png</b>
   * press the <b>Reload sequence</b> button

### 5.2 Play with the properties of the Sequence working mode
   * <b>auto_streaming</b>, <b>auto_next_image</b>, <b>loop</b>

## 6. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.

## 
Next: [1.2: Blur](ECOVI_Tutorial1_Task2)

