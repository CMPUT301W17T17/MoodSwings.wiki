### Project Part 4
-Basic xml interface for all pages   
-Be able to add a mood event and store it -Use Case 3- US 01.01.01       
-View mood event (dependent on mood object)  -Use Case 4- US 01.04.01  
-Edit mood event (dependent on mood object)  -Use Case 5- US 01.05.01  
-Delete mood event (dependent on mood object)  -Use Case 6- US 01.06.01  
-Mood history (will create template for follower mood page as well)  -Use Case 7- US 04.01.01  
 


### Project Part 5-Geolocation features (dependent on follower/following database connectivity)  
-Attach current mood to location (will be covered in mood event creation but needs to be stored properly here)  -part of Use Case 3, 4, 5- US 06.01.01   
-Map of mood events from history (that have locations, relies on mood history being stable) -Use Case 9- US 06.02.01   

### Future
-Create unique usernames for user (needs elastic search implementation)   -Use Case 2- US 03.01.01 
-Implement follower capability (dependent on mood history structure)  -Use Case 8- US 05.01.01, 05.02.01  
-Map of mood events from follower list with username  (that have locations, relies on follower capability being stable)   -Use Case 9-  
-Map of most recent mood event from everyone in a 5km radius (relies on geolocation implementation)  -Use Case 10-  
-Offline sync when reconnected (should save information to a file and prompt for a refresh when re-connected)  US 07.01.01