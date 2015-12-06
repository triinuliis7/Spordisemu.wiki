1. The application runs on Android (v 4.4 and up)
2. The user doesn’t have to log in every time
3. Interface should be intuitive (asking users)
4. Interface should be easy to use (user should get from home page to wished page in max 5 clicks)
5. User must be online to use the application
6. Users should be able to set up accounts and practices quickly (should be few seconds to store and get data from database)
7. Users’ passwords are protected in the database (MD5)
8. Application must have less than 1hr downtime one week


##**Verification of non-functional requirements:**   

**No. 3. Interface should be intuitive**    
We made a list of tasks and gave 5 people to try to do them without additional help. We provided only information of who are the users and what's the purpose of this app.    
Tasks were: 
* to create a practice
* join a practice
* comment on practice
* find the profile
* change the password
* to start searching something
* log out   
    
Users could mostly complete the tasks with the first try. For one of the users it was confusing to change the password, they first went to profile and wanted to change password from there. Others didn't have this problem. One user who was not very familiar with how apps work had only trouble with scrolling. We had also a user who doesn't know Estonian very much but still managed to do the tasks. All in all we would say that our application is intuitive.    
    
   
**No. 4. Interface should be easy to use (user should get from home page to wished page in max 5 clicks)**      
Everywhere you can get from Pealeht (home page) (Not all of the pages have their functionality):       
home -> create practice -> created practice detailed view   
home -> click on one of the practices -> practice detailed view (can join/remove, comment)    
home -> profile   
home -> my sports    
home -> settings -> change profile/password/notifications/the terms of use     
home -> friends    
home -> log out (get to login page)   
home -> search glass -> search results    
As it shows user can get everywhere with less than 5 clicks, we didn't count in the form fillings because it depends on form and how much information is needed (ex creating a practice needs more than 5 clicks since the requirements state that we need more information).     