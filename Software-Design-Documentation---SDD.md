# 1 INTRODUCTION

A recommendation system for travelers is a mobile application that learns the location of the user, is located in the area between the distance values entered by the user, shows and informs the location of the place or places that the travelers want to go, and if desired, guides the user to the place accepted in the system. This system includes Live Location Tracking and Navigator. 


## 1.1 Purpose

   The purpose of this document is to determine the requirements of the project to be carried out, to determine and explain the internal and external design used in it, to define and design the layout of the system before the project has been completed.

## 1.2 Overview

   In the introduction, information about the purpose of use of our product, what it contains, and its design is given. In the Approach section, the approach we will use while designing the product is emphasized. In the System Design section, the current class diagram, sequence diagram, and flowcharts of the product are designed.




## 1.3 Definitions and Acronyms Abbreviations

•	Android: A mobile operating system based on a modified version of the Linux kernel and other open-source software.

•	IOS: A mobile operating system created and developed by Apple.

•	User: Any user character that is yet to register to the system.

•	Administrator: The user character that supervised the system and a registered administration user.

•	Firebase: Offers comprehensive documentation and cross-platform SDKs to make it easier for developers to create and publish apps for iOS and Android. [1]

•	GPS: The Global Positioning System is a satellite-based radio navigation system owned by the US government.[2]

•	Geolocation: The process or technique of identifying the geographical location of a person or device by means of digital information processed via the internet.

•	Flutter: Mobile app development platform created by Google.[3]

•	Dart: Client-optimized language for developing fast apps on any platform.[3]

•	Swift- A programming language created by Apple to develop applications for iOS, Mac, Apple TV and Apple Watch.[4]

•	UI: UI design stands for "user interface".[5]

•	UX: UX design stands for "user experience".[5]


# 2 ARCHITECTURE DESIGN

## 2.1 Approach

'Recommendation system for travelers'; It is a GPS based mobile application that helps the user find and explore new historical places or natural areas and suggest places to go based on their current GPS location. It also has other features such as the application that draws a route for the determined location and the ability for users to upload and share photos to the system. This information will form the basis of the recommended results displayed to the user. The administrator also uses this application to manage the system and limit inappropriate or prohibited posts by the social platform and delete users from the platform when necessary. In addition, the administrator can add and delete places and update places informations. In addition, in case of a malfunction in the application structure, the administrator can directly handle and manage the situation. System information is stored in a cloud-based data warehouse. The stored data is filtered and transferred to the user interface and used. In addition, as a result of logging into the system, it is possible for the user to write comments and evaluate the places he/she has actually visited. In addition, the GPS of the device used by the user must be turned on in order for the user's instant location to be known by the system. While the GPS shows the instant location, the system suggests and shows the details of the nearby areas by taking the instant location data from the user according to the radius range determined by the user.

Briefly:

•	Admin can view/modify/delete User, upload places information.

•	Admin can view all feedback posted by customers, and identify negative comments and users to be restricted.

•	The user can log in to the system after entering the registration information.

•	Users can search places by rating and place type.

•	When the user is going somewhere, GPS must be turned on.

•	The user can evaluate and write a comment about that place according to where he went.

•	The user can post comments and reviews about a particular place. It can also provide photo sharing related to that place.

## 2.2 Class Diagram

### 2.2.1 Andorid

![android](https://user-images.githubusercontent.com/81471364/229322498-7326fd90-0bad-4c96-acd5-305364f13af3.png)

#### 2.2.1.1 User

![android-user](https://user-images.githubusercontent.com/81471364/229320064-17ae120b-ffbd-4c91-bf3f-f63567ca02bb.png)

Fields:

-	email: E-mail of the user.
-	uid: ID of the user.
-	photoUrl: Url of the profile picture of the user.
-	username: Username of the user.
-	fullname: Name of the user.
-	followers: Followers of the user.
-	following: List of other users the user follows.

Functions:
-	User(): Constructor of the User class.
-	toJson(): Converts json to list.

#### 2.2.1.2 User Provider

![android-user-provider](https://user-images.githubusercontent.com/81471364/229320082-2a48ce12-2440-43e2-b534-2758a2c36f52.png)

Fields:

-	user: Userprovider gets all the user data to there.
-	authMethods: Authenticator checks the user data.

Functions:

-	getUser(): This function is used for getting a user.
-	refreshUser(): This function is used to refresh the user.

#### 2.2.1.3 Post

![android-post](https://user-images.githubusercontent.com/81471364/229320093-edd1b616-02b2-4831-97a7-4beca372f04d.png)

Fields:

-	description: Post’s description.
-	uid: The ID of the user who shared the post.
-	username: The username of the user who shared the post.
-	likes: Number of likes of the post. 
-	postId: ID of the post.
-	postUrl: Url of the post.
-	profImage: The profile picture of the user who shared the post.
-	datePublished: Date of the publication of the post.

Functions:

-	Post(): Constructor of the Post class.
-	toJson(): Converts Json file to the list for posts.

#### 2.2.1.4 Widget Tree

![android-widget-tree](https://user-images.githubusercontent.com/81471364/229320118-d4bd2482-0cb6-42b6-9d59-e7c4c9e246c5.png)

Functions:

-	hasData(): If the user is entered the application.

#### 2.2.1.5 Splash Page

![android-splash-page](https://user-images.githubusercontent.com/81471364/229320147-a22ea256-c03d-48c8-8443-c8686cf266d0.png)

#### 2.2.1.6 Introduction Page

![android-introduction-page](https://user-images.githubusercontent.com/81471364/229320152-2263e293-1e87-4699-95b1-6db7faaafabe.png)

#### 2.2.1.7 Auth Methods

![android-auth-methods](https://user-images.githubusercontent.com/81471364/229320156-7c206c36-d9a4-4369-9113-8082f0b8dcf0.png)

Fields:

-	currentUser: The user object of the user who has logged in to the application.

Functions:

-	getUserDetail(): This function is used for getting details of the user who has logged in to the application.
-	signUpUser(): This function is used when a user registers to the system.
-	loginUser(): This function is used when the user logs in to the system.
-	signOut(): This function is used when the user logs out of the system.

#### 2.2.1.8 Auth Page

![android-auth-page](https://user-images.githubusercontent.com/81471364/229320166-2aa171ad-3c27-4477-83ca-e310444313f7.png)

Fields:

-	errorMessage: Error message displayed in case of an error during authentication.
-	isLogin: The value that holds whether the user is logged in to the application or not.
-	image: It gets the image input from the user and sends to the firebase.

Functions:

-	registerUser(): This function is used when a user registers to the system.
-	login(): This function is used for when the user logs in to the system.

#### 2.2.1.9 FireStore Methods

![android-firestore-methods](https://user-images.githubusercontent.com/81471364/229320208-bf63b838-1973-49ac-b954-d9beae961b9a.png)

Fields:

-	firestore: Gets the firestore details.

Functions:

-	uploadPost(): This function is used for uploading a post.
-	likePost(): This function is used for liking a post.
-	postComment(): This function is used for posting a comment on a post.
-	deletePost(): This function is used for deleting a post.
-	followUser(): This function is used for following an user.

#### 2.2.1.10 Storage Methods

![android-storage-methods](https://user-images.githubusercontent.com/81471364/229320216-05c774ea-a43b-4845-bc16-e2ab78d760c0.png)

Fields:

-	auth: Calls the auth methods to check whether there is a compatiable user.
-	storage: Firebase storage.

Functions:

-	uploadImageToStorage(): This function is used for uploading an image to storage.

#### 2.2.1.11 Routes

![android-routes](https://user-images.githubusercontent.com/81471364/229320227-414dfe0d-c893-42da-adbc-820aae9b6c72.png)

Fields:

-	index: Gets the current page index.

Functions:

-	Routes(): Constructor for Routes class.
-	pageList(): Gets all the included pages.

#### 2.2.1.12 Main Home Page

![android-main-home-page](https://user-images.githubusercontent.com/81471364/229320293-fe2c3a3a-29a9-4365-a4d7-5e644c5ba4cf.png)

Functions:

-	buildButton(): This function is used for building buttons.
-	buildHeader(): This function is used for building headers.


#### 2.2.1.13 Wish List
#### 2.2.1.14 Photos
#### 2.2.1.15 Recent Places
#### 2.2.1.16 Maps

![android-maps](https://user-images.githubusercontent.com/81471364/229320453-c243b61e-9186-4c80-bd40-558749b32b06.png)

Fields:

-	controller: Controlling Google API datas.
-	debounce : Google API asyncron method control.
-	radiusSlider: : Slider for setting radius value.
-	getDirections: Drawing and controlling polylines for Google maps.
-	markers: The icon for Google maps.
-	markersDupe: The dupe of the marker.
-	radiusValue: It determines how many meters of border places will be shown to the user.
-	allFavoritePlaces: List of favorite places of the user.
-	tokenKey: Allows us to take place API.
-	pageController: Controller for PageController class.
-	placeImage: Image of the place.
-	key: The actual Google API key.
-	circle: The shape that we use for getting scale.

Functions:

-	kPlex(): Starting location function.
-	setCircle(): This function is used for setting a circle based on radius value.
-	setNearMarker(): The parsing place datas and getting details.
-	label(): Label for map.
-	getByteFromAsset(): Receiving images from Google API.
-	initState(): Initial start function.
-	fetchImage(): This function is used for getting the image of the place.

#### 2.2.1.17 Map Service

![android-map-service](https://user-images.githubusercontent.com/81471364/229320569-919aed23-ec34-4006-87b7-42d055938c90.png)

Fields:

-	key: The actual API key.
-	types: Type of the place.

Functions:

-	searchPlaces(): This function is used for searching places.
-	getPlace(): This function is used for getting places.
-	getDirections(): This function is used for getting directions.
-	getPlaceDetails(): This function is used for getting place details.
-	getMorePlaceDetails(): This function is used for getting extra information about the place.

#### 2.2.1.18 Auto-Complete Result

![android-auto-complete-result](https://user-images.githubusercontent.com/81471364/229320642-87c0c6cd-4c95-4f21-891f-261190ad8b32.png)

Fields:

-	description: The description that gets from the Google API location.
-	placed: ID of the place.
-	reference: The link used for receiving reference.

Functions:

-	AutoCompleteResult(): Constructor for AutoCompleteResult class.
-	toJson(): Converting function that json to list.

#### 2.2.1.19 Place Result

![android-place-result](https://user-images.githubusercontent.com/81471364/229320765-b586e05d-12b5-404e-a623-7f793b2c6511.png)

Functions:

-	setResult(): This function is used for setting result.

#### 2.2.1.20 Activity Page
#### 2.2.1.21 Discover Page
#### 2.2.1.22 Post Page
#### 2.2.1.23 Profile Page

![android-profile-page](https://user-images.githubusercontent.com/81471364/229320927-d8ab017d-c3cb-4d0f-a934-1d8cb82fb18c.png)

Fields:

-	uid: The ID of the user who has logged in to the application.

Functions:

-	ProfilePage(): Constructor for Profile Page class.
-	getData(): This function is used for getting data.

### 2.2.2 iOS

![ios-class-diagram](https://user-images.githubusercontent.com/81471364/231915574-b0e763f7-3a79-4b4c-89c1-2e39b807acaf.png)

#### 2.2.2.1 Landmark

![iod-landmark](https://user-images.githubusercontent.com/81471364/231915601-82bc2ef2-b0be-4446-9374-1f05863a3f70.png)

Fields:

-	placemark: Includes information about the place.
-	id: ID of the place.
-	name: Name of the place.
-	title: Title of the place.
-	coordinate: Coordination of the place.

#### 2.2.2.2 MK Coordinate Region

![ios-mk-coordinate-region](https://user-images.githubusercontent.com/81471364/231915730-1f07d621-dd17-4875-8f76-074482baa577.png)

Functions:

-	defaultRegion(): This function is for setting default region.
-	regionFromLandmark(): This function is for finding region from the landmark.

#### 2.2.2.3 Location Manager-Extension

![ios-location-manager-extension](https://user-images.githubusercontent.com/81471364/231915797-1000b2fc-4e11-4f1d-8e76-2fec4d4f9678.png)

Functions:

-	checkAuthorization(): This funtction is for checking authorization.
-	locationManagerDidChangeAuthorization(): This function is for checking whether the manager made a change the authorization or not.
-	locationManager(): Constructor for location manager.

#### 2.2.2.4 Location Manager-Class

![ios-location-manager-class](https://user-images.githubusercontent.com/81471364/231915900-30c5a092-efdf-472e-9a17-b5985ff4f0ae.png)

Fields:

-	locationManager: Location manager.
-	region: Region of the location.

Functions:

-	init(): Initialization function.

#### 2.2.2.5 Location Search Service

![ios-location-search-service](https://user-images.githubusercontent.com/81471364/231915976-b6ee7124-76e3-4f96-a71a-a6c42b9e9689.png)

Fields:

-	region: Region.
-	locationManager: Location manager.
-	cancellables: Temporary variable for location.
-	landmarks: Landmarks lists.
-	landmark: Landmark.

Functions:

-	search(): This function is for searching.
-	init(): Initialization function.

#### 2.2.2.6 Map View

![ios-map-view](https://user-images.githubusercontent.com/81471364/231916043-48e85d45-e335-42ec-870c-3b59c98321c5.png)

Fields:

-	localSearchService: Location search service object.
-	search: Searched content.
-	body: Body of the view.

#### 2.2.2.7 Landmark List View

![ios-lanmdmark-list-view](https://user-images.githubusercontent.com/81471364/231916110-35d5e6af-f250-47fa-bea0-099a4ca39108.png)

Fields:

-	localSearchService: Local search service object.
-	body: Body of the view.

#### 2.2.2.8 Comment

![ios-comment](https://user-images.githubusercontent.com/81471364/231916160-7f140a1d-4ae2-42a7-94d7-3a234c5a5471.png)

Fields:

-	id: ID of the comment.
-	username: Username of the user who made the comment.
-	postOwnerUid: ID of the user who owns the post.
-	profileImageUrl: Profile image of the user who made the comment.
-	commentText: The content of the comment.
-	timestamp: The date the comment was made.
-	uid: ID of the user who made the comment.

#### 2.2.2.9 Comment View Model

![ios-comment-view-model](https://user-images.githubusercontent.com/81471364/231916405-edf61a86-5856-4f29-a30f-204ac6b5de36.png)

Fields:

-	post: The post that was commented about.
-	comments: All comments of the post.

Functions:

-	uploadComment(): This function is for uploading the comment.
-	fetch(): This function is for fetching all the comments of the post.
-	init(): Initialization function.

#### 2.2.2.10 Comments View

![ios-comments-view](https://user-images.githubusercontent.com/81471364/231916493-1ec8b2d8-7780-4703-89a6-0a718382ccc6.png)

Fields:

-	viewModel: Comment view model.
-	commentText: The content of the comment.
-	body: Body of the view.

Functions:

-	uploadComment(): This function is for uploading the comment.
-	init(): Initialization function.

#### 2.2.2.11 Comments Cell

![ios-comments-cell](https://user-images.githubusercontent.com/81471364/231916591-e5e0a71b-bfe4-4d91-8b98-5da83553c359.png)

Fields:

-	comment: Comment object.
-	body: Body of the view.

#### 2.2.2.12 Custom Input View

![ios-custom-input-view](https://user-images.githubusercontent.com/81471364/231919070-9c67e7f8-f132-44e7-a04a-f86c09dda8fa.png)

Fields:

-	inputText: Placeholder text.
-	action: Action button.
-	body: Body of the view.

#### 2.2.2.13 Post

![ios-post](https://user-images.githubusercontent.com/81471364/231921127-c37a14fa-c85d-48b9-b95b-4c87779a96cd.png)

Fields:

-	id: ID of the post.
-	ownerUid: ID of owner of the post.
-	ownerUsername: Username of owner of the post.
-	caption: Caption of the post.
-	likes: Amount of likes of the post.
-	imageUrl: URL of the image of the post.
-	timestamp: The date of the post was shared.
-	ownerImageUrl: The URL of the profile picture of owner of the post. 
-	didlike: Whether the post is liked or not.
	
#### 2.2.2.14 Feed View Model-Class

![ios-feed-view-model-class](https://user-images.githubusercontent.com/81471364/231922223-da8f3d33-277b-49b4-92e1-e4a0ee286f29.png)

Fields:

-	posts: Posts.

Functions:

-	fetchPosts(): This function is for fetching the posts.
-	init(): Initialization function.

#### 2.2.2.15 Feed View

![ios-feed-view](https://user-images.githubusercontent.com/81471364/231922325-8186c24a-fa8e-4560-9bc4-7af656554c66.png)

Fields:

-	viewModel: View model object.
-	body: Body of the view.

#### 2.2.2.16 Feed Cell

![ios-feed-cell](https://user-images.githubusercontent.com/81471364/231922409-862121a5-852d-4931-8a92-68e50552b95f.png)

Fields:

-	viewModel: Feed cell view model object.
-	didLike: Whether the post is liked or not.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

#### 2.2.2.17 Feed Cell View Model

![ios-feed-cell-view-model](https://user-images.githubusercontent.com/81471364/231922451-d1ab1b76-c2a6-4a09-a73d-7786d5f31e13.png)

Fields:

-	post: Post object.
-	likeString: Controls the string "like" or "likes" based on the amount of likes.
-	label: Label of the string.

Functions:

-	like(): This function is for liking the post.
-	unlike(): This function is for unliking the post.
-	checkIfUserLikedPost(): This function checks whether the user has liked the post before.
-	init(): Initialization function.

#### 2.2.2.18 Post Grid View

![ios-post-grid-view](https://user-images.githubusercontent.com/81471364/231922713-ec9f7aac-3274-48f2-a7b7-846b05e1aff5.png)

Fields:

-	gridItems: Grid items.
-	width: Width of the grid.
-	PostGridConfiguration: Post grid view model object.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

#### 2.2.2.19 Post Grid View Model

![ios-post-grid-view-model](https://user-images.githubusercontent.com/81471364/231922755-6cd369af-cd97-4cea-bbea-3facd6fcebbd.png)

Fields:

-	posts: Posts.
-	config: Configuration for post grid.

Functions:

-	fetchPosts(): This function is for fetching posts.
-	fetchExplorePagePosts(): This function is for fetching explore page posts.
-	fetchProfilePagePosts(): This function is for fetching profile page posts.
-	init(): Initialization function.

#### 2.2.2.20 Search View Model

![ios-search-view-model](https://user-images.githubusercontent.com/81471364/231922814-7eb2d2e7-763b-43d4-ba3b-b1ed584a856c.png)

Fields:

-	users: Users.
-	posts: Posts.

Functions:

-	fetchUsers(): This function is for fetching users.
-	filteredUsers(): Lists of filtered users.
-	init(): Initialization function.

#### 2.2.2.21 Search View

![ios-search-view](https://user-images.githubusercontent.com/81471364/231922851-93376c40-99c6-4c0d-81ef-c7cfcf6d30fa.png)

Fields:

-	searchText: Searched text.
-	inSearchMode: Whether view is in search mode or not.
-	viewModel: View model object.
-	body: Body of the view.

#### 2.2.2.22 Search Bar

![ios-search-bar](https://user-images.githubusercontent.com/81471364/231922876-57a7d505-f768-458c-92a3-e5dd83af75fe.png)

Fields:

-	text: The content written into the search bar to search.
-	isEditing: Whether the user is editing the text or not.
-	body: Body of the view.

#### 2.2.2.23 User List View

![ios-user-list-view](https://user-images.githubusercontent.com/81471364/231922900-32db4083-ee5b-4d0f-83fe-055e0903c7f8.png)

Fields:

-	viewModel: Seach view model object.
-	searchText: Searched text.
-	users: Users list.
-	body: Body of the view.

#### 2.2.2.24 User Cell

![ios-user-cell](https://user-images.githubusercontent.com/81471364/231922924-e1965c12-9f87-4564-b183-d79a27baf7f3.png)

Fields:

-	user: User object.
-	body: Body of the view.

#### 2.2.2.25 User

![ios-user](https://user-images.githubusercontent.com/81471364/231922963-fe21be1e-1bfd-4b4d-9268-b23c007e6c1b.png)

Fields:

-	username: Username of the user.
-	email: Email of the user.
-	profileImageUrl: URL of the profile picture of the user.
-	uid: User ID.
-	fullname: Fullname of the user.
-	id: Document ID of the posts in profile view.
-	isFollowed: Bool variable for whether the user has already followed the user or not.
-	isCurrentUser: Bool variable for whether the user is the current user or not.

#### 2.2.2.26 Profile View Model

![ios-profile-view-model](https://user-images.githubusercontent.com/81471364/231922980-cee4e3f6-4e16-4626-b62c-af38eb18dfa9.png)

Fields:

-	user: User object.

Functions: 

-	follow(): This function is for following the user.
-	unfollow(): This function is for unfollowing the user.
-	checkIfUserIsFollowing(): This function checks whether the user has followed the user before or not.
-	init(): Initialization function.

#### 2.2.2.27 Profile Action Button View

![ios-profile-action-button-view](https://user-images.githubusercontent.com/81471364/231923014-13f49bc6-916b-4008-b9e8-4fd425bdeb7c.png)

Fields:

-	viewModel: Profile view model object.
-	isFollowed: This function checks whether the user has already followed the user or not.
-	body: Body of the view.

#### 2.2.2.28 Profile View

![ios-profile-view](https://user-images.githubusercontent.com/81471364/231923040-fa21066b-89f9-4f8b-b5a4-003d773a08b0.png)

Fields:

-	user: User object.
-	viewModel: Profile view model object.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

#### 2.2.2.29 Profile Header View

![ios-profile-header-view](https://user-images.githubusercontent.com/81471364/231923138-62e910bf-25b8-4fa2-9113-10180a592ecb.png)

Fields:

-	viewModel: Profile view model object.
-	body: Body of the view.

#### 2.2.2.30 User Stat View

![ios-user-stat-view](https://user-images.githubusercontent.com/81471364/231923166-567f28e8-603b-4b14-aa27-9204364cb37f.png)

Fields:

-	value: Amount of posts.
-	title: Text below the amount of posts.
-	body: Body of the view.

#### 2.2.2.31 Auth View Model

![ios-auth-view-model](https://user-images.githubusercontent.com/81471364/231923177-1f833d5e-52a1-403f-98a6-4908b16441eb.png)

Fields:

-	userSession: Users session.
-	currentUser: User object belongs to current user.
-	shared: AuthViewModel object.

Functions:

-	login(): This function is for logging in.
-	register(): This function is for registering.
-	signOut(): This function is for signing out.
-	fetchUser(): This function is for fetching user.
-	resetPassword(): This function is for resetting the users password.
-	init(): Initialization function.

#### 2.2.2.32 Reset Password View

![ios-reset-password-view](https://user-images.githubusercontent.com/81471364/231923198-0ca0eda8-6539-4152-b86d-f4762ca00773.png)

Fields:

-	viewModel: Auth view model object.
-	body: Body of the view.

#### 2.2.2.33 Content View

![ios-content-view](https://user-images.githubusercontent.com/81471364/231923202-2951f387-64cc-47fa-a8c9-68b2cf6f01d4.png)

Fields:

-	viewModel: Auth view model object.
-	selectedIndex: Selected index.
-	body: Body of the view.
-	user: User.

#### 2.2.2.34 Main Tab View

![ios-main-tab-view](https://user-images.githubusercontent.com/81471364/231923217-59e2560c-8d8e-456b-874b-369168613a70.png)

Fields:

-	user: User object.
-	selectedIndex: Selected index.
-	body: Body of the view.
-	logoutButton: Logout button.
-	tabTitle: Title of the tab.

#### 2.2.2.35 Register View-Struct

![ios-register-view-struct](https://user-images.githubusercontent.com/81471364/231923226-74607347-3143-46ca-8a39-c8e3aceaf221.png)

Fields:

-	email: Email of the user.
-	username: Username of the user.
-	fullname: Fullname of the user.
-	password: Password of the user.
-	selectedImage: Selected image by the user.
-	profileImage: Profile image of the user.
-	isImagePickedPresented:
-	viewModel: Auth view model object.
-	mode: Screen movement animation oriantation between register and login screen.
-	body: Body of the view.
-	profileImage:

#### 2.2.2.36 Register View-Extension

![ios-register-view-exntension](https://user-images.githubusercontent.com/81471364/231923236-a6af3c6f-754e-4159-ab5c-ea997d1909a3.png)

Functions:

-	loadImage(): This function is for loading an image.

#### 2.2.2.37 Custom Text Field

![ios-custom-text-field](https://user-images.githubusercontent.com/81471364/231923252-c8eb0574-ece3-44c6-982f-7630361a7225.png)

Fields:

-	text: Input text. 
-	placeholder: Placeholder.
-	imageName: Name of the image.
-	body: Body of the view.

#### 2.2.2.38 Custom Secure Field

![ios-custom-secure-field](https://user-images.githubusercontent.com/81471364/231923266-a5c39fc1-d548-4dc3-b494-ec14bddf614f.png)

Fields:

-	text: Input text.
-	placeholder: Placeholder.
-	body: Body of the view.

#### 2.2.2.39 Login View

![ios-login-view](https://user-images.githubusercontent.com/81471364/231923277-d3693c82-5f7c-49b3-87cb-ff5e91ad820e.png)

Fields:

-	email: Email of the user.
-	password: Password of the user.
-	viewModel: Auth view model object.
-	body: Body of the view.

#### 2.2.2.40 Upload Post View Model

![ios-upload-post-view-model](https://user-images.githubusercontent.com/81471364/231923284-52dd3f45-139f-4536-bcad-424dbd98ee36.png)

Functions:

-	uploadPost(): This function is for uploading a post.

#### 2.2.2.41 Image Uploader

![ios-image-uploader](https://user-images.githubusercontent.com/81471364/231923293-0ad385e9-3f80-4113-b2b9-f4ec0076de9c.png)

Functions:

-	uploadImage(): This function is for uploading an image.

#### 2.2.2.42 Upload Post View-Struct

![ios-upload-post-view-struct](https://user-images.githubusercontent.com/81471364/231923300-a19cfe45-4aff-4440-812c-3dd205f4a98c.png)

Fields:

-	selectedImage: Selected image.
-	postImage: Image of the post.
-	captionText: Caption of the post.
-	isImagePickerPresented: A bool that controls image picker.
-	tabIndex: The order of the posts.
-	viewModel: View model object.
-	body: Body of the view.
-	image: Image.

#### 2.2.2.43 Upload Post View-Extension

![ios-upload-post-view-extension](https://user-images.githubusercontent.com/81471364/231923312-3ea15d9f-659d-4c53-8750-02372bb204b4.png)

Functions:

-	loadImage(): This function is for loading an image.

#### 2.2.2.44 Text Area

![ios-text-area](https://user-images.githubusercontent.com/81471364/231923318-c6035034-414a-45de-b0cf-352e272466e5.png)

Fields:

-	text: Input text.
-	placeholder: Placeholder.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

#### 2.2.2.45 Image Picker

![ios-image-picker](https://user-images.githubusercontent.com/81471364/231923329-62db459f-a6b5-4c4a-89f9-2b2ad7784af7.png)

Fields:

-	image: Image.

Functions:

-	makeUIViewController(): Function that controls image picker.
-	makeCoordinator(): Function that controls coordinator.
-	updateUIViewController(): Function that controls choosing image.

#### 2.2.2.46 Coordinator

![ios-controller](https://user-images.githubusercontent.com/81471364/231923341-59831106-b9f2-4efa-989c-591a0ad83676.png)

Fields:

-	parent: Image picker object.

Functions:

-	imagePickerController(): Function that controls image picker.
-	init(): Initialization function. 

### 2.2.3 Machine Learning

![ml_class_diagram](https://user-images.githubusercontent.com/81471364/229530961-c82337e4-391e-460d-94bb-8076259d1385.png)

#### 2.2.3.1 Google Maps Dataset

![ml_google_maps_dataset](https://user-images.githubusercontent.com/81471364/229533839-b5661df6-8b9a-4877-bbfd-27aa4c8ba4da.png)

#### 2.2.3.2 User Class

![ml_user_class](https://user-images.githubusercontent.com/81471364/229533706-5002f34a-41f6-41ed-97f7-a7dda9f48ed4.png)

Fields:

-	user_id: ID of the user.
-	user_name: Name of the user.
-	user_in: User’s registration date.
-	user_address: User’s address.

Functions: 

-	addUser(): This function is used for adding users.
-	editUser(): This function is used for editing user information.
-	deleteUser(): This function is used for deleting users.
-	searchUser(): This function is used for searching users by their ID.


#### 2.2.3.3 Evaluation Class

![ml_evaluation_class](https://user-images.githubusercontent.com/81471364/229533497-aebb669e-99ed-4d21-948f-ecae905327c2.png)

Fields:

-	rate_num: Rating given by the user to a place.
-	rate_avg: Rating of the place.
-	most_pop_place_rate: The rank of the place in the popular places list.

Functions: 

-	add_new_rate(): This function is used for adding a new rate to a place.
-	edit_rate(): This function is used for the editing rate of a place.
-	delete_rate(): This function is used for deleting the rate of the place.
-	search_rate(): This function is used for searching a rate of place by their ID.


#### 2.2.3.4 Cluster Class

![ml_cluster_class](https://user-images.githubusercontent.com/81471364/229531915-058df3fd-4a40-4aba-9be9-87e0e2e409ad.png)

Fields:

-	cluster_id: ID value of the cluster.
-	k_num: How many clusters the data will be divided into is determined by the k value.
-	clusters_places: Places of the elements of the cluster.
-	clusters_rate: Rate of the cluster value.

Functions: 

-	searchCluster(): This function is used for searching a cluster.
-	addCluster(): This function is used for adding clusters.
-	editCluster(): This function is used for editing a cluster.
-	deleteCluster(): This function is used for deleting a cluster.


#### 2.2.3.5 Places Class

![ml_places_class](https://user-images.githubusercontent.com/81471364/229533364-e9bafe6f-24a2-4321-8f9c-96a91fa97643.png)

Fields:

-	places_name: Name of the place.
-	places_address: Address of the place.
-	places_id: ID value of the place.
-	places_rate: Rate value of the place.
-	most_pop_places: Most popular places.
-	users_place_rate: Rating given by the user.

Functions: 

-	addPlaces(): This function is used for adding a place.
-	editPlaces(): This function is used for editing a place.
-	deletePlaces(): This function is used for deleting a place.
-	searchPlaces(): This function is used for searching a place.

#### 2.2.3.6 Prediction Class

![ml_prediction_class](https://user-images.githubusercontent.com/81471364/229533060-11a9ca83-60b0-4518-9b7d-ea4af95d7fb8.png)

Fields:

-	users_rate_places: User’s rating of the place.
-	places_avg_rate: Places average rate.
-	top_list: Most liked places.
-	top_list_rate: Most liked places rates.
-	users_places_avg_rates: Average of ratings given by users.

Functions: 

-	addPrediction(): This function is used for adding prediction.
-	editPrediction(): This function is used for editing prediction.
-	searchPrediction(): This function is used for searching a prediction.
-	deletePrediction(): This function is used for deleting a prediction.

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

We got limited Time to Create this project so we will be using 3 steps finish method.

-1st step is creating the general parts of the project (Creating UI, adding new users activating the mail system, etc..) which should take 1 week,

-2nd step is Adding details step which is Creating under layers of the project (Giving votes, calculating the average, banning user,s etc.) which should again take 1 week,

-3rd step is Completing the hardest part (which is Creating a map, showing restaurants and places around users, etc...) and completing the project which should take around 2 weeks.

## 4.2 Performance

As our project is a mobile project that is going to run on Users' phones our project's performance will be dependent on User's internet, Android, IOS phone Memory, and Android, IOS version.

## 4.3 Application Constraints

-User can only use approximately 5000 words when giving a review. The real value of the word is to be confirmed later.

-The maximum distance that a map can be drawn is approximately 20 kilometers. The real value of the distance is to be confirmed later.

# 5 REFERENCES

	[1] Li, Yishan, and Sathiamoorthy Manoharan. "A performance comparison of SQL and NoSQL databases." 2013 IEEE Pacific Rim conference on communications, computers and signal processing (PACRIM). IEEE, 2013.

	[2] Aughey, Robert J. "Applications of GPS technologies to field sports." International journal of sports physiology and performance 6.3 (2011): 295-310.

	[3] Flutter Documentation | https://docs.flutter.dev/, Date Accessed: March 26, 2023.

	[4] García, Cristian González, et al. "Swift vs. objective-c: A new programming language." IJIMAI 3.3 (2015): 74-81.

	[5] Indriana, Marcelli, and Muhammad Leyri Adzani. "UI/UX analysis & design for mobile e-commerce application prototype on Gramedia. com." 2017 4th International Conference on New Media Studies (CONMEDIA). IEEE, 2017.

	[6] IEEE Standard for Information Technology - Systems Design - Software Design Descriptions | https://cengproject.cankaya.edu.tr/wpcontent/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf, Date Accessed: March 26, 2023.

	[7] SOFTWARE DESIGN DOCUMENT | https://senior.ceng.metu.edu.tr/2014/such/documents/SDD.pdf, Date Accessed: March 26, 2023.

	[8] Lucid | https://lucid.app/documents#/documents?folder_id=home, Date Accessed: March 26, 2023.
