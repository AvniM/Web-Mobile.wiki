## [Link to source code](https://github.com/AvniM/Web-Mobile/tree/master/Lab/Lab-5/Source)

## Objective:

1.	To create an android application for a simple pedometer.

2.	To create an android application for a face tracker that calculates the happiness and eye positions from the camera source. 


## Solution:

1.	I have completed the Step Counter application as follows:

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t1c1.PNG)

An incomplete application was provided with a list of TODOs. 

	Several global variables have been declared (before onCreate). 

	First, an instance of the SensorManager is generated using the method getSystemService(SENSOR_SERVICE)

	Then for that sensorManager, we get an Accelerometer sensor. Accelerometer is used to counting number of steps.

	For the next steps, I am getting views for Start button, Stop button and Steps Text View.


2.	The Face Tracker application is basically Android Vision. Since this is not a part of the course curriculum, Karthik has confirmed that we can use the code from the link he has provided. 

The code is executing fine and I will explain the main points:

	The onCreate method of the main activity requests camera permission if not already provided, otherwise it creates and starts the camera.

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t2c1.PNG)

	Next, in the createCameraSource method, instance of FaceDetector is created and is initialized with options to detect all classifications of faces and creates and instance of CameraSource, initialized with options. 
 
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t2c2.PNG)

	The main logic to draw a box with happiness %, left eye % and right eye% is in FileGraphic.java

	The draw function is overridden, and a canvas is drawn with calculated offsets. The happiness%, right eye% and left eye% is calculated using face.getIsSmilingProbability(), face.getIsRightEyeOpenProbability() and face.getIsLeftEyeOpenProbability() respectively.
 
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t2c3.PNG)


## Output:
**1.	Step Counter**


| User Interface | When Click on Start, and walk few steps |
| --- | --- |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t1o1.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t1o2.png) |


| As we walk, the count increases | On clicking Stop, #steps doesn’t increase when we walk |
| --- | --- |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t1o3.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t1o4.png) |



**2.	Face Tracker**

I have selected Google images of people with various levels of happiness and eye positions.


| Happy Person, Open Eyes | Happy Person, Half-closed eyes |
| --- | --- |
| Happiness = 98%, L. Eye = 100%, R. Eye = 99% | Happiness = 95%, L. Eye = 19%, R. Eye = 29% |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t2o1.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t2o2.png) |


| Unhappy Person, Open Eyes | 
| --- |
| Happiness = 28%, L. Eye = 99%, R. Eye = 86% |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-5/Documentation/t2o3.png) |


## Code:
The source code is uploaded to Github.