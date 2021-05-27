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


### Kepler
This week, I worked on merging my branch from last week (which I could not do because of failing tests, seemingly unrelated to my code), along with modifying the ActivityDescriptionActivity to display GPS recording data when applicable.

Fortunately, thanks to Anthony’s help, I was quickly able to understand why my tests were failing – I was not correctly setting up and tearing down my tests, and this was affecting subsequent tests. I was also able to more or less easily create the needed elements in the layout to display the GPS recording data appropriately, although due to lack of time I was not able to write test as much of the new code as I would have liked to.

Next week, as it will be our last, I will help my team create the video for the Battle of the Apps and try to make the code as best it can be before submitting the project.
* * *



### Mark (Scrum master)
* * *



### Roxane
* * *


### Victor 
* * *



### Overall team
* * *
