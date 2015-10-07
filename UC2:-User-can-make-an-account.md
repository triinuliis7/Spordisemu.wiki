#**User can make an account.**

Functional requirements: User's account 1   
Issue: https://github.com/triinuliis7/Spordisemu/issues/21  

**Precondition:**

The person using the app doesn't have an account, but he/she wants to start using the app.

**Primary actor:**

User

**Main success scenario:**

The user opens the app and presses the "Register" button. The user fills the form with needed information:  
* name  
* gender  
* date of birth (optional)  
* e-mail  
* password  
* password again  

The user presses "Register" button.

###**Extensions - possible alternatives of the main success scenario:**

**Needed information missing**  
User doesn't fill in all the compulsory information and presses "Register" button. The app shows a warning that user hasn't filled in all needed information and makes the empty boxes red. User fills in the missing information and presses "Register" button.

**Password doesn't match**  
User fills in all the needed information, but mistypes the password in "password again" and presses "Register". The app shows a warning that passwords don't match and makes the password boxes empty and red. User fills in the passwords again and presses "Register" button.

**Facebook**  
The user presses "Log in with Facebook" which creates the account using Facebook.
