## Summary for week 11
* * *


### Anthony (Scrum master)
* * *
On Friday, I did (just out of curiosity) an extra meeting with Victor so that he can explain to me in outline how he proceeds to retrieve the list of the most recent activities and how he uses the “LocationProvider” to retrieve the user's GPS position in real time. On Wednesday, Roxane and I did an extra meeting to fix a bug related to the name of a field for the “activities” collection in Firebase Firestore (the field participantId was written as participantsId (with an “S”) in our app). For this, I did a useful review on Wednesday for Roxane’s pull request to explain to the other team members where this bizarre error came from. On Wednesday evening, I did a third extra meeting (right after our regular standup meeting with the whole team) with Jean-Luc and Kepler to help them fix a problem related to old tests that suddenly didn’t pass anymore (among others in ProfileActivityTest and EditProfileActivityTest). In addition to my refactoring abstraction job during this week, I solved an important bug related to merged text and image messages in the chat.

My time estimate for this sprint was pretty accurate, despite the fact that I spent quite a bit of extra time supporting my fellow students. Apart from that, as the Scrum master for this sprint, I planned the demo quite early, which allowed me to refine the pitch and the scenario of the demo. We think we have to focus mainly on the requirements and leave the user stories of the backlog on the side…

Next week I will certainly try to implement few new features and rather above all concentrate on the bugs to fix that we have listed in a Google Docs Document. I will also improve our code coverage with useful tests wherever I can based on the Code Climate visualization.


### Jean-Luc
* * *
This week I mainly worked on the navigation to use the class that kepler made to remove duplicate code for the menu creation.

There were many more problems than expected mainly because of random merge, the merge returned conflicts and files that were not on either of the two branches to merge. I had to restart the work several times and many tests did not pass anymore which made me lose time again.

Next week, I will try to make some tests and maybe start to solve some bugs detected during the tests.

### Kepler
* * *
This week, I worked on removing the Firebase component from the UploadActivityActivityTest, to prepare for removal of the Firebase component from all other tests.

This proved much harder than anticipated, as Mockito mocks were no longer enough and I had to use spies to properly test the class. I had a hard time trying to find a way to use them easily so as to not overcomplicate the testing. This meant that I spent too much time on this single test class, when I would have liked to refactor many more test classes.

Next week, I will continue working on tests to make sure we can test as much of the code as possible, now that I have a better understanding of how to test classes in-depth. If I have time, I will also go back to my original task of better integrating the GPS recording into the app.


### Mark
* * *
This week I have completed the refactoring of EditProfileActivity and merged it with the main branch. I was also able to merge a very old pull request that featured UserDatabase. My time estimate for this part was not realistic because this old code had a lot of conflicts with the new structure of the project and required a lot of rewriting. Finally, I worked on adding new tests for other parts of the code to improve the test coverage.

Next week, I am planning on integrating other parts of my code into the main branch, such as Workouts.

### Roxane
* * *
This week my task was to finish the abstraction on the class description, and improve the test coverage in this class.
Wednesday, with Anthony we fix an error in the description for get the participant id, and I make a pull request for fix this bug in the main.

My time estimate was a bit bad, because I had some bugs with my test, so it takes my a lot of time.

Next week, I hope, I can start to work in the last feature, for display the list of registered activity.

### Victor 
* * *
This week, I have finalized my PR for the Firestore abstraction in the Activities Updater. I've also worked on improving the tests for the map to higher up the coverage. Since Cirrus never loads the Googlemap, and since our app heavily uses googlemap's features, this has been quite a struggle. I've been able to cover the map callbacks by directly calling them in the tests, instead of having to wait for the googlemap to be ready (since it would never be ready, as Cirrus won't load it). I had to change a few things to make that possible, for instance I had to take in consideration that those methods can only be called on the main UI thread. I've also offered my help to test other classes, such as the Navigation class and the backend classes.
The time estimate was good, but I didn't manage to get as much coverage as I wanted to.
Next week, I'll focus on finishing the cache for the activity pictures, and add other tests if I have time.


### Overall team
* * *
For the second week in a row, we all worked on increasing our test coverage and implementing Firebase abstractions wherever we managed to do it (⚠️ while keeping in mind that our top priority is of course not to break our app!). This implies that we have not implemented any new features for the moment (from the outside, our app is still pretty much in the same state since two weeks). So this sprint was not easy and we all worked hard to improve our project. Some parts of the code (namely the one dealing with images stored in Firebase Storage) could unfortunately not be abstracted for the moment at least. However, every calls to Firebase Firestore and Firebase Realtime Database could be modified based on our abstract classes and interfaces. To achieve this, despite the challenges we faced, we pulled together and collaborated in a friendly and professional atmosphere. In fact, we did three standup meetings (Monday, Wednesday and Thursday).

One important point to note about this sprint is that we were finally able to get rid of our “Firebase Database runloop (19.7.0)” error that systematically made the tests fail on Cirrus and prevented us from merging with the main branch (this was achieved by removing some of our navigation related tests). Thanks to this, we were again able to access the lines covered by the tests on Code Climate (which was very useful to spot the parts of code still to be tested).

⚠️ Most importantly, as the semester comes slowly but surely to an end, we will have to seriously discuss (among the team, but also with the TAs) where to put the priority for the last three weeks.