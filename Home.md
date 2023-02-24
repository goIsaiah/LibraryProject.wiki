## Planning Documents
To access planning document folder click [here](https://github.com/goIsaiah/LibraryProject/tree/master/Planning%20Documents).

To access the planning document for iteration 1, click [here](https://docs.google.com/document/d/1ugaHVDvSedYRwpCfkGmbZPcSzIySG3kk-meDSmvFmD4/edit?usp=sharing).

To access the Miro page for the UML's, click [here](https://miro.com/welcomeonboard/M0RJU3BYcThxaVFadkNYQ0xuNlJFYmZ5eG9KUHI3YUZNVkVVUzFRT0ZkS0hrN2FSQzZ0RmdBQ05UcHhJQTE5TnwzMDc0NDU3MzY2ODc0MTY5ODc2fDI=?share_link_id=658780374104).

***

## Pages Links
* [Bugs To Fix](https://github.com/goIsaiah/LibraryProject/wiki/Bugs-To-Fix)
***

# Iteration 1

## Architecture Sketch
[Sketch](https://drive.google.com/file/d/1uqfHhSfMRkHezxLL5jQIoiWwPb3bf-Bw/view?usp=share_link)
[Sketch-other-link](https://github.com/goIsaiah/LibraryProject/blob/master/Planning%20Documents/Flowchart.drawio.png)

In this iteration, the team was able to implement the a couple of high priority _user stories_ search books and registration functionality. In addition, several graphical interfaces were implemented such as 
* **LibraryUI**   - main GUI class that connects the other pages. 
* **Profile.java**  
* **MainPage.java** 
* **SearchPage.java** 
* **RegisterFrame.java**.

Some of the user stories are not implemented in this iteration such as the ability to add friends, get personalized recommendations and etc
because of issues with the GUI and database. In the next iteration, the team plans to implement a citation machine, fully functional log-in system, social media features and integrating the Google APi with search functionality. 





***

## Databases (package):

### bookmain.java

This class contains a public static void main and just ensures that the Book class is working as expected.

### UserDatabase.java

This class contains a database of all of the users in our library system.

### UserMain.java 

This class contains a public static void main and ensures that the User class is working as expected.

 ***
## Domain Objects (package)
### Book.java

This class contains all the required attributes and methods for the Book object.

### User.java

This class contains all the required attributes and methods for the User object.
## GUI (package)

### MainPage.java

This class extends the MainPageTemplate.java class and creates the main page for our library application.
### MainPageTemplate.java

This class extends the Template.java class, and this defines the template being used for the main page of our application. We make use of the imported javax.swing library. 

### Profile.java

This class creates the profile page that contains a profile picture, the user's basic info, as well as the number of books read and the number of followers they have.

### RegisterFrame.java

This class extends the Template.java class and enables the user to create their account.

### Template.java

This class extends the JFrame class, which is the container that we are using. This class serves as a template for all the other elements in the GUI package.

## Logic (package)
### AlreadyAFriendException.java

This class is quite simple and it contains the signature for an exception that is thrown if the user tries to friend a user that they already follow.

### Authentication.java

This class determines whether or not the user has a correct username and password, and therefore is verifying whether or not the user can access their account.
### Citation.java

This class is for future implementation of the citation machine that will be part of the application. It first grabs the JSONArray of authors from the Google API. Then it accounts for the amount of authors, as it changes how the citation will be formed. Once the cases are accounted for it grabs the rest of the relevant information for the citation and then combines it in the format of APA and returns the string. 

### GoogleJSON.java
This class is for future implementation of the Google API into BookMate allowing for a wider selection of books and better search functionality.

***

## Main (package)
### Main.java


This will launch the application and combine all of our classes and UI's to work in a functional program. 

## Tests (package) 
### JUnitTests.java

This is our Junit file to test all of our classes and methods within those classes. Currently, it tests the functionality of our Book and User classes, in addition to our Google JSON API.



