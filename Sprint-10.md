## Summary for week 10
 * * *


### Anthony
* * *
During this refactoring sprint, I first created a Google Doc document referencing the different bugs discussed with Lei and Dorian last Friday so that we can organize ourselves for solving them in the days to come. On Tuesday, I did a pull request review for the work made by Jean-Luc for having shifted all our hard-coded strings into strings.xml. I also added a few user stories in the sprint backlog (most of them related to new chat functionalities and additional privileges for the sport activity organizer). On Wednesday, we did an extra meeting with Jean-Luc so that I could make the working of Firebase (and its different services) clear to him. We also worked together to implement Firestore abstraction in RegisterActivity and ProfileActivity. I also updated the User class and created different files to properly handle the Kepler’s abstraction for the objects of type User (UserSerializer and FirestoreUserManager) and for the objects of type Message (MessageSerializer). During the whole week, Kepler helped the entire team to understand the concepts of abstraction and how to use his classes. On Thursday, Jean-Luc and I made an extra meeting to work together and exchange information about testing. Here, I prepared additional tests for RegisterActivity and ProfileActivity.

This sprint was a bit special and I guess we all worked more than what we expected in order to attempt to refactor our whole project (package architecture, strings extraction, Firebase abstraction, etc.)

In addition to my upcoming tasks, next week I will try to modify some of my tests that are not yet using Kepler’s abstraction and implement abstraction wherever it will be possible (maybe with an abstraction of Firebase Storage or Firebase Realtime Database).


### Jean-Luc (Scrum master)
* * *
This week I started by going over all the layouts to remove the hardcoded strings and put them in the string.xml document. I also took the opportunity to quickly fix some display problems. After that, I worked with Anthony on the abstraction of RegisterActivity, he also explained me more in detail how firebase works.

This sprint was a bit special and the work required was different from the other sprint but it allowed me to understand more in detail the use of firebase.

For next week, there are still some abstractions to do and it will be necessary to use the new implementation of the navigation made by kepler which allows to avoid the repetitions of code.


### Kepler
* * *
This week was dedicated to refactoring the code according to problems described in the code review. 
Since I was the one who created the classes for a generic backend interface, I created a document explaining the classes and how to use them so that my teammates could have a reference. Furthermore, we held several meetings throughout the week during which I further explained how to use the classes to the team, and we solved problems that arose together.

Aside from the team effort, I added documentation to classes that I wrote and refactored them to use the new generic interface. I also wrote new classes (BackendInterfaceProvider and AuthentificationProvider) which would allow us to mock backend services in the future so as to not have to rely on online Firebase services.

Next week, I will work on removing Firebase reliance from the tests.


### Mark
* * *

This week I was working on refactoring the EditProfileActivity to abstract it from using the Firebase code directly. On top of that, I used the extra time to improve the DistanceCalculator class and enrich the test suite for it.

The time estimates for my own code were more or less realistic, however, that was not the case for the refactoring and abstracting.

Next week, I will get back to working on the Workout feature.


### Roxane
* * *
This week, I work on the Firebase abstraction for class description activity, main and description for unregistered users. This work were hard to understand, but Kepler create a good documentation, and help us during stand up meeting.
I also take the time for clean my code, and add documentation.

Next week I hope the refactoring will finish, and so I can work on the list of activities.

### Victor 
* * *
This week, I've been working on using Firestore abstraction for the maps. But I figured that Firestore was mostly used for the Activities updater, and I had to spend most of my time on the class. I also noticed that this class could have been refactored in many ways, mainly in how I was using the listeners and the callbacks for the map. I also had to spend quite some time on the tests, to make them work for the map given the new abstraction. I think that my classes (main map, mini map, Activities Updater and Location fetcher) are now more pleasant to read. I also added documentation on the classes. I found a few bugs in the abstraction, and for the serializer, where the deserialize method didn't work correctly with Firebase.
We still struggle with some tests not passing for unknow reasons (or passing in local, but not on Cirrus), and it's frustrating as we'd like to move forward. I'm also looking forward to starting to work on the cache next week, but I might have to delay again if some abstraction is still required.


### Overall team
* * *
This week was special for the team because we had to stop our projects to refactor the code using the abstraction done by kepler last week.

This sprint required a big effort from the whole team but everyone gave their best. We can especially thank Kepler for his huge help during the whole sprint, he wrote a detailed document to explain us how to use his implementation. 

To help each other and succeed in this big step, we had a meeting every night from Monday to Thursday. Where everyone could explain their problems and if problems persisted, Kepler would unblock us with his knowledge of his Abstraction.