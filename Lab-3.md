## [Link to source code](https://github.com/AvniM/Web-Mobile/tree/master/Lab/Lab-3/Source)

## Task 1 Objective:
Create an application to display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API)

## Code:

The HTML page contains the input and search button. I have reused alot from my previous code of news application.
The Javascript contains the main logic to call Youtube API, pass parameters and get the results.
The css page contains code for styling and displaying the elements.

Here, I am calling API, getting top 10 results, setting the results into the videos array, and displaying proper error messages.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/code1.PNG)

## Output:
When the page loads..
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/output11.PNG)

When the user hits Search button without entering any keywords, the API will fetch Top 10 videos trending that time.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/output12.PNG)

Upon searching by keywords, top 10 videos will be embedded along with their titles
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/output13.PNG)

When the user plays the embedded videos,
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/output14.PNG)


## Task 2 Objective:
Get twitter friends list using twitter API and visualize them through D3.JS

## Code:
The html page displays the friends and friends of friends as a tree. The code has been reused from the previous in class exercise of d3.js.
The css page contains code for styling and displaying the elements.

The Javascript contains the API call, where screen_name and #records is passed as parameter and the resulting array is stored into a dictionary.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/code2.PNG)

The JSON file created is:
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/input.PNG)

## Output:
The output is in the form of a tree.
The Root level is the name that is queried.
The First level are the friends of root level.
The second level are the friends of friends.

![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/output21.PNG)

We can drag and drop the items in the tree
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-3/Documentation/output22.PNG)