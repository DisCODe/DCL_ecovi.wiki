## 
Prev: [4.1: Display RGB-D images from Kinect](ECOVI_Tutorial4_Task1) 
Next: [4.3: Load RGB-D images from hard drive](ECOVI_Tutorial4_Task3)
# ECOVI [4.2]: Save RGB-D images to hard drive

## 1. Tutorial objectives

Save RGB-D images to hard disk.

## 2. DisCODe task name
Spawn the [<b>ecovi:t4/KinectRGBDViewer</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t4/KinectRGBDViewer.xml) task.

## 3. DisCODe task structure
![](img/RGBDViewer.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>CameraNUI</b> - retrieves image from PrimeSense-based sensors
   * <b>ProcRain</b> - transforms the depth image into the so called rainbow image
   * <b>RGBDViewer</b> - displays the retrieved RGB-D image in window
   * <b>Window</b> - displays the depth image in window

<b>RGBDViewer</b> properties:
   * <b>directory</b> - directory in which the image files will be stored
   * <b>filename</b> - prefix used for generation of file names
   * <b>onSaveRGBDImage</b> - saves image RGB and depth images to two files (with postfixes _rgb and _depth respectively)

## 4. Tutorial tasks
Capture several RGB-D images to current directory.
For this purpose:
   * use the <b>onSaveRGBDImage</b> (<b>RGBDViewer</b> component) for every capturing of the currenty displayed RGB-D frames


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.

## 
Prev: [4.1: Display RGB-D images from Kinect](ECOVI_Tutorial4_Task1) 
Next: [4.3: Load RGB-D images from hard drive](ECOVI_Tutorial4_Task3)

