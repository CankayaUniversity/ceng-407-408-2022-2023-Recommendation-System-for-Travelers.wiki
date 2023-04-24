1.	Introduction
1.1.	Overview
The purpose of this test plan document is to test for “Recommendation for Travelers” Project according to the Software Requirement Specification (SRS) and Software Design Description (SDD) documents we have prepared.

1.2.	Scope
In our test document user login, showing recommended places,filtering, commenting and rating will be tested. These functions will be explained in detail in this document.

1.3.	Glossory
Acronym	Definition
SI	SIGN IN
SU	SIGN UP
SO	SIGN OUT
U	USER
GM	GOOGLE MAPS PAGE
GMR	GOOGLE MAPS RECOMMENDATION
UI	USER INTERFACE
MP 	MAIN PAGE
PP	PROFILE PAGE

2.	Features to be Tested
2.1.	Sign Up (SU)
Users must fill the fields. The fields are profile page, email, nickname and password.
	2.2.Sign In (SI)
		Users enter their email and password if they are already signed up.
2.3.Sign Out (SO)
	Users can sign out from the logged application from the profile page.
2.4.Google Maps (GM)
	Google Maps opens when the maps button from the page clicked. Google Maps checks your current location and if you wish to searh any place or destination, users can experience.
2.5.Goggle Maps Recommendation
	Recommendation System works when user is inside of the maps and sets the radius of the circle.
2.6.Main Page
When user sign up or sign in to the application, main page opens. Inside of the main page, we can see navigation bar and 4 buttons.
2.7.Profile Page
	Users click on the the far right button on the navigator bar, they will succesfully redirected to the main page.
3.	Features not to be tested
The hardware of the mobile application will not be tested.
4.	Pass/Fail Criteria
According to the SRS and SDD documents we have prepared, which functions of all functions are explained in detail in the documents. If the fuctions in these documents cannot be worked, the test will fail.Otherwise the test will pass.


5.	Exit Criteria
In this document, “H” refers to Highest priority and “M” refers to Medium priority. If all the high and medium priority cases are passed the product is considered to be sucessful.
6.	 Test Design Specification
6.1.	Sign In Part
TCID	Requirement	Priority	Scenerio Description
SIUS01		H	Testing page if page opening
SIUS02		H	Enter valid email, invalid password
SIUS03		H	Enter valid Password, invalid email
SIUS04		H	Checking to see if there is a user in the firebase 

6.2.	Sign Up Part
TCID	Requirement	Priority	Scenerio Description
SUUS01		H	Load picture, enter valid email,nickname and password
SUUS02		H	Load picture, enter valid email, nickname and blank password
SUUS03		H	Load picture, enter valid email, blank nickname and valid password
SUUS04		H	Load picture, enter invalid email, valid nickname and password
SUUS05		H	Not loading picture, enter valid email,nickname and password






6.3.	Maps Part
TCID	Requirement	Priority	Scenerio Description
MAP01		H	Testing Map loads
MAP02		H	Empty search bar field
MAP03		H	Empty origin and destination field
MAP04		H	Empty origin part, valid destination field
MAP05		H	Empty destination part, valid origin field
MAP06		H	Filled destination and origin part
MAP07		L	Setting radius is valid for slider
MAP08		H	Testing  the location data loads valid
MAP09		H	Testing the api data for the location
MAP10		H	Recommendation system ML is accurate
MAP11		H	Recommendation system ML is unaccurate

6.4.	Social Media Part
TCID	Requirement	Priority	Scenerio Description
SM01		H	Testing Posting Picture
SM02		H	Testing Commenting post
SM03		H	Testing Add friend
SM04		H	Testing Remove Friend









7.	 Detailed Test Cases
7.1.	SIUS01
TCID	SIUS01
Purpose	Testing page if page opening
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	No Dependency
Setup	Developer can create.
Procedure	          [A01] Go to the introduction page.
          [A02] Click the skip button or the navigator button.
          [A03] Observe that login page appears.
Cleanup	Refresh the page.




7.2.	SIUS02
TCID	SIUS02
Purpose	Enter valid email, invalid password
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	No dependency
Setup	Sign in page should be open
Procedure	          [A01] Go to the sign in page.
          [A02] Fill the email field valid.
          [A03] Fill the password field invalid.
          [A04] Click the Login button.
          [A05] Observe that the login is successfull and main page appears.
Cleanup	Logout

7.3.	SIUS03
TCID	SIUS03
Purpose	Enter valid Password, invalid email
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	SIUS02 must be worked
Setup	Sign in page should be open
Procedure	          [A01] Go to the sign in page.
          [A02] Fill the email field invalid .
          [A03] Fill the password field valid.
          [A04] Click the Login button.
          [A05] Observe that the login is not successfull and error occurs.
Cleanup	Logout



7.4.	SIUS04
TCID	SIUS04
Purpose	Checking to see if there is a user in the firebase
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	SIUS02 must be worked
Setup	Sign in page should be open
Procedure	          [A01] Go to the sign in page.
          [A02] Fill the email field valid.
          [A03] Fill the password field valid.
          [A04] Click the Login button.
          [A05] Observe that the login is not successfull and error occurs.
Cleanup	Logout

7.5.	SUUS01
TCID	SUUS01
Purpose	Load picture, enter valid email,nickname and password
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	No Dependency
Setup	Sign up Page should be open
Procedure	          [A01] Go to sign up page.
          [A02] Load picture.
          [A03] Fill the email field valid.
          [A04] Fill the nickname field valid.
          [A05] Fill the password field valid.
          [A06] Click the Register button.
          [A07] Observe that the register is successfull and main page appears.
Cleanup	Logout












7.6.	SUUS02
TCID	SUUS02
Purpose	Load picture, enter valid email, nickname and invalid password
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	SUUS01 must be worked
Setup	Sign up page should be open
Procedure	          [A01] Go to sign up page.
          [A02] Load picture.
          [A03] Fill the email field valid.
          [A04] Fill the nickname field valid.
          [A05] Fill the password field invalid.
          [A06] Click the Register button.
          [A07] Observe that the register is unsuccessfull and error occurs.
Cleanup	Logout












7.7.	SUUS03
TCID	SUUS03
Purpose	Load picture, enter valid email, invalid nickname and valid password
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	SUUS01 and SUUS02 must be worked
Setup	Sign up page should be open
Procedure	          [A01] Go to sign up page.
          [A02] Load picture.
          [A03] Fill the email field valid.
          [A04] Fill the nickname field invalid.
          [A05] Fill the password field valid.
          [A06] Click the Register button.
          [A07] Observe that the register is unsuccessfull and error occurs.
Cleanup	Logout











7.8.	SUUS04
TCID	SUUS04
Purpose	Load picture, enter invalid email, valid nickname and password
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	SUUS01 and SUUS02 must be worked
Setup	Sign up page should be open
Procedure	          [A01] Go to sign up page.
          [A02] Load picture.
          [A03] Fill the email field invalid.
          [A04] Fill the nickname field valid.
          [A05] Fill the password field valid.
          [A06] Click the Register button.
          [A07] Observe that the register is unsuccessfull and error occurs.
Cleanup	Logout












7.9.	SUUS05
TCID	SUUS05
Purpose	Not loading picture, enter valid email,nickname and password
Requirements	-
Priority	High
Estimated Time Needed	0-1 second
Dependency	SUUS01 and SUUS04 must be worked
Setup	Sign up page should be open
Procedure	          [A01] Go to sign up page.
          [A02] Don’t load picture.
          [A03] Fill the email field valid.
          [A04] Fill the nickname field valid.
          [A05] Fill the password field invalid.
          [A06] Click the Register button.
          [A07] Observe that the register is unsuccessfull and error occurs.
Cleanup	Logout












7.10.	MAP01
TCID	MAP01
Purpose	Testing Map loads
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	SIUS01 and SUUS01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Observe map page opening.
Cleanup	Refresh page.


7.11.	MAP02
TCID	MAP02
Purpose	Empty search bar field
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click the search bar.
          [A03] Click text field and don’t text.
          [A04] Click search.
          [A05] Observe the map searching is unsuccessfull, but no error occurs.
Cleanup	Refresh Page



7.12.	MAP03
TCID	MAP03
Purpose	Empty origin and destination field
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click the destination bar.
          [A03] Click origin text field and don’t fill.
          [A04] Click destination text field and don’t fill.
          [A05] Click ‘go’.
          [A06] Observe the maps directions is unsuccessfull, but no error occurs.
Cleanup	Refresh Page

7.13.	MAP04
TCID	MAP04
Purpose	Empty origin part, valid destination field
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click the destination bar.
          [A03] Click origin text field and don’t fill.
          [A04] Click destination text field and fill.
          [A05] Click ‘go’.
          [A06] Observe the maps directions is unsuccessfull, but no error occurs.
Cleanup	Refresh Page

7.14.	MAP05
TCID	MAP05
Purpose	Empty destination part, valid origin field
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click the destination bar.
          [A03] Click origin text field and fill.
          [A04] Click destination text field and don’t fill.
          [A05] Click ‘go’.
          [A06] Observe the maps directions is unsuccessfull, but no error occurs.
Cleanup	Refresh Page

7.15.	MAP06
TCID	MAP06
Purpose	Filled destination and origin part 
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click the destination bar.
          [A03] Click origin text field and fill.
          [A04] Click destination text field and fill.
          [A05] Click ‘go’.
          [A06] Observe the maps directions is successfull.
Cleanup	Refresh Page


7.16.	MAP07
TCID	MAP07
Purpose	Setting radius is valid for slider 
Requirements	-
Priority	Low
Estimated Time Needed	0-1 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click anywhere in the map.
          [A03] The previously entered default value can be changed.
          [A04] The value can change the circle size and the circle searches locations.
          [A05] 0bserve that the locations inside of the circle is successfull and location datas appear.
Cleanup	Refresh Page

7.17.	MAP08
TCID	MAP08
Purpose	Testing the location data loads valid
Requirements	-
Priority	High
Estimated Time Needed	1-5 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click anywhere in the map.
          [A03] Set radius.
          [A04] Observe that locations marked or not. If markers can’t load, then test is unsuccessfull.
Cleanup	Refresh Page


7.18.	MAP09
TCID	MAP09
Purpose	Testing the api data for the location
Requirements	-
Priority	High
Estimated Time Needed	1-5 minute.
Dependency	MAP01 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click anywhere in the map.
          [A03] Set radius.
          [A04] Observe that location’s data loaded into the bottom card successfullt. If couldn’t load, it will be unsuccessfull.
Cleanup	Refresh Page

7.19.	MAP10
TCID	MAP10
Purpose	Recommendation system ML is accurate
Requirements	-
Priority	High
Estimated Time Needed	1 minute.
Dependency	MAP01, MAP08 and MAP09 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click anywhere in the map.
          [A03] Location marker appears.
          [A04] On the card below, ML system works.
          [A05] Observe that the places on the card related with the user. If related, it is successfull.
Cleanup	Refresh Page


7.20.	MAP11
TCID	MAP11
Purpose	Recommendation system ML is unaccurate
Requirements	-
Priority	High
Estimated Time Needed	1 minute.
Dependency	MAP01, MAP08 and MAP09 must work.
Setup	The user should be shown a map
Procedure	          [A01] Click the map button.
          [A02] Click anywhere in the map.
          [A03] Location marker appears.
          [A04] On the card below, ML system works.
          [A05] Observe that the places on the card related with the user. If it is unrelated, it is unsuccessfull.
Cleanup	Refresh Page














7.21.	SM01
TCID	SM01
Purpose	Testing Posting Picture
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	SIUS01 and SUUS01 must be worked
Setup	User profile page should be shown
Procedure	          [A01] Click post page from the navigation bar.
          [A02] Click load picture button.
          [A03] Select a picture what you want to load.
          [A04] Load image.
          [A05] Write comment to post.
          [A06] Observe that uploaded image of the post is successfull. 
Cleanup	Refresh Page


7.22.	SM02
TCID	SM02
Purpose	Testing Commenting post
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	SIUS01, SUUS01 and SM01 must be worked
Setup	User profile page should be shown
Procedure	          [A01] Click post page from the navigation bar.
          [A02] Click load picture button.
          [A03] Select a picture what you want to load.
          [A04] Load image.
          [A05] Write comment to post.
          [A06] Observe that comment of the post is succesfull.
Cleanup	Refresh Page

7.23.	SM03
TCID	SM03
Purpose	Testing Add friend
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	SIUS01 and SUUS01 must be worked
Setup	User profile page should be shown
Procedure	          [A01] Click discover page from the navigation bar.
          [A02] Click search bar.
          [A03] Type the nickname of the user.
          [A04] Click on the user you want to add as a friend.
          [A05] Profile page appears.
          [A06] Click the add friend button.
          [A07] Observe that friend request is successfull or not.    

Cleanup	Refresh Page











7.24.	SM04
TCID	SM04
Purpose	Testing Remove Friend
Requirements	-
Priority	High
Estimated Time Needed	0-1 minute.
Dependency	SIUS01,SUUS01 and SM03 must be worked
Setup	User profile page should be shown
Procedure	          [A01] Click discover page from the navigation bar.
          [A02] Click search bar.
          [A03] Type the nickname of the user.
          [A04] Click on the user you want to add as a friend.
          [A05] Profile page appears.
          [A06] Click the remove friend button.
          [A07] Observe that removing friend is successfull or not.    

Cleanup	Refresh Page

