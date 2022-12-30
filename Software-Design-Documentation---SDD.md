# 1. INTRODUCTION

A recommendation system for travelers is a mobile application that learns the location of the user, is located in the area between the distance values entered by the user, shows and informs the location of the place or places that the travelers want to go, and if desired, guides the user to the place accepted in the system. This system includes Live Location Tracking and Navigator. Additionally, the system uses Google API.


## 1.1. Purpose

   The purpose of the document is to give a detailed description of the requirements for the “Recommendation System for Travelers” project. This application aims that users who will use the application called “Travelers” can easily find the places they can visit, share, and evaluate from the people who are interested in traveling. This document describes the requirement of the project in detail. For better understanding, this SDD includes various diagrams of the project such as UML diagram, activity diagram and block diagram.

## 1.2. Overview

   In the introduction, information about the purpose of use of our product, what it contains, and its design are given. In the Approach section, the approach we will use while designing the product is emphasized. In the System Design section, the current class diagram, sequence diagram and flowcharts of the product are designed.


## 1.3. Definitions and Acronyms. Abbreviations

•	SDD:   Software design document is a written description of the software product. Software design document is a document written and given by the software designer to guide the software developer team through the architecture of the software project.

•	UML:  UML (Unified Modeling Language) is an emerging language for modeling business systems. Although it is generally used in the software industry, it is used by those who want to explain business systems, a process, or any job with graphics.

•	DFD:   Data flow diagram is a form of diagram that is closer to programming. The level system is used and as the level systems starting from zero increase, the detail is specified.

•	User:   Any user character that is yet to register to the system.

•	Admin: The user character that supervised the system and a registered administration user.

•	Anonymous:  A user who can use the system in a limited way without being a member of the system.

•	Database:  The database where the registered users of the system are stored with their personal information.

•	Class Diagram:  A modeling language that is used in the software development process.

•	GPS: The Global Positioning System is a satellite-based radio navigation system owned by the US government.

## 1.4. References

•	https://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf

•	https://senior.ceng.metu.edu.tr/2014/such/documents/SDD.pdf

•	https://lucid.app/documents#/documents?folder_id=home 

# 2 ARCHITECTURE DESIGN

## 2.1 Approach

The entire system is actually propagated through the database. Currently, the system is only considered as a term project. 'Recommendation system for travelers'; It is a GPS based mobile application that helps the user find and explore new historical places or natural areas and suggest places to go based on their current GPS location. It also has other features such as the application that draws a route for the determined location and the ability for users to upload and share photos to the system. This information will form the basis of the recommended results displayed to the user. The administrator also uses this application to manage the system and limit inappropriate or prohibited posts by the social platform and delete users from the platform when necessary. In addition, the administrator can add and delete restaurants and update restaurant information. In addition, in case of a malfunction in the application structure, the administrator can directly handle and manage the situation. System information is stored in a web-based data warehouse. System information is stored in a web-based data warehouse. The stored data is filtered and transferred to the user interface and used. In addition, as a result of logging into the system, it is possible for the user to write comments and evaluate the restaurants or historical places he has actually visited. In addition, the GPS of the device used by the user must be turned on in order for the user's instant location to be known by the system. While the GPS shows the instant location, the system suggests and shows the details of the nearby areas by taking the instant location data from the user according to the radius range determined by the user.

Briefly:

•	Admin can view/upload/modify/delete User, Anonymous User and Restaurant information.

•	Admin can view all feedback posted by customers, identify negative comments and users to be restricted.

•	The user can log in to the system after entering the registration information.

•	User can search restaurant purely by rating and restaurant type.

•	When the user is going somewhere, GPS must be turned on.

•	The user can evaluate and write a comment about that place according to where he actually went.

•	The user can post comments and reviews about a particular food place. It can also provide photo sharing related to that place.

## 2.2 Class Diagram

![WhatsApp Image 2022-12-29 at 20 09 50](https://user-images.githubusercontent.com/59308946/210102066-688403e7-ec7d-4954-b33f-66c6c5eade21.jpeg)

### 2.2.1 Registration	
 
![register](https://user-images.githubusercontent.com/59308946/210107837-9d16e521-7c05-4db5-958d-f5f1a1b842c1.jpeg)

Fields:
-	new_user_name : This is the name of the user.
-	new_password: This is the password of the user.
-	email_address: This is the email of the user.
Functions:
-	verify_email(): This function checks the connection sent by email from the system and provides the transition.

### 2.2.2 Account

![account](https://user-images.githubusercontent.com/59308946/210107886-decaa374-abb9-4e96-b731-d2873ed9c7a7.jpeg)

Fields:
-	account_id : The field that holds the private number of everyone randomly assigned by the system.
-	username : The field is an actual email address for login to the system.
-	password : The field where the user specifies his/her password.

Functions:
-	search_friend(): Member can search friend from the system and can send request.
-	accept_friend_request(): Member can accept sent request.
-	upload_profile_photo(): Member can upload photo to the system.

### 2.2.3 Profile

![profile](https://user-images.githubusercontent.com/59308946/210108043-d7b52777-8df0-409e-8cc0-8e7ef7f736b4.jpeg)

Fields:
-	user_name: where the user determines their name in the profile.
-	user_last_name: where the user determines their lastname in the profile.
-	picture: where the user's profile picture is determined.

Functions:
o	send_friend_request(): A function where a user can send requests to other users.
-	report_profile(): Function where the user can report other users to the system.

### 2.2.4 Administrator

![admin](https://user-images.githubusercontent.com/59308946/210108108-cba969b1-cbc1-424d-b9c0-978775717776.jpeg)

Functions:
-	view_account(): Admin can see the accounts into the system. 
-	delete_account(): Admin can delete account from the system when it must.
-	delete_post(): Admin can delete inappropriate posts came from any user.

### 2.2.5 User
 
![user](https://user-images.githubusercontent.com/59308946/210108205-94f231c7-f646-44b6-9f3b-d2ffb14ea997.jpeg)

### 2.2.6 Favorites

![favorites](https://user-images.githubusercontent.com/59308946/210108218-81c5bba3-7274-454e-8410-e4f8be4afa2c.jpeg)

Fields:
-	favorites: The field where the user pre-determines the places they want to go and adds them.
Functions:
-	add_favorites(): The function where the user pre-determines the places they want to go and adds them to the list.
-	delete_favorites(): A function that allows the user to pre-determine the places they want to go and to extract the places they add to the list.

### 2.2.7 Message

![message](https://user-images.githubusercontent.com/59308946/210108237-3bf57f90-325f-4687-81a7-4a9baad77616.jpeg)

Fields:
-	message: chat of the user with other users.
Functions:
-	send_message(): function that allows the user to chat with other users.

### 2.2.8 Recent Places

![recent](https://user-images.githubusercontent.com/59308946/210108249-37abe82c-893c-46b1-95b1-660200cf9ca0.jpeg)

Fields:
-	recent_places: a list where the user has added previously visited places.
Functions:
-	add_recent_places():Function where the user adds previously visited places.

### 2.2.9 Recommended Places

![recomm](https://user-images.githubusercontent.com/59308946/210108263-bce7a591-8a1f-4699-a747-66b936132ac4.jpeg)

Fields:
-	radius: The radius of the area that the user will evaluate and suggest by the system.
Functions:
-	set_radius():The function that determines the radius of the area that the user will evaluate and suggest by the system.

### 2.2.10 Post

![post](https://user-images.githubusercontent.com/59308946/210108282-344dc971-b1c4-4dc8-854a-a5013e2c4e16.jpeg)

Fields:
-	post_id: The system-issued unique number of the user-submitted post.
-	post_message: The message written by the user in the post sent by the user.
-	post_picture: User-submitted image inside user-submitted post.
Functions:
-	upload_photo(): The function of the user-submitted image inside the user-submitted post.
-	post_message(): The function of the user-submitted message inside the user-submitted post.


### 2.2.11 Location Manager

![locationManager](https://user-images.githubusercontent.com/59308946/210108296-4c00900f-d7b0-40c1-bdd9-71324a477a0c.jpeg)

Fields:
-	id: unique number of the location.
-	name: the name of the location.
-	city: city of location.
-	picture: picture of location.
-	detail: details of the location previously written by another system.
-	rate: prior evaluation of the location by another system.
-	type: the type of place found in the location.
Functions:
-	get_Location(): function that returns the location of the location.

### 2.2.12 Location
 
![locationü](https://user-images.githubusercontent.com/59308946/210108310-9b771031-1169-40a2-ba15-d96ffdcd7487.jpeg)

Fields:
-	latitude: the latitude of the location.
-	longitude: the longitude of the location.

### 2.2.13 Network

![network](https://user-images.githubusercontent.com/59308946/210108325-191f8d19-f6da-4d8e-bf02-0c8502cf93f6.jpeg)

Functions:
-	checkNetwork():Function that controls the system's internet access.
-	checkGPS():function that controls the location access of the system.

## 2.3 Sequence Diagrams

### 2.3.1 Register Page

![RegisterPage](https://user-images.githubusercontent.com/59308946/210111279-7d503e15-5dca-4cc7-87f1-15c9b91da328.JPG)


### 2.3.2 Login Page

![LoginPage](https://user-images.githubusercontent.com/59308946/210111278-8689ccd7-70c8-47e8-90ba-98316d30637b.JPG)


## 2.4 Activity Diagram

### 2.4.1 Admin 

![Admin](https://user-images.githubusercontent.com/59308946/210111341-db5e7870-fa07-4ea7-9edb-bcebfa58e7aa.jpg)


### 2.4.2 Profile

![Profile (1)](https://user-images.githubusercontent.com/59308946/210111348-4a5a84b3-2ef1-43d2-b9ca-3cec0fbba85f.jpg)


### 2.4.3 Visit Place

![Visit Place](https://user-images.githubusercontent.com/59308946/210111354-9353e093-6953-47ac-8ed9-f779bd3d2fb0.jpg)


# 3 USER INTERFACE DESIGN

## 3.1 Open Page 

![enterpage](https://user-images.githubusercontent.com/59308946/210110907-9735b42e-432c-4052-b2b7-a33700b2af6b.jpg)

## 3.2 Register Page

![register](https://user-images.githubusercontent.com/59308946/210111029-5f67881c-f716-428a-82a7-f0685c15c6d6.jpg)

## 3.3 Login Page

![login](https://user-images.githubusercontent.com/59308946/210111039-32cbfe5c-d893-4730-85be-1ae7bd502de2.jpg)

## 3.4 Main Page Top

![MainPageTop](https://user-images.githubusercontent.com/59308946/210111050-fd4b546b-f36f-4148-bf8b-4e8ee402cb19.jpg)

## 3.5 Main Page Down

![MainPageDown](https://user-images.githubusercontent.com/59308946/210111065-e2a802a5-126a-4000-aeb8-4d6f8bcea193.jpg)

## 3.6 Message

![Messages](https://user-images.githubusercontent.com/59308946/210111079-8aec5a3d-fac1-423c-9772-c99ca737e808.jpg)

## 3.7 Profile

![Profile](https://user-images.githubusercontent.com/59308946/210111081-da306c1f-0cc9-4515-9dfa-e83516dd5c6d.jpg)

## 3.8 Settings

![Settings](https://user-images.githubusercontent.com/59308946/210111090-937e7685-3140-47b0-ab85-753157fe1571.jpg)



# 4 CONSTRAINTS

## 4.1 Time
We got limited Time to Create this project so we will be using 3 step to finish method.

-1st step is creating the general parts of project (Creating UI, adding new user activating mail system etc..) which should take 1 week,

-2nd step is Adding details step which is Creating under layers of project (Giving votes, calculating average, banning user etc.) which should again take 1 week,

-3rd step is Completing the hardest part (which is Creating a map, showing restaurants around user, etc...) and completing the project which should take around 2 weeks.

## 4.2. Performance
As our project is a mobile project that is going to run in Users phones our project's performance will be dependent on User's internet, and Android, IOS phone's Memory and Their Android, IOS version.

## 4.3. Application Constraints

-User can only use approximately 5000 words when giving a review. Real value of word to be confirmed later.

-The maximum distance that a map can be drawn is approximately 20 kilometers. Real value of distance to be confirmed later.

## 4.4. Assumption and Dependencies

Assumption and Dependencies are written in the SRS file please check from there.
