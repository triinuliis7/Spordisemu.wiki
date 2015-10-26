## Modifications  
1. Updated README.md file -> added project description.  
2. FR "User's account" nr 3 & 4 - split nr 3 into two requirements ("3. User can search other people." and "4. User can view other person's profile") ([link](https://github.com/triinuliis7/Spordisemu/wiki/Functional-requirements#users-account))  
3. FR "Practices" nr 5 - Added option to cancel practice ([link](https://github.com/triinuliis7/Spordisemu/wiki/Functional-requirements#practices))  
4. FR "Practices" - deleted three requirements ("User can leave comments below the scheduled practice to propose new meeting places or a different time.", "User can see from a map where the practice takes place." and "Only logged in users should be able to see scheduled practices.")  
5. FR "Practices" nr 6 and nr 1 - changed the sentence. ([link](https://github.com/triinuliis7/Spordisemu/wiki/Functional-requirements#practices))  
6. Updated [Use Case 1](https://github.com/triinuliis7/Spordisemu/wiki/UC1:-User-can-schedule-a-practice) and [Use Case 2](https://github.com/triinuliis7/Spordisemu/wiki/UC2:-User-can-make-an-account)

## Application  
Release: https://github.com/triinuliis7/Spordisemu/releases/tag/v0.1  
Known-bugs: https://github.com/triinuliis7/Spordisemu/issues/67  

## Build process and deployment  
Since we write our app in Android Studio, we have build.gradle which automatically builds the application. After every iteration we upload the apk file of the app for our client and mentor to test. The apk file needs to be run on android device or android emulator. 

In order to run the app correctly, the device must be connected to internet and location (GPS) must be enabled.

## Staging environment
We are going to test our application in Android Studio's emulator or in our phones. After every sprint, we are going to send an apk file to customer so they can see it on [Bluestacks](http://www.bluestacks.com/) emulator.

## Continuous Integration  
We are using GreenhouseCI. 

## [Mockups](https://github.com/triinuliis7/Spordisemu/wiki/Mockups)

## Scope  
We plan to finish all the requirements besides "Nice to have" before the end of this course. We will work on "Nice to have" when everything else is finished. 