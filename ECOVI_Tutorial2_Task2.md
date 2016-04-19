## 
Prev: [2.1: 1D edge extraction](ECOVI_Tutorial2_Task1) 
Next: [2.3: Canny operator](ECOVI_Tutorial2_Task3)
# ECOVI [2.2]: 2D edge extration


## 1. Tutorial objectives

Analyse the result of composition of the edge extraction performed in two orthogonal directions.

## 2. DisCODe task name

Spawn the [<b>ecovi:t2/Edge2D</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t2/Edge2D.xml) task.

## 3. DisCODe task structure
![](img/Edge2D.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>VertEdge</b> - Filter2D with kernel resulting in vertical edges detection
   * <b>HoriEdge</b> - Filter2D with kernel resulting in horizontal edges detection
   * <b>Sum</b> - component performing a normalized sum of the two edge images
   * <b>Window</b> - displays the resulting images

<b>Sequence</b> properties:
   * <b>auto_next_image</b> - next image loading mode: next vs triggered (i.e. the component returns ext image from the sequence only when the handler is activated e.g. by pressing the <b>Next Image</b> button in GUI)
   * <b>auto_streaming</b> - streaming mode: auto vs triggered (i.e. the component returns image only when the handler is activated e.g. by pressing the <b>Stream Image</b> button in GUI)
   * <b>loop</b> - after the last of the images from the sequence the component will start once again from returning the first one
   * <b>sort</b> - sort image sequence by their names
   * <b>read_on_init</b> - Loads images right during the component initialization
   * <b>directory</b> - directory containing the images sequence
   * <b>pattern</b> - sequence loads only files with nemes fitting to a given pattern (regular expression)

Selected <b>Sequence</b> handlers:
   * <b>Next Image</b> - loads the next image from the sequence

<b>Filter2D</b> properties:
   * <b>kernel</b> - a convolution kernel (floating point matrix)
   * <b>norm</b> - a normalization factor

<b>Sum</b> properties:
   * <b>norm</b> - a normalization factor

## 4. Tutorial tasks
Experiment with the parameters of both the edge extraction and the composition in order to receive the best edges possible.


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [Filter2D](http://docs.opencv.org/modules/imgproc/doc/filtering.html#filter2d) Documentation of the OpenCV function

## 
Prev: [2.1: 1D edge extraction](ECOVI_Tutorial2_Task1) 
Next: [2.3: Canny operator](ECOVI_Tutorial2_Task3)

