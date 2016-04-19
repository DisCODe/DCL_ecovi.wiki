## 
Prev: [4.2: Save RGB-D images to hard drive](ECOVI_Tutorial4_Task2) 
Next: [4.4: Segmentation of RGB-D images](ECOVI_Tutorial4_Task4)
# ECOVI [4.3]: Load RGB-D images from hard drive

## 1. Tutorial objectives
Load and display RGB-D images from hard disk.

## 2. DisCODe task name
Spawn the [<b>ecovi:t4/RGBDSequenceViewer</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t4/RGBDSequenceViewer.xml) task.

## 3. DisCODe task structure
![](img/RGBDLoader.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - two components responsible for loading images from disk
   * <b>Window</b> - displays the retrieved RGB-D image in window

<b>Sequence</b> properties:
   * <b>directory</b> - directory containing the image files
   * <b>pattern</b> - file name(s)

## 4. Tutorial tasks

### 4.1 Load the RGB channels.
   * Select the <b>RGBSequence</b> component in the Task Browser.
   * Set the <b>pattern</b> to filename containing the RGB channels.
   * press the <b>onSequenceReload</b> button.

### 4.2 Perform the same steps for Depth channel.

## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.

## 
Prev: [4.2: Save RGB-D images to hard drive](ECOVI_Tutorial4_Task2) 
Next: [4.4: Segmentation of RGB-D images](ECOVI_Tutorial4_Task4)

