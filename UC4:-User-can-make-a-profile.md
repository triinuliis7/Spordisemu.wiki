##**User can make a profile**  
  
Functional requirements: Users account 7  
Issue: https://github.com/triinuliis7/Spordisemu/issues/56  
Mock-ups: https://github.com/triinuliis7/Spordisemu/wiki/Mockups#creating-a-profile  
**Precondition:**

The person using the app has just registered and wants to make a profile.  

**Primary actor:**

User  

**Main success scenario:**

After finishing registration by clicking "Registreeru" (sign up) button, new view opens. On the view user has a default picture (man/woman silhouette). Under the picture user clicks on button "Lisa pilt" (add new picture). User selects picture from their device and uploads it. User clicks next and new view opens.  

User chooses the sports from list and their level (algaja (novice), kerge (easy), keskmine (medium), raske (hard), ekspert (expert)) on each sport. User must add at least one sport. When finished, user clicks "Edasi" (next). 

User can put his/her address or find it by GPS and then apply the location. This will not be shown on their profile later. User clicks next and new view opens. 

After that user will be at the main page and there will be text telling that we won’t share their information with third-party.

###**Extensions - possible alternatives of the main success scenario:**

**User wants to skip a step when making a profile**  
User clicks "Jäta vahele" (skip) on the view they want to skip, except choosing sports from the list (at least one sport is compulsory).  

~~**User loses connection or accidentally exits/closes the app**  
User logs in again and app directs them to the last view they were on, before losing connection/closing the app. All previously inserted information on this view is lost and has to be added again.~~  