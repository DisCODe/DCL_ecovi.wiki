## 
Next: [2.2: 2D edge extraction](ECOVI_Tutorial2_Task2) 
# ECOVI [2.1]: 1D edge extration


## 1. Tutorial objectives

Play with the convolution filters resulting in edges extraction.

## 2. DisCODe task name

Spawn the [<b>ecovi:t2/Edge1D</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t2/Edge1D.xml) task.

## 3. DisCODe task structure
![](img/Edge1D.png)

For more details regarding the structure please click [here](img/legend.png) 

Components:
   * <b>Sequence</b> - retrieves image from sequence
   * <b>Filter2D</b> - applies a filter on an image
   * <b>Window</b> - displays the retrieved image in window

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
   * <b>kernel</b> - convolution kernel (floating point matrix)
   * <b>norm</b> - normalization factor

## 4. Tutorial tasks
Select the <b>Filter2D</b> component in the Task Browser (widget on the lefloopt side of the GUI).

### 4.1 Bluring 1
   * Change <b>kernel</b> to <b>1 1 1; 1 1 1; 1 1 1</b>
   * Change <b>norm</b> to <b>0.11111</b>

### 4.2 Bluring 2
   * Change <b>kernel</b> to <b>10 10 10; 10 10 10; 10 10 10</b>
   * Change <b>norm</b> to <b>0.011111</b>


### 4.3 Vertical edge detection 1
   * Change <b>kernel</b> to <b>1 1 1; 0 0 0; -1 -1 -1</b>
   * Change <b>norm</b> to <b>1</b>

### 4.4 Vertical edge detection 2
   * Change <b>kernel</b> to <b>5 5 5; 0 0 0; -5 -5 -5</b>
   * Change <b>norm</b> to <b>1</b>

### 4.5 Horizontal edge detection 1
   * Change <b>kernel</b> to <b>1 0 -1; 1 0 -1; 1 0 -1</b>
   * Change <b>norm</b> to <b>1</b>

### 4.6 Horizontal edge detection 2
   * Change <b>kernel</b> to <b>5 0 -5; 5 0 -5; 5 0 -5</b>
   * Change <b>norm</b> to <b>1</b>


## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [Filter2D](http://docs.opencv.org/modules/imgproc/doc/filtering.html#filter2d) Documentation of the OpenCV function

## 
Next: [2.2: 2D edge extraction](ECOVI_Tutorial2_Task2) 

