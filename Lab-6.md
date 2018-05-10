## [Link to source code](https://github.com/AvniM/Web-Mobile/tree/master/Lab/Lab-6/Source)

## Objective:
To create an android application which integrates the following features into one application: a)Speech to text, b)Text to speech, c)SQLite

## Solution:
I have implemented the above requirements in my already existing application "Data Science CheatSheets":

When a user logins to the app, instead of clicking everything, he/she can use the hands-free (Siri) version. The user can ask the assistant to list the available topics (Speech-to-Text and Text-to-Speech). Also the user can add or delete a topic (SQLite).

## Code	 
**Home Activity**
The home activity consists of 4 image buttons. I had used **Constraint Layout and Grid layout** for this page. Now I have added Scrollview and Textview to view the Speech-To-Text and also I have added a mic button to say options. 

XML Code: 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/c1.PNG)

Part of SQLite Code:

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/c2.PNG)

Part of Activity Code: 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/c2.PNG)
 
 	 	 
## Video:
A [Video](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/video.mp4) of the application is uploaded to Github. The screenshots cannot be used to demo this application. So please check the video before seeing the output screenshots.
 	 
	 
## Output:

Home screen with assistant: 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o1.png)

Click on mic to select option: 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o2.png)

When selected 1, assistant fetches list of topics from database: 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o3.png)

When selected 2, assistant asks for topic to add

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o4.png)

Assistant says topic added. 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o5.png)

Lets check the list of topics again

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o6.png)

When selected 2, assistant asks for topic to delete: 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o7.png)

Assistant says topic deleted

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o8.png)

Lets check the list of topics again

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-6/Documentation/o9.png)
