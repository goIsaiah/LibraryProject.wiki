# Iteration 2

## User Stories

- Search for books 
- Forum 
- Accounts
- Ratings and Reviews

## Detailed Stories 
- Add Comments to Books \
   Expected: 8 days \
   Actual: 12 days 
- Database and API connections and Searching \
Expected 5 days \
Actual 5 days
- Login and register \
 Expected 4 days\
 Actual 11 days
- Ratings and Reviews \
 Expected 3 days\
 Actual 5 days

*** 
## Violations From Previous Plan
- Citation were not added in this iteration. 
- Recommendations are not added as it requires more from the database. 

# LibraryUI
This class is the main class container for all the GUI. The classes connected as of this iteration are as follows;
* Profile - Displays profile info
* RegisterFrame - Log in and Register 
* ForumPanel - Inputs and Outputs comments for books
* Template - The base GUI class 



# Forum
- CommentsPanel: This is where the comments are displayed. 
- CommentBlob: This is a container for a single comment. 
- CommentTextFeild: This is where the text input is added. 
- ForumPanel: The container for the classes above. 

![Forum](https://user-images.githubusercontent.com/29023871/224362053-8cfdbd8c-87e8-40cf-ba37-aacb573e0bcd.png)

# Rating.java
This class defines the attributes for a Rating. It accepts a User, and a Book object, so we can keep track of which user is rating which book.

# Review.java
This class defines the attributes for a Review, and is closely related to the Rating class. It also accepts a User and a Book object as a parameter, as well a String message where the user can type in their review. 

# RatingTest.java
This class tests the Rating.java class, and links it to the MySQL Database. As of right now, we have arbitrarily set the rating, however we plan for the next iteration to prompt the user to enter their own rating. Since this tests the mySQL Database as well, it is also an integration test.

# ReviewTest.java
This class tests the Review.java class and also links it to the MySQL Database. Similar to the RatingTests class, we have also arbitrarily set a message, however in the next iteration the user will be able to enter their own message. This test class also tests the mySQL Database.


