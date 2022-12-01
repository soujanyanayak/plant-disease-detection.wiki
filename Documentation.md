
Soujanya Ravindra Nayak - snayak@horizon.csueastbay.edu

Lakshmi Salini Ivaturi - [livaturi@horizon.csueastbay.edu](mailto:livaturi@horizon.csueastbay.edu)


## Section 1. Execution Instructions: 
1. Github Repository with android application code

|![image](https://user-images.githubusercontent.com/24238837/204213537-22356298-be57-4790-be3e-f38301072b95.png)|
|:--:|
|_screenshot 1.1. directory view of github repo._|


2. Clone the repository from development branch or download the files from https://github.com/soujanyanayak/plant-disease-detection

|![image](https://user-images.githubusercontent.com/24238837/204208467-58434e48-1f42-486b-9bcc-fed3f20ecc2f.png)|
|:--:|
|_screenshot 1.2. directory view of directory after unzipping downloaded code._|

3. Launch the project in Android Studio from the main folder which consists of build.gradle file. This project is built based on project of [tflite-object-detection-android](https://developers.google.com/codelabs/tflite-object-detection-android#7).

|![image](https://user-images.githubusercontent.com/24238837/204208734-c5957f10-ab76-4ed1-b2da-f77836341af2.png)|
|:--:|
|_screenshot 1.3. Android Studio running project._|

4. Connect android phone and execute on the android device.

|![image](https://user-images.githubusercontent.com/24238837/204352205-878c904b-1712-4353-a69d-62557d9fa2be.png)|
|:--:|
|_screenshot 1.4. Android Studio running the application on android._|

## Section 2. Code Description
1. app/src/main/AndroidManifest.xml - configure the required permissions
2. app/src/main/Assets - tflite models are stored here. There are multiple tfilte models, saved after training for various epochs.
4. app/src/main/res/layout/activity_main.xml - User interface code of the android application is developed here
5. app/src/main/java/org/tensorflow/codelabs/objectdetection/MainActivity.kt - this file contains all the code to capture image, and process the results.
getCapturedImage() - Captures the image from the camera
runObjectDetection() - Process image via two object detectors i.e. one detector returns results for disease and another for leaf_results.
drawDetectionResult() - Draws bounding box on the image. Additionally it also calculates total area of leaf bounding boxes and diseases.

|![image](https://user-images.githubusercontent.com/24238837/204212480-68b18dc0-d312-42de-b810-57e2e2b1200f.png)|
|:--:|

## Section 3. Testing:

### 3.1: Starting application

|![image](https://user-images.githubusercontent.com/24238837/204354409-2760dd0a-0df5-4ee9-9f0f-232b36c0118e.png)|
|:--:|
|_screenshot 3.1a. Icon of Easy Farming Android app_|

|![image](https://user-images.githubusercontent.com/24238837/204354736-f890bdda-bb63-4add-a09c-dc155f8bf25d.png)|
|:--:|
|_screenshot 3.1b. Initial screen of android app_|

### 3.2: In the home screen, user can select a pre existing sample image or click on take photo to capture image that needs to be processed.

|![image](https://user-images.githubusercontent.com/24238837/204352205-878c904b-1712-4353-a69d-62557d9fa2be.png)|
|:--:|
|_screenshot 3.2a. Click on Take Photo_|

|<img src="https://user-images.githubusercontent.com/24238837/204441272-383a2c10-5efb-44a0-a628-99ad2efc35c1.png" width= "400">|
|:--:|
|screenshot 3.2b. screen shot of active image in your application you are going to process|

|<img src="https://user-images.githubusercontent.com/24238837/204443787-7677cdb9-4301-480c-9e71-bd05596705ef.png" width="400">|
|:--:|
|_screenshot 3.2c. screen shot of showing results of running your program._|

## Section 4. Comments:
We were able to implement Leaf detection and Disease detection. As second part of the project we are to detect the percentage of disease in the image. 

To detect percentage of infection, we took total of area of bounding box of disease and divided by all areas of bounding box of leaf. But we were supposed to find intersection of two bounding box to detect the percentage. We didn't do intersection as few leaves wouldn't have disease and each leaf would get a different percentage of infection. So we think it is same to take sum of areas of diseases divided by area of leaves same as taking intersection of bounding box of leaf and disease for each leaf and adding it.

Based on testing we performed we noticed 7 out of 10 images were rightly detected with disease and in all images model was able to detect leaves ie. 10 out of 10, but among those, the class of blight disease was more accurate than the other disease class like bacterial spot, yellow virus & mosaic virus.

This could be due to limited data set that was available to us. Most of the data available contained unrealistic scenarios single leaves plucked and placed on blank backgrounds. Such images were eliminated to keep only realistic images for training. this reduced the data size largely.

Additionally we don't know the authenticity of the dataset as some of the diseases like blight and bacterial spot can look very much alike and can cheat human eye. This is where our model can fails sometimes to detect bacterial spot.

## Section 5. Youtube video:
[Android app Demo on youtube](https://youtu.be/-Lvvb8iZxMc)