## Planning Documents

Placeholder

Inside our src folder, we have the following:

## Databases (package):
* 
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

This class also extends the Template.java class. This class creates the profile page that contains a profile picture, the user's basic info, as well as the number of books read and the number of followers they have.

### RegisterFrame.java

This class extends the Template.java class and enables the user to create their account.

### Template.java

This class extends the JFrame class, which is the container that we are using. This class serves as a template for all the other elements in the GUI package.

## Logic (package)
### Citation.java

This class is for future implementation of the citation machine that will be part of the application. It first grabs the JSONArray of authors from the Google API. Then it accounts for the amount of authors, as it changes how the citation will be formed. Once the cases are accounted for it grabs the rest of the relevant information for the citation and then combines it in the format of APA and returns the string. 

### GoogleJSON.java

Placeholder

## Main (package)
### Main.java


This will launch the application and combine all of our classes and UI's to work in a functional program. 

## Tests (package) 
### JUnitTests.java

This is our Junit file to test all of our classes and methods.

