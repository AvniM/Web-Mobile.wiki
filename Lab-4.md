--------------------------------------------------------------------------------------------------------------------------------------
CS5590 Mobile – Lab 4 –Report
#26, Avni Mehta
--------------------------------------------------------------------------------------------------------------------------------------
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
The main activity consists of buttons for Sign in and Sign Up. I have used Relative layout for this page.

**b.	Sign In Activity**
The login activity consists of manual login and Facebook(social) login with all proper validations. I have used Linear Vertical layout and Linear Horizontal layout for this page.


| This activity has a manual login, Facebook login and a toggle for Register in the bottom.	| When clicked on Facebook login, it connected with my Facebook credentials. We can logout by clicking the Logout button for Facebook. | Validation for manual login – invalid username/password | Validation for manual login |
| --- | --- | --- | --- |
| ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login1.PNG) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login2.PNG) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login3.PNG) | ![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-4/Documentation/login4.PNG) |

**c.	Sign Up Activity**
I have used Linear Horizontal Layout and Linear Vertical Layout for this page.
The sign up activity consists of all required fields and also a toggle for Login in the bottom	Validation for sign up activity	Validation for sign up activity
 	 	 

d.	Home Activity
The home activity consists of 4 image buttons. I have used Grid layout for this page.
 
e.	Topics Activity
The topics activity lists the topics and number of cheatsheets in a tabular format. I have used Table Layout for this page.
 

f.	Cheat sheet Activity
The cheat sheet activity lists all topics in a scrollable list view. When clicked on a topic, a toast says Downloading.
List view of topics..	Scrollable	When clicked on Machine Learning
 	 	 


g.	Settings and Help Activities
The settings and help activities consists of Linear Layout and Relative layout.
Settings – Delete Account	Settings – Logout	Help
 	 	 

Code:
The source code is uploaded to Github.
