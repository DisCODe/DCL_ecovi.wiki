## 
Next: [4.2: Save RGB-D images to hard drive](ECOVI_Tutorial4_Task2) 
# ECOVI [4.2]: Display RGB-D images from Kinect


## 1. Tutorial objectives

Acquisition of RGB-D images from Kinect.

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

## 4. Tutorial tasks
Retrieve the RGB-D image from Kinect.

In case of problems with starting the acquisition please try to run one of the Freenect viewers:
```
$ glview
```
or
```
$ freenect-glview
```


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.

## 
Next: [4.2: Save RGB-D images to hard drive](ECOVI_Tutorial4_Task2) 
 

