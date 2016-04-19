## 
Prev: [3.3: Recognition of a user object](ECOVI_Tutorial3_Task3) 
Next: [3.5: Naive Bayes Classifier - your own OCR](ECOVI_Tutorial3_Task5) 
# ECOVI [3.4]: Naive Bayes Classifier - introduction

## 1. Tutorial objectives



## 2. DisCODe tasks

   *   [<b>ecovi:t3/BayesTraining</b>](https://github.com/tkornuta/DCL_ecovi/blob/master/tasks/t3/BayesTraining.xml)   - task responsible for Naive Bayes Classifier training and classification.

## 3. Structure of the BayesTraining task
![](img/BayesTraining.png)

For more details regarding the structure please click [here](img/legend.png).

Components:
   * <b>Sequence</b> - retrieves image from the RGB camera of Kinect.
   * <b>RGBClassifier</b> - performs the image binarization (cased on the colour classification).
   * <b>Contour</b> - extracts contours from the binary images.
   * <b>Sequence</b> - retrieves image from the RGB camera of Kinect.
   * <b>Moments</b> - describes each of the contours with a set of the moments.
   * <b>Bayes</b> - Bayes classifier.
   * <b>Window</b> - displays the retrieved image in window.

### 3.1 The <b>Bayes</b> component
Properties - section <b>Classifier</b>:
   * <b>Spatial moments</b> - if checked, training/recognition uses 10 spatial moments.
   * <b>Central moments</b> - if checked, training/recognition uses 7 central moments.
   * <b>Normalized central moments</b> - if checked, training/recognition uses 7 normalized central moments.
The selction is not exclusive, in particular all features might be used at once.

Properties - section <b>Recognition</b>:
   * <b>continuous</b> - tries to classify all of the objests classify in the incoming images.

Properties - section <b>Training</b>:
   * <b>class</b> - class of the object (training sample).
   * <b>continuous samples collection</b> - collects all samples from the incoming images (assumes that they belong to the <b>class</b>).

Most useful buttons:
   * <b>Training dataset add sample</b> - adds currently retrieved sample to the training dataset.
   * <b>Training dataset clear</b> - clear the possesed training dataset.
   * <b>Training dataset display</b> - displays the training dataset in the console.
   * <b>Bayes train classifier with dataset</b> -  trains the classifier.
   * <b>Bayes reset</b> - Resets the classifier.

## 4. Tutorial tasks

   * Run the <b>ecovi:t3/BayesTraining</b> task


### 4.1 Train classifier
#### 4.1.1 Collect the dataset associated with the "a" letters 
   * Select the <b>Bayes</b> component in the Task Browser.
   * Make sure that the <b>continuous samples collection</b> is unchecked (OFF).
   * Select the <b>Sequence</b> component in the Task Browser.
   * Set the <b>directory</b> to path/<b>training_a</b>.
   * Push the "Reload sequence" button.
   * Select the <b>Bayes</b> component in the Task Browser.
   * Set the <b>class</b> <b>1</b>.
   * Check the <b>continuous samples collection</b> (ON).
   * When collection is finished, uncheck the <b>continuous samples collection</b> (OFF).

#### 4.1.2 Collect the dataset associated with the "b" letters 
   * <b>Bayes</b>: Make sure that the <b>continuous samples collection</b> is unchecked (OFF).
   * <b>Sequence</b>: Set the <b>directory</b> to path/<b>training_b</b>.
   * <b>Sequence</b>: Push the "Reload sequence" button.
   * <b>Bayes</b>: Set the <b>class</b> <b>2</b>.
   * <b>Bayes</b>: Check the <b>continuous samples collection</b> (ON).
   * <b>Bayes</b>: When collection is finished, check the <b>continuous samples collection</b> (OFF).

#### 4.1.3 Collect the dataset associated with the "c" letters 
   * <b>Bayes</b>: Make sure that the <b>continuous samples collection</b> is checked (OFF).
   * <b>Sequence</b>: Set the <b>directory</b> to path/<b>training_c</b>.
   * <b>Sequence</b>: Push the "Reload sequence" button.
   * <b>Bayes</b>: Set the <b>class</b> <b>3</b>.
   * <b>Bayes</b>: Check the <b>continuous samples collection</b> (ON).
   * <b>Bayes</b>: When collection is finished, check the <b>continuous samples collection</b> (OFF).

#### 4.1.4 Train the classifier with training samples
   * <b>Bayes</b>: Press the <b>Training dataset display</b> button and make sure that the dataset is correct. 
   * <b>Bayes</b>: Press the <b>Bayes train classifier with dataset</b> button. 

### 4.2 Test the classifier
   * <b>Sequence</b>: Set the <b>directory</b> to path/<b>test_abc</b>.
   * <b>Sequence</b>: Push the <b>Reload sequence</b> button.
   * <b>Sequence</b>: Check the <b>Triggered</b> (ON).
   * <b>Bayes</b>: Check the <b>Recognition</b>:<b>continuous</b> (ON).

#### 4.2.1 Test the classifier
   * <b>Sequence</b>: Push the <b>Trigger</b> button.
   * Observe the recognized class in the console.
   * Analyze the results.





## 5. Materials
   * [DisCODe GUI](ECOVI_DisCODe) Running and stopping tasks with the use of DisCODe GUI.
   * [CV6: Pattern classification](http://www.ia.pw.edu.pl/~wkasprza/did/CV6.pdf) ECOVI lectures
   * [CV8: Object recognition: model-to-image matching, graph search.](http://www.ia.pw.edu.pl/~wkasprza/did/CV8.pdf) ECOVI lectures
   * [Naive Bayes Classifer](http://en.wikipedia.org/wiki/Naive_Bayes_classifier) Wikipedia
   * [BayesClassifer](http://docs.opencv.org/modules/ml/doc/normal_bayes_classifier.html) Documentation of the OpenCV class
   * [Image moments](http://en.wikipedia.org/wiki/Image_moment) Wikipedia
   * [Moments](http://docs.opencv.org/doc/tutorials/imgproc/shapedescriptors/moments/moments.html) Documentation of the OpenCV class



## 
Prev: [3.3: Recognition of a user object](ECOVI_Tutorial3_Task3) 
Next: [3.5: Naive Bayes Classifier - your own OCR](ECOVI_Tutorial3_Task5) 

