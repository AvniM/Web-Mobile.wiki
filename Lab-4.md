## [Link to source code](https://github.com/AvniM/Web-Mobile/tree/master/Lab/Lab-4/Source/)

## Objective:
To create an android application that contains manual and social login, sign up and various other activities with different layouts. 

## Solution:
I have implemented the following layouts and views in this application:

| Layouts | Views |
| --- | --- |
| Constraint Layout | TextView |
| Relative Layout | EditTextView |
| Grid Layout | ImageView |
| Table Layout | ListView |
| Linear Layout (Horizontal) | Button |
| Linear Layout (Vertical) | View |

## Application flow:
**a.	Main Activity**
The main activity consists of buttons for Sign in and Sign Up. I have used **Relative layout** for this page.

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/main.png)


**b.	Sign In Activity**
The login activity consists of manual login and Facebook(social) login with all proper validations. I have used **Relative Layout, Linear Vertical layout and Linear Horizontal layout** for this page.

This activity has a manual login, Facebook login and a toggle for Register in the bottom. When clicked on Facebook login, it connected with my Facebook credentials. We can logout by clicking the Logout button for Facebook. Validation for manual login consists of – invalid username/password and null check.


| Login Page | Facebook login | Validation | Validation |
| --- | --- | --- | --- |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login1.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login3.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login2.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login4.png) |


**c.	Sign Up Activity**
I have used **Relative Layout, Linear Vertical layout and Linear Horizontal layout** for this page.

The sign up activity consists of all required fields and also a toggle for Login in the bottom. Validation for manual login consists of – invalid password/ re-enter password and null check.

 	 	 
| Sign Up Page | Validation | Validation |
| --- | --- | --- |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/register1.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/register2.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/register3.png)

		 
**d.	Home Activity**
The home activity consists of 4 image buttons. I have used **Constraint Layout and Grid layout** for this page.

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/home.png)
 
**e.	Topics Activity**
The topics activity lists the topics and number of cheatsheets in a tabular format. I have used **Table Layout** for this page.

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/topics.png)

**f.	Cheat sheet Activity**
The cheat sheet activity lists all topics in a scrollable **list view**. When clicked on a topic, a toast says Downloading.

 	 	 
| Listview | ListView2 | Once Clicked |
| --- | --- | --- |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/cs1.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/cs2.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/cs3.png)

 	 	 
**g.	Settings and Help Activities**
The settings and help activities consists of **Linear Layout and Relative layout**.
Settings – Delete Account	Settings – Logout	Help

| Settings | Settings | Help |
| --- | --- | --- |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/settings1.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/settings2.png) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/help.png)

 	 	 
## Video:
A [Video](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/video.mp4) of the application is uploaded to Github.
 	 
	 
## Code:
The source code is uploaded to Github.