##**User can schedule a practice.**

Functional requirements: Practices 3,4,5  
Issue: https://github.com/triinuliis7/Spordisemu/issues/28  

**Precondition:**

The person using the app has an account, has successfully signed in, is on "Pealeht" (home) and wants to schedule a practice.  

**Primary actor:**

User  

**Main success scenario:**

The user presses the plus rounded button on the screen (buttom-right) and fills out a form with needed information:  
* sport  
* level (algaja (novice), kerge (easy), keskmine (medium), raske (hard), ekspert (expert))  
* kuupäev (date)  
* kellaaeg (time)  
* asukoht (location) - user can choose from the known sports grounds or type the address by themselves
* min and max people needed for the practice  
* eelistatud sugu (preferred gender) (naised (females)/mehed (males)/mõlemad (both)) (by default it is both)

The user presses "Lisa" (add) button.

###**Extensions - possible alternatives of the main success scenario:**
**Needed information missing**  
User doesn't fill in all the information and presses "Lisa" (add) button. The app shows a warning that user hasn't filled in all the information and makes the empty boxes red. User fills in the missing information and presses "Lisa" (add) button.

**Cancel scheduling practice**  
User fills in the information and then decides to cancel scheduling the practice. User presses "Loobu" (cancel) button or back button on the device and app asks: "Oled kindel, et soovid loobuda?" (Are you sure you want to cancel the practice?). User presses "Jah" (yes), app goes back to "Pealeht" (home)

**Accidently cancelling practice**  
User fills in the information, but then accidentally presses "Loobu" (cancel) (button or back button on the device) and the app asks: "Oled kindel, et soovid loobuda?" (Are you sure you want to cancel the practice?). User presses "Ei" (no) and then fills in the rest of the information and presses "Lisa" (add)

(written in 1st iteration)