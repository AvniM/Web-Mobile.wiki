## [Link to source code](https://github.com/AvniM/Web-Mobile/tree/master/Lab/Lab-2/Source)

## Task 1 Objective:
To create an online news app that makes asynchronous calls to API – BBC News API and displays the news results. 

## Code:
###a.	Html page
The launch page called home.html. This page toggles between Login and Register. The login behind login and register is not implemented as it is not in the scope.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2c1.PNG)

The search page(news.html) consists of two criteria by which a user can search news. They are search topic and news source. At least one of the search criteria needs to be selected. The news is displayed as heading, time and image. On clicking the image, the news article opens in a new tab.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2c2.PNG)

###b.	news.js (Javascript)
This javascript contains all the code behind toggle of login/register page, API call using ajax, error messages etc. 
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2c3.PNG)
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2c4.PNG)

## Output:
When the page loads..
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o1.PNG)

Toggle when user clicks on Register
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o2.PNG)

Login page logic not implemented, still all the mandatory fields needs to be entered.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o3.PNG)

When the user logs in or registers, the news page is loaded.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o4.PNG)

At least one criteria needs to be selected.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o5.PNG)

A proper message is displayed when no results are found
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o6.PNG)

News being displayed on the page
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o7.PNG)

When the user clicks on image, the article is displayed in new tab. 
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t2o8.PNG)


## Task 2 Objective:
To create Tic-Tac-Toe game using Angular JS.

## Code:
###a.	Html page
The html page contains the board with angular js element ng-repeat. The page displays the current player when game is in progress. When the game is complete, it displays the results along with an option to play a new game
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1c1.PNG)

###b. Javascript page
This page consists of all the game logic to set and reset the board when started. It checks if the game is over by checking rows, columns, diagonal and tie-case. It also contains the logic to flip a cell.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1c2.PNG)
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1c3.PNG)
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1c4.PNG)
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1c5.PNG)

###c. css page
The css page contains code for styling and displaying the elements.

## Output:
Home page. The game starts with player X’s turn
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1o1.PNG)

After a tile is clicked, message displays “Player O’s turn”
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1o2.PNG)

Diagonal win – Message displays who won. Also a new game button is enabled.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1o3.PNG)

Horizontal win
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1o4.PNG)

Tie situation.
![](https://github.com/AvniM/Web-Mobile/blob/master/Lab/Lab-2/Documentation/t1o5.PNG)