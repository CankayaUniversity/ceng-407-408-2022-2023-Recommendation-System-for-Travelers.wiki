## Recommendation System for Travelers
## Literature Review
#### Taha Koyutürk, Abdullah Ömür Şenocak, Ceren Eroğlu, Hüseyin Dikbasan, Pelin Su Gök

#### Çankaya Üniversitesi Bilgisayar Mühendisliği Bölümü
##### c1811044@student.cankaya.edu.tr, c1811403@student.cankaya.edu.tr, c1811029@student.cankaya.edu.tr,

##### c1611014@student.cankaya.edu.tr, c2011405@student.cankaya.edu.tr

## Abstract
Travel has always been an innate desire of human beings. These days travel and adventure have become the most
trending entertainment as well. With the development of information technology and social media, there are
numerous possibilities and opportunities in fetching suited information that can yield to setting up an appropriate
travel plan and hence enhance the quality of travel. The significance of a Recommender System (RS) has become
extremely common in recent years. It helps users to discover information and settle on choices that they prefer. It
is a software tool and technique that provide a suggestion based on the customer's taste to come upon a new
appropriate thing for them by filtering personalized information based on the user's preferences from a large
volume of information. Recommendation Systems (RS) have been extensively utilized as a means of reducing
information overload and offering travel recommendations to tourists. [1] The aim of recommendation systems for
tourism is to enrich the tourists' experience by recommending rich multimedia content, context-aware services,
and views/ratings of peer users.
This survey reviews mobile tourism recommendation systems and provides insights into their offered services. We
conducted a detailed review and chronological evolutions of various methods and techniques used in the travel
and tourism sector and compared them to our project.

Keywords: Recommendation system, Types of the recommendation system, Travel, and Tourism

## 1. Introduction
The explosive growth of online environments has made the issue of information search and selection
increasingly cumbersome; users are overwhelmed by options that they may not have the time or knowledge
to assess. . According to Google statistics, about 80 percent of people seek information
from the web for planning their upcoming holidays. Another analysis uncovers that 52% remain positive while
48% reexamine their travel arrangements based on reviews on online platforms. [2] Recommender Systems
(RSs) have proven to be a valuable tool for online users to cope with information overload. [3] A relatively
recent development recommendation system lies in the use of mobile devices as a primary platform for
information access. The unique characteristics of mobile tourism bring forward new challenges and
opportunities for the evolution of innovative personalized services.
Recommender Systems were implemented in many domains like Social websites like Facebook,
Entertainment like Netflix, and YouTube, Ecommerce like Amazon, and Flipkart, In Travel domains like
TripAdvisor, and Trivago. [4]

## 2. Recommendation Systems
Recommendation systems have become extremely common in recent years. It aids the customer in gathering knowledge and making decisions. By filtering individualized information based on the user's preferences from a massive volume of information, it is a software tool and approach that offer suggestions based on the customer's taste to discover new relevant things for them. Because they assist users in finding products they might not have otherwise found, recommender systems are a helpful alternative to search algorithms.
It's important to note that recommender systems are frequently built utilizing search engines that index unconventional data.
The First RS was created by Goldberg, Nichols, and Oki&Terry in 1992. A recommendation system is a solution to the problem of giving the consumer the right items aside from looking through many different options.
Although people's likes differ from one another, there are some patterns that they all share. There are multiple types of recommendation systems.
### 2.2.1 Personalized Recommendation System
Personalization is the process of matching the appropriate users with the appropriate services, goods, or content. When done properly, it enhances user engagement, which refers to any interaction’s users have with a service, website, app, etc. There are 3 types of filtering when personalizing a recommendation system.
#### 2.2.1.1 Content-Based Filtering
By identifying similarities, the content-based filtering (CBF) algorithm makes suggestions based on particular item features. These systems build data profiles based on description data, which may include user or item characteristics. The profiles that have been built are then utilized to suggest products that are comparable to those that the user has previously enjoyed, purchased, watched, or listened to.
#### 2.2.1.2 Collaborative Filtering
Collaborative filtering (CF), the algorithm that is used the most frequently, generates suitable recommendations based on how various users interact with the target items.
These recommender systems collect data on prior user activity and mine it to determine which products to show to other active users who have similar likes.
This may include things like the music they've listened to, items they've added to their shopping cart, adverts they've clicked on, movies they've reviewed in the past, etc.
Such a system aims to anticipate how a person will respond to things they haven't yet engaged with.
#### 2.2.1.3 Hybrid Filtering
To address the drawbacks and shortcomings of pure recommendation system models, hybrid filtering was developed.
The hybrid models combine numerous recommendation strategies under one roof to produce recommendations with a higher degree of accuracy and fewer drawbacks than any single one.
Collaborative filtering is typically combined with other techniques to address the cold start issue. However, this is not a requirement since techniques can be integrated into various ways.
### 2.2.2 Recommender System Feedback Techniques
Information feedback is the fundamental component of a recommendation system since it provides the information the RS need to make appropriate recommendations to the customers based on their preferences. Generally speaking, there are three categories of feedback techniques.

#### 2.2.2.1 Explicit Feedback Technique
The system must prompt users to rate products to gather explicit feedback from them. The system determines how relevant or similar an item is to users' choices after gathering feedback. Although this enables the recommender to understand the user's actual viewpoint, it is frequently difficult to gather because it involves direct user interaction.
#### 2.2.2.2 Implicit Feedback Technique
Contrary to explicit feedback, gathering implicit input doesn't require user involvement. By observing activities taken by users, such as which things they viewed, where they clicked, what they bought, or how long they spent on a web page, the system automatically analyzes users' preferences.
#### 2.2.2.3 Hybrid Feedback Technique
To improve prediction quality, hybrid feedback employs both explicit and implicit feedback. The system must be able to gather both explicit and implicit feedback from users to employ the hybrid method.
### 2.3 Mobile Application Development
A mobile application, more known simply as "an app," is a category of application software created specifically to run on mobile devices like smartphones and tablets. Similar services to those accessed on PCs are routinely made available to consumers through mobile applications. Mobile devices have grown in popularity in recent years thanks to their cheaper prices and compact, stylish design. Developers now face additional challenges as a result of the rise in popularity of mobile devices, including how to handle increases in bandwidth and how to adapt old codebases to run on a screen that is ten times smaller than it was intended to.
#### 2.3.1 Java
A variety of apps can be created using the flexible and strong programming language Java. It can be used on any platform, including iOS and Android, because it is platform-independent. It's vital to understand that iPhones do not run the Java Virtual Machine due to iOS. Compiling the Java input to the Objective-C code allows you to get around this restriction, though.

#### 2.3.2 Dart
Dart is a programming language that forms the basis of Flutter, it’s created for client development, including web and mobile app development. It was created by Google and may be used to create desktop and server apps.
It is a class-based, garbage-collected, object-oriented language with C-style syntax. It supports type inference, interfaces, mixins, abstract classes, and reified generics, and can be compiled to either machine code or JavaScript.
#### 2.3.3 Objective-C
A general-purpose, object-oriented programming language called Objective-C enhances the C programming language with Smalltalk-like messaging. Early in the 1980s, Brad Cox and Tom Love created the original version. Up to the release of the Swift programming language in 2014, Objective-C was the preferred programming language utilized, supported, and pushed by Apple for the creation of macOS and iOS applications.
#### 2.3.4 Swift
Swift is a multi-paradigm, general-purpose programming language that was created by Apple Inc. and the open-source community. Swift was created as a replacement for Apple's previous programming language Objective-C, which had been mostly untouched since the early 1980s and lacked modern language capabilities. Swift was first released in 2014.

## 4. Related Work Overview
### 4.1 Google Maps
Navigation is the first thing that comes to mind when it comes to route planning, Google Maps is an
indispensable part of our travels. Features such as adding your destination to the favorites on the application,
and adding multiple stops to your route are our favorite aspects. You can also use Google Maps as an offline
map. If there is no internet at your destination, you download the map of this place where there is the internet
and you can use this map offline while you are there. [5] Google Maps is excellent, but there are no downsides.
Sometimes he can take you off the beautiful route and take you to the mountain, to the forest. This can also
allow you to encounter unusual things. At this point, it is suggested to look at the general route in general
while saying the route is OK. And sometimes he tries to change the route itself, so don't accidentally choose
and take a different route. Finally, you can look at the photos and comments of the places you will go on the
application. Especially in the comments, you can find very useful things. You can also sort comments by date.
Google Maps is the most important application to have on a phone. Apple and Yandex maps are also other
alternatives. As stated, the application is good, but you should not completely give up control over the route,
especially when it comes to the application.

When we created our project we were inspired by Google Maps. However, we wanted to design our
application by developing Google maps in slightly different directions. That's why Google maps, is one of the
applications that most fits our original logic. We will talk about the extra features we have added here; First,
user comments, route determination, an indication of how long it will take to reach this route, and an indication
of which vehicles can be used in our application, as well as in Google Maps. We have added interaction with
platforms such as Facebook and Instagram to increase socialization to have socialization. Additionally, by
selecting a specific range, the display of sights and historical monuments at a distance will again be selected.
However, here Google maps only show all petrol offices, shopping malls, etc., including all the places in the
region.

### 4.2 Travel Shop Turkey
Three alternatives are presented here, aiming for a straightforward cultural trip without confusing people too
much. Firstly, tours are being organized to historical monuments located in various regions of Turkey (at a
distance that is more well-known) and places where there is a lot of interest.
Secondly, cabin trips are provided at the designated locations separately from the tours.
Thirdly, it determines the routes that can be traveled by high-speed train in advance and then leaves it to the
preference of passengers who want to attend these routes. [6] The difference from our project is; since we do
not want a situation where people will be confused here, we thought of making an application so that they can
easily make their preferences and not be undecided about issues such as where what is there or which places
are more popular. Thus, after the application users have determined the desired range, they will be informed
about many more places such as restaurants, historical places, and entertainment venues located within that
range, and will also make recommendations from them, including the closest to the user's age and favorite
things. Additionally, it can be linked to applications such as Facebook and Instagram to increase sociability. Finally, we have designed the application interface as convenient and understandable
as possible for users to be satisfied with the application.

### 4.3 City Mapper
City Mapper is a must-have application for city transportation. The application, which has a very large
database in which all vehicles used in public transportation are connected and synchronized, also cooperates
with many other applications such as Google, Foursquare, and Uber. [7] It both takes you from point A to point
B with the directions it offers and supports the processes from places to your means of transportation. You
can find out your journey time by vehicle or how far you will walk, what alternatives there are by bus or metro
on the route, and their fares. There are both android and iOS-supported versions. [8] In our project, it is
progressing in the same process, only different, it can be thought of as a slightly higher model. While city
mapper provides access only to certain entered points, many places are determined according to the range
chosen in the application, depending on the person. Then it is ranked according to its popularity.

### 4.4 LiveTrekker
The purpose of the LiveTrekker application is to record the route you took during your trip, then show where
you can go for how long on the interactive map and share it on social networks. You can also create a travel
diary by uploading photos, notes, audio recordings, and video content to the application. The application we
will develop is one of the most similar applications among the applications. The route is determined by travel
time, similarly, it is used in an integrated way with platforms such as Instagram and Facebook in case you
want to share it on social networks. In the application mentioned here, many features such as photos, notes,
voice recordings, etc. can be uploaded inside the application.

### 4.5 Time Out
Time Out, an application that lists restaurants, cafes, and entertainment venues located on the route you
designate, also calculates the distance by showing the address information of the listed places on the map. In
addition, you can easily make plans with the Time Out application, which also shows current cultural, art, and
music events. This application is one of the closest applications to the application we will make. However,
unlike our application, it can interact with platforms such as Instagram and Facebook to ensure sociability.
However, although determining places via a specific route is similar to its features, such as showing the
popularity of these places, addition, our application also determines historical places.

### 4.6 Zomato
In a city where you are going for the first time, you don't know where to eat and how much to pay. Zomato,
which comes to the rescue of users in this regard, saves you from a big burden by listing the businesses closest
to your location, their concepts, menus, and other user experiences. Which also offers the ability to make
reservations, and stands out as a very useful application. On the other hand, we see that this application
answers more questions such as what is on the menu and where we should I eat, but our application it is a
little different in this regard. There is no routing based on the location of the user in this application. And also,
Zomato doesn’t integrate with any type of social networking application.

## 5. Summary
Our goal in this project is to plan and develop the popular recommendation that systems examine our
positive aspects are included in the practice, while other applications on the negative aspects and think
about how we can fix it based on user feedback, and develop software for developing the negative aspects.
Especially to provide personalization, unlike other recommendation systems.

## References
[1] V.K, Muneer & K P, Dr. (2020). The evolution of travel recommender systems: A comprehensive review. Malaya Journal of Matematik. 8. 10.26637/MJM0804/0075.

[2] C. A. Gomez-Uribe and N. Hunt, The Netflix recommender system: Algorithms, business value, and innovation, TMIS, 2016.

[3] Kenteris, Michael & Gavalas, Damianos & Mpitziopoulos, Aristides. (2010). A Mobile tourism recommender system. Proceedings - IEEE Symposium on Computers and Communications. 840-845. 10.1109/ISCC.2010.5546758.

[4] L R, Roopesh & Bomatpalli, Tulasi. (2019). A Survey of Travel Recommender System. 10.13140/RG.2.2.34775.32168.

[5] https://bujuyollarda.com/en-iyi-seyahat-uygulamalari/

[6] https://travelshopturkey.com/

[7] https://www.neredekal.com/blog/her-gezginin-mutlaka-kullanmasi-gereken-16-seyahat-uygulamasi/

[8] https://www.bizevdeyokuz.com/en-iyi-seyahat-uygulamalari/

[9] Gavalas, Damianos & Konstantopoulos, Charalampos & Mastakas, Konstantinos & Pantziou, Grammati. (2014). Mobile Recommender Systems in Tourism. Journal of Network and Computer Applications. 39. 319–333. 10.1016/j.jnca.2013.04.006.

[10] Park, Deuk-Hee & Kim, Hyea-Kyeong & Choi, Il-Young & Kim, Jae Kyeong. (2011). A Literature Review and Classification of Recommender Systems on Academic Journals. Journal of Intelligence and Information Systems. 17.

[11] Gironacci, Irene. (2021). Literature Review of Recommendation Systems. 10.4018/978-1-7998-4339-9.ch009.