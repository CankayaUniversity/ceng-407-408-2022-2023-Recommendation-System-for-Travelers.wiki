# 1 INTRODUCTION

A recommendation system for travelers is a mobile application that learns the location of the user, is located in the area between the distance values entered by the user, shows and informs the location of the place or places that the travelers want to go, and if desired, guides the user to the place accepted in the system. This system includes Live Location Tracking and Navigator. 


## 1.1 Purpose

   The purpose of this document is to determine the requirements of the project to be carried out, to determine and explain the internal and external design used in it, to define and design the layout of the system before the project has been completed.

## 1.2 Overview

   In the introduction, information about the purpose of use of our product, what it contains, and its design is given. In the Approach section, the approach we will use while designing the product is emphasized. In the System Design section, the current class diagram, sequence diagram, and flowcharts of the product are designed.




## 1.3 Definitions and Acronyms Abbreviations

•	Android: A mobile operating system based on a modified version of the Linux kernel and other open-source software.

•	iOS: A mobile operating system created and developed by Apple.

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

![android-user](https://user-images.githubusercontent.com/81471364/232263598-8b7c0493-1b40-4dd1-bb1c-a917ed01e7f7.png)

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

![android-user-provider](https://user-images.githubusercontent.com/81471364/232263606-a3992e9c-ca81-4f1a-a799-4606d078d1cd.png)

Fields:

-	user: Userprovider gets all the user data to there.
-	authMethods: Authenticator checks the user data.

Functions:

-	getUser(): This function is used for getting a user.
-	refreshUser(): This function is used to refresh the user.

#### 2.2.1.3 Post

![android-post](https://user-images.githubusercontent.com/81471364/232263613-6a648dae-2697-4cd6-83b9-fcba21b41da7.png)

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

![android-widget-tree](https://user-images.githubusercontent.com/81471364/232263623-c329ecc5-dcba-418f-8507-307a15eccc50.png)

Functions:

-	hasData(): If the user is entered the application.

#### 2.2.1.5 Splash Page

![android-splash-page](https://user-images.githubusercontent.com/81471364/232263633-5890df21-c6d1-4335-a694-a6ea0caf819e.png)

#### 2.2.1.6 Introduction Page

![android-introduction-page](https://user-images.githubusercontent.com/81471364/232263640-d5a66c0e-8614-491a-a4e0-cd06c8f8f6c7.png)

#### 2.2.1.7 Auth Methods

![android-auth-methods](https://user-images.githubusercontent.com/81471364/232263648-29776929-965a-4e23-a0b5-bfb9d03a60f5.png)

Fields:

-	currentUser: The user object of the user who has logged in to the application.

Functions:

-	getUserDetail(): This function is used for getting details of the user who has logged in to the application.
-	signUpUser(): This function is used when a user registers to the system.
-	loginUser(): This function is used when the user logs in to the system.
-	signOut(): This function is used when the user logs out of the system.

#### 2.2.1.8 Auth Page

![android-auth-page](https://user-images.githubusercontent.com/81471364/232263654-37c415a6-c357-45bc-8ac4-2b0c03b9b9fd.png)

Fields:

-	errorMessage: Error message displayed in case of an error during authentication.
-	isLogin: The value that holds whether the user is logged in to the application or not.
-	image: It gets the image input from the user and sends to the firebase.

Functions:

-	registerUser(): This function is used when a user registers to the system.
-	login(): This function is used for when the user logs in to the system.

#### 2.2.1.9 FireStore Methods

![android-firestore-methods](https://user-images.githubusercontent.com/81471364/232263656-4408d568-4f92-47a4-a8e0-be7a6be0e5d2.png)

Fields:

-	firestore: Gets the firestore details.

Functions:

-	uploadPost(): This function is used for uploading a post.
-	likePost(): This function is used for liking a post.
-	postComment(): This function is used for posting a comment on a post.
-	deletePost(): This function is used for deleting a post.
-	followUser(): This function is used for following an user.

#### 2.2.1.10 Storage Methods

![android-storage-methods](https://user-images.githubusercontent.com/81471364/232263660-4d9962c4-7660-45bb-acbf-fe8ca6ca7767.png)

Fields:

-	auth: Calls the auth methods to check whether there is a compatiable user.
-	storage: Firebase storage.

Functions:

-	uploadImageToStorage(): This function is used for uploading an image to storage.

#### 2.2.1.11 Routes

![android-routes](https://user-images.githubusercontent.com/81471364/232263664-022b7caf-daeb-4355-8ca3-de61927cf2d8.png)

Fields:

-	index: Gets the current page index.

Functions:

-	Routes(): Constructor for Routes class.
-	pageList(): Gets all the included pages.

#### 2.2.1.12 Main Home Page

![android-main-home-page](https://user-images.githubusercontent.com/81471364/232263667-a497d890-19b3-4ac3-aac6-c1cc16f059c5.png)

Functions:

-	buildButton(): This function is used for building buttons.
-	buildHeader(): This function is used for building headers.


#### 2.2.1.13 Wish List
#### 2.2.1.14 Photos
#### 2.2.1.15 Recent Places
#### 2.2.1.16 Maps

![android-maps](https://user-images.githubusercontent.com/81471364/232263672-9b8946c6-8e99-4af6-94b3-07d15b005e5f.png)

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

![android-map-service](https://user-images.githubusercontent.com/81471364/232263675-7a8f36c7-4e6c-40e9-8819-22b2d6412daf.png)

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

![android-auto-complete-result](https://user-images.githubusercontent.com/81471364/232263680-d8591d56-2335-48ae-a841-87601aea70cf.png)

Fields:

-	description: The description that gets from the Google API location.
-	placed: ID of the place.
-	reference: The link used for receiving reference.

Functions:

-	AutoCompleteResult(): Constructor for AutoCompleteResult class.
-	toJson(): Converting function that json to list.

#### 2.2.1.19 Place Result

![android-place-result](https://user-images.githubusercontent.com/81471364/232263685-5556c905-0156-4578-819a-4c161db9eb82.png)

Functions:

-	setResult(): This function is used for setting result.

#### 2.2.1.20 Activity Page
#### 2.2.1.21 Discover Page
#### 2.2.1.22 Post Page
#### 2.2.1.23 Profile Page

![android-profile-page](https://user-images.githubusercontent.com/81471364/232263691-be0e95e7-d820-429f-b841-562baf5f26d3.png)

Fields:

-	uid: The ID of the user who has logged in to the application.

Functions:

-	ProfilePage(): Constructor for Profile Page class.
-	getData(): This function is used for getting data.

### 2.2.2 iOS

![ios-class-diagram](https://user-images.githubusercontent.com/81471364/232256685-cade1b51-49ee-4920-a070-10a3a8a1294e.png)

#### 2.2.2.1 Landmark

![ios-landmark](https://user-images.githubusercontent.com/81471364/232256690-3a8cd4ca-830e-466b-8480-99055148ec4d.png)

Fields:

-	placemark: Includes information about the place.
-	id: ID of the place.
-	name: Name of the place.
-	title: Title of the place.
-	coordinate: Coordination of the place.

#### 2.2.2.2 Local Search Service

![ios-local-search-service](https://user-images.githubusercontent.com/81471364/232256716-2b1c211b-b9ed-4b0f-b49e-726ea46b76ac.png)

Fields:

-	region: Region.
-	locationManager: Location manager.
-	cancellables: Temporary variable for location.
-	landmarks: Landmarks lists.
-	landmark: Landmark.

Functions:

-	search(): This function is for searching.
-	init(): Initialization function.

#### 2.2.2.3 Location Manager-Extension

![ios-location-manager-extension](https://user-images.githubusercontent.com/81471364/232256739-9a50e3af-6ae8-4734-9b50-4f6fe9f8148a.png)

Functions:

-	checkAuthorization(): This funtction is for checking authorization.
-	locationManagerDidChangeAuthorization(): This function is for checking whether the manager made a change the authorization or not.
-	locationManager(): Constructor for location manager.

#### 2.2.2.4 Location Manager-Class

![ios-location-manager-class](https://user-images.githubusercontent.com/81471364/232256747-0b8313da-ee3c-4147-ae62-9917f3ee6104.png)

Fields:

-	locationManager: Location manager.
-	region: Region of the location.

Functions:

-	init(): Initialization function.

#### 2.2.2.5 MK Coordinate Region

![ios-mk-coordinate-region](https://user-images.githubusercontent.com/81471364/232256700-0dee6a41-069b-4c3a-b6b6-b6dae61d7e1f.png)

Functions:

-	defaultRegion(): This function is for setting default region.
-	regionFromLandmark(): This function is for finding region from the landmark.

#### 2.2.2.6 Map View

![ios-map-view](https://user-images.githubusercontent.com/81471364/232256752-a31bf8f4-c1c8-46ae-9342-018c6341e94d.png)

Fields:

-	localSearchService: Location search service object.
-	search: Searched content.
-	body: Body of the view.

#### 2.2.2.7 Landmark List View

![ios-landmark-list-view](https://user-images.githubusercontent.com/81471364/232256756-708775ff-156c-4ec0-bf68-c3e1f747931b.png)

Fields:

-	localSearchService: Local search service object.
-	body: Body of the view.

#### 2.2.2.8 Comment

![ios-comment](https://user-images.githubusercontent.com/81471364/232256763-f89631a7-b073-481b-a664-66caf81e21c7.png)

Fields:

-	id: ID of the comment.
-	username: Username of the user who made the comment.
-	postOwnerUid: ID of the user who owns the post.
-	profileImageUrl: Profile image of the user who made the comment.
-	commentText: The content of the comment.
-	timestamp: The date the comment was made.
-	uid: ID of the user who made the comment.

#### 2.2.2.9 Comment View Model

![ios-comment-view-model](https://user-images.githubusercontent.com/81471364/232256767-70d63a1c-1707-4915-81ee-dd2d2be1796b.png)

Fields:

-	post: The post that was commented about.
-	comments: All comments of the post.

Functions:

-	uploadComment(): This function is for uploading the comment.
-	fetch(): This function is for fetching all the comments of the post.
-	init(): Initialization function.

#### 2.2.2.10 Comments View

![ios-comments-view](https://user-images.githubusercontent.com/81471364/232256780-a0912cff-117f-4780-96b1-0483b86bb798.png)

Fields:

-	viewModel: Comment view model.
-	commentText: The content of the comment.
-	body: Body of the view.

Functions:

-	uploadComment(): This function is for uploading the comment.
-	init(): Initialization function.

#### 2.2.2.11 Comments Cell

![ios-comments-cell](https://user-images.githubusercontent.com/81471364/232256786-99dbb5d0-5bf0-48a5-8e1b-cf6d657f8fb7.png)

Fields:

-	comment: Comment object.
-	body: Body of the view.

#### 2.2.2.12 Custom Input View

![ios-custom-input-view](https://user-images.githubusercontent.com/81471364/232256791-a414d92e-ffdd-4fff-8268-cdcea7dfd7ae.png)

Fields:

-	inputText: Placeholder text.
-	action: Action button.
-	body: Body of the view.

#### 2.2.2.13 Post

![ios-post](https://user-images.githubusercontent.com/81471364/232256796-96af36c0-967e-42df-8aef-2e86e5cc26a3.png)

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

![ios-feed-view-model-class](https://user-images.githubusercontent.com/81471364/232256805-4289bc14-58b3-485c-93a8-a1b298ddcc40.png)

Fields:

-	posts: Posts.

Functions:

-	fetchPosts(): This function is for fetching the posts.
-	init(): Initialization function.

#### 2.2.2.15 Feed View

![ios-feed-view](https://user-images.githubusercontent.com/81471364/232256808-47563699-e47b-49d9-be95-f521fc2ec3af.png)

Fields:

-	viewModel: View model object.
-	body: Body of the view.

#### 2.2.2.16 Feed Cell View Model

![ios-feed-cell-view-model](https://user-images.githubusercontent.com/81471364/232256835-c64f8aaa-9c4f-4409-bd13-807a357fb3ee.png)

Fields:

-	post: Post object.
-	likeString: Controls the string "like" or "likes" based on the amount of likes.
-	label: Label of the string.

Functions:

-	like(): This function is for liking the post.
-	unlike(): This function is for unliking the post.
-	checkIfUserLikedPost(): This function checks whether the user has liked the post before.
-	init(): Initialization function.

#### 2.2.2.17 Feed Cell

![ios-feed-cell](https://user-images.githubusercontent.com/81471364/232256822-954b88ca-686b-49ae-ab5d-5fb6097a9d00.png)

Fields:

-	viewModel: Feed cell view model object.
-	didLike: Whether the post is liked or not.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

#### 2.2.2.18 Post Grid View Model

![ios-post-grid-view-model](https://user-images.githubusercontent.com/81471364/232256850-356b77f3-6faf-46f1-b8cd-5798702716e3.png)

Fields:

-	posts: Posts.
-	config: Configuration for post grid.

Functions:

-	fetchPosts(): This function is for fetching posts.
-	fetchExplorePagePosts(): This function is for fetching explore page posts.
-	fetchProfilePagePosts(): This function is for fetching profile page posts.
-	init(): Initialization function.

#### 2.2.2.19 Post Grid View

![ios-post-grid-view](https://user-images.githubusercontent.com/81471364/232256860-b0959193-8acd-40a9-90ff-8b60b9e0abfd.png)

Fields:

-	gridItems: Grid items.
-	width: Width of the grid.
-	PostGridConfiguration: Post grid view model object.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

#### 2.2.2.20 Search View Model

![ios-search-view-model](https://user-images.githubusercontent.com/81471364/232256868-a26af399-c389-4f60-931e-50d1df358e75.png)

Fields:

-	users: Users.
-	posts: Posts.

Functions:

-	fetchUsers(): This function is for fetching users.
-	filteredUsers(): Lists of filtered users.
-	init(): Initialization function.

#### 2.2.2.21 Search View

![ios-search-view](https://user-images.githubusercontent.com/81471364/232256874-a3cd9fa6-a5fe-439f-b78d-8733a3baed2b.png)

Fields:

-	searchText: Searched text.
-	inSearchMode: Whether view is in search mode or not.
-	viewModel: View model object.
-	body: Body of the view.

#### 2.2.2.22 Search Bar

![ios-search-view](https://user-images.githubusercontent.com/81471364/232256882-3503cdc4-dde3-4301-950b-4ca3328409e9.png)

Fields:

-	text: The content written into the search bar to search.
-	isEditing: Whether the user is editing the text or not.
-	body: Body of the view.

#### 2.2.2.23 User List View

![ios-user-list-view](https://user-images.githubusercontent.com/81471364/232256913-09d15bf7-79c3-4636-8b43-73a612962c19.png)

Fields:

-	viewModel: Seach view model object.
-	searchText: Searched text.
-	users: Users list.
-	body: Body of the view.

#### 2.2.2.24 User Cell

![ios-user-cell](https://user-images.githubusercontent.com/81471364/232256955-ec7b3c29-f54f-415b-8b48-f5ee8587b1a4.png)

Fields:

-	user: User object.
-	body: Body of the view.

#### 2.2.2.25 User

![ios-user](https://user-images.githubusercontent.com/81471364/232256982-5e577e59-35ba-4443-b443-a8643170e255.png)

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

![ios-profile-view-model](https://user-images.githubusercontent.com/81471364/232257017-ea0280c5-abdb-4fd4-9724-b780761f257f.png)

Fields:

-	user: User object.

Functions: 

-	follow(): This function is for following the user.
-	unfollow(): This function is for unfollowing the user.
-	checkIfUserIsFollowing(): This function checks whether the user has followed the user before or not.
-	init(): Initialization function.

#### 2.2.2.27 Profile Action Button View

![ios-profile-action-button-view](https://user-images.githubusercontent.com/81471364/232257060-51b205f6-e52c-419a-97d4-265a84ddeca2.png)

Fields:

-	viewModel: Profile view model object.
-	isFollowed: This function checks whether the user has already followed the user or not.
-	body: Body of the view.

#### 2.2.2.28 Profile View

![ios-profile-view](https://user-images.githubusercontent.com/81471364/232257102-1fc9c124-c1bd-4236-84cc-d6a991827730.png)

Fields:

-	user: User object.
-	viewModel: Profile view model object.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

#### 2.2.2.29 Profile Header View

![ios-profile-header-view](https://user-images.githubusercontent.com/81471364/232257139-a49596e0-efb6-44fc-b72f-808627bb144a.png)

Fields:

-	viewModel: Profile view model object.
-	body: Body of the view.

#### 2.2.2.30 User Stat View

![ios-user-stat-view](https://user-images.githubusercontent.com/81471364/232257265-adf236b4-ace3-4b10-a9de-6f7ac67ec7f9.png)

Fields:

-	value: Amount of posts.
-	title: Text below the amount of posts.
-	body: Body of the view.

#### 2.2.2.31 Auth View Model

![ios-auth-view-model](https://user-images.githubusercontent.com/81471364/232257296-2651214c-5400-465d-88f8-f29ec4d039d8.png)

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

#### 2.2.2.32 Register View-Struct

![ios-register-view-struct](https://user-images.githubusercontent.com/81471364/232257369-ddc3ed28-440a-4150-b1f0-7d99be700b39.png)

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
-	profileImage: Image.

#### 2.2.2.33 Custom Text Field

![ios-custom-text-field](https://user-images.githubusercontent.com/81471364/232257930-37a3abcc-c3dc-4017-9d06-e87b9bdc3848.png)

Fields:

-	text: Input text. 
-	placeholder: Placeholder.
-	imageName: Name of the image.
-	body: Body of the view.

#### 2.2.2.34 Register View-Extension

![ios-register-view-extension](https://user-images.githubusercontent.com/81471364/232257712-c9ec05b8-a910-4f23-85b7-4a4067efbde2.png)

Functions:

-	loadImage(): This function is for loading an image.

#### 2.2.2.35 Custom Secure Field

![ios-custom-secure-field](https://user-images.githubusercontent.com/81471364/232257774-16ec808f-8a3f-4af5-981c-3ee56e307c3f.png)

Fields:

-	text: Input text.
-	placeholder: Placeholder.
-	body: Body of the view.

#### 2.2.2.36 Image Picker

![ios-image-picker](https://user-images.githubusercontent.com/81471364/232257879-07a00709-018b-4578-af5f-bf39f5ddd1ed.png)

Fields:

-	image: Image.

Functions:

-	makeUIViewController(): Function that controls image picker.
-	makeCoordinator(): Function that controls coordinator.
-	updateUIViewController(): Function that controls choosing image.

#### 2.2.2.37 Coordinator

![ios-coordinator](https://user-images.githubusercontent.com/81471364/232257885-ac638a20-af9f-46f4-a11e-dbd11e29ba7e.png)

Fields:

-	parent: Image picker object.

Functions:

-	imagePickerController(): Function that controls image picker.
-	init(): Initialization function. 

#### 2.2.2.38 Image Uploader

![ios-image-uploader](https://user-images.githubusercontent.com/81471364/232257829-4b55afdd-ac5c-4363-8ed3-5c4d5f28e804.png)

Functions:

-	uploadImage(): This function is for uploading an image.

#### 2.2.2.39 Reset Password View

![ios-reset-password-view](https://user-images.githubusercontent.com/81471364/232257911-04875148-5d53-4b77-b316-cf66abe1dd6b.png)

Fields:

-	viewModel: Auth view model object.
-	body: Body of the view.

#### 2.2.2.40 Content View

![ios-content-view](https://user-images.githubusercontent.com/81471364/232257548-56174003-17cd-475c-919d-698e09db4d34.png)

Fields:

-	viewModel: Auth view model object.
-	selectedIndex: Selected index.
-	body: Body of the view.
-	user: User.

#### 2.2.2.41 Login View

![ios-login-view](https://user-images.githubusercontent.com/81471364/232257807-73d0bb7e-35f2-485d-8c85-709c7398be1f.png)

Fields:

-	email: Email of the user.
-	password: Password of the user.
-	viewModel: Auth view model object.
-	body: Body of the view.

#### 2.2.2.42 Main Tab View

![ios-main-tab-view](https://user-images.githubusercontent.com/81471364/232257643-4af4f733-1079-425e-9cf6-4d2712bcb178.png)

Fields:

-	user: User object.
-	selectedIndex: Selected index.
-	body: Body of the view.
-	logoutButton: Logout button.
-	tabTitle: Title of the tab.

#### 2.2.2.43 Upload Post View Model

![ios-upload-post-view-model](https://user-images.githubusercontent.com/81471364/232257842-87bc12b4-7dc0-445b-adf6-196d150570a5.png)

Functions:

-	uploadPost(): This function is for uploading a post.


#### 2.2.2.44 Upload Post View-Struct

![ios-upload-post-view](https://user-images.githubusercontent.com/81471364/232257858-09e74ea3-7f89-4054-80a8-c57a4c34611c.png)

Fields:

-	selectedImage: Selected image.
-	postImage: Image of the post.
-	captionText: Caption of the post.
-	isImagePickerPresented: A bool that controls image picker.
-	tabIndex: The order of the posts.
-	viewModel: View model object.
-	body: Body of the view.
-	image: Image.

#### 2.2.2.45 Upload Post View-Extension

![ios-upload-post-view-exntension](https://user-images.githubusercontent.com/81471364/232257865-aa71736d-be1e-49bd-900b-2372fcf487cf.png)

Functions:

-	loadImage(): This function is for loading an image.

#### 2.2.2.46 Text Area

![ios-text-area](https://user-images.githubusercontent.com/81471364/232257872-ce64268f-c056-43b5-984d-8ff005eda52e.png)

Fields:

-	text: Input text.
-	placeholder: Placeholder.
-	body: Body of the view.

Functions:

-	init(): Initialization function.

### 2.2.3 Machine Learning

![ml_final_project_2023](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Recommendation-System-for-Travelers/assets/80061493/10d6787e-8af3-4627-8b41-41a1dd7866ec)


#### 2.2.3.1 Google Review Rating Dataset

![google_review_dataset_star_uml_model](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Recommendation-System-for-Travelers/assets/80061493/24f05bc3-67c8-4316-b084-3471d35e1e5f)


#### 2.2.3.2 User Class

![ml_user_class](https://user-images.githubusercontent.com/81471364/232263744-9f703699-6a58-4ee5-b2ec-2c9ca6813836.png)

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

![ml_evaluation_class](https://user-images.githubusercontent.com/81471364/232263748-9439e549-d883-4f33-8bd9-754a1b160fa9.png)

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

![ml_cluster_class](https://user-images.githubusercontent.com/81471364/232263753-8310d6fd-172c-4530-839d-af005af12ca9.png)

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

![ml_places_class](https://user-images.githubusercontent.com/81471364/232263756-20cb3dcd-3c3b-4621-bb5d-1c987fb81513.png)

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

![ml_prediction_class](https://user-images.githubusercontent.com/81471364/232263762-0f341c44-d59c-457c-a0e3-8503100016d8.png)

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


#### 2.2.3.7 Recommendation Class


![Recommendation_part_of_star_uml](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Recommendation-System-for-Travelers/assets/80061493/1d326152-5778-4df2-a57a-1c2fdffa1363)


Fields:

-	users_places_rate: User’s rating of the place.
-	places_avg_rate: Places average rate.
-	top_list: Most liked places.
-	top_list_rate: Most liked places rates.
-	users_places_avg_rates: Average of ratings given by users.
-	recommend_places: Recommendation of users which rating and visiting places.
-	user_id: Users have an id. 
-	activeUser: The recommend the places for specific user.
-	N: User number to recommend places.
-	metric: Which one select methods or theorems.

Functions: 

-	recommendation_cosine(): This function is recommend for user to cosine theorem.
-	recommendation_correlation(): This function is recommend user of correlation 
        theorem.
-	recommendation_euclidean(): This function is recommend user for euclidean 
        theorem.
-	nearestNeighbourRating(): This function is used the nearest neighbor method, it 
        calculates users' pre-evaluations for more optimized and realistically.
-	topNRecommendations(): This function is used for the most highest 
        recommendation part of users.
-	similarity(): This function is used for similarity calculator.
-	favoritePlace(): This function is used for places where users are most frequent 
        and have the highest ratings.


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

## 3.1. Android

### 3.1.1 Open Page

![Open Page](https://user-images.githubusercontent.com/81471364/234117449-1baf84cb-655a-406e-a1c0-30e344460880.jpg)

### 3.1.2 Login Page

![Login](https://user-images.githubusercontent.com/81471364/234117770-b9b383c0-7cb6-418d-9365-8adcc404cb04.jpg)

### 3.1.3 Sign Up Page

![Sign Up](https://user-images.githubusercontent.com/81471364/234117806-5295ea0f-f589-4f16-9016-78b406e5bd48.jpg)

### 3.1.4 Main Page

![Main ](https://user-images.githubusercontent.com/81471364/234117822-73e3d797-3b0e-4171-85c8-eb965326bd8e.jpg)

### 3.1.5 New Post Page

![Post](https://user-images.githubusercontent.com/81471364/234117926-7e5f2a46-eefb-4f11-b686-3b49940635da.jpg)

### 3.1.6 Map Page

![Map2](https://user-images.githubusercontent.com/81471364/234117946-196dd5cb-42d4-4b77-bcbe-56f861b6bf6f.jpg)

![Map](https://user-images.githubusercontent.com/81471364/234117967-0bbe3111-87fa-45d4-ba79-5550db684855.jpg)

### 3.1.7 Profile Page 

![Profile](https://user-images.githubusercontent.com/81471364/234117994-ba246525-968e-4d93-840a-f838d5f52626.jpg)

## 3.2 Apple

### 3.2.1 Login Page

![Sign In](https://user-images.githubusercontent.com/81471364/234118689-b0310d3b-e0ec-4d7e-a30e-af014ac50214.jpg)

### 3.2.2 Sign Up Page

![Sign Up](https://user-images.githubusercontent.com/81471364/234118703-86b20d45-ce6a-4351-95e3-4153ee2264ed.jpg)

### 3.2.3 Feed

![Feed](https://user-images.githubusercontent.com/81471364/234118718-aa3b205d-9aef-4987-83a9-a3a5d9eb24a5.jpg)

### 3.2.4 Explore Page

![Explore](https://user-images.githubusercontent.com/81471364/234118735-a80ae0a6-7f0d-4868-ac72-c45576439156.jpg)

### 3.2.5 New Post Page

![New Post](https://user-images.githubusercontent.com/81471364/234118775-c164f3f5-7e05-43dc-965d-acbb365e96b6.jpg)

### 3.2.6 Map Page

![Places](https://user-images.githubusercontent.com/81471364/234118823-3e3784f5-6eb4-4b2d-ad4e-7cafce30a909.jpg)

### 3.2.7 Profile Page

![Profile](https://user-images.githubusercontent.com/81471364/234118845-a172e824-90db-4b7f-b684-9ce37124c218.jpg)

### 3.2.8 Search Page

![Search](https://user-images.githubusercontent.com/81471364/234118860-2373e21d-7ac3-46cf-b7b6-85cc4b6d0964.jpg)

### 3.2.9 Another Users Profile Page

![Another Profile](https://user-images.githubusercontent.com/81471364/234118876-5476858a-daf9-4e2c-ad2f-c164d340f469.jpg)

### 3.2.10 Comments Page

![Comment](https://user-images.githubusercontent.com/81471364/234118890-f976a621-b2cb-4356-b4e1-b54dab8089e1.jpg)

# 4 CONSTRAINTS

## 4.1 Time

We got limited Time to Create this project so we will be using 3 steps finish method.

-1st step is creating the general parts of the project (Creating UI, adding new users activating the mail system, etc..) which should take 1 week,

-2nd step is Adding details step which is Creating under layers of the project (Giving votes, calculating the average, banning user,s etc.) which should again take 1 week,

-3rd step is Completing the hardest part (which is Creating a map, showing restaurants and places around users, etc...) and completing the project which should take around 2 weeks.

## 4.2 Performance

As our project is a mobile project that is going to run on Users' phones our project's performance will be dependent on User's internet, Android, iOS phone Memory, and Android, iOS version.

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
