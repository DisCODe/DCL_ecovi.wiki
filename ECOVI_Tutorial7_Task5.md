Prev: [7.4: Merging RGB-D images on the basis of visual odometry with additional loop closure](ECOVI_Tutorial7_Task4)
## 

# ECOVI [7.5]: Register your own RGB-D sequence and generate a map

## 1. Tutorial objectives

The main goal of this tutorial is generation of your own maps. It is required that you generate maps of two types, i.e.:
   * created on the basis of frames taken by the camera moving inside of a room and observing its walls, which in fact will create a map of a room (in here called external map)
   * created from frames acquired by sensor moving around an object (internal map)
For this purpose you must prepare two different sequences of RGB-D images and use them for an off-line map building.

Each sequence must consist of 10 to 20 frames. <b>Please be aware that it is quite probable that you will have to manually reject some of the improper frames!</b> Hence in fact please collect more frames...;)

## 2. Usefull tasks
There are several DisCODe tasks that facilitate the map generation.

### Tasks for acquisition of RGB-D images
   * [<b>ecovi:t4/KinectRGBDViewer.xml</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t4/KinectRGBDViewer.xml.xml) - displays RGB and Depth images captured from Kinect, the <b>ImageWriter</b> component enables saving of images to harddrive (<b>do not forget to create a separate directories for your sequence and the change component filename property!</b>)

   * Alternativelly, you may use [<b>ecovi:t5/KinectXYZRGBCloudViewer.xml</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t5/KinectXYZRGBCloudViewer.xml.xml) - displays point cloud acquired from Kinect, however also contains the <b>ImageWriter</b> component, hence enables storing RGB-D images 

### Tasks for displaying/filtering of RGB-D images
   * [<b>ecovi:t5/RGBD2PCSequenceViewer.xml</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t5/RGBD2PCSequenceViewer.xml.xml) - loads RGB and D sequences and displays resulting point clouds

### Task for generation of maps
   * [<b>ecovi:t7/GenerateMapWithLoopClosure</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t7/GenerateMapWithLoopClosure.xml) - joins consecutive views, with detection of loop-closures and graph optimization. Enables to store the model in the form of XYZRGB and XYZSIFT clouds via the <b>Writer</b> component (<b>do not forget to change the filename property!</b>)

### Task for displaying the resulting model of the scene
   * [<b>ecovi:t6/DisplaySOM.xml</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t6/DisplaySOM.xml) - displays the SIFT Object Model (i.e. two resulting clouds XYZRGB and XYZSIFT) in one window

## 3. Step-by-step instruction

1. Create directory for your sequence of images

2. Use [<b>ecovi:t4/KinectRGBDViewer.xml</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t4/KinectRGBDViewer.xml.xml) task for storing the sequences of RGB and Depth images

3. Manually filter the sequence: display it with the [<b>ecovi:t5/RGBD2PCSequenceViewer.xml</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t5/RGBD2PCSequenceViewer.xml.xml) task, check whether it is consistent, check its overlappings with other frames etc.

4. Run the [<b>ecovi:t7/GenerateMapWithLoopClosure</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t7/GenerateMapWithLoopClosure.xml) task and generate the model of the scene, observe whether frames are merged properly - if not, reject invalid frames or acquire new images or - in the worst case - whole new sequence

5. Store the model of the scene to two point clouds

6. Generate a json file enabling to read the model of the scene as SIFT Object Model

```
- Exemplary SIFTObjectModel file
{
- Name and type of object model
    "name": "my_scene",
    "type": "SIFTObjectModel",
- Unused parameter (but must be present in file)
    "mean_viewpoint_features_number": "1",
- Names of files containing object model clouds
    "cloud_xyzsift": "my_scene_xyzsift.pcd",
    "cloud_xyzrgb": "my_scene_xyzrgb.pcd"
}
```

7. Load the scene with the use of the [<b>ecovi:t6/DisplaySOM.xml</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t6/DisplaySOM.xml) task


Good luck! :)

## 
Prev: [7.4: Merging RGB-D images on the basis of visual odometry with additional loop closure](ECOVI_Tutorial7_Task4)


<script type="text/javascript">
$.each($('.terminal'), function() {
    var lines = $(this).html().split('\n');
    var i = 0;
    var output = "";
    $.each(lines, function(){
        line = String(this);
        if (line) {
            if (line.substring(0, 1) == '-') {
                output += "<span class=\"bash-output\">" + line.substring(1) + "</span>\n";
            } else {
                output += "<span class=\"codeline\">" + line + "</span>\n";
            }
        }
    });
    $(this).html(output);
});

</script>
