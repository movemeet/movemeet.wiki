## Summary for week 12
* * *


### Anthony
* * *
On Friday evening (the 14th of May), I did an extra meeting with Jean-Luc to speak about the remaining work we have to do during the last three weeks of the semester. We also briefly discussed about the “Firebase Database runloop (19.7.0)” error that suddenly reappeared when I merged my branch into the main branch! This error is apparently definitely due to the navigation to the chat. On Monday morning, I did an extra meeting with Kepler to fix a problem related to the “getDocumentPath()” method of the activities. On Monday evening, I did my first pull request review of the week for the work made by Jean-Luc for improving our coverage up to 82%! On Tuesday evening, Victor and I did an extra meeting to exchange information and see which direction we will take to implement the cache feature in accordance with the Firebase Storage abstraction. On Wednesday afternoon, Jean-Luc and I did an extra meeting to discuss the redirections that we plan to implement at the beginning of each activity to redirect the user to LoginActivity (in case he is not logged in anymore!). All in all, this week, contrary to the other weeks, I started working much earlier for SDP which allowed me not only to advance in my tasks (among others implementing the Firebase Storage abstraction), but also to finish those that some of my colleagues had not finished (regarding Firebase abstraction in EditProfileActivity for instance) and also to correct some bugs that we had for some weeks (such as registering participants to activities in Firebase Firestore and setting header pictures to sport activities in a consistent manner).

My time estimate for this week was reasonably correct considering the fact that I planned to work a bit more than 8 hours on our app since we still have a lot of work to do before the end of the semester (in two weeks).

Next week I will focus on the priorities we will discuss with the team to ensure the proper functioning of the app but also the satisfaction of the requirements (i.e. working on the test coverage, surely helping Victor with the local cache, implementing my remaining backlog tasks and frozen sprint tasks, etc.).

### Jean-Luc
* * *
As planned, this week I finished refactoring the navigation which also allowed me to test it well and increase the coverage considerably. The estimated time to do this was quite good but slightly too low. I was then able to work on a small refactor in the logic of our onCreate method which allows to avoid some bugs concerning a user who can be null.

I started earlier in the week to work on SDP which allowed me to review earlier and to distribute my hours better over the week.

Next week, I will work on the uploadActivity layout to have a better visual than the current one.

### Kepler
* * *
This week, I worked on linking the GPS recording data that the user can generate with the specific Activity that prompted the recording. I also spoke with some of my teammates to hunt down some bugs that were hampering our progress.

Linking the GPS data to the Activity was more or less trivial, and I was able to adapt the previous code and tests to work with the new code. However, I was held back from merging by other tests unrelated to the GPS recording. I have not yet found the solution to all the test failures, but I assume it is due to some tests not being self-contained and detrimentally interacting with other tests.

Next week, I will make sure that the user can display the stats from their recording and will continue hunting bugs.


### Mark
* * *

This week I worked on merging my older code and implementing the Workout feature.
I have also modified the tests of my classes as it was suggested by some of my teammates in the Pull Request reviews. 

My time estimates for writing new tests was accurate, but not for the code merging, since there were some conflicts with the changes regarding the Navigation.

Next week, I am planning on writing tests for the Workouts.

### Roxane (scrum master)
* * *
This week, I work for the new feature, the list of registered activities. I split it in two tasks, get and set this list and make the layout. I have to change the user in Firestore database, and the model user, for make it easier and faster. I also do a layout for display this list of activities.

My time estimate for this week was reasonably correct, but I had some problem with some tests in other activity, so it takes my some time to understand how fix it.

For next week, I will make the link between the two tasks, and add some test.

### Victor 
* * *
This week, I've been working on the cache for the activity pictures. I've had a meeting on Tuesday with Anthony to discuss the implementation of Firebase storage's abstraction, and how it relates to the cache. I struggled with how the directories were created and stored on local, as well as the refactoring of the permission checkers. I've managed to make the cache work with the new abstraction and the image handler (that loads and uploads images from/to the database) but I didn't have the time to add tests, so I decided to wait for next week before merging my code. I also found a bug in the firestore database that prevented the new activities from displaying on the map. I think my time estimation is good, and that we'll be able to implement all the features that we want, as well as having a robust code by next week. However, I wonder if we will have time to clean some parts of the code that still look a bit messy in my opinion.
Next week, I will work on the cache tests and merge my code, as well as trying to refactor the code in the best possible way and adding missing comments.


### Overall team
* * *
This week we made 3 stand up meeting : Monday, Wednesday and Thursday. Monday and Wednesday we show our work and discuss about some commons test failure. As usual, Thursday we merge together and help those who have problems.
We also spend time in code coverage, and we finally exceeded 80%.
For the abstraction, realtime database is finished, Firebase Storage and the navigation bar too.
