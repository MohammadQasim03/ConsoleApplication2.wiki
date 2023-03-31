# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 


![](https://user-images.githubusercontent.com/114746600/228986730-8a7634bd-aebb-45d0-bd28-2b6e97434665.jpg)

### UML: Class Diagram

![](https://user-images.githubusercontent.com/114746600/228990638-1489369d-d6b7-4ded-8c2a-02e623824f4a.jpg)
# (1) Post Message 

![](https://user-images.githubusercontent.com/114746600/228821285-28198817-f094-4dde-b10e-60c2af4b9c29.png)

# (2) Post Image


![](https://user-images.githubusercontent.com/114746600/228825096-b9c30c8a-2322-487d-8fad-c1d4ad56f43c.png)

# (3) Remove the Post 


![](https://user-images.githubusercontent.com/114746600/228826190-3924252a-f255-4a70-b631-c56b3a2a9625.png)

# (4) Display All 


![](https://user-images.githubusercontent.com/114746600/228827072-33897691-e8fe-40c2-ac2c-d034ccc821d7.png)

# (5) Display Post By Author 


![](https://user-images.githubusercontent.com/114746600/228837190-45f7b661-2e7d-4584-9e21-a12c1338bb20.png)


# (6) Add Comments to the Post 


![](https://user-images.githubusercontent.com/114746600/228828718-1b005809-1ec4-4bc4-bf5b-d28f5d87f090.png)

# (7) Like Post 


![](https://user-images.githubusercontent.com/114746600/228829745-a777e4e8-4cba-4d5b-8ce6-4314b195d8ea.png)


# (8) Unlike Post 


![](https://user-images.githubusercontent.com/114746600/228839527-a5e34ca5-ffdf-4510-a1c4-64824a234012.png)



### Black Box Testing
| Test No | Test Description  | Data Entered | Expected Result | Actual Result | Comments |
|1|Display Menu|10|Invalid try between 1 to 9!|Invalid try between 1 to 9| Correct!|
|2|Display Menu|A|Invalid try between 1 to 9!|Invalid try between 1 to 9| Correct!|



## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
