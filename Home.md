StackNow is an Android App which is built to present my skills (state on Dec 14, 2018).

# Goal
### App
* Build Android app, which uses StackExchange API to search questions asked on StackOverflow. 
* The questions should be displayed in any kind of UI componennt (ListView, RecyclerView, custom view, etc.). 
* Each result item should display issue title, answers count and user’s name with avatar if it’s available. 
* There is only one extra requirement, there need to be a way to refresh the results without going back to Search part. 
### Service
* Add a service that will run in the background, even when application will be destroyed. 
* It should query for last user search with specified (by you) time interval. 
* Remember to inform user, using notification, that there is ongoing query.