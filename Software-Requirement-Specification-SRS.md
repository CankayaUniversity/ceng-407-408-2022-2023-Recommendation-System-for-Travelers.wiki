# 1 INTRODUCTION

A recommendation system for travelers is a mobile application that learns the location of the user, is located in the area between the distance values entered by the user, shows and informs the location of the place or places that the travelers want to go, and if desired, guides the user to the place accepted in the system. This system includes Live Location Tracking and Navigator. Additionally, the system uses Google API.[1][2]

## 1.1 Purpose

The purpose of the document is to give a detailed description of the requirements for the “Recommendation System for Travelers” project. This application aims that users who will use the application called “Travelers” can easily find the places they can visit, share and evaluate from the people who are interested in traveling. This document describes the requirement of the project in detail.


## 1.2 Scope of Project

“Recommendation system for Travelers” is a GPS-Based mobile application that helps users to find and discover new historical places or natural areas based on the user's current GPS location and recommending places to go. There are other features such as the application drawing a route for the specified location and users can upload and share photos to the system. This information will form the basis for the recommended results displayed to the user. The administrator also uses this application to manage the system and limit inappropriate or prohibited posts by the social platform and delete users from the platform when necessary. In addition, if there is a malfunction in the application structure, the administrator can directly handle and manage the situation.
System information is stored in a web-based data store. System information is stored in a web-based data store. The stored data is filtered and transferred to the user interface and used. In addition, the GPS of the device used by the user must be turned on for the user's instant location to be known by the system. While the GPS shows the instant location, the system suggests and shows the details of the nearby areas by taking the instant location data from the user according to the radius range determined by the user.


## 1.3 Glossary

API: API stands for Application Programming Interface.

API Key: This is the key required to use the API.

Geolocation: The process or technique of identifying the geographical location of a person or device using digital information processed via the internet.

Machine Learning: ML is a subset of AI (artificial intelligence) that focuses on creating systems based on data they have learned.[3]

User: A person who uses or operates something.

iOS: A mobile operating system created by Apple.

Android: A mobile operating system created by America; Google.

Flutter: Flutter is an Open-Source UI SDK developed by Google.[4]

Dart: Dart is an Open-Source, client-side programming language.[5]

Swift: A programming language created by Apple to develop applications for iOS, Mac, Apple TV, and Apple Watch.[6]

SwiftUI: SwiftUI is a framework designed to be used with Swift.

Emulator: An emulator is a special software that allows you to use computers like a tablet or a phone.

Provider: It provides that the created components can be accessed by the contexts and that the rendering process is performed again when these contexts are updated. 

Firebase: Provides detailed documentation and cross-platform SDKs to help you build and ship apps on Android and iOS.[7]


# 2 OVERALL DESCRIPTION

## 2.1 Product Perspective
Recommendation System for Travelers project that has the purpose of recommending places to visit such as historical places, natural environments, etc. This section will give an overview of the system. The system is made to specify and organize the details to be done in the project. 


### 2.1.1 Development Methodology
For developing the project, we have planned to use the Waterfall software development methodology, as known as the Waterfall model.[8] The waterfall model uses a logical progression, similar to the direction water flows over the edge of a cliff. We planned to divide the project into equal parts in our group and to unite it after everyone did the task given in their field according to the determined requirements.



## 2.2 User Characteristics
Two types of users interact with the system: admin and user.

### 2.2.1 User
•	Users must have internet access and any mobile device to use the application.

•	The user must activate GPS for giving the system to the current location.

### 2.2.2 Admin
•	Admin should know the system well and be able to intervene when necessary. 

•	Admin must know how to use a computer and phone.

•	Admins must have internet access and any mobile device to use the application.

# 3 REQUIREMENTS SPECIFICATION

## 3.1 External Interface Requirements 

### 3.1.1 User Interface

The user interface must be easy-to-use and clear because the app's target users are general users, and for that reason, the possible errors should be minimized. In case of an error, error messages should be clear and understandable. The user interface should be designed in such a way that user can clearly show their current location on the map and the places they want to go or are recommended by the app. The target user of this app are people who are indecisive about where to see when traveling.

Flexibility and efficiency, Aesthetic and minimalist design, Help and documentation, as well as a design for the user to better use the given design, are being applied.


### 3.1.2 Hardware Interfaces 

The project is a mobile-based application. The client-side application will be developed as an Android and iOS application. To use the application user must have an Android or iOS-based operating system device. Since the application will work on the map, location permission must be given from the d used. Also, if the user wants to add a photo of the places they visited, camera and gallery access are needed.

### 3.1.3 Software Interfaces 

To develop the application, Flutter is the main programming language for Android devices, and for iOS devices, Swift programming language will be used. The application will support Android and iOS. To develop this application, Google’s database Google API will be used. Also, we are using GPS for location services.

### 3.1.4 Communications Interfaces 

To send the user's instant location to the system, the user's internet and GPS must be enabled.

## 3.2 Functional Requirements

### 3.2.1 Open Page

•	Login

•	Register

•	Exit

Use Case Diagram:
 
![open_page](https://user-images.githubusercontent.com/81471364/229243274-bbb9185c-ec13-4734-952a-a17afdc75c70.png)

Use Case Name: Open Page

Use Case Number: UC-1

Actors: User

Overview:

Users will use this use case to log in to the page.

Pre-Conditions:
- An Internet connection is required to open the page.

Post-Conditions:
- Users must log in to use the app.

Flow Description:
- The user clicks the “Register” button to register to the application.
- When the user clicks the “Login” button, they are redirected to the login screen.

### 3.2.2 Register Page

•	Register

•	Exit

Use Case Diagram:
 
![register_page](https://user-images.githubusercontent.com/81471364/229243381-71b152e0-bceb-4214-be7c-6e5135c4dd13.png)

Use Case Name: Register Page

Use Case Number: UC – 2

Actors: User

Overview:

In this use case, users register to the system.

Related Use Cases: UC – 1

Pre-Conditions:
- Users must log in to the register page.
- Users should not be registered in the system before.

Post-Conditions:
- When users fill in the required information correctly, they are successfully registered in the system.

Flow Description:
- The system expects users to enter their “Username”, “Email” and “Password” correctly.
- The system checks whether the users have this information in the database.
- If there is an error, it is indicated on the screen. Re-enters user information.

Alternative Flow Description
- If the user has registered in the system before, the application gives a warning and is redirected to the login page.

### 3.2.3 User Login Page

•	Login

•	Forgot My Password

•	Exit

Use Case Diagram: 
 
![user_login_page](https://user-images.githubusercontent.com/81471364/229243455-a93a03f1-8b71-4476-b585-eb74bf4d901c.png)

Use Case Name: User Login Page

Use Case Number: UC – 3

Actors: User

Overview:

In this use case, users log into the system.

Related Use Cases: UC – 1

Pre-Conditions:
- Users must enter user information correctly.

Post-Conditions:
- If the user has entered the correct “Username” and “Password”, she/he logs into the system.

Flow Description:
- Users fill in the username and password section on the screen after pressing the login button.
- The system checks the information entered by the users.
- If there is an error, it is indicated on the screen. Re-enters user information.

Alternative Flow Description:
- If the user has forgotten his password, click the “Forgot My Password” button.
- The system prompts the user to enter the e-mail registered to the system.
- The system sends a password change mail to the user’s e-mail.
- The user can reset his password in line with the incoming mail.

### 3.2.4 Admin Login Page

•	Login as Admin

•	Exit

Use Case Diagram:

![admin_login_page](https://user-images.githubusercontent.com/81471364/229243891-686dabdc-ac0f-4949-b05f-0a2edf6470fd.png)

Use Case Name: Admin Login Page

Actors: Admin

Overview: 

In this use case, admins log into the system.

Related Use Cases: UC-1

Pre-Conditions:
-Admins must have an internet connection.

Post-Conditions:
-If the admin information is entered correctly, it logs into the admin page.

Flow Description:
- Admin must click “Login as Admin” on the login screen
- Admin enters “Username” and “Password” correctly.
- If there is an error, it is indicated on the screen. Re-enters admin information.


### 3.2.5 Setting Profile

•	Add Photo

•	Add Username

•	Add a Social Media Link

Use Case Diagram: 
 
![setting_profile](https://user-images.githubusercontent.com/81471364/229244189-bc91da14-dba7-41c6-8152-859ae7ebdfab.png)

Use Case Name: Setting Profile

Use Case Number: UC-5

Actors: User

Overview:

In this use case, users are redirected to the “Settings Profile” page, where users can share their photos, add a nickname for themselves and share links to other social media platforms.

Related Use Case: UC-1, UC-3

Pre-Conditions:
- Users must be registered in the system.

Post-Conditions:
- When the users click the setting profile button, they are directed to the setting profile page.

Flow Description:
- User presses the setting profile button.
- If the user wants to add a photo, he/she clicks the “add photo” button.
- If the user wants to change their username, they click the “change username” button.
- When the users make changes to their profile or add something new, they should press the save button.

Alternative Flow Description
- If the user does not press the “save” button on the settings they have changed, the system will continue to use the user’s default settings.

### 3.2.6 Recent Places 

•	Show Recent Places

•	Share Recent Place

•	Rate Recent Place


Use Case Diagram:
 
![recent_places](https://user-images.githubusercontent.com/81471364/229244549-4e4cd4ef-f4d7-4581-b6e3-b484dd2e2ec1.png)

Use Case Name: Recent Places

Use Case Number: UC-6

Actors: User, System

Overview:

In this use case, users can see the recent places visited by other users or themselves.

Related Use Cases: UC-1, UC-3

Pre-Conditions:
- Users must be registered in the system.
- Users must have an internet connection.
- Users must have the GPS turned on, on their phones.

Post-Conditions:
- When the users click “Recent Places”, they can see the last places they have visited of the user.
- When the users click “Share Recent Place”, they can share that the place they have visited.
- When the user clicks “Rate Recent Place”, the user can rate the place.

Flow Description:
- The user should enter their own or another user’s profile and click the “Recent Places” button. 
- The user can like the recent places he/she has been to by pressing the like button under the photo or location.
- The user can write his/her comment in the comment box about this place and share it with the share button.
- If users want, they can stop sharing with the close “Share Recent Places” button in the profile settings section.

Alternative Flow Description:
- Users cannot see the last visited GPS feature and the internet connection on their phones is not turned on.

### 3.2.7 Favorites

•	Show Favorites
•	Add to Favorites

Use Case Diagram:
 
![favorites](https://user-images.githubusercontent.com/81471364/229244643-331fb2fc-e8c8-4706-8703-3bf88242d981.png)

Use Case Name: Favorites

Use Case Number: UC-7

Actors: User

Overview:

In this use case, users can create and share collages on the “Add Favorites to Visit” page.

Related Use Cases: UC-1, UC-3

Pre-Conditions:
- Users must be registered in the system.
- Users must have an internet connection.
- Users must have the GPS turned on, on their phones.

Post-Conditions:
- When the users click “My Favorite Places”, they can see the added favorite places.

Flow Description:
- Users should click on the “Recent Places” button.
- Users should click on the heart icon above the place they like.
- When the user clicks on the heart symbol, the system automatically creates a “My Favorites Places” folder in the user’s profile.

Alternative Flow Description:
- Users cannot see the last visited GPS feature and the internet connection on their phones is not turned on.


### 3.2.8 Map

•	Current Location

•	Set Radius Value

•	Show Recommended Places Inside Radius

•	Show Place Details

•	Select Place

•	Set Departure Location

•	Create and Show Path

Use Case Diagram: 
 
![map](https://user-images.githubusercontent.com/81471364/229247222-febd0777-ac07-4bb6-b608-f2c5718aa7c0.png)

Use Case Name: Map

Use Case Number: UC-8

Actors: User

Overview:
In this use case, after logging into the application, users can find their location on the map on the main screen with the GPS feature on their phones. The user can set how many kilometers in diameter they want to see places around them. The system recommends places to users according to the places they visit. The system creates the route of the place where the user wants to go on the map used by the application most shortly.

Related Use Cases: UC-1, UC-3

Pre-Conditions:
- Users must be registered in the system.
- Users must have an internet connection.
- Users must have the GPS turned on, on their phones. 

Post-Conditions:
- When the user clicks on the “show my current location” button on the map, it shows the current location and its surroundings. 
- When the user clicks on the “Set Radius Value” button on the map, they enter the desired value, and the surrounding places are shown according to the entered value.
- The system of the application learns by machine learning by keeping the places visited by the user in its database.
- The system sends warning messages for the location of similar places on the map used by the application, according to the type of places the user visits the most. 
- The user should select the place from the list where s/he wants to go on the map used by the application and click the “Create Path” button.

Flow Description:
- After the user logs into the application, the map appears on the main screen.
- The users press the “show my location” button on the map to find their location on the map.
- After pressing the button, the users can see their location and surroundings on the map.
- The user chooses settings and “Set Radius Value”, and enters the desired Radius value.
- The application recommends the location of the places s/he may like to the user in the form of a list.
- After the user selects a place, they also have to select a departure location from the map or they can choose their current location as the departure location.
- When the locations are entered correctly the “Create Path” button should be clicked.
- After pressing the button, the system creates the shortest route from the user’s current location to the location they want to go and displays it on the map.
- When the user reaches the place s/he wants to go, the message that s/he has reached that place. 

Alternative Flow Description:
- If the user does not have an internet connection, they cannot see their location on the map.
- If the GPS feature of the users is not turned on, they cannot see their location.
- If there is no place to show within the selected radius, a warning message is shown to the user to select a wider radius.


### 3.2.9 Commenting and Rating

•	Comment & Rate
•	Share Rating

Use Case Diagram:
 
![commenting_and_rating](https://user-images.githubusercontent.com/81471364/229244846-eccbd33c-c983-4b04-ab80-32b1a5eb23ed.png)

Use Case Name: Commenting and Rating

Use Case Number: UC-9

Actors: User

Overview:

In this use case, the user sets how many kilometers in diameter they want to see places around them.

Related Use Cases: UC-1, UC-3

Pre-Conditions:
- Users must be registered in the system
- Users must have an internet connection.
- GPS service must be turned on.
- Users must have gone to the place to comment and rating. 

Post-Conditions: 
- If was in location update database, refresh is called and exit activity.
- If it wasn’t in location send an error message and exit activity. 

Flow Description:
- If the user wants to comment and rate the place s/he went, s/he should press the “Comment & Rate” button.
- After pressing the button, the user can write a comment in the box that appears.
- The user can rate the place one to five stars.
- When the user presses the “Publish” button, their comment and rating are published so that everyone can see them.

Alternative Flow Description:
-If there is no place to show within the selected radius, a warning message is shown to the user to select a wider radius.

### 3.2.10 Deleting Comments and Ratings

•	Delete Comment

•	Delete Rating

Use Case Diagram:
 
![deleting_comments_and_ratings](https://user-images.githubusercontent.com/81471364/229244927-09a59dcb-1493-43ac-9074-3be07b6b5bc7.png)

Use Case Name: Deleting Comments and Ratings

Use Case Number: UC-9

Actors: User

Overview:

In this use case, after the user opens the application and logs in, the GPS service activation warning message appears on the system screen.

Related Use Cases: UC-1, UC-3, UC-8 

Pre-Conditions:
- The user must be registered in the system. 
- User must have an internet connection 
- The user must have previously commented on that place or rated that place.

Post-Conditions:
- When the user presses the “Delete Comment” or “Delete Rating” button, the selected content will be deleted. 

Flow Description:
- User clicks the "Delete Comment" or "Delete Rating" button.
- A message is shown to the user asking, "Are you sure you want to delete the content". 
- The selected content will be deleted if the user confirms their choice. 

Alternative Flow Description:
- If the user's comment has been deleted by the admin, a message should be sent to the user stating this.

### 3.2.11 Adding/Removing Picture

•	Add a Picture of the Place

•	Delete Picture of the Place

Use Case Diagram:
 
![add_remove_pic](https://user-images.githubusercontent.com/81471364/229245116-81e98104-f724-484b-a98e-9873ee755dea.png)

Use Case Name: Adding/Removing Picture

Use Case Number: UC-11

Actors: Users

Overview:

In this use case, the user adds a photo to the location they have visited.

Related Use Cases: UC-1, UC-3, UC-7

Pre-Conditions:
- The user must be logged in to the system. 
- The user must have an internet connection. 
- The user must allow camera access.
- The user must have visited that place before adding a photo. 

Post-Conditions:
- When the user clicks on the “Add Photo” button, the user can add the photo they have taken. 
- If the user clicks “Add Photo”, the selected photo will be uploaded and can be seen on the app.
- If the user clicks “Delete Photo”, the selected photo will be deleted from the app.

Flow Description:
- User clicks the "Add New Photo" button. 
- User either picks the photo from their gallery or they can take the picture from their camera. 
- User uploads the photo to the system. 
- The user clicks the “Delete Photo” button, and pictures get deleted from the application.

Alternative Flow Description:
- If the photo cannot be uploaded due to internet connection problems or the resolution of the photo an error message will appear on the screen.

### 3.2.12 Delete Inappropriate Content

•	Deleting inappropriate Content

Use Case Diagram:

![delete_inappropriate_content](https://user-images.githubusercontent.com/81471364/229246997-fe016581-70a4-48b4-97a2-3e74cde8d663.png)

Use Case Number: UC-12

Actors: Admin

Overview: 

In this use case, the admin can delete inappropriate content that may disturb other users.

Related Use Cases: UC-1, UC-4

Pre-Conditions:
- Admin must be logged into the system.
- Admin must have an internet connection.
- When the admin clicks on the "Delete Comment" or "Delete Photo" button, the chosen content will be deleted.

Post-Condition:
- If the admin clicks the button, the selected comment or photo will be deleted, and the user will be added to the blacklist.

Flow Description:
- Admin clicks "Delete Comment/Photo"
- The selected comment or photo will be deleted from the system.
- The user will be added to the blacklist.
Alternative Flow Description: 
- If the user has already been blacklisted, the user’s account will be deleted.

### 3.2.13 Blacklist User

•	Add the user to the Blacklist 
•	Remove the user from Blacklist

Use Case Diagram:

![blacklist_user](https://user-images.githubusercontent.com/81471364/229247113-f34a17a6-7891-4134-b9f2-eb87f83775ad.png)

Use Case Number: UC-13

Actors: Admin

Overview: 

In this case, Admin can delete users if the user makes an inappropriate action on the system.

Related Use Cases: UC-1, UC-4

Pre-Conditions:
- Admin must be logged into the system.
- Admin must have an internet connection.
- The admin must have previously deleted the user's inappropriate content, or the user must have been reported to the admin.

Post-Condition:
- If the admin clicks the "Blacklist User" button, the user's account will be suspended.

Flow Description:
- Admin clicks the “Blacklist User” button.
- The admin specifies why the user's account wants to be blacklisted.
- The user's account is suspended. 

Alternative Flow Description:
- If the user's account has already been suspended, the admin will be shown an error message indicating this.

### 3.2.14 Recommendation System

•       Recommending the most suitable places to users.

Use Case Diagram:

![user_case_ml](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Recommendation-System-for-Travelers/assets/80061493/9997b5da-0804-4e8d-8edc-fcc23ea9c42c)

Use Case Number: UC-14

Actors: User, System

Overview:

In this case, Users provide ratings and comments for the places they have visited, the system utilizes this feedback to generate personalized recommendations from its extensive database. These recommendations are tailored to the users' preferences based on the ratings and comments provided by other users.

Related Use Cases: UC-1, UC-4, UC-6, UC-7, UC-9

Pre-Conditions:

- Admin must be logged into the system.
- Admin must have an internet connection.
- The user must have gone places to give compliments and ratings.

Post-Condition:

- If the user clicks the rating with stars button, the user will be recommend places are designed.

Flow Description:

- User clicks the rating with stars button.
- The system receives the high ratings and positive comments the user gives to certain places and classifications/categorizes the places according to these choices.
- The system will suggest different places for users, but these places will be similar to places with high ratings and positive comments from users' previous visits.

Alternative Flow Description:

- If the user is already making comments and ratings for the places they go. The recommendation system will start working for that user and the most appropriate selections will be shown to the user.


## 3.3 Software System Attributes

### 3.3.1 Portability
The system will be a mobile application, it will be able to be used on all mobile devices.
### 3.3.2 Usability
This application is user-friendly. 
### 3.3.3 Reliability
Reliability is one of the key attributes of the system. Back-ups will be made regularly so that restoration with minimal data loss is possible in the event of unforeseen events. The system will also be thoroughly tested by all team members to ensure reliability.
### 3.3.4 Availability
This application will be available on Google Play Store and also AppStore.
### 3.3.5 Security
The system shall be designed with a level of security appropriate for the sensitivity of information enclosed in the database. More interaction is needed with the client about the volatility of the information. The only requirements that could be implemented are encrypting the database and/or making the database password-protected, by the user’s request.

# 4 REFERENCES

	[1] Mehta, Heeket, Pratik Kanani, and Priya Lande. "Google maps." International Journal of Computer Applications 178.8 (2019): 41-46.
	[2] Google Maps Platform | https://developers.google.com/maps/documentation, Date Accessed: March 26, 2023.
	[3] Mitchell, Tom Michael. Machine learning. Vol. 1. New York: McGraw-hill, 2007.
	[4] Flutter Documentation | https://docs.flutter.dev/, Date Accessed: March 26, 2023.
	[5] Bracha, Gilad. The Dart programming language. Addison-Wesley Professional, 2015.
	[6] García, Cristian González, et al. "Swift vs. objective-c: A new programming language." IJIMAI 3.3 (2015): 74-81.
	[7] Li, Yishan, and Sathiamoorthy Manoharan. "A performance comparison of SQL and NoSQL databases." 2013 IEEE Pacific Rim conference on communications, computers and signal processing (PACRIM). IEEE, 2013.
	[8] Adenowo, Adetokunbo AA, and Basirat A. Adenowo. "Software engineering methodologies: a review of the waterfall model and object-oriented approach." International Journal of Scientific & Engineering Research 4.7 (2013): 427-434.
	[9] Dataset_1 used in the machine learning (recommendation) part of the project: https://www.kaggle.com/datasets/gaurav146/tourist?select=data_collaborative.csv
	[10] Dataset_2 used in the machine learning (recommendation) part of the project: https://www.kaggle.com/datasets/gaurav146/tourist?select=data_content.csv
	[11] Dataset_3 used in the machine learning (recommendation) part of the project: https://www.kaggle.com/datasets/gaurav146/tourist?select=User.csv


