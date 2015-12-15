Welcome to the Spordisemu wiki!   
Spordisemu is an Android app for finding people to do sports together.   
Team: Triinu Liis Kelder, Ingrid Kaasik, ~~Julia Kaas~~ (not in the team anymore), Kelian Kaio

User for testing is:    
username: test    
password: testtest

# Project Summary  

Overall, the project went well. At first, we decided to use Scrum method for our project. We used Scrum methods but we made changes that fitted best for our team. We didn’t have a planning before every sprint. We got together with the team every week and discussed what has be done and what are we going to do next.  

One thing we definitely learned during these three months was how to deal with a team member who didn’t do work and didn’t stick with the deadlines. We gave her smaller things to work on and with a deadline that was early enough that if she didn’t finish them til time, we would have time to finish it by ourselves.  

One of the biggest challenges was to explain to the client what we were doing. Our client has never been part of software development and thus it was complicated to ensure her that we are working on project eventhough she could really not see the result or it wasn’t pretty yet. Luckily she was very understanding and we didn’t have problems because of that. Through this experience we learned how to demonstrate our work to a person who has no knowledge how software is developed.  
 
At the beginning of the project we planned to continue working together with the client after the course has ended. So we had an agreement together which functional requirements we will finish within the course and which will be done later. We will finish this project, client will find people for the marketing and we can release application for users. 


# Used technologies   

## Build process and deployment   
Since we write our app in Android Studio, we have build.gradle which automatically builds the application. After every iteration we upload the apk file of the app for our client and mentor to test. The apk file needs to be run on android device or android emulator. 

In order to run the app correctly, the device must be connected to internet and location (GPS) must be enabled.

## Staging environment
We are going to test our application in Android Studio's emulator or in our phones. After every sprint, we are going to send an apk file to customer so they can see it on [Bluestacks](http://www.bluestacks.com/) emulator.

## Continuous Integration  
We are using GreenhouseCI. 

## Automated tests
For automated tests we use Espresso. Locally you can run tests if you make a right click on folder src/androidTest/java and click "run 'All Tests'". You have to choose device and then it will run all the tests.    
Greenhouse might have errors randomly with our automated tests. We have elements which we use more then once and in different classes and Greenhouse does not support that. Greenhouse reports it as error but we are unable to test unless we use these values which are also used in other classes. Most of the time tests pass in Greenhouse too.   
From Registration we had to remove a test which shows that everything is correctly filled during the registration because we now check if there is already the username in database. So after tests are run once it will fail because then the user exists in database and test can't create a new user.    
We are unable to test few things in profile making process. First is adding a picture and second is google maps. With emulator there are no known possibilities to test them so we made tests for buttons only.    
We are also unable to test everything involved with google maps. For that we use manual testing on mobile phone.   
With espresso it's impossible to test navigation drawer. They are not supporting it. We googled some hacks and tried them but they are not working for our app. So we are unable to test password changing (user needs to be logged in for that before it).      

## Server
Repository for server is located here: https://github.com/triinuliis7/spordisemu_server
