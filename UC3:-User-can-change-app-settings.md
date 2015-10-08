##**User can change app settings**

Functional requirements:  User's account 8,11, Notifications 1,2,3  
Issue:  
  
**Precondition:**
  
The person using the app has an account, has successfully signed in, is on any view and wants to change user settings. 
  
**Primary actor:**

User  
  
**Main success scenario:**
  
The user presses icon with three vertical lines on the left upper side. Side view opens. Side menu is built up like this: 

* Home
* Search
* Profile
* Settings
* Log out

User clicks on "Settings". 

* Edit Profile - opens another view  
  * Photo - user can upload a new photo. User can remove the photo and app replaces it with a default picture (man/woman silhouette)  
  * Location
  * Max Distance from Location
  * Sports & Levels

* Change Password - opens another view with fields "Old Password", "New Password" and "Confirm new Password"

* Notifications
   * Time until the Practice - can choose different times (by default 1 hour)
   * Comments Notifications - can turn on/off (default is "on")
   * Scheduled Practice in Location - can turn on/off (default is "on")

* Terms of Service

After changing any settings (profile, password or notifications), user clicks on a button "Apply" and text will come up "Settings are changed." and app will go to the previous view. 

###**Extensions - possible alternatives of the main success scenario:**

**User didn't make any changes or user doesn't want to change anything**  
User clicks back and gets to the previous view with no settings changed. 

**User loses connection**  
The settings will remain the same and when user activates app again, it will show "Main view". 