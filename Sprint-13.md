## Summary for week 13
* * *


### Anthony
* * *
On Saturday morning, I did my first pull request review for the modifications made by Jean-Luc to the layout of UploadActivityActivity. On Tuesday morning, I reviewed the pull request created by Victor one week ago regarding the implementation of the local cache requirement. As requested by Kepler during our first standup meeting of the week, I also fetched his branch “feature/123-link-gps-data” to run the tests locally (with “./gradlew connectedCheck”) on my computer and check if the “MiniMapFragmentTest” only fails on his side or if it is a general issue. In fact, it also fails on my side… We had to investigate more and Kepler finally found a solution! On Wednesday evening, I did an extra meeting with Jean-Luc to help him with a question regarding the participant registration in ActivityDescriptionActivity for correctly placing the buttons in the layout. On Wednesday evening as well, Kepler and I made an extra meeting before our standup meeting with the rest of the team. He helped me to solve an issue with the test FirestoreActivityManagerTest that couldn’t pass anymore after I changed the constructor of FirestoreManager and I thank him particularly for that! On Wednesday evening, I did my third review on Kepler’s pull request for the GPS tracking feature. On Thursday morning and afternoon, I discussed with Roxane to implement a new field “createdActivitiesId” in the constructor of the User objects. This is intended to easily spot the activities organized by the user itself in order to remove them accordingly from Firebase Firestore in case he deletes his account (as suggested by Lei a few weeks ago).

This week I worked on the tasks that had been frozen for a few weeks so that we could take care of the Firebase services abstraction. The two main features I worked on are adding the user profile picture in the chat (so that we can easily identify who sent which message) and implementing an “Unregister” button in ActivityDescriptionActivity to let the participant unregister from an activity (only the organizer is NOT allowed to unregister from his activity). I also fixed the “delete account” issue that caused it to not work all the time. Apart from that I also gave some solution ideas and tracks for Victor so that we can continuously update the activities in MainMapFragment (by listening to the “activities” collection of Firebase Firestore). Finally, I also reimplemented some tests with bad assertions such as EditProfileActivityDeleteAccountTest.

This week, for the first time, my time estimate for my initial tasks was set a little bit too high. This allowed me to spend more time on reviewing some tests, cleaning the code, correcting little bugs and helping my colleagues in their own tasks.

Next week, I plan mainly to finish implementing the “delete account” feature in order to also remove all the activities created by the user (as an organizer) from Firebase Firestore. In addition to that, my team and I will focus on the last steps before submitting our final product (reviewing tests, eventually adding new ones, cleaning the code, eventually refactoring it at some places, etc. and of course preparing the demo for the Battle of the Apps!).


### Jean-Luc
* * *

This week, I mainly worked on the UI and on the bugs of some buttons to have an application more resembling a native android application in behavior and design.

My estimated time was pretty good this week but with the end of the semester coming up and exams next week, it was a little hard to get organized between revisions and the project.

Next week, we will all polish the app to finalize it and prepare the video for the battle of the app
### Kepler

This week, I worked on merging my branch from last week (which I could not do because of failing tests, seemingly unrelated to my code), along with modifying the ActivityDescriptionActivity to display GPS recording data when applicable.

Fortunately, thanks to Anthony’s help, I was quickly able to understand why my tests were failing – I was not correctly setting up and tearing down my tests, and this was affecting subsequent tests. I was also able to more or less easily create the needed elements in the layout to display the GPS recording data appropriately, although due to lack of time I was not able to write test as much of the new code as I would have liked to.

Next week, as it will be our last, I will help my team create the video for the Battle of the Apps and try to make the code as best it can be before submitting the project.

* * *



### Mark (Scrum master)
* * *

This week I continued working on the Workout feature. Unfortunately, due to the increased workload for other courses, I was not able to finalize all of the features that I envisioned. 

My time estimates were not very realistic. I ran into a lot of bugs with the UI (layouts).

Next week, I will work on polishing the Workout feature by writing exhaustive tests and improving the code quality and readability. I will also help my teammates with working on our demo for the Battle of the Apps.


### Roxane
* * *
This week I still work in the feature for show the registered activities. I add the field in Firebase and change the user constructor for it. I also created a function for get this activities in Firebase.
As I discuss with Anthony, I also change the user constructor for get the activities created by the user.

My time estimate was good, I split my task for make some small task, but I wait for merge when the task will be full finish.

Next week I will work for make the link with the layout and finish this feature.

### Victor 
* * *
This week, I've been working on resolving a few bugs with the cache. I also made a PR to make sure the activities on the map are always up to date with the database, by refetching the activities everytime the map is resumed. This way, when registering to an activity, and going back to the map and back to the description again, the description is updated as well. I also started working on the optimization, using listeners on the database, to prevent having to always refetch all activities (which is not optimized). I intend to finish that next week, and make a last reread of the whole codebase.
The time estimate was good, and I have the feeling that I finally have a good grasp on how to manage my time during a sprint.


### Overall team
* * *

This sprint was mostly dedicated to improving the overall quality-of-life features of our app. We have added major improvements to the GPS feature of the app, such as the GPS statistics. We have also worked on improving the layouts of the various activities of our app and the UI in general.

As for the code itself, we have continued abstracting away the Firebase-specific features and making our codebase more backend-agnostic. We have improved the tests by fixing the ones that are broken and adding new ones that model the users' behavior more thoroughly.

We have had 3 stand-up meetings on Monday, Wednesday and Thursday. Everyone was able to discuss their progress with others and work on the bugs that arose along the way.

The next and final sprint will be dedicated to polishing the code and making a captivating demo for the Battle of the Apps.