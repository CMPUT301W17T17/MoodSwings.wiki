### Project Part 4
-Basic xml interface for all pages  
-Add mood event and store it    
-View mood event (dependent on mood object)  
-Edit mood event (dependent on mood object)  
-Delete mood event (dependent on mood object)  
-Mood history (will create template for follower mood page as well)  
-Create unique usernames for user (needs elastic search implementation)   


### Project Part 5
-Implement follower capability (dependent on mood history structure)  
-Geolocation features (dependent on follower/following database connectivity)   
-Attach current mood to location (will be covered in mood event creation but needs to be stored properly here)   
-Map of mood events from history (that have locations, relies on mood history being stable)    
-Map of mood events from follower list with username  (that have locations, relies on follower capability being stable)    
-Map of most recent mood event from everyone in a 5km radius (relies on geolocation implementation)  
-Offline sync when reconnected (should save information to a file and prompt for a refresh when re-connected)   


