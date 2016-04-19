## 
Prev: [3.4: Naive Bayes Classifier - introduction](ECOVI_Tutorial3_Task4)
# ECOVI [3.5]: Naive Bayes Classifier - your own OCR

## 1. Tutorial objectives

The goal of this tutorial is to


## 2. DisCODe tasks

   * [<b>ecovi:t3/KinectRGBViewer</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/KinectRGBViewer.xml) - for image retrieval.
   *   [<b>ecovi:t3/BayesTraining</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/BayesTraining.xml)   - task responsible for Naive Bayes Classifier training and classification.

## 3. Tutorial tasks

### 3.1 Prepare your own datasets

#### 3.1.1 Prepare image
   * Open the ecovi/data/letters folder.
| %ICON{folder}% *home* | |
| %ICON{dot_ur}% %ICON{folder}% _[username]_ | your home directory |
| %ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *DCL* | base directory of all DCLs (component libraries) |
| %ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *ecovi* | |
| %ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *data* | directory containing ecovi-related datasets |
| %ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{empty}%%ICON{dot_ur}% %ICON{folder}% *letters* | directory for images used in this task |
   * Create directories for training datasets of each of five letter classes (e.g. my_traning_x) and one for test dataset (e.g my_test)

#### 3.1.2 Retrieve image with letters.
It may be one image, containing all letters from all datasets, including training and test.
Write at least 12 letters for each of 5 classes.
Remember to choose those classes of letters, that consist of a single segment (!).
   * Write letters on a piece of paper.
   * Spawn the [<b>ecovi:t3/KinectRGBViewer</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/KinectRGBViewer.xml) task.
   * Place the paper with letters written on it in the field of view of the camera.
   * Select the <b>Window</b> component in the Task Browser.
   * Set the desired <b>directory</b> path and <b>filename</b>.
   * Press the <b>OnSaveImage0</b> button to write the currently retrieved frame to a file.


#### 3.1.3 Prepare training and test datasets
   * Open the ecovi/data/<b><your_directory></b> folder.
   * Open the  retrieved  <b><your_filename></b> image with GIMP.

For every letter in the image:
   * Select the region of the image that contains only a single letter with the Rectangle selection tool (press "r").
   * Copy the selection (press "CTRL+c").
   * Paste the selection into new image (press "CTRL+SHIFT+v").
   * Save the image as a new file in the proper folder (press "CTRL+SHIFT+s", remember to add the <b>png</b> extension!).

Divide samples into training and test datasets in proportions 5:1.

#### 3.1.4 Train the classifer
   * Spawn the [<b>ecovi:t3/BayesTraining</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/BayesTraining.xml) task.
   * Select the set of moments used in this experiment.
   * Train the classifier with all classes (as described in the previous task 3.4).

#### 3.1.5 Test classifier
   * Test the discriminative power of the classifier on both training and test datasets.
   * Collect data and fill the report form.
   * Discuss the results.

Perform 3.1.4 and 3.1.5 for all three combinations of features (only spatial, only central, only normalized central).


## 4. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [CV6: Pattern classification](http://www.ia.pw.edu.pl/~wkasprza/did/CV6.pdf) ECOVI lectures
   * [CV8: Object recognition: model-to-image matching, graph search.](http://www.ia.pw.edu.pl/~wkasprza/did/CV8.pdf) ECOVI lectures
   * [Naive Bayes Classifer](http://en.wikipedia.org/wiki/Naive_Bayes_classifier) Wikipedia
   * [BayesClassifer](http://docs.opencv.org/modules/ml/doc/normal_bayes_classifier.html) Documentation of the OpenCV class
   * [Image moments](http://en.wikipedia.org/wiki/Image_moment) Wikipedia
   * [Moments](http://docs.opencv.org/doc/tutorials/imgproc/shapedescriptors/moments/moments.html) Documentation of the OpenCV class

## 
Prev: [3.4: Naive Bayes Classifier - introduction](ECOVI_Tutorial3_Task4)
