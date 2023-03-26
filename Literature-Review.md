## Recommendation System for Travelers
## Literature Review
#### Taha Koyutürk, Abdullah Ömür Şenocak, Ceren Eroğlu, Hüseyin Dikbasan, Pelin Su Gök

#### Çankaya Üniversitesi Bilgisayar Mühendisliği Bölümü
#####
c1811044@student.cankaya.edu.tr,
c1811403@student.cankaya.edu.tr,
c1811029@student.cankaya.edu.tr,
c1611014@student.cankaya.edu.tr,
c2011405@student.cankaya.edu.tr

## Abstract
Travel has always been an innate desire of human beings. These days travel and adventure has become the most trending entertainment as well. With the development of information technology and social media, there are numerous possibilities and opportunities in fetching suited information that can yield to setting up an appropriate travel plan and hence enhance the quality of travel. The significance of a Recommender System (RS) has become extremely common in recent years. It helps users to discover information and settle on choices that they prefer. It is a software tool and technique that provide a suggestion based on the customer's taste to come upon a new appropriate thing for them by filtering personalized information based on the user's preferences from a large volume of information. Recommendation Systems (RS) have been extensively utilized as a means of reducing information overload and offering travel recommendations to tourists. [1] The aim of recommendation systems for tourism is to enrich the tourists' experience by recommending rich multimedia content, context-aware services, and views/ratings of peer users. This survey reviews mobile tourism recommendation systems and provides insights into their offered services. We conducted a detailed review and chronological evolutions of various methods and techniques used in the travel and tourism sector and compared them to our project.

Keywords: Recommendation system, Types of the recommendation system, Travel, and Tourism


## 1. Introduction
The explosive growth of online environments has made the issue of information search and selection increasingly cumbersome; users are overwhelmed by options that they may not have the time or knowledge to assess. According to Google statistics, about 80 percent of people seek information from the web for planning their upcoming holidays. Another analysis uncovers that 52% remain positive while 48% reexamine their travel arrangements based on reviews on online platforms. [2] Recommender Systems (RSs) have proven to be a valuable tool for online users to cope with information overload. [3] A relatively recent development recommendation system lies in the use of mobile devices as a primary platform for information access. The unique characteristics of mobile tourism bring forward new challenges and opportunities for the evolution of innovative personalized services. Recommender Systems were implemented in many domains like social websites like Facebook, Entertainment like Netflix, and YouTube, Ecommerce like Amazon, and Flipkart, In Travel domains like TripAdvisor, and Trivago. [4]

## 2. Recommendation Systems
Recommendation systems have become extremely common in recent years. It aids the customer in gathering knowledge and making decisions. By filtering individualized information based on the user's preferences from a massive volume of information, it is a software tool and approach that offer suggestions based on the customer's taste to discover new relevant things for them. Because they assist users in finding products they might not have otherwise found, recommender systems are a helpful alternative to search algorithms.[5]
It's important to note that recommender systems are frequently built utilizing search engines that index unconventional data.
The First RS was created by Goldberg, Nichols, and Oki&Terry in 1992. A recommendation system is a solution to the problem of giving the consumer the right items aside from looking through many different options.
Although people's likes differ from one another, there are some patterns that they all share. There are multiple types of recommendation systems.

### 2.1 Personalized Recommendation System
Personalization is the process of matching the appropriate users with the appropriate services, goods, or content. When done properly, it enhances user engagement, which refers to any interaction users have with a service, website, app, etc. There are 3 types of filtering when personalizing a recommendation system.[6]

#### 2.1.1 Content-Based Filtering
By identifying similarities, the content-based filtering (CBF) algorithm makes suggestions based on particular item features. These systems build data profiles based on description data, which may include user or item characteristics. The profiles that have been built are then utilized to suggest products that are comparable to those that the user has previously enjoyed, purchased, watched, or listened to.

#### 2.1.2 Collaborative Filtering
Collaborative filtering (CF), the algorithm that is used the most frequently, generates suitable recommendations based on how various users interact with the target items.
These recommender systems collect data on prior user activity and mine it to determine which products to show to other active users who have similar likes.[7]
This may include things like the music they've listened to, items they've added to their shopping cart, adverts they've clicked on, movies they've reviewed in the past, etc.
Such a system aims to anticipate how a person will respond to things they haven't yet engaged with.

#### 2.1.3 Hybrid Filtering
To address the drawbacks and shortcomings of pure recommendation system models, hybrid filtering was developed.
The hybrid models combine numerous recommendation strategies under one roof to produce recommendations with a higher degree of accuracy and fewer drawbacks than any single one.[8]
Collaborative filtering is typically combined with other techniques to address the cold start issue. However, this is not a requirement since techniques can be integrated into various ways.

### 2.2 Recommender System Feedback Techniques
Information feedback is the fundamental component of a recommendation system since it provides the information the RS need to make appropriate recommendations to the customers based on their preferences. Generally speaking, there are three categories of feedback techniques.

#### 2.2.1 Explicit Feedback Technique
The system must prompt users to rate products to gather explicit feedback from them. The system determines how relevant or similar an item is to users' choices after gathering feedback. Although this enables the recommender to understand the user's actual viewpoint, it is frequently difficult to gather because it involves direct user interaction.

#### 2.2.2 Implicit Feedback Technique
Contrary to explicit feedback, gathering implicit input doesn't require user involvement. By observing activities taken by users, such as which things they viewed, where they clicked, what they bought, or how long they spent on a web page, the system automatically analyzes users' preferences.[9]

#### 2.2.3 Hybrid Feedback Technique
To improve prediction quality, hybrid feedback employs both explicit and implicit feedback. The system must be able to gather both explicit and implicit feedback from users to employ the hybrid method.

## 3. Machine Learning

ML is an artificial intelligence system that uses mathematical models that learn according to the data they receive and improve their performance. Instead of machine learning being explicitly programmed, machine learning algorithms are trained to find patterns and correlations in large data sets and to find the best algorithm suitable for this analysis. Artificial intelligence means a machine aimed at producing systems that imitate human intelligence and it is a very comprehensive field, it can be said that machine learning is a subfield of artificial intelligence.[10]
Machine learning algorithms are designed to classify events or data, find examples, predict results, and make decisions based on predicted results. There are several approaches to machine learning. These are supervised machine learning, unsupervised machine learning, semi-supervised learning, reinforcement learning, and learning to learn.[11]

### 3.1 Supervised Learning
While the algorithm is being developed, the person who develops the algorithm needs to determine the strict rules and limits that the algorithm should follow while working. So, a supervised algorithm developed in a supervised manner can apply what has been learned in the past to new data by using labeled examples to predict events that may happen in the future. The principle of operation is based on defining a set of input data and results, the algorithm is considered successful when it finds a match and a near-correct prediction as a result.
The main purpose of supervised machine learning is to predict the target in the closest possible way using a function defined over a series of independent variables.[12]
Examples of supervised machine learning include linear and logistic regression, CART (Classification and Regression Trees), Naïve Bayesian classification, and the KNN(K-Nearest Neighbor) algorithm.

#### 3.1.1 Regression
Regression is a statistical measurement that determines the strength of the relationship between a dependent variable and other independent variables. In the case of changes in independent variables, it reveals how dependent variables change. In this way, the cause-and-effect relationship between the variables can be estimated. Regression can be used to understand the fit of data to equations.[13]	

##### 3.1.1.1 Linear Regression
It examines the linear relationship between two variables and creates a model that allows estimating the value of one variable from the other variable based on this relationship. Although it is often confused with correlation, they are different things. Correlation shows how much two variables are related.[14] The purpose of using linear regression is to find the most appropriate straight line or hyper equation for a set of points, using the most appropriate regression line, establishes a relationship between the dependent variable and one or more independent variables. The most appropriate regression line is used to decipher the relationship between the dependent variable and one or more independent variables.

##### 3.1.1.2 Logistic Regression
Although the word regression is mentioned in its name, it is a classification algorithm. It is the most suitable theorem for binary classification. The biggest difference between linear regression and the line that will decouple the two classes is how the fit is applied. Linear regression uses the Least Squares method to find the optimal line, while logistic regression uses the Maximum Likelihood method.[15] The Sigmoid function is used to make the classification, this function is an S-shaped curve. The Sigmoid function is a function that is used to compress data between 0 and 1. The sigmoid function is a function that decrypts data between 0 and 1. Advantages; it is quite easy to implement and interpret and is less prone to overfitting at the same time, it performs very well when the data can be separated linearly. Disadvantages are; if the data set cannot be separated linearly or if the number of observations is less than the number of features, logistic regression cannot be applied to that data set.

#### 3.1.2 Naïve Bayes
Bayes' theorem is a computational formula found by Thomas Bayes in 1812, it is used to calculate conditional probability. It is studied in probability theory, this theorem shows the deceleration between conditional probabilities and marginal probabilities for a random variable. It is a classifier created based on the Bayes theorem. when calculating the probability of an event occurring, it takes into account the occurrence of an event at the same time.[16] It is a lazy learning algorithm. One of the biggest advantages is that it can work on unstable data sets and does not need a lot of training data. The way the algorithm works calculates the probability of each situation for an element and classifies the data according to the highest probability value.

#### 3.1.3 KNN(K-Nearest Neighbor Algorithm)
Unlike other algorithms, the entire data set is used as a training set, in other algorithms, the data set is divided into training and test sets. KNN estimates the class of the data based on which class the vector formed by the values of the independent variables to be estimated in its data is concentrated to its nearest neighbors.[17] The K-Nearest Neighbors algorithm works by using two basic values. These are the distance and the number of neighbors(k). The distance is the distance between the point to be estimated and the other points, it is found by the Minkowski distance calculation method. If the number of neighbors(k) is the number of neighbors with whom the calculation will be made, it has a direct impact on the result. If the value of K is 1, overfitting can occur, if it is too large, very general results will occur, so the value of k must be carefully selected and selected by the algorithm developer, the main problem of the algorithm is to determine the value of K. Three different indicators can be used to measure KNN success.
1-Jaccard Index takes values between 1 and 0, 1 is the most successful stat. It is found by proportioning the intersection set of the correct set of estimates and the real set of values, and the combination set of the correct set and the real set of values.
2-F1-Score is calculated using the confusion matrix. Precision and recall values are used when calculating. it takes a value between 1 and 0, 1 is the most successful state.
3-LogLoss, like other indicators, takes a value between 1 and 0, but unlike other indicators, 0 indicates the most successful state. It is calculated from the logistic regression result.

### 3.2 Unsupervised Learning
When developing the algorithm, the information used to train the algorithm does not need to be classified or labeled in any way, the algorithm finds out how systems can extract a function to explain a hidden structure from their unlabeled data. If the system does not find the correct output, it continues to search the data and tries to find the correct output by examining the data sets. Unsupervised learning is usually used if the algorithm developer does not have information about the labels of the data to be given to the algorithm. Since the data given to the algorithm are unlabeled, no definite comments can be made about the accuracy of the resulting output. For example: association(Apriori algorithm), clustering(K-means, hierarchical, KNN)

#### 3.2.1 Clustering 
Clustering is one of the most important concepts for the unsupervised learning algorithm. It deconstructs the data into clusters or groups by analyzing the similarities and differences between the data. This is done by taking data points in the same group and dividing the data into groups by their similarity and difference with other data points in their group or with data in another data group. There are different clustering algorithms.[18]

##### 3.2.1.1 K-Means Clustering
It is a recursive clustering algorithm. How many clusters the data will be divided into is determined by the k value, the k value is usually determined by the algorithm developer, and the more iterations of the k value, the higher the value will be found.[18] According to the k value selected by the algorithm developer, the data is combined by the algorithm into k sets. As long as there is a similarity between the combined data, the other data are clustered, and the algorithm ends when the maximum similarity is reached.

##### 3.2.1.2 Hierarchial Clustering 
The principle of this algorithm is that the data in the data set are examined and similar data are clustered based on the similarity between the data, groups in which similar objects coexist are called clusters.  Each cluster is different from the others, but the data within the clusters are highly similar to each other. In other words, a hierarchy has been created for each of the clusters.[18]
Differences between K-means and Hierarch Clustering techniques: k means consumes less memory than hierarchical and usually compute time is O(n), but K-means results are much more sensitive to random initialization than hierarchical. the number of clusters to be formed in the k-means clustering method is predetermined and its use in categorical variables does not give very accurate results.
Hieratrchail is a deterministic algorithm, unlike k-means, the number of clusters is not predetermined, the fact that the number k is not fixed gives clustering e flexibility, but memory also takes up a lot of space according to k-means.

##### 3.2.1.3 KNN Clustering
It is one of the most commonly used clustering methods. There are two types of data for K-NN, one of which is data obtained in the past and the other is new data. K-NN decouples by looking at the distance between the past data and the new data. K represents the number of neighbors, and the distance between neighbors up to the number of k is examined, as a result, the data is included in the most expectable class.

#### 3.2.2 DBSCAN
Density-Based Spatial Clustering of Applications with Noise. It is often used for data containing clusters of similar density, finds high-density core samples, and expands clusters from these samples. Unlike K-Means, DBSCAN evaluates clusters instead of gaps in density, thanks to which it can successfully detect separated clusters.

### 3.3 Data Analysis
#### 3.3.1 PCA
Principal Component Analysis. It is a statistical technique used in the fields of recognition, classification, and image compression. Its main purpose is to keep the data set with the highest variance in high-dimensional data, but in doing so it tries to achieve size reduction, but while reducing the data size at this time, care should be taken that the lost properties are not too sensitive or important for the data.[20] As a result of PCA, an artificial set of variables called "basic components" is created, this set includes highly correlated variables. PCA reduces the number of features, but it is not a feature selection method. Its advantages are that it destroys correlated columns, improves algorithm performance and visualization capability, and reduces overfitting. 
Disadvantages are that there should be a loss of information and data normalization should be performed. It becomes more difficult to interpret the independent variables.
Steps; continuous and initial data must be standardized, then the covariance matrix is found to find the correlation. The created covariance matrix contains the eigenvector and eigenvalue, so the principal components are accessed. to decide which principal concepts are useful, a new feature vector is created and the data is recast.

#### 3.3.2 EDA
Exploratory Data Analysis. EDA is one of the most critical stages in machine learning. It is usually used to analyze data using visual methods. It provides deciphering the data whole, features, and the relationship between data and features.[21] EDA briefly extracts the summary of the data set. EDA can be divided into 4 main stages. These are general picture extraction, univariate analysis, bivariate analysis, and multivariate analysis). General image extraction allows for obtaining information about the entire data set. In univariate analysis, information is obtained about features one by one, for example, missing values, outliers, and abnormal values can be given as examples. Bivariate analysis decodes the relationship between features. Multivariate analysis, on the other hand, has correlations between three or more features.

## 4. Mobile Application Development
A mobile application, more known simply as "an app," is a category of application software created specifically to run on mobile devices like smartphones and tablets. Similar services to those accessed on PCs are routinely made available to consumers through mobile applications.[22] Mobile devices have grown in popularity in recent years thanks to their cheaper prices and compact, stylish design. Developers now face additional challenges as a result of the rise in popularity of mobile devices, including how to handle increases in bandwidth and how to adapt old codebases to run on a screen that is ten times smaller than it was intended to.[23]

### 4.1 Java
Java is a multi-platform, object-oriented, and network-centric software development language. It is a high-security and fast programming language that can be used while developing applications such as mobile and web applications, servers, enterprise software, big data, game development, and artificial intelligence. Java has an API and a virtual machine. Java defines the programming language and its semantics and defines the rules needed to develop a program. Java APIs are pre-written and packaged Java programs, used to perform certain operations.[24] A Java Virtual Machine (JVM) is a layer between software and machine hardware. It is a java code compiler, all java codes are compiled first in bytecode, and these bytecodes only work in JVM. The JVM interprets the application according to the operating system on which the application is running.

### 4.2 Kotlin
It first appeared in 2011. It was statically written by JetBrains company to be fully compatible with Java and was fully accepted by Google in 2017. It is free and open source with an Apache 2.0 license, and can also be used together with JavaScript and in HTML pages. Java and Kotlin can be defined as programming languages that complement each other, the biggest difference and advantage from Java is that the probability of receiving a null warning is close to impossible.[25] Although it can be used in server and client-side developments, the most widely used area is to develop Android applications.

### 4.3 Dart
It is a programming language developed by Google in 2011 and has become standardized by ECMA for the development of mobile applications, web applications, servers, and IoT devices.[26] It is largely similar to C as a syntax, it can be compiled using machine code or JavaScript, along with supporting features such as type inference, interface, etc. Dart is a programming language that forms the basis of Flutter. Flutter is an SDK (Software Development Kit) developed by Google to help with mobile application development. The biggest advantage of Flutter is that it allows you to develop a single application instead of developing separate applications for both operating systems (Android and IOS).

### 4.4 Objective-C
Objective-C is an object-oriented programming language written based on C that began development in 1983 and was continued to be developed by Apple in 2007. It was developed by Brad Cox and Tom Love under the Stepstone company. Its syntax is almost identical to the C programming language, but it does not support custom libraries. Until the Swift programming language was released in 2014, Objective-C was the preferred programming language used, supported, and enforced by Apple for the creation of macOS and iOS applications.[27]

### 4.5 Swift
Swift is a multi-paradigm, general-purpose programming language that was created by Apple at the year of 2014. Swift is an open-source, object-oriented programming language used to develop software on Apple platforms.[27] Swift was created as a replacement for Apple's previous programming language Objective-C, which had been mostly untouched since the early 1980s and lacked modern language capabilities. Swift is preferred more than Objective-C due to its fast, powerful, and understandable. the open-source community.  In addition to writing applications for apple products (devices with macOS, iOS, iPadOS, watchOS, and tvOS installed) using Swift, Linux-based applications can also be developed, although they are not very preferred.

## 5. Database
The concept of a database emerged in the 1960s. It is the collection and recording of data or complex information records in a specific area. A database is an area where data that is usually related to each other is stored, it is controlled by a management system and has its management system.[28] Database Management systems are systems that make the data stored in an electronic environment easily accessible, by using database management systems, tables can be created for any desired information, access restrictions can be placed on these tables, and queries can be made in tables. There are multiple types of databases, they are relational(SQL) databases, object-oriented databases, non-relational(NoSQL) databases, OLTP databases, distributed databases, graphical databases, and cloud databases. The two most popular types of databases are:

### 5.1 SQL
SQL(Structured Query Language) was created in the 1970s based on the relational data model, it is a database management system that hosts many data of different sizes and different functions. It is not a programming language, it can be defined as a database sublanguage. It is the basis of database management, and its purpose is to model data and datasets for the job to be done. It allows operations such as data saving, data update, data query or search, and data deletion. It is powerful, ensures data security, is scalable, and has high performance, at the same time it is user-friendly.[28]

#### 5.1.1 MySQL
MySQL is launched in 1995, it is a relational database(RDBMS-Relational Database Management System) that is most popularly used for web design. One of the biggest advantages is that it is free and open source, high-performance, and simple to use. In addition to providing easy management and availability to its users, it provides scalability, data security, and low cost. MySQL and SQL are different things from each other, they should not be confused. SQL is used for database execution, database query, and database management purposes. MySQL is a database software language.

### 5.2 NoSQL
NoSQL databases came out in the 2000s, they are a non-table structure and non-relational database type, which is not suitable for relational models, it is preferred for processing big data. Stores data as a key/value pair in a schemeless way. Calls are made with key values. It is used to store data in columns and use it in analytical applications.[28]

#### 5.2.1 Firebase
Firebase developed by Google provides login authorization and data storage in a real-time/synchronous way for the programmer's web and mobile applications to be run on the server side. Firebase is a real-time database, real-time database provides connection via WebSocket instead of HTTP, and the database is synchronized simultaneously in case of a data update in the application. Firebase can also be used for file storage purposes, allows controlling the data requested to be uploaded to the server, and provides data security. One of the most important features of Firebase is that it provides authentication.

#### 5.2.2 MongoDB
MongoDB is developed in 2009 as, NoSQL, an open-source database. It is among the most popular NoSQL databases. All data and records are stored as documents in JSON format. The table structure is called a collection, the row structure is called a document, and the column structure is called a field. It is based on a document, key/value, graph, and column. In general, it is used in applications where performance is important. It can create multiple copies of the original data and thus prevents data loss. As well as allowing the processing of big data, it can also perform collection operations and provides driver support for most of the current programming languages.

#### 5.3 Differences Between SQL and NoSQL
While SQL database is used in the relational and structured query language, NoSQL database is not relational and has dynamic schemas for structured data. SQL databases are used vertically, as tables, and in multi-row operations, while NoSQL databases are used horizontally to perform operations with documents, keys/values, graphs, or large columns and documents.[29] The advantages of NoSQL are that it processes data at high speed, can store various types of data, and easily updates schemas and fields. The disadvantages are that standardization is not possible, and database backup and consistency are low. The advantages of SQL are that it is easier to use than NoSQL, it is secure, scalable, and at the same time, they are versatile.

## 6. Related Work Overview

### 6.1 Google Maps
Navigation is the first thing that comes to mind when it comes to route planning, Google Maps is an indispensable part of our travels. Features such as adding your destination to the favorites on the application, and adding multiple stops to your route are our favorite aspects. You can also use Google Maps as an offline map. If there is no internet at your destination, you download the map of this place where there is internet and you can use this map offline while you are there. [29] Google Maps is excellent, but there are no downsides. Sometimes he can take you off the beautiful route and take you to the mountain, to the forest. This can also allow you to encounter unusual things. At this point, it is suggested to look at the general route in general while saying the route is OK. And sometimes he tries to change the route itself, so don't accidentally choose and take a different route. Finally, you can look at the photos and comments of the places you will go on the application. Especially in the comments, you can find very useful things. You can also sort comments by date. Google Maps is the most important application to have on a phone. Apple and Yandex maps are also other alternatives. As stated, the application is good, but you should not completely give up control over the route, especially when it comes to the application.
When we created our project we were inspired by Google Maps. However, we wanted to design our application by developing Google maps in slightly different directions. That's why Google maps, is one of the applications that most fit our original logic. We will talk about the extra features we have added here; First, user comments, route determination, an indication of how long it will take to reach this route, and an indication of which vehicles can be used in our application, as well as in Google Maps. We have added interaction with platforms such as Facebook and Instagram to increase socialization to have socialization. Additionally, by selecting a specific range, the display of sights and historical monuments at a distance will again be selected. However, here Google maps only show all petrol offices, shopping malls, etc., including all the places in the region.

### 6.2 Travel Shop Turkey
Three alternatives are presented here, aiming for a straightforward cultural trip without confusing people too much. Firstly, tours are being organized to historical monuments located in various regions of Turkey (at a distance that is more well-known) and places where there is a lot of interest. Secondly, cabin trips are provided at the designated locations separately from the tours. Thirdly, it determines the routes that can be traveled by high-speed train in advance and then leaves it to the preference of passengers who want to attend these routes. [30] The difference from our project is; since we do not want a situation where people will be confused here, we thought of making an application so that they can easily make their preferences and not be undecided about issues such as where what is there or which places are more popular. Thus, after the application users have determined the desired range, they will be informed about many more places such as restaurants, historical places, and entertainment venues located within that range, and will also make recommendations from them, including the closest to the user's age and favorite things. Additionally, it can be linked to applications such as Facebook and Instagram to increase sociability. Finally, we have designed the application interface as convenient and understandable as possible for users to be satisfied with the application.

### 6.3 City Mapper
City Mapper is a must-have application for city transportation. The application, which has a very large database in which all vehicles used in public transportation are connected and synchronized, also cooperates with many other applications such as Google, Foursquare, and Uber. It both takes you from point A to point B with the directions it offers and supports the processes from places to your means of transportation. You can find out your journey time by vehicle or how far you will walk, what alternatives there are by bus or metro on the route, and their fares. There are both android and iOS-supported versions. [8] In our project, it is progressing in the same process, only different, it can be thought of as a slightly higher model. While city mapper provides access only to certain entered points, many places are determined according to the range chosen in the application, depending on the person. Then it is ranked according to its popularity.

### 6.4 LiveTrekker
The purpose of the LiveTrekker application is to record the route you took during your trip, then show where you can go for how long on the interactive map and share it on social networks. You can also create a travel diary by uploading photos, notes, audio recordings, and video content to the application. The application we will develop is one of the most similar applications among the applications. The route is determined by travel time, similarly, it is used in an integrated way with platforms such as Instagram and Facebook in case you want to share it on social networks. In the application mentioned here, many features such as photos, notes, voice recordings, etc. can be uploaded inside the application.

### 6.5 Time Out
Time Out, an application that lists restaurants, cafes, and entertainment venues located on the route you designate, also calculates the distance by showing the address information of the listed places on the map. In addition, you can easily make plans with the Time Out application, which also shows current cultural, art, and music events. This application is one of the closest applications to the application we will make. However, unlike our application, it can interact with platforms such as Instagram and Facebook to ensure sociability. However, although determining places via a specific route is similar to its features, such as showing the popularity of these places, addition, our application also determines historical places.

### 6.6 Zomato
In a city where you are going for the first time, you don't know where to eat and how much to pay. Zomato, which comes to the rescue of users in this regard, saves you from a big burden by listing the businesses closest to your location, their concepts, menus, and other user experiences. Which also offers the ability to make reservations, and stands out as a very useful application. On the other hand, we see that this application answers more questions such as what is on the menu and where we should I eat, but our application it is a little different in this regard. There is no routing based on the location of the user in this application. And also, Zomato doesn't integrate with any type of social networking application.

## 7. Conclusion
Our goal in this project is to plan and develop the popular recommendation that systems examine our positive aspects are included in the practice, while other applications on the negative aspects and think about how we can fix it based on user feedback, and develop software for developing the negative aspects. Especially to provide personalization, unlike other recommendation systems.
While developing our application, we will use hybrid filtering, and explicit feedback. As a programming language, we will use flutter for Android devices, and Swift for Apple devices. For the database of our mobile application, we will use a NoSQL database, Firebase.

## 8. References
[1] V.K, Muneer & K P, Dr. (2020). The evolution of travel recommender systems: A comprehensive review. Malaya Journal of Matematik. 8. 10.26637/MJM0804/0075.

[2] C. A. Gomez-Uribe and N. Hunt, The Netflix recommender system: Algorithms, business value, and innovation, TMIS, 2016.

[3] Kenteris, Michael & Gavalas, Damianos & Mpitziopoulos, Aristides. (2010). A Mobile tourism recommender system. Proceedings - IEEE Symposium on Computers and Communications. 840-845. 10.1109/ISCC.2010.5546758.

[4] L R, Roopesh & Bomatpalli, Tulasi. (2019). A Survey of Travel Recommender System. 10.13140/RG.2.2.34775.32168.

[5] Isinkaye, Folasade Olubusola, Yetunde O. Folajimi, and Bolande Adefowoke Ojokoh. "Recommendation systems: Principles, methods and evaluation." Egyptian informatics journal 16.3 (2015): 261-273.

[6] Das, Debashis, Laxman Sahoo, and Sujoy Datta. "A survey on recommendation system." International Journal of Computer Applications 160.7 (2017).

[7] Shani, Guy, and Asela Gunawardana. "Evaluating recommendation systems." Recommender systems handbook (2011): 257-297.

[8] Ko, Hyeyoung, et al. "A survey of recommendation systems: recommendation models, techniques, and application fields." Electronics 11.1 (2022): 141.

[9] Lee, Tong Queue, Young Park, and Yong-Tae Park. "A time-based approach to effective recommender systems using implicit feedback." Expert systems with applications 34.4 (2008): 3055-3062.

[10] Mitchell, Tom Michael. Machine learning. Vol. 1. New York: McGraw-hill, 2007.

[11] Zhou, Zhi-Hua. Machine learning. Springer Nature, 2021.

[12] Cunningham, Pádraig, Matthieu Cord, and Sarah Jane Delany. "Supervised learning." Machine learning techniques for multimedia: case studies on organization and retrieval (2008): 21-49.

[13] Singh, Amanpreet, Narina Thakur, and Aakanksha Sharma. "A review of supervised machine learning algorithms." 2016 3rd International Conference on Computing for Sustainable Global Development (INDIACom). Ieee, 2016.

[14] Montgomery, Douglas C., Elizabeth A. Peck, and G. Geoffrey Vining. Introduction to linear regression analysis. John Wiley & Sons, 2021.
[15] LaValley, Michael P. "Logistic regression." Circulation 117.18 (2008): 2395-2399.

[16] Webb, Geoffrey I., Eamonn Keogh, and Risto Miikkulainen. "Naïve Bayes." Encyclopedia of machine learning 15 (2010): 713-714.

[17] Sun, Shiliang, and Rongqing Huang. "An adaptive k-nearest neighbor algorithm." 2010 seventh international conference on fuzzy systems and knowledge discovery. Vol. 1. IEEE, 2010.

[18] Barlow, Horace B. "Unsupervised learning." Neural computation 1.3 (1989): 295-311.

[19] Xu, Rui, and Donald Wunsch. "Survey of clustering algorithms." IEEE Transactions on neural networks 16.3 (2005): 645-678.

[20] Kurita, Takio. "Principal component analysis (PCA)." Computer Vision: A Reference Guide (2019): 1-4.

[21] Tukey, John W. Exploratory data analysis. Vol. 2. 1977.

[22] Charland, Andre, and Brian Leroux. "Mobile application development: web vs. native." Communications of the ACM 54.5 (2011): 49-53.

[23] McWherter, Jeff, and Scott Gowell. Professional mobile application development. John Wiley & Sons, 2012.

[24] Gavalas, Damianos, and Daphne Economou. "Development platforms for mobile applications: Status and trends." IEEE software 28.1 (2010): 77-86.

[25] Moskala, Marcin, and Igor Wojda. Android Development with Kotlin. Packt Publishing Ltd, 2017.

[26] Bracha, Gilad. The Dart programming language. Addison-Wesley Professional, 2015.

[27] García, Cristian González, et al. "Swift vs. objective-c: A new programming language." IJIMAI 3.3 (2015): 74-81.

[28] Li, Yishan, and Sathiamoorthy Manoharan. "A performance comparison of SQL and NoSQL databases." 2013 IEEE Pacific Rim conference on communications, computers and signal processing (PACRIM). IEEE, 2013.

[29] Mehta, Heeket, Pratik Kanani, and Priya Lande. "Google maps." International Journal of Computer Applications 178.8 (2019): 41-46.

[30] Travel Shop Turkey, https://travelshopturkey.com/. Date Accessed: March 26, 2023.

[31] Gavalas, Damianos & Konstantopoulos, Charalampos & Mastakas, Konstantinos & Pantziou, Grammati. (2014). Mobile Recommender Systems in Tourism. Journal of Network and Computer Applications. 39. 319–333. 10.1016/j.jnca.2013.04.006.

[32] Park, Deuk-Hee & Kim, Hyea-Kyeong & Choi, Il-Young & Kim, Jae Kyeong. (2011). A Literature Review and Classification of Recommender Systems on Academic Journals. Journal of Intelligence and Information Systems. 17.


