##**User can join practices**

Functional requirements: Practices 1,5  
Issue: https://github.com/triinuliis7/Spordisemu/issues/30  
Mock-ups: [first](https://github.com/triinuliis7/Spordisemu/wiki/Mock-ups#homepage), [second](https://github.com/triinuliis7/Spordisemu/wiki/Mock-ups#attending-a-practice)  

**Precondition:**

The person using the app has an account, has successfully signed in, is on "Pealeht" (home), has added sports to profile and wants to join a practice.  

**Primary actor:**

User  

**Main success scenario:**  

User looks on "Pealeht" (home) for a practice user would like to participate. There are the practices by information user provided while making profile (location, sports, level, gender). User clicks on a practice. Opens a single practice view, where user can see who has already joined the practice, when and where this practice is going to take place (on a map) and comments about this practice. User clicks on a Button "Osale" (attend). "Osale" button changes into "Loobu" (cancel) Button and user has joined the practice. 

###**Extensions - possible alternatives of the main success scenario:**
**User doesn't find suitable practice**  
Look Use Case 6. https://github.com/triinuliis7/Spordisemu/wiki/UC6:-User-can-search-practices

**User has clicked on practice but doesn't want to join**  
User clicks back and gets to the "Pealeht" (home) and can look for another practice. 

**User loses connection**  
When user is back on app they can look up for practices again from "Pealeht" (home). 

**User wants to comment practice**  
User clicks on "Lisa kommentaar" button. An edit text view appears where user can write his/her comment. User clicks on "Lisa kommentaar" button again to send a comment.