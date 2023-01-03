# 1 INTRODUCTION
A recommendation system for travelers is a mobile application that learns the location of the user, is located in the area between the distance values entered by the user, shows and informs the location of the place or places that the travelers want to go, and if desired, guides the user to the place accepted in the system. This system includes Live Location Tracking and Navigator. Additionally, the system uses Google API.

## 1.1 Purpose
The purpose of the document is to give a detailed description of the requirements for the “Recommendation System for Travelers” project. This application aims that users who will use the application called “Travelers” can easily find the places they can visit, share and evaluate from the people who are interested in traveling. This document describes the requirement of the project in detail.


## 1.2 Scope of Project
“Recommendation system for Travelers” is a GPS-Based mobile application that helps users to find and discover new historical places or natural areas based on the user's current GPS location and recommending places to go. There are other features such as the application drawing a route for the specified location and users can upload and share photos to the system. This information will form the basis for the recommended results displayed to the user. The administrator also uses this application to manage the system and limit inappropriate or prohibited posts by the social platform and delete users from the platform when necessary. In addition, if there is a malfunction in the application structure, the administrator can directly handle and manage the situation.
System information is stored in a web-based data store. System information is stored in a web-based data store. The stored data is filtered and transferred to the user interface and used. In addition, the GPS of the device used by the user must be turned on for the user's instant location to be known by the system. While the GPS shows the instant location, the system suggests and shows the details of the nearby areas by taking the instant location data from the user according to the radius range determined by the user.


## 1.3 Glossary
API –API stands for Application Programming Interface.
Geolocation – the process or technique of identifying the geographical location of a person or device by means of digital information processed via the internet.
User-A person who uses or operates something.
Flutter-Flutter is an Open-Source UI SDK developed by Google.
IOS- A mobile operating system created by Apple.
Android- A mobile operating system created by America; Google.
Dart-Dart is an Open-Source, client-side programming language.


## 1.4 Overview of Document
The second part of the document describes the functionalities of the Recommendation System for Travelers. Informal requirements are described, and it is a context for technical requirement specification in the Requirement Specification chapter.

# 2 OVERALL DESCRIPTION


## 2.1 Product Perspective
Recommendation System for Travelers project that has the purpose of recommending places to visit such as historical places, natural environments, etc. This section will give an overview of the system. The system is made to specify and organize the details to be done in the project. 


### 2.1.1 Development Methodology
For developing the project, we have planned to use the Waterfall software development methodology, as known as the Waterfall model. The waterfall model uses a logical progression of SDLC steps for a project, similar to the direction water flows over the edge of a cliff. The main advantages of the Waterfall Model can be summarized as follows; Simple planning and control possibilities. Using this solution, we planned to divide the project into equal parts in our group and to unite it after everyone did the task given in their field according to the determined requirements.



## 2.2 User Characteristics
There are two types of users that interact with the system: admin and user.

### 2.2.1 Admin
•	Admin should know the system well and be able to intervene when necessary.
•	Admin must know how to use a computer and phone.
•	Admins must have internet access and have any mobile device to use the application.

### 2.2.2 User
•	Users must have internet access and any mobile device to use the application.
•	The user must activate GPS for giving the system to the current location.

# 3 REQUIREMENTS SPECIFICATION

## 3.1 External Interface Requirements 

### 3.1.1 User Interface
The user interface must be easy-to-use and clear, because the app's target users are general users, and for that reason, the possible errors should be minimized. In case of an error, error messages should be clear and understandable. The user interface should be designed in such a way that user can clearly show their current location on the map and the places they want to go or are recommended by the app. The target user of this app are people who are indecisive about where to see when traveling. 


### 3.1.2 Hardware Interfaces 
The project is a mobile-based application. The client-side application will be developed as an Android and IOS application. To use the application user must have an Android or IOS-based operating system device. Also, if the user wants to add a photo of the places they visited, a camera may be needed. There will also be a database to store the places that will be recommended to the users.


### 3.1.3 Software Interfaces 
To develop the application, Flutter is the main programming language for the app because the application will support Android and IOS. Also, Visual Studio Code will be used as IDE. To develop this application, Google’s own database Google API will be used. 

### 3.1.4 Communications Interfaces 
There is an internet connection and enabled GPS service is required to run this software.

## 3.2 Functional Requirements
### 3.2.1 Open Page

•	Register

•	Login as User

•	Login as Admin

•	Exit

Use Case Diagram:
 
![openpage](https://user-images.githubusercontent.com/59308946/208318600-ebae6c89-0da3-433e-8035-e4b7458ea819.JPG)

Use Case Name: Open Page

Use Case Number: UC-1

Actors: User, Admin

Overview:

Users will use this use case to log in to the page.

Pre-Conditions:
- An Internet connection is required to open the page.
Post-Conditions:
- Users must log in to use the app.
Flow Description:
- The user clicks the “Login” button to register to the application.
- When the user clicks the “Login” button, they are redirected to the login screen.
Alternative Flow Description:
- If the person entering the application is “Admin”, then click the “Login as Admin” button.
- If the person entering the application is a “User”, they click the “Login as User” button.



### 3.2.2 Register Page

•	Register

•	Exit

Use Case Diagram:
 
![register](https://user-images.githubusercontent.com/59308946/208318811-597a7abf-a8db-4682-8bc4-b6613547956b.JPG)

Use Case Name: Register Page

Use Case Number: UC – 2

Actors: User

Overview:

- In this use case, users register to the system.

Related Use Cases: UC – 1

Pre-Conditions:
- Users must login to the register page.
- Users should not be registered in the system before
Post-Conditions:
- When users fill in the required information correctly, they are successfully registered in the system.
Flow Description:
- The system expects users to enter their “Username”, “Email” and “Password” correctly.
- The system checks whether the users have this information in the database.
- If there is an error, it is indicated on the screen. Re-enters user information.

### 3.2.3 Member Login Page

•	Login

•	Forgot My Password

•	Exit

Use Case Diagram: 
 
![memberlogin](https://user-images.githubusercontent.com/59308946/208320135-e774ce53-15e1-4ab0-bd72-8a9b06497cd8.JPG)

Use Case Name: Member Login Page

Use Case Number: UC – 3

Actors: Users

Overview:

In this use case, users log into the system.

Related Use Cases: UC – 1

Pre-Conditions:
- Users must enter user information correctly.
Post-Conditions:
- If the user has entered the correct “Username” and “Password”, she/he logs into the system.
Flow Description:
- Users fill in the username and password section that appears on the screen after pressing the login button.
- The system checks the information entered by the users.
	- If there is an error, it is indicated on the screen. Re-enters user information.
	 Alternative Flow Description:
- If the user has forgotten his password, click the “Forgot My Password” button.
- The system prompts the user to enter the e-mail registered to the system.
- The system sends a password change mail to the user’s e-mail.
- The user can reset his password in line with the incoming mail.

### 3.2.4 Admin Login

•	Login as Admin

•	Exit

Use Case Diagram:

![adminlogin](https://user-images.githubusercontent.com/59308946/208318840-7cfe7ded-dce0-4896-83af-d9fa1453e63e.JPG)

Use Case Name: Admin Login

Use Case Number: UC-4

Actors: Admin, System

Overview:

In this use case, admins log into the system.

Related Use Cases: UC-1

Pre-Conditions:
- Admins must have an internet connection.
Post-Conditions:
- If the admin information is entered correctly, it logs into the admin page.
Flow Description:
- Admin must press “Login as Admin” on the login screen
- Admin enters “Username” and “Password” correctly.
- If there is an error, it is indicated on the screen. Re-enters admin information.

### 3.2.5 Setting Profile

•	Add Photo

•	Add Nickname

•	Add Social Media Link

Use Case Diagram: 
 
![settingprofile](https://user-images.githubusercontent.com/59308946/208318853-49184e87-6aa6-4282-823c-3f05403689f4.JPG)

Use Case Name: Setting Profile

Use Case Number: UC-5

Actors: Users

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
-When the users make changes to their profile or add something new, they should press the save button.
Alternative Flow Description
- If the user does not press on the “save” button the settings they have changed, the system will continue to use the user’s default settings.

### 3.2.6 Recent Places 

•	Showing Recent Places

Use Case Diagram:
 
![recentplaces](https://user-images.githubusercontent.com/59308946/208318867-f56eb463-e357-4ff9-83aa-c59efbe13eb6.JPG)

Use Case Name: Recent Places

Use Case Number: UC-6

Actors: Users, System

Overview:

In this use case, users can see the recent places visited by other users or themselves.

Related Use Cases: UC-1, UC-3

Pre-Conditions:
- Users must be registered in the system.
- Users must have an internet connection.
- Users must have the GPS turned on, on their phones.
Post-Conditions:
- When the users click “Recent Places”, they can see the last places of the user.
Flow Description:
- The user should enter their own or another user’s profile and click the “Recent Places” button. 
- The user can like the recent places he/she has been to by pressing the like button under the photo or location.
- The user can write his/her comment in the comment box about this place and share it with the share button.
- If users want, they can stop sharing with the close “Share Recent Places” button in the profile settings section.
Alternative Flow Description:
- Users cannot see the last visited GPS feature and the internet connection on their phones is not turned on.

### 3.2.7 Add Favorites To Visit

•	Adding Places to Visit

Use Case Diagram:
 
![addfavorites](https://user-images.githubusercontent.com/59308946/208318910-ac8eb99f-234a-4297-92a6-088e6d23b8d9.JPG)

Use Case Name: Add Favorites To Visit

Use Case Number: UC-7

Actors: Users

Overview:

In this use case, users can create collages and share them on the “Add Favorites to Visit” page.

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


### 3.2.8 Showing Current Location

•	Current Location

Use Case Diagram: 
 
![showcurrent](https://user-images.githubusercontent.com/59308946/208318978-8b9823fb-c933-4964-81c0-582efc85ceb5.JPG)

Use Case Name: Showing Current Location

Use Case Number: UC-8

Actors: Users, System

Overview:

In this use case, after logging into the application, users can find their location on the map on the main screen with the GPS feature on their phones.

Related Use Cases: UC-1, UC-3

Pre-Conditions:
- Users must be registered in the system.
- Users must have an internet connection.
- Users must have the GPS turned on, on their phones.
Post-Conditions:
- When the user clicks on the “show my current location” button on the map, it shows the current location and its surroundings.
Flow Description:
- After the user logs into the application, the map appears on the main screen.
- The users press the “show my location” button on the map to find their location on the map.
- After pressing the button, the users can see their location and surroundings on the map.
Alternative Flow Description:
- If the user does not have an internet connection, they cannot see their location on the map.
- If the GPS feature of the users is not turned on, they cannot see their location.

### 3.2.9 Setting Radius Value

•	Setting value

Use Case Diagram:
 
![settingprofile](https://user-images.githubusercontent.com/59308946/208318980-71a3d0c9-ba4b-46ba-af9e-fb7682e3c1eb.JPG)

Use Case Name: Setting Radius Value

Use Case Number: UC-9

Actors: Users, System

Overview:

In this use case, the user sets how many kilometers in diameter they want to see places around them.

Related Use Cases: UC-1, UC-3, UC-8

Pre-Conditions:
- Users must be registered in the system.
- Users must have an internet connection.
- Users must have the GPS turned on, on their phones.
Post-Conditions: 
- When the user clicks on the “Set Radius Value” button on the map, they enter the desired value, and the surrounding places are shown according to the entered value.
Flow Description:
- After the user logs into the application, the map appears on the main screen.
-The user's current location is shown on the map.
-The user chooses settings and “Set Radius Value”, and enters the desired Radius value.
- The application shows the desired area.
Alternative Flow Description:
-If there is no place to show within the selected radius, a warning message is shown to the user to select a wider radius.


### 3.2.10 GPS Services

•	Scanning Places

Use Case Diagram:
 
![gpsserv](https://user-images.githubusercontent.com/59308946/208319887-05f6da74-367c-4690-8fac-3775ecb2deff.JPG)

Use Case Name: GPS Services

Use Case Number: UC-10

Actors: Admin, Users, System, Google Maps

Overview:

In this use case, after the user opens the application and logs in, the GPS service activation warning message appears on the screen of the system.

Related Use Cases: UC-1, UC-3, UC-4, UC-6, UC-7, UC-8 

Pre-Conditions:
- Users must be registered in the system.
- Users must have an internet connection.
- Google Maps should be accessible.
Post-Conditions:
- The system prompts users to turn on GPS services to use the app.
Flow Description:
- User clicks Scan.
- The system asks the user where she/he wants to go.
- After the user chooses the place to go, the system draws the shortest distance to be traveled and can see the nearby recommended places with the GPS services.
Alternative Flow Description:
- If the user’s GPS service is not turned on, the system cannot create a route to the destination and cannot scan for nearby places.

### 3.2.11 Showing Recommended Places

•	Pick

•	Unpick

•	Places

Use Case Diagram:
 
![showingrec](https://user-images.githubusercontent.com/59308946/208319160-39aec03e-0ba8-433b-bc66-c78e17a2bc2d.JPG)

Use Case Name: Showing Recommended Places

Use Case Number: UC-11

Actors: Users, System

Overview:

In this use case, the system recommends places to users according to the places they visit.

Related Use Cases: UC-1, UC-3, UC-10, UC-9, UC-8, UC-6

Pre-Conditions:
- Users must be registered in the system
- Users must have an internet connection.
- Google Maps should be accessible.
- The user must find the places they visit through the application.
Post-Conditions:
- The system of the application learns by machine learning by keeping the places visited by the user in its database.
- The system sends warning messages for the location of similar places on the map used by the application, according to the type of places the user visits the most.
Flow Description:
- After the user logs into the application, the map appears on the login screen.
- While the user is traveling, the application sends the location of the places s/he may like to the user in the form of a warning message as a pop-up.
- If the user accepts to go to this place suggested by the system, s/he should click the “Yes” button in the warning message that appears.
- After the user clicks the “Yes” button, the shortest route that the user can go to this recommended place is created.
Alternative Flow Description:
- If the GPS service and internet connection on the user’s phone is not turned on, the system cannot recommend places to visit


### 3.2.12 Creating Path

•	Creating path

Use Case Diagram:

![createpath](https://user-images.githubusercontent.com/59308946/208319176-d8754d44-653e-4fa1-a066-4aadb80f1c0e.JPG)

Use Case Name: Creating Path

Use Case Number: UC-12

Actors: System

Overview:

In this use case, the system creates the route of the place where the user wants to go on the map used by the application in the shortest way.

Related Use Cases: UC-1, UC-3, UC-6, UC-8, UC-9, UC-10

Pre-Conditions:
- Users must be registered in the system
- Users must have an internet connection.
	- Google Maps should be accessible.
- GPS service must be turned on.
Post-Conditions:
- The user should write the name of the place at the bottom of the map where s/he wants to go on the map used by the application and click the “Create Path” button.

Flow Description:
- After logging into the application, the user should open the slider at the bottom of the map to choose the place s/he wants to go.
- When its slider, the user should write the location of the user and the place s/he wants to go into the spaces.
- When the locations are entered correctly the “Create Path” button should be clicked.
- After pressing the button, the system creates the shortest route from the user’s current location to the location they want to go and displays it on the map.
- When the user reaches the place s/he wants to go, the message that s/he has reached that place.
Alternative Flow Description:
- If the user does not have an internet connection, the route of the place they want to go cannot be created.
- If the GPS service is not turned on, it cannot see the location of the destination and the location of the user.

### 3.2.13 Add Stop

•	Adding wanted stop location

Use Case Diagram: 

 ![addstop](https://user-images.githubusercontent.com/59308946/208319220-42bb1414-098b-49e0-861a-412c283e1795.JPG)

Use Case Name: Add Stop

Use Case Number: UC-13

Actors: Users

Overview:

In this use case, the user can add stop points on the creating path s/he has created by pressing and holding the selected locations with the “Add stop point” button.

Related Use Cases: UC-1, UC-3, UC-6, UC-8, UC-9, UC-10, UC-12

Pre-Conditions:
- Users must be registered in the system
- Users must have an internet connection.
- Google Maps should be accessible.
- GPS service must be turned on.
- Users must create a path to go.
Post-Conditions:
- After the user creates the path to go, if there are places on the path that s/he wants to go, s/he should press the “add stop” button.
Flow Description:
- The user should click on the “Create Path” button using the slider.
- If there is another place that the user wants to go on the path created after creating the paths/he should click on the “add stop” button after pressing and holding on to the place where these locations are on the map.
- After the stops are added, these points appear as a red dot on the map.
- After stops can be deleted by pressing the “delete stop” button.
Alternative Flow Description:
- If the user has not created a path, s/he cannot add stops.

	
### 3.2.14 Commenting and Rating

•	Comment & Rate

•	Publish

Use Case Diagram: 
 
![commentandratinmg](https://user-images.githubusercontent.com/59308946/208319242-78cc6c68-24ef-4544-9fb3-5e7264ec1b12.JPG)

Use Case Name: Commenting and Rating

Use Case Number: UC-14

Actors: Users, System

Overview:

In this use case, users can comment and rate the places they go and publish these comments, and rate with other users.

Related Use Cases: UC- 1, UC-3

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
-When the user presses the “Publish” button, their comment and rating are published so that everyone can see it.
Alternative Flow Description:
-If the user has not visited that place before, they cannot make comments or give ratings.

### 3.2.15 Deleting Comments and Ratings

•	Delete Comment

•	Delete Rating

Use Case Diagram:
 
![deletingcommentsrates](https://user-images.githubusercontent.com/59308946/208319253-3f21b9a0-f087-4824-a731-fed4f62c272f.JPG)

Use Case Name: Deleting Comments and Ratings

Use Case Number: UC-15

Actors: User, System

Overview:

In this use case, users can delete the comments they have made before or the ratings they have given.

Related Use Cases: UC-1, UC-3, UC-14

Pre-Conditions:
-The user must be registered in the system.
-User must have an internet connection
-The user must have previously commented on that place or rated that place.


Post-Conditions:
- When the user presses the “Delete Comment” or “Delete Rating” button, the selected content will be deleted.
Flow Description:
-User clicks the "Delete Comment" or "Delete Rating" button
-A message is shown to the user asking the question "Are you sure you want to delete the content".
-The selected content will be deleted if the user confirms their choice.
Alternative Flow Description:
- If the user's comment has been deleted by the admin, a message should be sent to the user stating this.

### 3.2.16 Add Place Photo

•	Add Place Photo

Use Case Diagram:
 
![addplacesphotos](https://user-images.githubusercontent.com/59308946/208319263-f8792074-10ba-4046-aefa-b3463f4cd936.JPG)

Use Case Name: Add Place Photo

Use Case Number: UC-16

Actors: User

Overview:

In this use case, the user adds a photo to the location they have visited.

Related Use Cases: UC-1, UC-3, UC-6

Pre-Conditions:
-The user must be logged in to the system.
-The user must have an internet connection.
-The user must allow camera access.
- The user must have visited that place before adding a photo.
Post-Conditions:
- When the user clicks on the “Add Photo” button, the user can add the photo they have taken.
Post-Conditions:
-If the user clicks “Add Photo”, the selected photo will be uploaded and can be seen on the app.  
Flow Description:
-User clicks the "Add New Photo" button.
-User either picks the photo from their gallery or they can take the Picture from their camera.
-User uploads the photo to the system.
Alternative Flow Description:
-If the photo cannot be uploaded due to internet connection problems or the resolution of the photo an error message will appear on the screen.


### 3.2.17 Delete Inappropriate Content

•	Deleting inappropriate content

Use Case Diagram:
 
![deleteinapprop](https://user-images.githubusercontent.com/59308946/208319266-f9b4151b-b5da-4bdb-8514-fb60685b90e6.JPG)

Use Case Name: Delete Inappropriate Content

Use Case Number: UC-17

Actors: Admin

Overview: 

In this use case, the admin can delete inappropriate content that may disturb other users.

Related Use Cases: UC-4

Pre-Conditions:
-Admin must be logged into the system.
-Admin must have an internet connection.
-When the admin clicks on the "Delete Comment" or "Delete Photo" button, the chosen content will be deleted.
Post-Conditions:
- If the admin clicks the button, the selected comment or photo will be deleted, and the user will be added to the blacklist.
Flow Description:
-Admin clicks "Delete Comment/Photo"
-The selected comment or photo will be deleted from the system.
-The user will be added to the blacklist.
Alternative Flow Description:
-If the user has already been blacklisted, the user’s account will be deleted.

### 3.2.18 Adding to the Blacklist

•	Add user to the Blacklist

Use Case Diagram:
 
![blacklist](https://user-images.githubusercontent.com/59308946/208319272-69582b1b-757b-40c4-b77c-b4317446aab0.JPG)

Use Case Name: Adding to the Blacklist

Use Case Number: UC-18

Actors: Admin, System

Overview:
In this case, Admin can delete users if user makes an inappropriate action on the system.

Related Use Cases: UC-4, UC-17

Pre-Conditions:
-Admin must be logged into the system.
-Admin must have an internet connection.
-The admin must have previously deleted the user's inappropriate content, or the user must have been reported to the admin.
Post-Conditions:
- If the admin clicks the "Blacklist User" button, the user's account will be suspended.
Flow Description:
-Admin clicks the “Blacklist User” button.
-The admin specifies why the user's account wants to be blacklisted.
-The user's account is suspended.
Alternative Flow Description:
-If the user's account has already been suspended, the admin will be shown an error message indicating this.
	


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
The system shall be designed with a level of security appropriate for the sensitivity of information enclosed in the database. More interaction is needed with client about the volatility of the information. The only requirements that could be implemented are encrypting the database and/or making the database password-protected, by user’s request.

# 4 References

	[1] Google Maps Platform | https://developers.google.com/maps/documentation
	[2] Overview of GPS-Based Mobile Apps | https://www.cogniteq.com/blog/overview-gps-based-mobile-apps-types-features-technologies#:~:text=GPS%20technology%20in%20mobile%20app,Uber%2C%20Lyft%2C%20and%20Curb.
	[3] SDLC Waterfall Model | https://www.projectmanager.com/guides/waterfall-methodology
	[4] Flutter Documentation | https://docs.flutter.dev/



