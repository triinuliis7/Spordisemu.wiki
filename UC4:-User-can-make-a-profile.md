##**User can make a profile**  
  
Functional requirements: Users account 7  
Issue: https://github.com/triinuliis7/Spordisemu/issues/56

**Precondition:**

The person using the app has just registered and wants to make a profile.  

**Primary actor:**

User  

**Main success scenario:**

After finishing registration by clicking "Register" button, new view opens. On the view user has a default picture (man/woman silhouette). Under the picture user clicks on button "Add New Picture". User selects picture from their device and uploads it. User clicks next and new view opens.  

User chooses their main location and the limit how far practices can take place to get a notification. User clicks next and new view opens.  

User chooses the sports from list and their level(novice, easy, medium, hard, expert) on each sport. User must add at least one sport. When finished, user clicks next. 

###**Extensions - possible alternatives of the main success scenario:**

**User wants to skip a step when making a profile**  
User clicks "Skip" on the view they want to skip, except choosing sports from the list (at least one sport is compulsory).  

**User loses connection or addicently exits/closes the app**  
User logs in again and app directs them to the last view they were on, before losing connection/closing the app. All previously inserted information on this view is lost and has to be added again.  