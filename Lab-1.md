## [Link to source code](https://github.com/AvniM/Web-Mobile/tree/master/Lab/Lab-1)

## Objective:
To create a page-responsive course registration application containing of two web pages.

## Code:
a.	courseSearch.html

I have created a launch page called courseSearch.html. To make it look like a real university page, I have added a navigation bar. The user can search the courses based on Term, Level and Career. If any option is not selected, an error message will be shown to the user. Upon searching, a list of courses will be displayed in a tabular format. There is an image that shows if that course is online or instructor based. Upon clicking of a particular image or course number link, a new page opens showing that course details. For all the pages, bootstrap class have been used and there is some styling done in css.

P.S.: The courses are hardcoded here. Upon clicking the search button, random 3 courses will be displayed from the hard-coded course list. Also, I have made use of “Lorem Ipsum” text as they are not real courses. 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/code1.PNG)

b.	courseApp.js (Javascript for courseSearch.html)

This javascript contains all the code behind random selection of course, randomly populating the table etc. 

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/code2.PNG)

c.	courseRegister.html

When the user clicks on the image or course url, it get redirected to this page. This page also contains the navigation bar. This page displays the course details. When the user clicks on Register button, a success message is displayed to the user. Also the available seats gets updated. Once the user is registered to the course, the register button gets disabled.

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/code3.PNG)

d.	courseRegister.js (Javascript for courseRegister.html)

This javascript contains code for fetching details for the selected course and populating the tables. It also contains code to register and updating of available seats.

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/code4.PNG)


## Output:
When the page loads..
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output1.PNG)

When the user clicks on search button without selecting all the options, an error message is displayed..
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output2.PNG)

On selecting the options and clicking search, the courses are displayed in tabular format. 
P.S : The text is “Lorem Ipsum”
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output3.PNG)

When the user clicks on either the image or the course url, a new page opens that displays that course details
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output4.PNG)

When the user clicks on Register button, a success message is displayed to the user. 
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output5.PNG)

Upon registering, the available seats gets updated and the Register button is disabled. 
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output6.PNG)

Both the html pages are RWD.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output7.PNG)

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-1/Documentation/output8.PNG)