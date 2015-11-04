#**User can make an account.**

Functional requirements: User's account 1   
Issue: https://github.com/triinuliis7/Spordisemu/issues/16  
Mock-up: https://github.com/triinuliis7/Spordisemu/wiki/Mockups#signing-up  

**Precondition:**

The person using the app doesn't have an account, but he/she wants to start using the app.

**Primary actor:**

User

**Main success scenario:**

The user opens the app and presses the "Register" button. The user fills the form with needed information:  

* kasutajanimi (username)
* eesnimi (firstname)
* perekonnanimi (lastname)  
* sugu (gender)  
* e-mail  
* parool (password)  
* parool uuesti (password again)  

The user presses "Registreeru" (sign up) button.

###**Extensions - possible alternatives of the main success scenario:**

**Needed information missing**  
User doesn't fill in all the compulsory information and presses "Registreeru" (sign up) button. The app shows a warning that user hasn't filled in all needed information and makes the empty boxes red. User fills in the missing information and presses "Registreeru" (sign up) button.

**Password doesn't match**  
User fills in all the needed information, but mistypes the password in "parool uuesti" (password again) and presses "Registreeru" (sign up). The app shows a warning that passwords don't match and makes the password boxes empty and red. User fills in the passwords again and presses "Registreeru" (sign up) button.

**Facebook** (nice to have)  
The user presses "Logi sisse Facebookiga" (log in with Facebook) which creates the account using Facebook.

(written in 1st iteration)