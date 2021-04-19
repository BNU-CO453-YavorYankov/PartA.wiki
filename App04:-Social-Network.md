## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!). This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter. In BlueJ version 6 it is discussed in chapters 10 and 11.

There is a video to guide you through the code refactoring.
Please read the BlueJ book for a deeper understanding of the concepts covered.

If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH
Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core and a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks. The Post, PhotoPost and MessagePost classes would form the Model, the Controllers and Views would form the NetworkApp and the NewsPost classes.

You must add any images to an images folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder. There is no need to add code for users to upload image files. Although that is an extension that would be needed for a full featured application.

## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.

## Design

### UML: Use Case Diagram

![Timeline](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App04/Timeline.png)

![RenderUserProfile](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App04/RenderUserProfile.png)

![LikeOrUnlikePost](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App04/LikeOrUnlikePost.png)

![FilterPostsByDate](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App04/FilterPostsByDate.png)

![CommentPost](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App04/CommentPost.png)

### UML: Class Diagram

![ModelsUmlClassDiagrams](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App04/ModelsUmlClassDiagrams.png)

![ModelsUmlClassDiagrams](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App04/ControllersUmlClassDiagrams.png)

[![SERVICES](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App04/ServicesUmlClassDiagram.png)](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App04/ServicesUmlClassDiagram.png)

![DataUmlClassDiagrams](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App04/DataUmlClassDiagram.png)

## Testing

### Unit testing screenshots
![app04](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UnitTestingScreenshots/App04.png)

### Web screenshots

**Guest home page**

![HomePage](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/GuestHomeView.png)

**Register & login forms**

![registerform](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/RegisterForm.png)

![loginform](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/LoginForm.png)

**Timeline**

![timeline](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/AllPosts.png)

**Empty filtered result by date**

![empty](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/EmptyFilteredResult.png)

**Posts by date**

![posts by date](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/PostsByDate.png)

**Profile page**

![Profile page](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/ProfilePage.png)

**New post**

![NewPost](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/NewPost.png)

**New post listed on timeline**

![NewPostListed](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/NewPostListed.png)

**New comment**

![NewComment](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App04/NewComment.png)

## Evaluation

1. Login/Register functionality with ASP.NET Identity.
2. Use Dependency Injection for post and comment services to follow SOLID principles.
3. Sending AJAX requests for like/unlike of a post without refreshing the given page.
4. Using SQLite in-memory database in order to test the post and comment services without affecting records in the local database.
5. Implementation of Fake models for testing purposes with Bogus library.
6. Use the fluent assertion library for testing.