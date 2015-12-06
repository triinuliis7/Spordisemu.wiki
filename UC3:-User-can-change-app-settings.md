##**User can change app settings**

###**From this use case only password changing and logging out is done.**

Functional requirements:  User's account 7,11
Issue:  https://github.com/triinuliis7/Spordisemu/issues/25  
Mockups: [first](https://github.com/triinuliis7/Spordisemu/wiki/Mock-ups#side-menu), [second](https://github.com/triinuliis7/Spordisemu/wiki/Mockups#settings), [third](https://github.com/triinuliis7/Spordisemu/wiki/Mockups#editing-profile), [fourth](https://github.com/triinuliis7/Spordisemu/wiki/Mockups#changing-password), [fifth](https://github.com/triinuliis7/Spordisemu/wiki/Mockups#notifications)  
**Precondition:**
  
The person using the app has an account, has successfully signed in, is on any view and wants to change user settings. 
  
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

User clicks on "Seaded" (settings). 

* Muuda profiili (edit profile) - opens another view  
  * Pilt (photo) - user can upload a new photo. User can remove the photo and app replaces it with a default picture (man/woman silhouette) 
  * Asukoht (location) - user can put his/her address or find it by GPS and then apply the location. This is not shown on the user's profile.
  * Spordialad ja tasemed (sports and levels)

* Vaheta parooli (change password) - opens another view with fields "Vana parool" (old password), "Uus parool" (new password) and "Uus parool uuesti" (new password again).

* Teavitused (notifications)
   * Treeningute teavitused (time until the practice) - can choose different times (by default 1 hour), also can turn on/off (default is "on")
   * Kommentaaride teavitused (comments notifications) - can turn on/off (default is "on")
   * Teavita kui minu asukohas on uus treening (new practice notification in my location) - can turn on/off (default is "on")
      * Kaugus minu asukohast (distance from my location) - can choose number of km's (default is 50km)

* Kasutustingimused (terms of service)

After changing any settings (profile, password or notifications), user clicks on a button "Kinnita" (apply) and text will come up "Seaded on muudetud" (setting are changed) and app will go to the previous view. 

###**Extensions - possible alternatives of the main success scenario:**

**User didn't make any changes or user doesn't want to change anything**  
User clicks back and gets to the previous view with no settings changed. 

**User loses connection**  
The settings will remain the same and when user activates app again, it will show "Pealeht" (home). 