# Recommendation System for Travelers
## Literature Review
#### Taha Koyutürk, Abdullah Ömür Şenocak, Ceren Eroğlu, Hüseyin Dikbasan, Pelin Su Gök

#### Çankaya Üniversitesi Bilgisayar Mühendisliği Bölümü
##### c1811044@student.cankaya.edu.tr, c1811403@student.cankaya.edu.tr, c1811029@student.cankaya.edu.tr,

##### c1611014@student.cankaya.edu.tr, c2011405@student.cankaya.edu.tr

### Abstract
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

### 1. Introduction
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
### 2. Popular Recommendation Systems Overview
#### 2.1 Google Maps
Navigation is the first thing that comes to mind when it comes to route planning, Google Maps is an
indispensable part of our travels. Features such as adding your destination to the favorites on the application,
and adding multiple stops to your route are our favorite aspects. You can also use Google Maps as an offline
map. If there is no internet at your destination, you download the map of this place where there is the internet
and you can use this map offline while you are there. [5] Google Maps is nice, but there are no downsides.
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
However, here Google maps only shows all petrol offices, shopping malls, etc., including all the places in the
region.

#### 2.2 Travel Shop Turkey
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
things. Additionally, it can be linked to applications such as Facebook and Instagram both in the name of
increasing sociability. Finally, we have designed the application interface as convenient and understandable
as possible for users to be satisfied with the application.

#### 2.3 City Mapper
City Mapper is a must-have application for city transportation. The application, which has a very large
database in which all vehicles used in public transportation are connected and synchronized, also cooperates
with many other applications such as Google, Foursquare, and Uber. [7] It both takes you from point A to point
B with the directions it offers and supports the processes from places to your means of transportation. You
can find out your journey time by vehicle or how far you will walk, what alternatives there are by bus or metro
on the route, and their fares. There are both android and iOS-supported versions. [8] In our project, it is
progressing in the same process, only different, it can be thought of as a slightly higher model. While city
mapper provides access only to certain entered points, many places are determined according to the range
chosen in the application, depending on the person. Then it is ranked according to its popularity.

#### 2.4 LiveTrekker
The purpose of the LiveTrekker application is to record the route you took during your trip, then show where
you can go for how long on the interactive map and share it on social networks. You can also create a travel
diary by uploading photos, notes, audio recordings, and video content to the application. The application we
will develop is one of the most similar applications among the applications. The route is determined by travel
time, similarly, it is used in an integrated way with platforms such as Instagram and Facebook in case you
want to share it on social networks. In the application mentioned here, many features such as photos, notes,
voice recordings, etc. can be uploaded inside the application.

#### 2.5 Time Out
Time Out, an application that lists restaurants, cafes, and entertainment venues located on the route you
designate, also calculates the distance by showing the address information of the listed places on the map. In
addition, you can easily make plans with the Time Out application, which also shows current cultural, art, and
music events. This application is one of the closest applications to the application we will make. However,
unlike our application, it can interact with platforms such as Instagram and Facebook to ensure sociability.
However, although determining places via a specific route is similar to its features, such as showing the
popularity of these places, addition, our application also determines historical places.

#### 2.6 Zomato
In a city where you are going for the first time, you don't know where to eat and how much to pay. Zomato,
which comes to the rescue of users in this regard, saves you from a big burden by listing the businesses closest
to your location, their concepts, menus, and other user experiences. Which also offers the ability to make
reservations, and stands out as a very useful application. On the other hand, we see that this application
answers more questions such as what is on the menu and where we should I eat, but our application it is a
little different in this regard. There is no routing based on the location of the user in this application. And also,
Zomato doesn’t integrate with any type of social networking application.

### 3. Summary
Our goal in this project is to plan and develop the popular recommendation that systems examine our
positive aspects are included in the practice, while other applications on the negative aspects and think
about how we can fix it based on user feedback, and develop software for developing the negative aspects.
Especially to provide personalization, unlike other recommendation systems.

### References
###### [1] V.K, Muneer & K P, Dr. (2020). The evolution of travel recommender systems: A comprehensive review. Malaya Journal of Matematik. 8. 10.26637/MJM0804/0075.

###### [2] C. A. Gomez-Uribe and N. Hunt, The Netflix recommender system: Algorithms, business value, and innovation, TMIS, 2016.

###### [3] Kenteris, Michael & Gavalas, Damianos & Mpitziopoulos, Aristides. (2010). A Mobile tourism recommender system. Proceedings - IEEE Symposium on Computers and Communications. 840-845. 10.1109/ISCC.2010.5546758.

###### [4] L R, Roopesh & Bomatpalli, Tulasi. (2019). A Survey of Travel Recommender System. 10.13140/RG.2.2.34775.32168.

###### [5] https://bujuyollarda.com/en-iyi-seyahat-uygulamalari/

###### [6] https://travelshopturkey.com/

###### [7] https://www.neredekal.com/blog/her-gezginin-mutlaka-kullanmasi-gereken-16-seyahat-uygulamasi/

###### [8] https://www.bizevdeyokuz.com/en-iyi-seyahat-uygulamalari/

###### [9] Gavalas, Damianos & Konstantopoulos, Charalampos & Mastakas, Konstantinos & Pantziou, Grammati. (2014). Mobile Recommender Systems in Tourism. Journal of Network and Computer Applications. 39. 319–333. 10.1016/j.jnca.2013.04.006.

###### [10] Park, Deuk-Hee & Kim, Hyea-Kyeong & Choi, Il-Young & Kim, Jae Kyeong. (2011). A Literature Review and Classification of Recommender Systems on Academic Journals. Journal of Intelligence and Information Systems. 17.

###### [11] Gironacci, Irene. (2021). Literature Review of Recommendation Systems. 10.4018/978-1-7998-4339-9.ch009.