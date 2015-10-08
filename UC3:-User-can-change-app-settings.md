##**User can change app settings**

Functional requirements:  User's account 11, Notifications 1,2,3  
Issue:  
  
**Precondition:**
  
The person using the app has an account, has successfully signed in, is on "Profile view" and wants to change user settings. 
  
**Primary actor:**

User  
  
**Main success scenario:**
  
The user presses icon with three vertical spots. Settings view opens. Settings menu is built up like this: 

* Account
   * Change Password
   * Photo
   * Location 
   * Kaugus Treeningkohast (english?)
* Notifications
   * Time until the Practice - can choose different times (by default 1 hour)
   * Comments Notifications - can turn on/off (default is "on")
   * Scheduled Practice in Location - can turn on/off (default is "on")


Change Password opens a new view where user has to insert "Old Password", "New Password" and "Confirm new Password". Last is to avoid typos. 

After changing the settings, user clicks on a button "Apply" and text will come up "Settings are changed. "

###**Extensions - possible alternatives of the main success scenario:**

**User didn't make any changes**  
If user hasn't made any changes, it's only possible to click on button "Exit". After that user will be taken to their Profile

**User doesn't want to change anything**  
If user changed something, the button "Cancel" is also available to click to cancel all changes. After clicking "Cancel" user will be taken to their profile. 

**User loses connection**  
The settings will remain the same and when user activates app again, it will show "Main view". 