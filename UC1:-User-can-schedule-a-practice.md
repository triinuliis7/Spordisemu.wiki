##**User can schedule a practice.**

Functional requirements: Practices 3,4,5,6 
Issue: https://github.com/triinuliis7/Spordisemu/issues/28  

**Precondition:**

The person using the app has an account, has successfully signed in, is on "Main view" and wants to schedule a practice.  

**Primary actor:**

User  

**Main success scenario:**

The user presses "Add new practice" button and fills out a form with needed information:  
* sport  
* level (novice, easy, medium, hard, expert)  
* date  
* time  
* location - user can choose from the known sports grounds or type the address by themselves
* min and max people needed for the practice  
* preferred gender (females/males/both) (by default it is both)

The user presses "Add" button.

###**Extensions - possible alternatives of the main success scenario:**
**Needed information missing**  
User doesn't fill in all the information and presses "Add" button. The app shows a warning that user hasn't filled in all the information and makes the empty boxes red. User fills in the missing information and presses "Add" button.

**Cancel scheduling practice**  
User fills in the information and then decides to cancel scheduling the practice. User presses "Cancel" button or back button on the device and app asks: "Are you sure you want to cancel the practice?" User presses "Yes".

**Accidently cancelling practice**  
User fills in the information, but then accidently presses "Cancel" button or back button on the device and the app asks: "Are you sure you want to cancel the practice?" User presses "No" and then fills in the rest of the information and presses "Add"