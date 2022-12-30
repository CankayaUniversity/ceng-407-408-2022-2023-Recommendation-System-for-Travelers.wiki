# 1.Introduction

A recommendation system for travelers is a mobile application that learns the location of the user, is located in the area between the distance values entered by the user, shows and informs the location of the place or places that the travelers want to go, and if desired, guides the user to the place accepted in the system. This system includes Live Location Tracking and Navigator. Additionally, the system uses Google API.


## 1.1. Purpose

The purpose of the document is to give a detailed description of the requirements for the “Recommendation System for Travelers” project. This application aims that users who will use the application called “Travelers” can easily find the places they can visit, share, and evaluate from the people who are interested in traveling. This document describes the requirement of the project in detail. For better understanding, this SDD includes various diagrams of the project such as UML diagram, activity diagram and block diagram.

## 1.2. Overview

In the introduction, information about the purpose of use of our product, what it contains, and its design are given. In the Approach section, the approach we will use while designing the product is emphasized. In the System Design section, the current class diagram, sequence diagram and flowcharts of the product are designed.


## 1.3. Definitions and Acronyms. Abbreviations

SDD:   Software design document is a written description of the software product. Software design document is a document written and given by the software designer to guide the software developer team through the architecture of the software project.
UML:  UML (Unified Modeling Language) is an emerging language for modeling business systems. Although it is generally used in the software industry, it is used by those who want to explain business systems, a process, or any job with graphics.
DFD:   Data flow diagram is a form of diagram that is closer to programming. The level system is used and as the level systems starting from zero increase, the detail is specified.

User:   Any user character that is yet to register to the system.
Admin: The user character that supervised the system and a registered administration user.
Anonymous:  A user who can use the system in a limited way without being a member of the system.
Database:  The database where the registered users of the system are stored with their personal information.
Class Diagram:  A modeling language that is used in the software development process.
GPS: The Global Positioning System is a satellite-based radio navigation system owned by the US government.

## 1.4. References

•	https://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf

•	https://senior.ceng.metu.edu.tr/2014/such/documents/SDD.pdf

•	https://lucid.app/documents#/documents?folder_id=home 

# 2. Approach

The entire system is actually propagated through the database. Currently, the system is only considered as a term project. 'Recommendation system for travelers'; It is a GPS based mobile application that helps the user find and explore new historical places or natural areas and suggest places to go based on their current GPS location. It also has other features such as the application that draws a route for the determined location and the ability for users to upload and share photos to the system. This information will form the basis of the recommended results displayed to the user. The administrator also uses this application to manage the system and limit inappropriate or prohibited posts by the social platform and delete users from the platform when necessary. In addition, the administrator can add and delete restaurants and update restaurant information. In addition, in case of a malfunction in the application structure, the administrator can directly handle and manage the situation. System information is stored in a web-based data warehouse. System information is stored in a web-based data warehouse. The stored data is filtered and transferred to the user interface and used. In addition, as a result of logging into the system, it is possible for the user to write comments and evaluate the restaurants or historical places he has actually visited. In addition, the GPS of the device used by the user must be turned on in order for the user's instant location to be known by the system. While the GPS shows the instant location, the system suggests and shows the details of the nearby areas by taking the instant location data from the user according to the radius range determined by the user.

Briefly,
Admin can view/upload/modify/delete User, Anonymous User and Restaurant information.
Admin can view all feedback posted by customers, identify negative comments and users to be restricted.
The user can log in to the system after entering the registration information.
User can search restaurant purely by rating and restaurant type.
When the user is going somewhere, GPS must be turned on.
The user can evaluate and write a comment about that place according to where he actually went.
The user can post comments and reviews about a particular food place. It can also provide photo sharing related to that place.
# 3 System Design

## 3.1 Class Diagram

![WhatsApp Image 2022-12-29 at 20 09 50](https://user-images.githubusercontent.com/59308946/210102066-688403e7-ec7d-4954-b33f-66c6c5eade21.jpeg)

## 3.1.1 
 
# 4 Constraints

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
