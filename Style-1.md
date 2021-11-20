Steps:
1. Clone the starter code folder

2. We want to create a basic page outline so all the pages will look similar except for the information on each page. First, we want to decide how many tabs we want on the left side and what we want them to say (you can always go back to change them later). Let's create a new div class inside of our body and call it "Links". 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/1.PNG)

3. Now we need to put our links in the tabs by using href tags (\<a href="index.html"> Home \</a> ). For the link put the name_of_tab.html (index.html) and in between the tags put the name of the tab (Home).

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/2.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/3.PNG)

4. Now to add the profile picture. Create another div class called "ProfilePic" and inside of it add an img tag (\<img src="ProfilePicture.png" alt="A profile picture of Alex"/>). Upload your profile picture into the assets folder and rename it to be "ProfilePicture". Finally, add a header tag (\<h1> NAME \</h1>) with your name inside of it. 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/4.PNG)

5. Now add the ProfilePic class and Links class to another class called "Base"

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/5.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/6.PNG)


6. Go to the style.css so we can start creating the style. When you want to style a class you use, .ClassName{} , when you want to style a tag you do tagName{}. 

7. Choose a body background-color 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/7.PNG)

8. Choose a .Base background-color and copy the code below. 

    float: left;

    width: 25%;

    display: flex;

    flex-direction: column;

    height: 100vh;
* float: means which side the tabs will be on, left or right
* width: how wide the tab will be: can be 100px, 50px, 25%, 50%, etc
* display: specifies the display behavior
* flex-direction: how they will be set
* height: how tall it will be 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/9.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/8.PNG)


9. We want our profile picture to be in the top left corner and have a circular border around it. Copy the code below. It will align the photo to the center, display it and add padding around it

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/10.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/11.PNG)

10. To style the links we will need to style both .Links and .Links a. .Links a refers to the actual links we created. This uses the same style options we used above. 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/12.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/13.PNG)

11. In index.html, now we want to add another class called CurrentTab. This allow us to see which tab we are currently on. Add it to the index tab like below...

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/14.PNG)

12. In the style.css add a CurrentTab style that changes the background color

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/15.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/16.PNG)

13. Finally, to finish this template we need to add another class below the Base class, let's call it "Tab". In this class, we will have the information for every page stored here. 
![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/32.PNG)


14. Now copy the code in index.html and paste the code into the other HTML pages we made earlier.


15. Starting with index.html, let's add information inside of the tab class. Add a header and a p tag ( \<h1>\<p>) And put whatever information you want to add

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/17.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/18.PNG)

16. Go to style.css and add some style. These are basic styles that you can mess around with. 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/19.PNG)


This is what it should look like if we try to run the page:
![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/20.PNG)




17. Go to resume.html. In this file we will upload a pdf of our resume for people to download and see. In the tab class we will add an embedded source. Save your resume as a pdf in the assets folder and add this line inside of the tab class

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/21.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/22.PNG)



18. Go to projects.html. Here we will use a href tag to turn our project name into a link. This link will bring us to our project page. Below it, write in a paragraph tag what the project is about. 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/23.PNG)


This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/24.PNG)


19. Go to the experiences.html. This is where you can talk about all of your experiences. We will create a paragraph tag and have a \<r> tag which we will create so we can make half of it float right. Inside the \<p> tag put the company name and then the dates you worked there. \<p>Github April 2030 - June 2040\</p>, now add the <r> tag around the dates, \<p>Github \<r> April 2030 - June 2040 \</r>\</p>

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/26.PNG)


20. Go to the style.css and create a new style for p r {} and add the code below

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/27.PNG)

21. Now to add the list of things you did at that company. Create an unsorted list by using the tag \<ul> to create the list and \<li> for all of the bullets you want

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/25.PNG)


22. Add style for .Tab ul {}. 

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/28.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/29.PNG)

23. Finally, go to contacts.html and put the information you want to share with others on how they contact you. You can also add a link to your LinkedIn so they can connect with you on there.

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/30.PNG)

This is what it should look like if we try to run the page:

![](https://github.com/alexmiller522/resuME/blob/master/style%201%20filled/codeScreenshots/31.PNG)

