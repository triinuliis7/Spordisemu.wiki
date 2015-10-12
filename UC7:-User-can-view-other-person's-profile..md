##**User can view other person's profile**

Functional requirements: User's account 3,4,5,9   
Issue: https://github.com/triinuliis7/Spordisemu/issues/24  
Issue: https://github.com/triinuliis7/Spordisemu/issues/18     

**Precondition:**

The person using the app has an account, has successfully signed in, is on "Pealeht" (home) and wants to view other person's profile.  

**Primary actor:**

User

**Main success scenario:**

The user presses icon with three vertical lines on the left upper side. Side view opens. Side menu is built up like this:

* Pealeht (home)  
* Otsing (search)  
* Profiil (profile)  
* Sõbrad (friends) 
* Seaded (settings)  
* Logi välja (log out)  

User clicks on "Search" and inserts another person's name in the search box and clicks "Otsing" (search). The person's profile comes up and the user can see user information with their name, gender, sports, ratings(stars from 1-5), comments. There is also a button to add person to a friend list. If the person is already a friend, the user can remove the person from friend list. 

###**Extensions - possible alternatives of the main success scenario:**  
**Person is not a user**  
Search will tell that such person is not using the app and user should try again. 

**User wants to view person's profile from practice**  
The user goes to the practice where they went together and looks up the attenders list. User clicks on the person they want to add and gets to their profile. 

**User loses connection**  
When user activates app again, it will show "Pealeht" (home). 

**User wants to leave a rating to the other user**  
User clicks on "Jäta tagasiside" button. Appears a view with 5 stars and a edit text box. User clicks on one of the stars to leave a raiting. User can also leave a comment (optional). User clicks on "Jäta tagasiside" button again to leave a raiting.