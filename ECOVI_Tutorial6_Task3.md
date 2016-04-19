## 
Prev: [6.2: Recognize object by grouping of correspondences](ECOVI_Tutorial6_Task2)

# ECOVI [6.3]: Create your own model and use it for recognition

## 1. Tutorial objectives

In this tutorial you will have to recognize your object.
For this purpose you must generate its model and load it in the textured object recognition task.

### 1.1. Generation of a user object
   * Prepare your own JSON file containing the description of the object

```
- Exemplary file containing the desription of your object
{
- Name of the model
    "name": "lipton_green_tea_citrus",
- Files containing textures for all six sides of cuboid
    "left": "left.jpg",
    "right": "right.jpg",
    "front": "front.jpg",
    "back": "back.jpg",
    "top": "top.jpg",
    "bottom": "bottom.jpg",
- Real dimensions of your object
    "width": "150",
    "height": "60",
    "depth": "40"
}
```
   * Place the file in the same directory as files containing textures of the cuboid


   * Spawn the [<b>ecovi:t6/GenerateCuboidRGBSIFTPointClouds</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t6/GenerateCuboidRGBSIFTPointClouds.xml) task.

   * Change <b>dataJSONname</b> property of the <b>Generator</b> component - enter path and name of your JSON file describing the parameters of the model.

   * Set model resolution.

   * Select the <b>Writer</b> component, set resulting <b>filename</b>
   * Press <b>writeXYZRGB</b> button to store the dense colour cloud to file
   * Press <b>writeXYZSIFT</b> button to store the sparse feature cloud to file

   * Create your own SIFTObjectModel JSON file 

```
- Exemplary SIFTObjectModel file
{
- Name and type of object model
    "name": "loyd_kinect",
    "type": "SIFTObjectModel",
- Unused parameter (but must be present in file)
    "mean_viewpoint_features_number": "155",
- Names of files containing object model clouds
    "cloud_xyzsift": "lipton_xyzsift.pcd",
    "cloud_xyzrgb": "lipton_xyzrgb.pcd"
}
```

   * Place the file in the same directory as files containing clouds od the model


### 2.1. Recognition of a user object

   * Spawn the [<b>ecovi:t6/RecognizeSOM</b>](https://github.com/DisCODe/DCL_ecovi/blob/master/tasks/t6/RecognizeSOM.xml) task.

   * Change the <b>filenames</b> property of the <b>SOMJSONReader</b> component to path and name of the SIFTObjectModel file containing your object.

   * Press the <b>loadModels</b> in order to load the model


## 
Prev: [6.2: Recognize object by grouping of correspondences](ECOVI_Tutorial6_Task2)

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